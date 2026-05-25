# 第16课：TON 区块链集成

> 学习时间：3-4小时 | 难度：⭐⭐⭐⭐

## 📋 本课目标

- 理解 TON 区块链的基本概念
- 学会用 Java 调用 TON API
- 实现 TON 余额查询和交易查询
- 了解 Jetton 代币和 NFT 查询

## 🔄 TON 与以太坊对比

| 特性 | 以太坊 | TON |
|------|--------|-----|
| 地址格式 | `0x742d35Cc...`（20字节） | `EQA...wNd`（Bounceable） |
| 原生代币 | ETH（18位小数） | TON（9位小数） |
| 代币标准 | ERC20 | Jetton |
| NFT 标准 | ERC721 | TON NFT |
| 合约语言 | Solidity | FunC / Tact |
| 账户模型 | 单链账户 | 智能合约账户（每个合约一个地址） |
| 手续费 | Gas（ETH） | 存储费 + 计算费（TON） |
| Java SDK | Web3j | ton4j / HTTP API |

## 1. TON 开发准备工作

### 测试网环境

```
主网 (Mainnet):
- RPC: https://toncenter.com/api/v2/jsonRPC
- 浏览器: https://tonscan.org/

测试网 (Testnet):
- RPC: https://testnet.toncenter.com/api/v2/jsonRPC
- 浏览器: https://testnet.tonscan.org/
- 水龙头: https://t.me/testgiver_ton_bot
```

### 添加依赖

```xml
<!-- pom.xml -->
<!-- TON Java SDK -->
<dependency>
    <groupId>io.github.neodix42</groupId>
    <artifactId>ton4j-core</artifactId>
    <version>0.4.6</version>
</dependency>

<!-- HTTP 客户端（发 REST 请求） -->
<dependency>
    <groupId>com.squareup.okhttp3</groupId>
    <artifactId>okhttp</artifactId>
    <version>4.12.0</version>
</dependency>
```

## 2. 连接 TON 节点

### 方式1：通过 Toncenter HTTP API（推荐，简单）

```java
package com.skillsbay.service;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;
import okhttp3.OkHttpClient;
import okhttp3.Request;
import okhttp3.Response;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import java.io.IOException;

@Slf4j
@Service
public class TonApiService {

    private final OkHttpClient httpClient;
    private final ObjectMapper objectMapper;
    private final String rpcUrl;
    private final String apiKey;

    public TonApiService(
        @Value("${blockchain.ton.rpc-url}") String rpcUrl,
        @Value("${blockchain.ton.api-key:}") String apiKey) {
        this.httpClient = new OkHttpClient();
        this.objectMapper = new ObjectMapper();
        this.rpcUrl = rpcUrl;
        this.apiKey = apiKey;
    }

    /**
     * 通用 GET 请求
     */
    private JsonNode get(String path) throws IOException {
        String url = rpcUrl + path;
        Request.Builder builder = new Request.Builder().url(url).get();
        if (apiKey != null && !apiKey.isEmpty()) {
            builder.addHeader("X-API-Key", apiKey);
        }

        try (Response response = httpClient.newCall(builder.build()).execute()) {
            if (!response.isSuccessful()) {
                throw new IOException("TON API 请求失败: " + response.code());
            }
            String body = response.body().string();
            return objectMapper.readTree(body);
        }
    }
}
```

## 3. TON 余额查询

```java
@Service
@Slf4j
public class TonApiService {

    // ... 上面的代码

    /**
     * 查询 TON 余额
     * @param address TON 地址（支持 Raw 和 Bounceable 格式）
     * @return 余额（单位：nanoTON, 1 TON = 1,000,000,000 nanoTON）
     */
    public BigInteger getBalance(String address) {
        try {
            // TON 地址统一转为 Bounceable 格式
            String formattedAddress = toBounceable(address);

            JsonNode result = get("/getAddressInformation?address=" + formattedAddress);
            boolean ok = result.path("ok").asBoolean();

            if (!ok) {
                log.warn("查询 TON 余额失败: {}", result);
                return BigInteger.ZERO;
            }

            String balanceStr = result.path("result").path("balance").asText();
            return new BigInteger(balanceStr);

        } catch (Exception e) {
            log.error("查询 TON 余额失败: {}", address, e);
            return BigInteger.ZERO;
        }
    }

    /**
     * 获取地址信息（余额、状态、类型）
     */
    public TonAddressInfo getAddressInfo(String address) {
        try {
            JsonNode result = get("/getAddressInformation?address=" + toBounceable(address));
            JsonNode info = result.path("result");

            return TonAddressInfo.builder()
                .address(info.path("address").asText())
                .balance(new BigInteger(info.path("balance").asText()))
                .status(info.path("status").asText())      // active / uninitialized
                .wallet(info.path("wallet").asBoolean())
                .build();

        } catch (Exception e) {
            log.error("查询 TON 地址信息失败: {}", address, e);
            return null;
        }
    }

    /**
     * 转为 Bounceable 格式
     * TON 地址有三种格式：
     *   - Raw:        0:83df...（冒号分隔）
     *   - Bounceable: EQA...（以 EQ 开头，常用）
     *   - Non-bounceable: UQA...（以 UQ 开头）
     */
    private String toBounceable(String address) {
        // 如果已经是完整格式，直接返回
        if (address.startsWith("EQ") || address.startsWith("UQ")) {
            return address;
        }
        // 简化处理：通过 API 转换
        try {
            JsonNode result = get("/packAddress?address=" + address);
            return result.path("result").asText();
        } catch (Exception e) {
            log.error("地址格式转换失败: {}", address, e);
            return address;
        }
    }

    @Data @Builder
    public static class TonAddressInfo {
        private String address;
        private BigInteger balance;
        private String status;
        private boolean wallet;
    }
}
```

### Controller

```java
@RestController
@RequestMapping("/api/v1/ton")
@RequiredArgsConstructor
@Slf4j
public class TonController {

    private final TonApiService tonApiService;

    @GetMapping("/balance/{address}")
    public Result<Map<String, Object>> getBalance(@PathVariable String address) {
        BigInteger nanoTon = tonApiService.getBalance(address);
        BigDecimal ton = new BigDecimal(nanoTon).divide(
            new BigDecimal("1000000000"), 9, RoundingMode.HALF_UP);

        return Result.success(Map.of(
            "address", address,
            "nanoTon", nanoTon.toString(),
            "ton", ton.toPlainString()
        ));
    }

    @GetMapping("/address/{address}")
    public Result<TonApiService.TonAddressInfo> getAddressInfo(@PathVariable String address) {
        return Result.success(tonApiService.getAddressInfo(address));
    }
}
```

## 4. TON 交易查询

```java
@Service
@Slf4j
public class TonApiService {

    // ... 上面的代码

    /**
     * 查询交易列表
     * @param address TON 钱包地址
     * @param limit 限制数量
     */
    public List<TonTransaction> getTransactions(String address, int limit) {
        try {
            String path = String.format(
                "/getTransactions?address=%s&limit=%d&to_lt=0&archival=false",
                toBounceable(address), limit
            );

            JsonNode result = get(path);
            JsonNode txs = result.path("result");

            List<TonTransaction> transactions = new ArrayList<>();
            for (JsonNode tx : txs) {
                transactions.add(parseTonTransaction(tx));
            }
            return transactions;

        } catch (Exception e) {
            log.error("查询 TON 交易失败: {}", address, e);
            return List.of();
        }
    }

    /**
     * 获取单笔交易详情
     */
    public TonTransaction getTransaction(String txHash) {
        try {
            JsonNode result = get("/getTransactions?hash=" + txHash + "&limit=1");
            JsonNode tx = result.path("result").get(0);
            return tx != null ? parseTonTransaction(tx) : null;
        } catch (Exception e) {
            log.error("查询 TON 交易失败: {}", txHash, e);
            return null;
        }
    }

    private TonTransaction parseTonTransaction(JsonNode tx) {
        JsonNode data = tx.path("data");
        JsonNode inMsg = tx.path("in_msg");
        JsonNode outMsgs = tx.path("out_msgs");

        return TonTransaction.builder()
            .transactionId(tx.path("transaction_id").path("hash").asText())
            .lt(tx.path("transaction_id").path("lt").asText())  // 逻辑时间
            .timestamp(tx.path("utime").asLong())
            .fee(new BigInteger(tx.path("fee").asText()))
            .storageFee(new BigInteger(tx.path("storage_fee").asText()))
            .source(inMsg.path("source").asText())
            .destination(inMsg.path("destination").asText())
            .value(new BigInteger(inMsg.path("value").asText()))
            .message(inMsg.path("message").asText())
            .comment(getComment(inMsg))  // 交易备注
            .outMessagesCount(outMsgs.size())
            .build();
    }

    /**
     * 从交易中提取 Comment（TON 转账的备注）
     */
    private String getComment(JsonNode inMsg) {
        try {
            String message = inMsg.path("message").asText();
            if (message != null && !message.isEmpty()) {
                byte[] decoded = hexToBytes(message);
                return new String(decoded, StandardCharsets.UTF_8);
            }
        } catch (Exception e) {
            // 不是 UTF-8 编码的消息
        }
        return "";
    }

    @Data @Builder
    public static class TonTransaction {
        private String transactionId;
        private String lt;              // Logical Time
        private Long timestamp;
        private BigInteger fee;         // 手续费
        private BigInteger storageFee;  // 存储费
        private String source;          // 发送方
        private String destination;     // 接收方
        private BigInteger value;       // 金额
        private String message;
        private String comment;         // 备注
        private Integer outMessagesCount;
    }
}
```

## 5. Jetton 代币（TON 的 ERC20）

```java
@Service
@Slf4j
public class TonApiService {

    // ... 上面的代码

    /**
     * 查询 Jetton 余额
     *
     * TON 的账户模型特殊：每个钱包有一个自己的 Jetton Wallet 合约
     * 需要先找到用户的 Jetton Wallet 地址，再查余额
     */
    public BigInteger getJettonBalance(String ownerAddress, String jettonMasterAddress) {
        try {
            // 1. 获取 Jetton 钱包地址
            String jettonWallet = findJettonWallet(ownerAddress, jettonMasterAddress);
            if (jettonWallet == null) {
                return BigInteger.ZERO;  // 用户没有该 Jetton 的钱包
            }

            // 2. 通过 runGetMethod 调用 get_wallet_data()
            // 这一步需要用 ton4j 的合约调用能力或 TON HTTP API v4
            // 简化处理：通过 getAddressInformation 查余额
            TonAddressInfo walletInfo = getAddressInfo(jettonWallet);
            return walletInfo != null ? walletInfo.getBalance() : BigInteger.ZERO;

        } catch (Exception e) {
            log.error("查询 Jetton 余额失败: {} {}", ownerAddress, jettonMasterAddress, e);
            return BigInteger.ZERO;
        }
    }

    /**
     * 查找用户的 Jetton 钱包地址
     * Jetton Master → Jetton Wallet (per user)
     */
    private String findJettonWallet(String ownerAddress, String jettonMasterAddress) {
        try {
            // 调用 Jetton Master 的 get_wallet_address 方法
            JsonNode result = get(String.format(
                "/runGetMethod?address=%s&method=get_wallet_address&stack=[[\"tvm.Slice\",\"%s\"]]",
                jettonMasterAddress, ownerAddress
            ));
            // 解析返回的钱包地址...
            return result.path("result").path("stack").get(0)
                .path("value").asText();
        } catch (Exception e) {
            log.error("查找 Jetton 钱包失败", e);
            return null;
        }
    }
}
```

## 6. TON NFT 查询

```java
/**
 * 查询 NFT 信息
 */
public TonNftInfo getNftInfo(String nftAddress) {
    try {
        // 调用 NFT 合约的 get_nft_data 方法
        JsonNode result = get("/runGetMethod?address=" + nftAddress + "&method=get_nft_data&stack=[]");
        JsonNode stack = result.path("result").path("stack");

        if (stack.size() < 5) return null;

        return TonNftInfo.builder()
            .nftAddress(nftAddress)
            .initialized(stack.get(0).path("value").asInt() == -1)
            .index(new BigInteger(stack.get(1).path("value").asText()))
            .collectionAddress(stack.get(2).path("value").asText())
            .ownerAddress(stack.get(3).path("value").asText())
            .contentUri(stack.get(4).path("value").asText())
            .build();

    } catch (Exception e) {
        log.error("查询 NFT 失败: {}", nftAddress, e);
        return null;
    }
}

@Data @Builder
public static class TonNftInfo {
    private String nftAddress;
    private Boolean initialized;
    private BigInteger index;
    private String collectionAddress;
    private String ownerAddress;
    private String contentUri;
}
```

## 7. TON 与以太坊的主要差异（Web3 开发者必知）

```
                    ETH                     TON
账户    ｜ 一个私钥 = 一个地址       ｜ 一个私钥可派生多个地址
钱包    ｜ 原生 EOA 账户             ｜ 钱包也是智能合约
状态    ｜ 地址天然存在              ｜ 地址须先部署（uninitialized → active）
手续费 ｜ 只有 Gas                   ｜ 存储费 + Gas 费
地址    ｜ 固定 0x + 40 hex          ｜ 多种格式（Raw / Bounceable / Non-bounceable）
异步    ｜ 同步执行                  ｜ 合约间调用是异步的！
多签    ｜ Gnosis Safe               ｜ 内置多签支持
```

## 📝 本课作业

1. **余额查询**：用 TON API 查询一个活跃地址的余额
2. **交易查询**：查询该地址最近 10 笔交易
3. **地址信息**：获取地址的状态（active/uninitialized）
4. **Jetton 查询**：查询 USDT 在 TON 上的代币信息

[第16课的作业代码](../homework/day16/)

## 🎯 检查点

- [ ] 能连接 TON API（主网或测试网）
- [ ] 能查询 TON 余额（理解 nanoTON 和 TON 单位）
- [ ] 能查询交易列表和详情
- [ ] 理解 TON 地址的三种格式（Raw/Bounceable/Non-bounceable）
- [ ] 理解 Jetton 的 Master + Wallet 模型
- [ ] 知道 TON 和 ETH 的核心差异（异步、账户模型）

## ⏭️ 下一课

区块链基本操作学完了，接下来深入交易 → [第17课：交易构建、签名、发送](./day17-transactions.md)
