# 第18课：事件监听 + Gas 估算

> 学习时间：3-4小时 | 难度：⭐⭐⭐⭐

## 📋 本课目标

- 掌握合约事件监听（实时 + 历史扫描）
- 学会 Gas Price 动态估算
- 实现交易状态追踪
- 了解 EIP-1559 动态费用机制

## 🔄 前端类比

| ethers.js | Java Web3j |
|-----------|-----------|
| `contract.on("Transfer", callback)` | `contract.transferEventFlowable(...).subscribe(...)` |
| `contract.queryFilter("Transfer", from, to)` | `contract.transferEventFlowable(start, end)` |
| `provider.getFeeData()` | `web3j.ethGasPrice().send()` + `ethMaxPriorityFeePerGas()` |
| `tx.wait(1)` | `web3j.transactionReceiptProcessor().waitForTransactionReceipt(...)` |
| `provider.on("block", ...)` | `web3j.blockFlowable(false).subscribe(...)` |

## 1. 事件监听

### 实时监听 Transfer 事件

```java
@Service
@Slf4j
public class EventListeningService {

    private final Web3j web3j;
    private final List<Disposable> subscriptions = new ArrayList<>();

    public EventListeningService(Web3j web3j) {
        this.web3j = web3j;
    }

    /**
     * 开始监听 ERC20 Transfer 事件
     */
    public void startListeningTransfers(String contractAddress) {
        ERC20 contract = ERC20.load(
            contractAddress, web3j,
            new ReadonlyTransactionManager(web3j, contractAddress),
            new DefaultGasProvider()
        );

        Disposable subscription = contract.transferEventFlowable(
            DefaultBlockParameterName.LATEST,
            DefaultBlockParameterName.LATEST
        ).subscribe(
            event -> {
                log.info("🔔 Transfer: {} → {} value={}",
                    event.from, event.to, event.value);
                // 存入数据库
                saveTransferEvent(event);
            },
            error -> log.error("事件监听错误", error),
            () -> log.info("事件监听完成")
        );

        subscriptions.add(subscription);
        log.info("开始监听 Transfer 事件: {}", contractAddress);
    }

    /**
     * 监听新区块
     */
    public void startListeningBlocks() {
        Disposable subscription = web3j.blockFlowable(false)  // false = 不包含完整交易
            .subscribe(block -> {
                log.info("新区块: #{} hash={} txCount={}",
                    block.getBlock().getNumber(),
                    block.getBlock().getHash(),
                    block.getBlock().getTransactions().size()
                );
            });

        subscriptions.add(subscription);
    }

    /**
     * 停止所有监听
     */
    @PreDestroy
    public void stopAll() {
        subscriptions.forEach(Disposable::dispose);
        subscriptions.clear();
        log.info("已停止所有事件监听");
    }

    private void saveTransferEvent(ERC20.TransferEventResponse event) {
        // 存入数据库、发送通知等
    }
}
```

### 扫描历史事件

```java
@Service
@Slf4j
public class HistoricalEventScanner {

    private final Web3j web3j;

    public HistoricalEventScanner(Web3j web3j) {
        this.web3j = web3j;
    }

    /**
     * 扫描指定区块范围的 Transfer 事件
     */
    public List<TransferEvent> scanHistoricalTransfers(
            String contractAddress,
            BigInteger fromBlock,
            BigInteger toBlock) {

        ERC20 contract = ERC20.load(
            contractAddress, web3j,
            new ReadonlyTransactionManager(web3j, contractAddress),
            new DefaultGasProvider()
        );

        List<TransferEvent> events = new ArrayList<>();

        // 分批扫描（防止一次扫太多超时）
        BigInteger batchSize = BigInteger.valueOf(1000);
        BigInteger currentStart = fromBlock;

        while (currentStart.compareTo(toBlock) < 0) {
            BigInteger currentEnd = currentStart.add(batchSize).min(toBlock);

            log.info("扫描区块: {} → {}", currentStart, currentEnd);

            contract.transferEventFlowable(
                DefaultBlockParameter.valueOf(currentStart),
                DefaultBlockParameter.valueOf(currentEnd)
            ).blockingSubscribe(event -> {
                events.add(TransferEvent.builder()
                    .from(event.from)
                    .to(event.to)
                    .value(event.value)
                    .transactionHash(event.log.getTransactionHash())
                    .blockNumber(event.log.getBlockNumber())
                    .contractAddress(contractAddress)
                    .build()
                );
            });

            currentStart = currentEnd.add(BigInteger.ONE);
        }

        log.info("扫描完成: {} 个 Transfer 事件", events.size());
        return events;
    }

    @Data @Builder
    public static class TransferEvent {
        private String from;
        private String to;
        private BigInteger value;
        private String transactionHash;
        private BigInteger blockNumber;
        private String contractAddress;
    }
}
```

## 2. Gas 估算

### EIP-1559 动态费用机制

```
传统 Gas：         EIP-1559（London 升级后）：
Total Fee =         Total Fee = Gas Used × (Base Fee + Priority Fee)
  Gas Price ×
  Gas Used

Base Fee：   每个区块自动调整（网络拥堵 → Base Fee ↑）
Priority Fee：给矿工的小费（越高越快被打包）
Max Fee：    你愿意支付的最高单价
```

```java
@Service
@Slf4j
public class GasEstimator {

    private final Web3j web3j;

    public GasEstimator(Web3j web3j) {
        this.web3j = web3j;
    }

    /**
     * 获取当前 Gas 价格（传统模式）
     */
    public BigInteger getGasPrice() throws IOException {
        EthGasPrice gasPrice = web3j.ethGasPrice().send();
        return gasPrice.getGasPrice();
    }

    /**
     * 获取 EIP-1559 费用信息
     */
    public Eip1559FeeInfo getEip1559FeeInfo() throws IOException {
        // 最新区块的 Base Fee
        EthBlock.Block latestBlock = web3j.ethGetBlockByNumber(
            DefaultBlockParameterName.LATEST, false
        ).send().getBlock();

        BigInteger baseFee = latestBlock.getBaseFeePerGas();

        // 获取优先费（Priority Fee）
        EthMaxPriorityFeePerGas priorityFee = web3j.ethMaxPriorityFeePerGas().send();
        BigInteger maxPriorityFee = priorityFee.getMaxPriorityFeePerGas();

        // 推荐 Max Fee = Base Fee × 2 + Priority Fee（足够应对下个区块的 Base Fee 波动）
        BigInteger maxFee = baseFee.multiply(BigInteger.valueOf(2)).add(maxPriorityFee);

        return Eip1559FeeInfo.builder()
            .baseFee(baseFee)
            .maxPriorityFee(maxPriorityFee)
            .maxFeePerGas(maxFee)
            .totalFeeEstimate(maxPriorityFee.add(baseFee))
            .build();
    }

    /**
     * 估算交易总花费
     */
    public GasEstimate estimateTransactionCost(String from, String to, BigInteger value) {
        try {
            // 估算 Gas Limit
            org.web3j.protocol.core.methods.request.Transaction tx =
                org.web3j.protocol.core.methods.request.Transaction.createEtherTransaction(
                    from, null, null, null, to, value
                );
            BigInteger gasLimit = web3j.ethEstimateGas(tx).send().getAmountUsed();

            // 获取当前 Gas Price
            Eip1559FeeInfo feeInfo = getEip1559FeeInfo();
            BigInteger gasPrice = feeInfo.getTotalFeeEstimate();

            // 总费用
            BigInteger maxCost = gasPrice.multiply(gasLimit);

            return GasEstimate.builder()
                .gasLimit(gasLimit)
                .gasPrice(gasPrice)
                .maxCostWei(maxCost)
                .maxCostEther(Convert.fromWei(new BigDecimal(maxCost), Convert.Unit.ETHER))
                .build();

        } catch (Exception e) {
            log.error("Gas 估算失败", e);
            return null;
        }
    }

    /**
     * 获取 Gas Price 历史趋势（近 10 个区块的平均值）
     */
    public GasTrend getGasTrend(int blockCount) throws IOException {
        return GasTrend.builder()
            .currentGasPrice(getGasPrice())
            .eip1559Info(getEip1559FeeInfo())
            .recommendation(getRecommendation())
            .build();
    }

    private String getRecommendation() throws IOException {
        Eip1559FeeInfo feeInfo = getEip1559FeeInfo();
        BigInteger totalFee = feeInfo.getTotalFeeEstimate();

        // 简单分类
        BigInteger low = Convert.toWei("20", Convert.Unit.GWEI).toBigInteger();
        BigInteger medium = Convert.toWei("50", Convert.Unit.GWEI).toBigInteger();
        BigInteger high = Convert.toWei("100", Convert.Unit.GWEI).toBigInteger();

        if (totalFee.compareTo(low) < 0) return "非常低，适合不急的交易";
        if (totalFee.compareTo(medium) < 0) return "适中，正常速度";
        if (totalFee.compareTo(high) < 0) return "偏高，快速确认";
        return "很高，网络拥堵";
    }

    @Data @Builder
    public static class Eip1559FeeInfo {
        private BigInteger baseFee;
        private BigInteger maxPriorityFee;
        private BigInteger maxFeePerGas;
        private BigInteger totalFeeEstimate;  // baseFee + priorityFee
    }

    @Data @Builder
    public static class GasEstimate {
        private BigInteger gasLimit;
        private BigInteger gasPrice;
        private BigInteger maxCostWei;
        private BigDecimal maxCostEther;
    }

    @Data @Builder
    public static class GasTrend {
        private BigInteger currentGasPrice;
        private Eip1559FeeInfo eip1559Info;
        private String recommendation;
    }
}
```

## 3. 交易状态追踪

```java
@Service
@Slf4j
public class TransactionTracker {

    private final Web3j web3j;
    private final TransactionMapper transactionMapper;

    public TransactionTracker(Web3j web3j, TransactionMapper transactionMapper) {
        this.web3j = web3j;
        this.transactionMapper = transactionMapper;
    }

    /**
     * 追踪交易状态直到确认
     */
    public void trackTransaction(String txHash) {
        CompletableFuture.supplyAsync(() -> {
            try {
                // 等待收据
                TransactionReceipt receipt = web3j.transactionReceiptProcessor()
                    .waitForTransactionReceipt(txHash, 300, TimeUnit.SECONDS);

                // 更新数据库
                Transaction tx = transactionMapper.selectOne(
                    new LambdaQueryWrapper<Transaction>()
                        .eq(Transaction::getTxHash, txHash)
                );

                if (tx != null) {
                    tx.setStatus(receipt.isStatusOK() ? "success" : "failed");
                    tx.setBlockNumber(receipt.getBlockNumber());
                    tx.setGasUsed(receipt.getGasUsed());
                    transactionMapper.updateById(tx);

                    log.info("交易已确认: {} block={} status={}",
                        txHash, receipt.getBlockNumber(), tx.getStatus());
                }

                return receipt;

            } catch (Exception e) {
                log.error("交易追踪失败: {}", txHash, e);

                // 超时可能还在 pending，标记为 unknown
                Transaction tx = transactionMapper.selectOne(
                    new LambdaQueryWrapper<Transaction>()
                        .eq(Transaction::getTxHash, txHash)
                );
                if (tx != null && "pending".equals(tx.getStatus())) {
                    tx.setStatus("unknown");
                    transactionMapper.updateById(tx);
                }

                return null;
            }
        });
    }

    /**
     * 扫描 pending 交易，确认状态
     */
    @Scheduled(fixedDelay = 30000)  // 每 30 秒执行一次
    public void checkPendingTransactions() {
        List<Transaction> pendingTxs = transactionMapper.selectList(
            new LambdaQueryWrapper<Transaction>()
                .eq(Transaction::getStatus, "pending")
        );

        for (Transaction tx : pendingTxs) {
            try {
                EthGetTransactionReceipt receipt = web3j.ethGetTransactionReceipt(
                    tx.getTxHash()
                ).send();

                if (receipt.getTransactionReceipt().isPresent()) {
                    TransactionReceipt r = receipt.getTransactionReceipt().get();
                    tx.setStatus(r.isStatusOK() ? "success" : "failed");
                    tx.setBlockNumber(r.getBlockNumber());
                    tx.setGasUsed(r.getGasUsed());
                    transactionMapper.updateById(tx);

                    log.info("Pending 交易已确认: {}", tx.getTxHash());
                }
            } catch (Exception e) {
                log.error("检查交易状态失败: {}", tx.getTxHash(), e);
            }
        }
    }
}
```

## 4. Gas 价格监控 + 预警

```java
@Service
@Slf4j
public class GasPriceMonitor {

    private final GasEstimator gasEstimator;
    private final BigInteger alertThreshold;

    public GasPriceMonitor(GasEstimator gasEstimator,
                           @Value("${gas.alert-threshold-gwei:100}") Long threshold) {
        this.gasEstimator = gasEstimator;
        this.alertThreshold = Convert.toWei(BigDecimal.valueOf(threshold), Convert.Unit.GWEI).toBigInteger();
    }

    /**
     * 定时检查 Gas 价格
     */
    @Scheduled(fixedDelay = 15000)  // 每 15 秒检查一次
    public void monitorGasPrice() {
        try {
            GasEstimator.GasTrend trend = gasEstimator.getGasTrend(10);
            BigInteger current = trend.getCurrentGasPrice();

            if (current.compareTo(alertThreshold) > 0) {
                // Gas 费太高，发通知
                log.warn("⚠️ Gas 费过高！当前: {} gwei",
                    Convert.fromWei(new BigDecimal(current), Convert.Unit.GWEI));
                // 可以发钉钉/飞书/邮件通知
            }

            log.debug("当前 Gas: {} gwei | {}",
                Convert.fromWei(new BigDecimal(current), Convert.Unit.GWEI),
                trend.getRecommendation());

        } catch (Exception e) {
            log.error("Gas 监控异常", e);
        }
    }
}
```

## 📝 本课作业

1. **事件监听**：监听 USDT 的 Transfer 事件（最新 10 个区块）
2. **Gas 估算**：实现 Gas 预估，打印推荐费用
3. **历史扫描**：扫描 USDT 合约前 100 个区块的 Transfer 事件
4. **状态追踪**：写一个 pending 交易状态检查任务

[第18课的作业代码](../homework/day18/)

## 🎯 检查点

- [ ] 能实时监听合约事件（EventFlowable）
- [ ] 能扫描历史事件（分批次）
- [ ] 理解 EIP-1559 动态费用机制
- [ ] 能估算交易 Gas 费用
- [ ] 能追踪交易确认状态
- [ ] 能用 @Scheduled 做定时任务

## ⏭️ 下一课

区块链核心操作学完了，接下来学缓存和消息队列 → [第19课：Redis 缓存 + 消息队列](./day19-redis-mq.md)
