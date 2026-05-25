# 第19课：Redis 缓存 + 消息队列

> 学习时间：3-4小时 | 难度：⭐⭐⭐⭐

## 📋 本课目标

- 掌握 Spring Data Redis 的使用
- 学会缓存策略（@Cacheable）
- 实现 Redis 消息队列
- 用 @Async 实现异步任务
- 理解 Web3 场景中的缓存最佳实践

## 🔄 前端类比

| Vue / JS | Java Spring |
|----------|------------|
| `localStorage` | Redis 缓存 |
| `Map` 内存缓存 | `ConcurrentHashMap` + Redis |
| `setTimeout` / `Promise` | `@Async` 异步任务 |
| 事件总线 EventBus | 消息队列（Redis Pub/Sub / RabbitMQ） |
| `setInterval` | `@Scheduled` 定时任务 |
| Service Worker 离线缓存 | `@Cacheable` 方法缓存 |

## 1. Redis 配置

### 添加依赖

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

<!-- Redis 连接池 -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
</dependency>
```

### application.yml 配置

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
      password: ${REDIS_PASSWORD:}
      database: 0
      timeout: 3000ms
      lettuce:
        pool:
          max-active: 8
          max-idle: 8
          min-idle: 2
          max-wait: 1000ms
```

### RedisConfig 配置类

```java
package com.skillsbay.config;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;
import org.springframework.cache.annotation.EnableCaching;

@Configuration
@EnableCaching  // 开启 @Cacheable
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);

        // Key 用 String 序列化
        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());

        // Value 用 JSON 序列化（可读性好）
        ObjectMapper mapper = new ObjectMapper();
        mapper.registerModule(new JavaTimeModule());
        mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);

        GenericJackson2JsonRedisSerializer jsonSerializer =
            new GenericJackson2JsonRedisSerializer(mapper);

        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        return template;
    }
}
```

## 2. Redis 基本操作

```java
@Service
@Slf4j
@RequiredArgsConstructor
public class RedisService {

    private final RedisTemplate<String, Object> redisTemplate;

    // ====== String 操作 ======

    public void set(String key, Object value, long timeout, TimeUnit unit) {
        redisTemplate.opsForValue().set(key, value, timeout, unit);
    }

    public <T> T get(String key, Class<T> clazz) {
        Object value = redisTemplate.opsForValue().get(key);
        return clazz.cast(value);
    }

    public Boolean delete(String key) {
        return redisTemplate.delete(key);
    }

    public Boolean hasKey(String key) {
        return redisTemplate.hasKey(key);
    }

    // ====== 计数器 ======

    public Long increment(String key, long delta) {
        return redisTemplate.opsForValue().increment(key, delta);
    }

    // ====== Hash 操作 ======

    public void hSet(String key, String hashKey, Object value) {
        redisTemplate.opsForHash().put(key, hashKey, value);
    }

    public Object hGet(String key, String hashKey) {
        return redisTemplate.opsForHash().get(key, hashKey);
    }

    // ====== List 操作（队列） ======

    public Long lPush(String key, Object value) {
        return redisTemplate.opsForList().leftPush(key, value);
    }

    public Object rPop(String key) {
        return redisTemplate.opsForList().rightPop(key);
    }

    // ====== Set 操作（去重） ======

    public Long sAdd(String key, Object... values) {
        return redisTemplate.opsForSet().add(key, values);
    }

    public Boolean sIsMember(String key, Object value) {
        return redisTemplate.opsForSet().isMember(key, value);
    }
}
```

## 3. Web3 缓存实战

### 场景1：Gas Price 缓存（30秒过期）

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class GasPriceCacheService {

    private final RedisService redisService;
    private final GasEstimator gasEstimator;

    private static final String GAS_PRICE_KEY = "gas:price";
    private static final long CACHE_TTL = 30;  // 30 秒（Gas 变动快）

    /**
     * 获取 Gas Price（带 Redis 缓存）
     */
    public BigInteger getGasPrice() {
        // 先查缓存
        String cached = redisService.get(GAS_PRICE_KEY, String.class);
        if (cached != null) {
            log.debug("Gas Price 缓存命中: {}", cached);
            return new BigInteger(cached);
        }

        // 缓存未命中，查链上
        try {
            BigInteger gasPrice = gasEstimator.getGasPrice();
            redisService.set(GAS_PRICE_KEY, gasPrice.toString(), CACHE_TTL, TimeUnit.SECONDS);
            log.debug("Gas Price 缓存更新: {}", gasPrice);
            return gasPrice;
        } catch (IOException e) {
            log.error("查询 Gas Price 失败", e);
            // 降级：返回旧缓存
            return cached != null ? new BigInteger(cached) : BigInteger.ZERO;
        }
    }
}
```

### 场景2：地址余额缓存（2分钟过期）

```java
@Service
@Slf4j
@RequiredArgsConstructor
public class BalanceCacheService {

    private final RedisTemplate<String, Object> redisTemplate;
    private final EthereumService ethService;

    private static final String BALANCE_PREFIX = "balance:eth:";
    private static final long CACHE_TTL_MINUTES = 2;

    /**
     * 查询余额（缓存穿透保护）
     */
    public BigInteger getBalance(String address) {
        String key = BALANCE_PREFIX + address.toLowerCase();

        // 查缓存
        String cached = (String) redisTemplate.opsForValue().get(key);
        if (cached != null) {
            return new BigInteger(cached);
        }

        // 缓存未命中
        BigInteger balance = ethService.getEthBalance(address);

        // 写入缓存（2分钟过期）
        redisTemplate.opsForValue().set(key, balance.toString(),
            CACHE_TTL_MINUTES, TimeUnit.MINUTES);

        return balance;
    }

    /**
     * 批量查询（Pipeline 优化）
     */
    public Map<String, BigInteger> getBatchBalances(List<String> addresses) {
        Map<String, BigInteger> result = new HashMap<>();

        // 1. 批量查缓存
        List<String> keys = addresses.stream()
            .map(a -> BALANCE_PREFIX + a.toLowerCase())
            .toList();

        List<Object> cached = redisTemplate.opsForValue().multiGet(keys);

        // 2. 找出未命中的地址
        List<String> missedAddresses = new ArrayList<>();
        for (int i = 0; i < addresses.size(); i++) {
            if (cached.get(i) != null) {
                result.put(addresses.get(i), new BigInteger((String) cached.get(i)));
            } else {
                missedAddresses.add(addresses.get(i));
            }
        }

        // 3. 批量查链上（用 CompletetableFuture 并发查）
        if (!missedAddresses.isEmpty()) {
            log.info("缓存未命中 {} 个地址，查询链上", missedAddresses.size());

            // 并发查询
            missedAddresses.forEach(addr -> {
                BigInteger balance = ethService.getEthBalance(addr);
                result.put(addr, balance);

                // 异步写缓存
                redisTemplate.opsForValue().set(
                    BALANCE_PREFIX + addr.toLowerCase(),
                    balance.toString(),
                    CACHE_TTL_MINUTES, TimeUnit.MINUTES
                );
            });
        }

        return result;
    }

    /**
     * 主动失效缓存（交易后）
     */
    public void invalidateBalance(String address) {
        String key = BALANCE_PREFIX + address.toLowerCase();
        redisTemplate.delete(key);
        log.debug("缓存已失效: {}", address);
    }
}
```

### 场景3：用 @Cacheable 注解（更简洁）

```java
@Service
@Slf4j
public class TokenInfoCacheService {

    /**
     * @Cacheable：自动缓存方法返回值
     * - value: 缓存名
     * - key: 缓存的 key（SpEL 表达式）
     * - unless: 不缓存的规则
     */
    @Cacheable(
        value = "tokenInfo",
        key = "#contractAddress.toLowerCase()",
        unless = "#result == null"
    )
    public TokenInfo getTokenInfo(String contractAddress) {
        log.info("查询代币信息（缓存未命中）: {}", contractAddress);
        // 这行代码只在缓存未命中时执行
        return ethereumService.getErc20Info(contractAddress);
    }

    /**
     * @CacheEvict：清除缓存
     */
    @CacheEvict(value = "tokenInfo", key = "#contractAddress.toLowerCase()")
    public void evictTokenInfo(String contractAddress) {
        log.info("代币信息缓存已清除: {}", contractAddress);
    }

    /**
     * @CachePut：更新缓存（总是执行方法并更新缓存）
     */
    @CachePut(value = "tokenInfo", key = "#contractAddress.toLowerCase()")
    public TokenInfo refreshTokenInfo(String contractAddress) {
        return ethereumService.getErc20Info(contractAddress);
    }
}
```

## 4. 缓存三大问题及解决方案

| 问题 | 描述 | 解决方案 |
|------|------|---------|
| **缓存穿透** | 查一个不存在的数据，每次都穿到数据库 | 缓存空值 + 布隆过滤器 |
| **缓存击穿** | 热点 key 过期，大量请求打到数据库 | 互斥锁 / 永不过期 + 异步更新 |
| **缓存雪崩** | 大量 key 同时过期 | 过期时间加随机值 |

```java
/**
 * 缓存穿透解决方案：缓存空值
 */
public BigInteger getBalanceWithPenetrationProtection(String address) {
    String key = BALANCE_PREFIX + address.toLowerCase();
    String cached = (String) redisTemplate.opsForValue().get(key);

    if (cached != null) {
        return cached.equals("NULL") ? BigInteger.ZERO : new BigInteger(cached);
    }

    BigInteger balance = ethService.getEthBalance(address);

    if (balance.equals(BigInteger.ZERO)) {
        // 缓存空值（1分钟），防止穿透
        redisTemplate.opsForValue().set(key, "NULL", 1, TimeUnit.MINUTES);
    } else {
        redisTemplate.opsForValue().set(key, balance.toString(), 2, TimeUnit.MINUTES);
    }

    return balance;
}

/**
 * 缓存雪崩解决方案：随机过期时间
 */
public void setWithRandomTTL(String key, Object value) {
    // 在基础时间上加随机秒数（0~60s），防止同时过期
    long randomTtl = 120 + (long) (Math.random() * 60);
    redisTemplate.opsForValue().set(key, value, randomTtl, TimeUnit.SECONDS);
}
```

## 5. 异步任务

```java
// 开启异步支持
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean("web3Executor")
    public Executor web3Executor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("web3-async-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
}

@Service
@Slf4j
public class AsyncTaskService {

    /**
     * @Async：让方法异步执行（不阻塞主线程）
     */
    @Async("web3Executor")
    public CompletableFuture<BigInteger> queryBalanceAsync(String address) {
        log.info("异步查询余额: {}", address);
        BigInteger balance = ethereumService.getEthBalance(address);
        return CompletableFuture.completedFuture(balance);
    }

    /**
     * 交易后异步更新缓存
     */
    @Async("web3Executor")
    public void asyncUpdateAfterTransaction(String from, String to) {
        balanceCacheService.invalidateBalance(from);
        balanceCacheService.invalidateBalance(to);
        log.info("异步缓存更新完成: {} → {}", from, to);
    }
}
```

## 6. 消息队列（Redis Pub/Sub）

```java
/**
 * 消息发布者：交易状态变更通知
 */
@Service
@Slf4j
@RequiredArgsConstructor
public class TxStatusPublisher {

    private final RedisTemplate<String, Object> redisTemplate;

    private static final String TX_STATUS_CHANNEL = "tx:status:change";

    public void publishStatusChange(String txHash, String oldStatus, String newStatus) {
        Map<String, String> message = Map.of(
            "txHash", txHash,
            "oldStatus", oldStatus,
            "newStatus", newStatus,
            "timestamp", Instant.now().toString()
        );
        redisTemplate.convertAndSend(TX_STATUS_CHANNEL, message);
        log.info("交易状态变更已发布: {} → {}", txHash, newStatus);
    }
}

/**
 * 消息订阅者：监听交易状态变更
 */
@Service
@Slf4j
public class TxStatusSubscriber implements MessageListener {

    private final NotificationService notificationService;  // 通知服务（WebSocket/邮件）

    @Override
    public void onMessage(Message message, byte[] pattern) {
        // 解析消息
        String body = new String(message.getBody());
        log.info("收到交易状态变更: {}", body);

        // 处理（发通知、更新前端等）
        notificationService.sendNotification(body);
    }
}

// 注册监听
@Configuration
public class RedisMessageConfig {

    @Bean
    public RedisMessageListenerContainer listenerContainer(
            RedisConnectionFactory factory,
            TxStatusSubscriber subscriber) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        container.addMessageListener(subscriber,
            new PatternTopic("tx:status:change"));
        return container;
    }
}
```

## 📝 本课作业

1. **Redis 缓存**：给余额查询接口加上 Redis 缓存，2分钟过期
2. **@Cacheable**：用 @Cacheable 缓存 TokenInfo
3. **异步任务**：在交易回调中，用 @Async 异步更新缓存
4. **Pub/Sub**：实现交易状态变更的消息发布和订阅

[第19课的作业代码](../homework/day19/)

## 🎯 检查点

- [ ] 能配置 Spring Data Redis
- [ ] 会用 RedisTemplate 做 CRUD
- [ ] 会用 @Cacheable 自动缓存
- [ ] 理解缓存穿透/击穿/雪崩及解决方案
- [ ] 会用 @Async 异步执行任务
- [ ] 理解 Redis Pub/Sub 消息队列

## ⏭️ 下一课

所有组件学完了，接下来整合成完整项目 → [第20-21课：实战 - 区块链交互服务](./day20-21-blockchain-service.md)
