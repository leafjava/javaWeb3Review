# 第17课：交易构建、签名、发送

> 学习时间：3-4小时 | 难度：⭐⭐⭐⭐⭐

## 📋 本课目标

- 理解以太坊交易结构
- 掌握私钥安全管理方案
- 学会构建、签名、发送交易
- 理解 Nonce 管理和交易重试
- 了解 ERC20 转账全流程

## 🔄 前端类比

| ethers.js | Java Web3j |
|-----------|-----------|
| `new ethers.Wallet(privateKey)` | `Credentials.create(privateKey)` |
| `wallet.signTransaction(tx)` | `TransactionEncoder.signMessage(tx, credentials)` |
| `provider.getTransactionCount(addr)` | `web3j.ethGetTransactionCount(...)` |
| `tx.wait()` | `web3j.transactionReceiptProcessor().waitForTransactionReceipt(...)` |
| `ethers.parseEther("1.0")` | `Convert.toWei("1.0", Convert.Unit.ETHER)` |

## 1. 以太坊交易结构

```java
/**
 * 以太坊交易包含的字段：
 */
public class EthTxStructure {
    // nonce        — 发送方发出的交易序号（防重放）
    // gasPrice     — 愿意支付的 Gas 单价（wei）
    // gasLimit     — 最大 Gas 用量
    // to           — 接收方地址
    // value        — 转账金额（wei）
    // data         — 合约调用数据（普通转账为空）
    // chainId      — 链 ID（防跨链重放，EIP-155）
    // v, r, s      — 签名数据
}
```

## 2. 私钥安全管理（重要！）

### 方案1：环境变量（开发/小项目）

```java
/**
 * ⚠️ 最简单但不够安全，仅适合开发环境
 */
@Service
public class KeyManagementService {

    // 从环境变量读取（绝不要硬编码！）
    @Value("${blockchain.ethereum.private-key:}")
    private String privateKey;

    private Credentials credentials;

    @PostConstruct
    public void init() {
        if (StringUtils.hasText(privateKey)) {
            this.credentials = Credentials.create(privateKey);
            log.info("私钥加载成功，地址: {}", credentials.getAddress());
        }
    }

    public Credentials getCredentials() {
        if (credentials == null) {
            throw new BusinessException(500, "私钥未配置");
        }
        return credentials;
    }
}
```

### 方案2：加密存储到数据库（中等安全）

```java
/**
 * 私钥加密后存数据库，运行时内存中解密使用
 */
@Service
@Slf4j
public class EncryptedKeyService {

    @Autowired
    private KeyStoreMapper keyStoreMapper;

    private final Map<String, Credentials> cache = new ConcurrentHashMap<>();

    /**
     * 获取凭证（带内存缓存）
     */
    public Credentials getCredentials(String address) {
        return cache.computeIfAbsent(address, addr -> {
            KeyStoreEntity entity = keyStoreMapper.selectOne(
                new LambdaQueryWrapper<KeyStoreEntity>()
                    .eq(KeyStoreEntity::getAddress, addr)
            );

            if (entity == null) {
                throw new BusinessException(404, "密钥不存在");
            }

            // 解密私钥（用应用主密钥解密）
            String decryptedKey = decrypt(entity.getEncryptedKey());
            return Credentials.create(decryptedKey);
        });
    }

    /**
     * 加密存储私钥
     */
    public void storeKey(String address, String rawPrivateKey, String password) {
        String encrypted = encrypt(rawPrivateKey, password);

        KeyStoreEntity entity = new KeyStoreEntity();
        entity.setAddress(address);
        entity.setEncryptedKey(encrypted);
        keyStoreMapper.insert(entity);

        log.info("密钥已加密存储: {}", address);
    }

    private String encrypt(String data, String password) {
        // 使用 AES-256-GCM 加密
        // 实际项目中用 Jasypt 或 AWS KMS
        return data; // 简化
    }

    private String decrypt(String encrypted) {
        // 解密逻辑
        return encrypted; // 简化
    }
}
```

### 方案3：AWS KMS / 阿里云 KMS（生产环境推荐）

```java
/**
 * 生产级方案：KMS 管理私钥，私钥永不离开 KMS
 */
@Service
@Slf4j
public class KmsSigningService {

    /**
     * 用 KMS 签名交易（私钥在 KMS 中，不暴露）
     */
    public String signTransactionWithKms(RawTransaction rawTx, String keyId) {
        // 1. 计算交易哈希
        byte[] txHash = TransactionEncoder.encode(rawTx);

        // 2. 调用 KMS 签名
        // SignResponse response = kmsClient.sign(keyId, txHash);

        // 3. 组装签名交易
        // return encodeSignedTransaction(rawTx, response.getSignature());
        return "signed_tx_hex";
    }
}
```

## 3. 完整转账流程

```java
@Service
@Slf4j
public class TransferService {

    private final Web3j web3j;
    private final KeyManagementService keyService;

    public TransferService(Web3j web3j, KeyManagementService keyService) {
        this.web3j = web3j;
        this.keyService = keyService;
    }

    /**
     * ETH 转账（完整版：nonce 管理 + Gas 预估 + 重试）
     */
    public TransferResult transferEth(String to, BigDecimal amountInEther) {
        Credentials credentials = keyService.getCredentials();

        try {
            // Step 1: 获取 nonce（取链上的 + 本地 pending 数）
            BigInteger nonce = getNonce(credentials.getAddress());

            // Step 2: 获取 Gas Price（动态估算）
            BigInteger gasPrice = getDynamicGasPrice();

            // Step 3: 估算 Gas Limit
            BigInteger gasLimit = estimateGasLimit(credentials.getAddress(), to);

            // Step 4: 金额转换
            BigInteger value = Convert.toWei(amountInEther, Convert.Unit.ETHER).toBigInteger();

            // Step 5: 构建原始交易
            RawTransaction rawTx = RawTransaction.createEtherTransaction(
                nonce, gasPrice, gasLimit, to, value
            );

            // Step 6: 签名
            byte[] signedTx = TransactionEncoder.signMessage(rawTx, credentials);
            String hexSignedTx = Numeric.toHexString(signedTx);

            // Step 7: 发送
            EthSendTransaction response = web3j.ethSendRawTransaction(hexSignedTx).send();

            if (response.hasError()) {
                String error = response.getError().getMessage();
                log.error("交易发送失败: {}", error);

                // 特殊错误处理
                if (error.contains("nonce too low")) {
                    // Nonce 问题 → 重试
                    return transferEth(to, amountInEther);
                }
                throw new RuntimeException("交易发送失败: " + error);
            }

            String txHash = response.getTransactionHash();
            log.info("交易已发送: {} → {} value={} ETH txHash={}",
                credentials.getAddress(), to, amountInEther, txHash);

            // Step 8: 等待确认
            TransactionReceipt receipt = waitForReceipt(txHash, 120);

            return TransferResult.builder()
                .txHash(txHash)
                .from(credentials.getAddress())
                .to(to)
                .value(value)
                .gasUsed(receipt.getGasUsed())
                .blockNumber(receipt.getBlockNumber())
                .status(receipt.isStatusOK() ? "success" : "failed")
                .build();

        } catch (Exception e) {
            log.error("转账失败", e);
            throw new RuntimeException("转账失败: " + e.getMessage(), e);
        }
    }

    /**
     * 获取正确的 Nonce（包含 pending 交易）
     */
    private BigInteger getNonce(String address) throws IOException {
        // 查 pending 状态（包含还在交易池里的）
        EthGetTransactionCount txCount = web3j.ethGetTransactionCount(
            address, DefaultBlockParameterName.PENDING
        ).send();
        return txCount.getTransactionCount();
    }

    /**
     * 动态 Gas Price（根据网络拥堵情况）
     */
    private BigInteger getDynamicGasPrice() throws IOException {
        EthGasPrice gasPrice = web3j.ethGasPrice().send();
        BigInteger basePrice = gasPrice.getGasPrice();

        // 加 20% 加速确认
        return basePrice.multiply(BigInteger.valueOf(120)).divide(BigInteger.valueOf(100));
    }

    /**
     * 估算 Gas Limit
     */
    private BigInteger estimateGasLimit(String from, String to) throws IOException {
        org.web3j.protocol.core.methods.request.Transaction tx =
            org.web3j.protocol.core.methods.request.Transaction.createEtherTransaction(
                from, null, null, null, to, BigInteger.ZERO
            );

        EthEstimateGas estimate = web3j.ethEstimateGas(tx).send();
        BigInteger estimated = estimate.getAmountUsed();

        // 上浮 20% 防止 out of gas
        return estimated.multiply(BigInteger.valueOf(120)).divide(BigInteger.valueOf(100));
    }

    /**
     * 等待交易确认（带超时）
     */
    private TransactionReceipt waitForReceipt(String txHash, int timeoutSeconds) throws Exception {
        return web3j.transactionReceiptProcessor()
            .waitForTransactionReceipt(txHash, timeoutSeconds, TimeUnit.SECONDS);
    }

    @Data @Builder
    public static class TransferResult {
        private String txHash;
        private String from;
        private String to;
        private BigInteger value;
        private BigInteger gasUsed;
        private BigInteger blockNumber;
        private String status;
    }
}
```

## 4. ERC20 代币转账

```java
/**
 * ERC20 代币转账
 * 本质是调用合约的 transfer 方法
 */
public TransferResult transferErc20(String contractAddress, String to, BigDecimal amount) {
    Credentials credentials = keyService.getCredentials();

    try {
        // 加载合约（用 Web3j Maven Plugin 生成的 Wrapper）
        ERC20 contract = ERC20.load(
            contractAddress,
            web3j,
            credentials,
            new StaticGasProvider(gasPrice, gasLimit)
        );

        // 获取代币小数位
        BigInteger decimals = contract.decimals().send();

        // 金额转换（根据 decimals）
        BigInteger tokenAmount = amount.multiply(
            new BigDecimal(BigInteger.TEN.pow(decimals.intValue()))
        ).toBigInteger();

        // 发送转账
        TransactionReceipt receipt = contract.transfer(to, tokenAmount).send();

        log.info("ERC20 转账成功: {} {} → {} amount={}",
            contractAddress, credentials.getAddress(), to, amount);

        return TransferResult.builder()
            .txHash(receipt.getTransactionHash())
            .from(credentials.getAddress())
            .to(to)
            .value(tokenAmount)
            .gasUsed(receipt.getGasUsed())
            .status(receipt.isStatusOK() ? "success" : "failed")
            .build();

    } catch (Exception e) {
        log.error("ERC20 转账失败", e);
        throw new RuntimeException("ERC20 转账失败", e);
    }
}
```

## 5. Nonce 管理（重要！）

```java
/**
 * Nonce 是防重放攻击的核心机制
 *
 * 规则：
 * 1. Nonce 从 0 开始，每笔交易 +1
 * 2. 不能跳过 nonce（必须先发 nonce=5，再发 nonce=6）
 * 3. 如果 nonce=5 卡住了，nonce=6 永远不会被打包
 *
 * 解决方案：
 */
@Service
@Slf4j
public class NonceManager {

    // 本地 nonce 缓存（避免并发问题）
    private final ConcurrentHashMap<String, AtomicBigInteger> nonceCache = new ConcurrentHashMap<>();

    private final Web3j web3j;

    public NonceManager(Web3j web3j) {
        this.web3j = web3j;
    }

    /**
     * 获取下一个 nonce（线程安全）
     */
    public BigInteger nextNonce(String address) throws IOException {
        synchronized (getLock(address)) {
            // 如果本地有缓存，用本地的（因为链上的可能有延迟）
            AtomicBigInteger cached = nonceCache.get(address);
            if (cached != null) {
                return cached.getAndIncrement();
            }

            // 第一次：查链上
            BigInteger chainNonce = web3j.ethGetTransactionCount(
                address, DefaultBlockParameterName.PENDING
            ).send().getTransactionCount();

            nonceCache.put(address, new AtomicBigInteger(chainNonce));
            return chainNonce;
        }
    }

    /**
     * 替换卡住的交易（相同 nonce，更高 gas price）
     */
    public String replaceStuckTransaction(Credentials credentials, BigInteger nonce) throws IOException {
        // 提高 Gas Price（至少 10%）
        EthGasPrice currentGas = web3j.ethGasPrice().send();
        BigInteger newGasPrice = currentGas.getGasPrice()
            .multiply(BigInteger.valueOf(120))
            .divide(BigInteger.valueOf(100));

        // 构建 0 ETH 给自己转账（覆盖卡住的交易）
        RawTransaction cancelTx = RawTransaction.createEtherTransaction(
            nonce,
            newGasPrice,
            BigInteger.valueOf(21000),
            credentials.getAddress(),  // to = 自己
            BigInteger.ZERO            // value = 0
        );

        byte[] signed = TransactionEncoder.signMessage(cancelTx, credentials);
        EthSendTransaction response = web3j.ethSendRawTransaction(
            Numeric.toHexString(signed)
        ).send();

        return response.getTransactionHash();
    }

    private Object getLock(String address) {
        return ("nonce_lock_" + address).intern();
    }
}
```

## 📝 本课作业

1. **交易构建**：用测试网的 ETH（Sepolia），构建一笔 RawTransaction
2. **签名和发送**：签名并发送交易，等待确认
3. **ERC20 转账**：在测试网转一笔 USDT / USDC
4. **Nonce 管理**：实现一个简单的 nonce 缓存

[第17课的作业代码](../homework/day17/)

## 🎯 检查点

- [ ] 理解交易结构的每个字段
- [ ] 知道私钥管理的三种方案
- [ ] 能构建、签名、发送 ETH 转账
- [ ] 能发送 ERC20 代币转账
- [ ] 理解 nonce 的作用和管理方式
- [ ] 知道如何处理卡住的交易

## ⏭️ 下一课

交易学完了，接下来学事件监听和 Gas 估算 → [第18课：事件监听 + Gas 估算](./day18-events-gas.md)
