# 第20-21课：实战 - 区块链交互服务

> 学习时间：6-8小时（2天）| 难度：⭐⭐⭐⭐⭐

## 📋 本课目标

- 整合第三周所有知识
- 构建完整的多链交互服务
- 实现余额查询、交易监控、Gas 预测
- 掌握定时任务和异步处理
- 输出一个完整的 Web3 后端模块

## 1. 项目架构

```
skillsbay-api/
├── src/main/java/com/skillsbay/
│   ├── blockchain/                       # 区块链模块
│   │   ├── config/
│   │   │   └── BlockchainConfig.java     # 多链配置
│   │   ├── ether/
│   │   │   ├── EthereumService.java      # ETH 服务
│   │   │   ├── Erc20Service.java         # ERC20 服务
│   │   │   └── EthEventService.java      # ETH 事件监听
│   │   ├── ton/
│   │   │   ├── TonApiService.java        # TON API 服务
│   │   │   └── TonJettonService.java     # Jetton 服务
│   │   ├── cache/
│   │   │   ├── BalanceCacheService.java  # 余额缓存
│   │   │   └── GasPriceCacheService.java # Gas 缓存
│   │   ├── monitor/
│   │   │   ├── TransactionMonitor.java   # 交易监控
│   │   │   └── GasPriceMonitor.java      # Gas 监控
│   │   └── controller/
│   │       ├── BalanceController.java    # 余额查询
│   │       ├── TransactionController.java
│   │       └── GasController.java        # Gas 查询
```

## 2. 核心服务实现

### 多链余额聚合服务

```java
package com.skillsbay.blockchain.service;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.math.BigInteger;
import java.util.Map;
import java.util.concurrent.CompletableFuture;

/**
 * 多链余额聚合查询
 * 一次请求，查询所有链的余额
 */
@Slf4j
@Service
@RequiredArgsConstructor
public class MultiChainBalanceService {

    private final EthereumService ethService;
    private final TonApiService tonService;
    private final BalanceCacheService cacheService;

    /**
     * 查询多链余额
     */
    public MultiChainBalances getBalances(String ethAddress, String tonAddress) {
        // 并行查询（不互相等待）
        CompletableFuture<ChainBalance> ethFuture = CompletableFuture.supplyAsync(
            () -> queryEthBalance(ethAddress)
        );

        CompletableFuture<ChainBalance> tonFuture = CompletableFuture.supplyAsync(
            () -> queryTonBalance(tonAddress)
        );

        // 等待所有查询完成
        CompletableFuture.allOf(ethFuture, tonFuture).join();

        return MultiChainBalances.builder()
            .eth(ethFuture.join())
            .ton(tonFuture.join())
            .totalValueUsd(calculateTotalUsd(ethFuture.join(), tonFuture.join()))
            .updatedAt(Instant.now())
            .build();
    }

    private ChainBalance queryEthBalance(String address) {
        try {
            // 查缓存
            BigInteger cached = cacheService.getEthBalance(address);
            if (cached != null) {
                return ChainBalance.builder()
                    .chain("ETH")
                    .address(address)
                    .balance(new BigDecimal(cached))
                    .decimals(18)
                    .symbol("ETH")
                    .fromCache(true)
                    .build();
            }

            // 查链上
            BigInteger balance = ethService.getEthBalance(address);
            cacheService.setEthBalance(address, balance);

            return ChainBalance.builder()
                .chain("ETH")
                .address(address)
                .balance(new BigDecimal(balance))
                .decimals(18)
                .symbol("ETH")
                .fromCache(false)
                .build();

        } catch (Exception e) {
            log.error("ETH 余额查询失败: {}", address, e);
            return ChainBalance.error("ETH", address, e.getMessage());
        }
    }

    private ChainBalance queryTonBalance(String address) {
        try {
            BigInteger balance = tonService.getBalance(address);
            return ChainBalance.builder()
                .chain("TON")
                .address(address)
                .balance(new BigDecimal(balance))
                .decimals(9)
                .symbol("TON")
                .build();
        } catch (Exception e) {
            log.error("TON 余额查询失败: {}", address, e);
            return ChainBalance.error("TON", address, e.getMessage());
        }
    }

    private String calculateTotalUsd(ChainBalance... balances) {
        // 简化：实际项目中调用价格 API（CoinGecko / CoinMarketCap）
        return "N/A (需要价格 API)";
    }

    @Data @Builder
    public static class MultiChainBalances {
        private ChainBalance eth;
        private ChainBalance ton;
        private String totalValueUsd;
        private Instant updatedAt;
    }

    @Data @Builder
    public static class ChainBalance {
        private String chain;
        private String address;
        private BigDecimal balance;
        private Integer decimals;
        private String symbol;
        private Boolean fromCache;
        private String error;

        public static ChainBalance error(String chain, String address, String msg) {
            return ChainBalance.builder()
                .chain(chain).address(address).error(msg).build();
        }
    }
}
```

### 交易监控服务

```java
/**
 * 交易监控服务
 * 监听特定地址的交易活动，发生交易时触发通知
 */
@Slf4j
@Service
public class TransactionMonitorService {

    private final Web3j web3j;
    private final TransactionMapper transactionMapper;
    private final NotificationService notificationService;

    // 监控的地址集合（可从数据库动态加载）
    private final Set<String> watchedAddresses = ConcurrentHashMap.newKeySet();

    // 是否正在监控
    private volatile boolean monitoring = false;

    @Value("${blockchain.monitor.poll-interval:10000}")
    private long pollInterval;  // 轮询间隔（ms）

    /**
     * 开始监控（轮询新区块）
     */
    @PostConstruct
    public void startMonitoring() {
        if (monitoring) return;
        monitoring = true;

        log.info("交易监控已启动，轮询间隔: {}ms", pollInterval);

        CompletableFuture.runAsync(() -> {
            BigInteger lastBlock = null;

            while (monitoring) {
                try {
                    BigInteger currentBlock = web3j.ethBlockNumber().send().getBlockNumber();

                    if (lastBlock == null) {
                        lastBlock = currentBlock;
                        Thread.sleep(pollInterval);
                        continue;
                    }

                    // 有新块
                    if (currentBlock.compareTo(lastBlock) > 0) {
                        // 扫描新区块
                        for (BigInteger blockNum = lastBlock.add(BigInteger.ONE);
                             blockNum.compareTo(currentBlock) <= 0;
                             blockNum = blockNum.add(BigInteger.ONE)) {

                            scanBlock(blockNum);
                        }
                        lastBlock = currentBlock;
                    }

                    Thread.sleep(pollInterval);

                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    break;
                } catch (Exception e) {
                    log.error("交易监控异常", e);
                    try {
                        Thread.sleep(pollInterval);
                    } catch (InterruptedException ie) {
                        Thread.currentThread().interrupt();
                        break;
                    }
                }
            }
        });
    }

    private void scanBlock(BigInteger blockNumber) throws IOException {
        EthBlock block = web3j.ethGetBlockByNumber(
            DefaultBlockParameter.valueOf(blockNumber), true
        ).send();

        List<EthBlock.TransactionResult> txs = block.getBlock().getTransactions();

        for (EthBlock.TransactionResult txResult : txs) {
            EthBlock.TransactionObject tx = (EthBlock.TransactionObject) txResult.get();

            // 检查是否涉及监控地址
            String from = tx.getFrom();
            String to = tx.getTo();

            if (watchedAddresses.contains(from) || watchedAddresses.contains(to)) {
                log.info("🔔 监控地址有交易: from={} to={} block={}",
                    from, to, blockNumber);

                // 保存交易
                saveMonitoredTransaction(tx, blockNumber);

                // 发送通知
                sendNotification(tx, blockNumber);
            }
        }
    }

    /**
     * 添加监控地址
     */
    public void addWatchedAddress(String address) {
        watchedAddresses.add(address.toLowerCase());
        log.info("添加监控地址: {}", address);
    }

    /**
     * 移除监控地址
     */
    public void removeWatchedAddress(String address) {
        watchedAddresses.remove(address.toLowerCase());
        log.info("移除监控地址: {}", address);
    }

    private void saveMonitoredTransaction(EthBlock.TransactionObject tx, BigInteger blockNumber) {
        Transaction entity = new Transaction();
        entity.setTxHash(tx.getHash());
        entity.setFromAddress(tx.getFrom());
        entity.setToAddress(tx.getTo());
        entity.setValue(tx.getValue());
        entity.setGasPrice(tx.getGasPrice());
        entity.setChain("ETH");
        entity.setStatus("pending");
        entity.setBlockNumber(blockNumber);
        transactionMapper.insert(entity);
    }

    private void sendNotification(EthBlock.TransactionObject tx, BigInteger blockNumber) {
        String message = String.format(
            "地址 %s 有交易: %s → %s | 金额: %s ETH | 区块: %s",
            tx.getFrom(),
            tx.getFrom(),
            tx.getTo(),
            Convert.fromWei(new BigDecimal(tx.getValue()), Convert.Unit.ETHER),
            blockNumber
        );
        notificationService.send(message);
    }
}
```

### Controller 层

```java
@RestController
@RequestMapping("/api/v1/blockchain")
@RequiredArgsConstructor
@Slf4j
public class BlockchainController {

    private final MultiChainBalanceService balanceService;
    private final GasEstimator gasEstimator;
    private final TransactionMonitorService monitorService;

    // ====== 余额查询 ======

    @GetMapping("/balances")
    public Result<MultiChainBalanceService.MultiChainBalances> getBalances(
            @RequestParam String ethAddress,
            @RequestParam(required = false) String tonAddress) {
        return Result.success(balanceService.getBalances(ethAddress, tonAddress));
    }

    // ====== Gas 查询 ======

    @GetMapping("/gas/current")
    public Result<GasEstimator.GasEstimate> getCurrentGas(
            @RequestParam(defaultValue = "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb") String from,
            @RequestParam(defaultValue = "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb") String to) {
        return Result.success(gasEstimator.estimateTransactionCost(from, to, BigInteger.ZERO));
    }

    @GetMapping("/gas/trend")
    public Result<GasEstimator.GasTrend> getGasTrend() {
        return Result.success(gasEstimator.getGasTrend(10));
    }

    // ====== 交易监控管理 ======

    @PostMapping("/monitor/address")
    public Result<Void> addMonitorAddress(@RequestParam String address) {
        monitorService.addWatchedAddress(address);
        return Result.success();
    }

    @DeleteMapping("/monitor/address")
    public Result<Void> removeMonitorAddress(@RequestParam String address) {
        monitorService.removeWatchedAddress(address);
        return Result.success();
    }
}
```

## 3. 定时任务调度

```java
@Configuration
@EnableScheduling
@EnableAsync
public class ScheduleConfig {
}

@Component
@Slf4j
@RequiredArgsConstructor
public class ScheduledTasks {

    private final GasPriceMonitor gasMonitor;
    private final TransactionTracker txTracker;
    private final BalanceCacheService cacheService;

    /**
     * 每 30 秒检查 Gas 价格
     */
    @Scheduled(fixedDelay = 30000)
    public void checkGasPrice() {
        try {
            gasMonitor.monitorGasPrice();
        } catch (Exception e) {
            log.error("Gas 检查任务异常", e);
        }
    }

    /**
     * 每 1 分钟检查 pending 交易状态
     */
    @Scheduled(fixedDelay = 60000)
    public void checkPendingTransactions() {
        try {
            txTracker.checkPendingTransactions();
        } catch (Exception e) {
            log.error("交易检查任务异常", e);
        }
    }

    /**
     * 每天凌晨 3 点清理过期缓存
     */
    @Scheduled(cron = "0 0 3 * * ?")
    public void cleanExpiredCache() {
        log.info("开始清理过期缓存");
        cacheService.cleanExpired();
    }
}
```

## 4. API 文档总览

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/v1/blockchain/balances` | 多链余额聚合查询 |
| GET | `/api/v1/blockchain/gas/current` | 当前 Gas 费用 |
| GET | `/api/v1/blockchain/gas/trend` | Gas 趋势 + 建议 |
| GET | `/api/v1/blockchain/eth/block/latest` | 最新区块号 |
| GET | `/api/v1/blockchain/eth/balance/{address}` | ETH 余额 |
| GET | `/api/v1/blockchain/eth/erc20/{contract}/balance/{owner}` | ERC20 余额 |
| GET | `/api/v1/blockchain/ton/balance/{address}` | TON 余额 |
| GET | `/api/v1/blockchain/ton/tx/{address}` | TON 交易列表 |
| POST | `/api/v1/blockchain/monitor/address` | 添加监控地址 |
| DELETE | `/api/v1/blockchain/monitor/address` | 移除监控地址 |

## 📝 本课作业

1. **多链查询**：实现同时查询 ETH + TON 余额的接口
2. **交易监控**：实现地址监控功能，发生交易时打印日志
3. **Gas 预警**：当 Gas > 100 gwei 时输出告警日志
4. **定时任务**：用 @Scheduled 实现定时检查 pending 交易

## 🎯 检查点

- [ ] 能聚合查询多链余额
- [ ] 能实现交易监控（轮询区块）
- [ ] 能用定时任务定期检查状态
- [ ] 能用 CompletableFuture 并行查询
- [ ] 完整的错误处理和日志

## 🎉 第三周完成！

恭喜！你已经掌握了 Web3 后端开发的核心能力：
- ✅ Web3j 调用以太坊（余额、交易、合约、事件）
- ✅ TON 区块链集成（余额、交易、Jetton）
- ✅ 交易构建、签名、发送
- ✅ 事件监听 + Gas 估算
- ✅ Redis 缓存 + 消息队列
- ✅ 多链交互服务

**下周学工程化和面试！**

## ⏭️ 下一课

进入第四周：测试和部署 → [第22课：单元测试 JUnit 5 + Mockito](../week4/day22-testing.md)
