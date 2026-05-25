# 第15课：Web3j 调用以太坊合约

> 学习时间：3-4小时 | 难度：⭐⭐⭐⭐

## 📋 本课目标

- 掌握 Web3j 库的安装和使用
- 学会连接以太坊节点
- 实现 ETH 余额查询和转账
- 调用智能合约（ERC20 为例）
- 监听合约事件

## 🔄 前端类比

| Web3 前端（ethers.js / web3.js） | Java（Web3j） |
|--------------------------------|--------------|
| `new ethers.JsonRpcProvider(url)` | `Web3j.build(new HttpService(url))` |
| `provider.getBalance(address)` | `web3j.ethGetBalance(address, ...).send()` |
| `contract.balanceOf(address)` | `contract.balanceOf(address).send()` |
| `contract.on("Transfer", ...)` | `contract.transferEventFlowable(...)` |
| `wallet.signMessage(msg)` | `Sign.signMessage(msg, credentials)` |
| `ethers.parseEther("1.0")` | `Convert.toWei("1.0", Convert.Unit.ETHER)` |

## 1. 添加依赖

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.web3j</groupId>
    <artifactId>core</artifactId>
    <version>4.11.3</version>
</dependency>
```

## 2. 连接以太坊节点

### 获取 RPC 节点

开发阶段可以用免费公共节点（生产环境用付费节点或自己搭）：

- **Chainlist**: https://chainlist.org/
- **Alchemy**: https://www.alchemy.com/（免费额度）
- **Infura**: https://infura.io/（免费额度）
- **公共 RPC**: `https://eth.llamarpc.com`、`https://rpc.ankr.com/eth`

### 连接代码

```java
package com.skillsbay.service;

import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;
import org.web3j.protocol.Web3j;
import org.web3j.protocol.core.DefaultBlockParameterName;
import org.web3j.protocol.core.methods.response.*;
import org.web3j.protocol.http.HttpService;

import java.math.BigInteger;

@Slf4j
@Service
public class EthereumService {

    private final Web3j web3j;

    public EthereumService(@Value("${blockchain.ethereum.rpc-url}") String rpcUrl) {
        this.web3j = Web3j.build(new HttpService(rpcUrl));
        log.info("以太坊节点连接成功: {}", rpcUrl);
    }

    /**
     * 获取最新区块号
     */
    public BigInteger getLatestBlockNumber() {
        try {
            EthBlockNumber blockNumber = web3j.ethBlockNumber().send();
            return blockNumber.getBlockNumber();
        } catch (Exception e) {
            log.error("获取区块号失败", e);
            throw new RuntimeException("获取区块号失败", e);
        }
    }

    /**
     * 获取网络 ID（确认连接的是哪条链）
     */
    public BigInteger getChainId() {
        try {
            EthChainId chainId = web3j.ethChainId().send();
            return chainId.getChainId();
        } catch (Exception e) {
            log.error("获取 Chain ID 失败", e);
            throw new RuntimeException("获取 Chain ID 失败", e);
        }
    }
}
```

## 3. 查询 ETH 余额

```java
@Service
public class EthereumService {

    // ... 上面的代码

    /**
     * 查询 ETH 余额
     * @param address 钱包地址
     * @return 余额（单位：wei）
     */
    public BigInteger getEthBalance(String address) {
        try {
            EthGetBalance balance = web3j.ethGetBalance(
                address,
                DefaultBlockParameterName.LATEST  // 最新区块
            ).send();

            return balance.getBalance();
        } catch (Exception e) {
            log.error("查询余额失败: {}", address, e);
            return BigInteger.ZERO;
        }
    }

    /**
     * 查询 ETH 余额（转为 Ether 单位）
     */
    public BigDecimal getEthBalanceInEther(String address) {
        BigInteger wei = getEthBalance(address);
        return Convert.fromWei(new BigDecimal(wei), Convert.Unit.ETHER);
    }

    /**
     * 批量查询余额
     */
    public Map<String, BigInteger> getBatchBalances(List<String> addresses) {
        Map<String, BigInteger> result = new ConcurrentHashMap<>();

        List<CompletableFuture<Void>> futures = addresses.stream()
            .map(addr -> CompletableFuture.runAsync(() -> {
                BigInteger balance = getEthBalance(addr);
                result.put(addr, balance);
            }))
            .toList();

        CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
        return result;
    }
}
```

## 4. 发送交易

```java
@Service
public class EthereumService {

    // ... 上面的代码

    /**
     * 发送 ETH 转账
     * ⚠️ 生产环境私钥必须用 KMS 管理，这里仅做演示
     */
    public String sendTransaction(String privateKey, String to, BigDecimal amountInEther) {
        try {
            // 1. 加载凭证
            Credentials credentials = Credentials.create(privateKey);

            // 2. 获取 Gas Price
            EthGasPrice gasPrice = web3j.ethGasPrice().send();
            BigInteger gasPriceWei = gasPrice.getGasPrice();

            // 3. 获取 nonce
            EthGetTransactionCount txCount = web3j.ethGetTransactionCount(
                credentials.getAddress(),
                DefaultBlockParameterName.LATEST
            ).send();
            BigInteger nonce = txCount.getTransactionCount();

            // 4. 构建交易
            BigInteger value = Convert.toWei(amountInEther, Convert.Unit.ETHER).toBigInteger();
            RawTransaction rawTx = RawTransaction.createEtherTransaction(
                nonce,
                gasPriceWei,
                BigInteger.valueOf(21000),  // gas limit（标准 ETH 转账）
                to,
                value
            );

            // 5. 签名交易
            byte[] signedTx = TransactionEncoder.signMessage(rawTx, credentials);

            // 6. 发送交易
            EthSendTransaction response = web3j.ethSendRawTransaction(
                Numeric.toHexString(signedTx)
            ).send();

            if (response.hasError()) {
                log.error("交易发送失败: {}", response.getError().getMessage());
                throw new RuntimeException("交易发送失败: " + response.getError().getMessage());
            }

            String txHash = response.getTransactionHash();
            log.info("交易已发送: {}", txHash);
            return txHash;

        } catch (Exception e) {
            log.error("发送交易失败", e);
            throw new RuntimeException("发送交易失败", e);
        }
    }

    /**
     * 等待交易确认
     */
    public TransactionReceipt waitForReceipt(String txHash, int timeoutSeconds) {
        try {
            return web3j.transactionReceiptProcessor()
                .waitForTransactionReceipt(txHash, timeoutSeconds, TimeUnit.SECONDS);
        } catch (Exception e) {
            log.error("等待交易确认超时: {}", txHash, e);
            throw new RuntimeException("交易确认超时", e);
        }
    }
}
```

## 5. 调用 ERC20 代币合约

### 加载合约

```java
/**
 * 加载 ERC20 合约
 * @param contractAddress 合约地址
 */
public Function getErc20Contract(String contractAddress) {
    // ERC20 标准 ABI（只包含常用方法）
    // 实际开发中用完整的 ABI JSON 或生成的 Java Wrapper
    return new Function(
        "balanceOf",
        Arrays.asList(new Address(ownerAddress)),
        Arrays.asList(new TypeReference<Uint256>() {})
    );
}

/**
 * 查询 ERC20 代币余额
 * @param contractAddress 代币合约地址
 * @param ownerAddress 持有者地址
 * @return 余额
 */
public BigInteger getErc20Balance(String contractAddress, String ownerAddress) {
    try {
        // 构造调用
        Function function = new Function(
            "balanceOf",
            Arrays.asList(new Address(ownerAddress)),
            Arrays.asList(new TypeReference<Uint256>() {})
        );

        // 编码调用数据
        String encodedFunction = FunctionEncoder.encode(function);

        // 构造交易对象
        org.web3j.protocol.core.methods.request.Transaction tx =
            org.web3j.protocol.core.methods.request.Transaction.createEthCallTransaction(
                ownerAddress,
                contractAddress,
                encodedFunction
            );

        // 调用合约
        EthCall response = web3j.ethCall(tx, DefaultBlockParameterName.LATEST).send();

        // 解码返回值
        List<Type> decoded = FunctionReturnDecoder.decode(
            response.getValue(),
            function.getOutputParameters()
        );

        if (!decoded.isEmpty() && decoded.get(0) instanceof Uint256) {
            return ((Uint256) decoded.get(0)).getValue();
        }
        return BigInteger.ZERO;

    } catch (Exception e) {
        log.error("查询 ERC20 余额失败: {} {}", contractAddress, ownerAddress, e);
        return BigInteger.ZERO;
    }
}

/**
 * 查询代币信息
 */
public TokenInfo getErc20Info(String contractAddress) {
    try {
        String name = callContractRead(contractAddress, "name");
        String symbol = callContractRead(contractAddress, "symbol");
        BigInteger decimals = callContractReadUint(contractAddress, "decimals");

        return TokenInfo.builder()
            .contractAddress(contractAddress)
            .name(name)
            .symbol(symbol)
            .decimals(decimals.intValue())
            .build();

    } catch (Exception e) {
        log.error("查询代币信息失败: {}", contractAddress, e);
        return null;
    }
}

@Data @Builder
public static class TokenInfo {
    private String contractAddress;
    private String name;
    private String symbol;
    private Integer decimals;
}
```

## 6. 使用 Web3j Maven Plugin 生成合约 Wrapper（推荐）

有了合约 ABI，可以用 Maven Plugin 自动生成 Java 类：

```xml
<!-- pom.xml -->
<plugin>
    <groupId>org.web3j</groupId>
    <artifactId>web3j-maven-plugin</artifactId>
    <version>4.11.3</version>
    <configuration>
        <packageName>com.skillsbay.contract</packageName>
        <sourceDestination>${project.basedir}/src/main/java</sourceDestination>
        <soliditySourceFiles>
            <directory>${project.basedir}/src/main/resources/abi</directory>
            <includes>
                <include>ERC20.json</include>
            </includes>
        </soliditySourceFiles>
    </configuration>
</plugin>
```

```bash
# 生成合约 Wrapper
mvn web3j:generate
```

```java
// 生成后的使用方式（比上面手写 encode/decode 方便太多）
ERC20 contract = ERC20.load(
    "0xContractAddress...",
    web3j,
    credentials,
    new DefaultGasProvider()
);

BigInteger balance = contract.balanceOf("0xUserAddress...").send();
String name = contract.name().send();
String symbol = contract.symbol().send();
BigInteger decimals = contract.decimals().send();

// 转账 ERC20
TransactionReceipt receipt = contract.transfer(toAddress, amount).send();
```

## 7. 事件监听

```java
/**
 * 监听 USDT Transfer 事件
 */
public void listenTransferEvents(String contractAddress) {
    ERC20 contract = ERC20.load(contractAddress, web3j, credentials, new DefaultGasProvider());

    // 实时监听
    Disposable subscription = contract.transferEventFlowable(
        DefaultBlockParameterName.LATEST,  // 从最新区块开始
        DefaultBlockParameterName.LATEST   // 到最新区块（持续监听）
    ).subscribe(event -> {
        log.info("Transfer 事件: from={}, to={}, value={}",
            event.from, event.to, event.value);
        // 这里可以：存入数据库、发送通知、触发业务逻辑
    });

    // 不需要时取消监听
    // subscription.dispose();
}

/**
 * 扫描历史事件
 */
public List<ERC20.TransferEventResponse> scanHistoricalTransfers(
        String contractAddress, BigInteger startBlock, BigInteger endBlock) {

    ERC20 contract = ERC20.load(contractAddress, web3j, credentials, new DefaultGasProvider());

    List<ERC20.TransferEventResponse> events = new ArrayList<>();
    contract.transferEventFlowable(
        DefaultBlockParameter.valueOf(startBlock),
        DefaultBlockParameter.valueOf(endBlock)
    ).subscribe(events::add);

    return events;
}
```

## 8. Spring Boot 集成

```java
// application-dev.yml
blockchain:
  ethereum:
    rpc-url: https://eth.llamarpc.com
    chain-id: 1

// BlockchainConfig.java
@Data
@Component
@ConfigurationProperties(prefix = "blockchain")
public class BlockchainConfig {
    private EthereumConfig ethereum;
    private TonConfig ton;

    @Data
    public static class EthereumConfig {
        private String rpcUrl;
        private Integer chainId;
    }
}

// EthereumService.java（注入配置）
@Service
@Slf4j
public class EthereumService {

    private final Web3j web3j;

    public EthereumService(BlockchainConfig config) {
        this.web3j = Web3j.build(new HttpService(config.getEthereum().getRpcUrl()));
        log.info("连接到以太坊: {} (chainId={})",
            config.getEthereum().getRpcUrl(), config.getEthereum().getChainId());
    }
}

// Controller
@RestController
@RequestMapping("/api/v1/ethereum")
@RequiredArgsConstructor
public class EthereumController {

    private final EthereumService ethereumService;

    @GetMapping("/balance/{address}")
    public Result<Map<String, Object>> getBalance(@PathVariable String address) {
        BigInteger wei = ethereumService.getEthBalance(address);
        BigDecimal ether = Convert.fromWei(new BigDecimal(wei), Convert.Unit.ETHER);

        return Result.success(Map.of(
            "address", address,
            "wei", wei.toString(),
            "ether", ether.toPlainString()
        ));
    }

    @GetMapping("/block/latest")
    public Result<BigInteger> getLatestBlock() {
        return Result.success(ethereumService.getLatestBlockNumber());
    }

    @GetMapping("/erc20/{contractAddress}/balance/{ownerAddress}")
    public Result<Map<String, Object>> getErc20Balance(
            @PathVariable String contractAddress,
            @PathVariable String ownerAddress) {
        BigInteger balance = ethereumService.getErc20Balance(contractAddress, ownerAddress);
        return Result.success(Map.of(
            "contract", contractAddress,
            "owner", ownerAddress,
            "balance", balance.toString()
        ));
    }
}
```

## 📝 本课作业

1. **连接节点**：用 Web3j 连接以太坊主网，打印最新区块号
2. **查询余额**：查询 Vitalik 地址的 ETH 余额（`0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045`）
3. **ERC20 查询**：查询 USDT 合约（`0xdAC17F958D2ee523a2206206994597C13D831ec7`）的 name/symbol/decimals
4. **监听事件**：监听 USDT 最新 10 个 Transfer 事件

[第15课的作业代码](../homework/day15/)

## 🎯 检查点

- [ ] 能用 Web3j 连接以太坊节点
- [ ] 能查询 ETH 余额（wei 和 ether 单位互转）
- [ ] 能调用 ERC20 合约（balanceOf、name、symbol）
- [ ] 理解 ABI 和合约方法编码
- [ ] 了解事件监听的基本方式

## ⏭️ 下一课

以太坊搞定了，接下来接入 TON 区块链 → [第16课：TON 区块链集成](./day16-ton.md)
