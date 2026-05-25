# 第12课：配置管理 + 日志

> 学习时间：2-3小时 | 难度：⭐⭐

## 📋 本课目标

- 掌握多环境配置
- 学会 @ConfigurationProperties 绑定配置
- 配置 Logback 日志
- 敏感配置加密（Jasypt）

## 🔄 前端类比

| Vue / JS | Java Spring Boot |
|----------|-----------------|
| `.env.development` / `.env.production` | `application-dev.yml` / `application-prod.yml` |
| `import.meta.env.VITE_API_URL` | `@Value("${api.url}")` |
| `console.log()` / `console.error()` | `log.info()` / `log.error()` |
| Winston / Pino 日志库 | Logback / Log4j2 |
| 环境变量 `process.env` | `System.getenv()` / `@Value` |

## 1. 配置文件优先级

Spring Boot 会按以下优先级加载配置（高的覆盖低的）：

```
1. 命令行参数（--server.port=9090）
2. 操作系统环境变量（SERVER_PORT=9090）
3. application-prod.yml（profile 激活的）
4. application.yml（默认的）
```

## 2. 多环境配置

### application.yml（公共配置）

```yaml
spring:
  application:
    name: skillsbay-api
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}  # 默认 dev 环境

server:
  port: ${SERVER_PORT:8080}

mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true
  global-config:
    db-config:
      logic-delete-field: deleted
```

### application-dev.yml（开发环境）

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/skillsbay?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai
    username: root
    password: root

# 开发环境打印 SQL
mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl

blockchain:
  ethereum:
    rpc-url: https://eth-sepolia.g.alchemy.com/v2/${ALCHEMY_API_KEY}
    chain-id: 11155111  # Sepolia 测试网
  ton:
    rpc-url: https://testnet.toncenter.com/api/v2
    api-key: ${TON_API_KEY}

jwt:
  secret: dev-secret-key-change-in-production-1234567890
  expiration: 86400000  # 24 小时

logging:
  level:
    com.skillsbay: DEBUG  # 项目代码 DEBUG 级别
    org.springframework: INFO
```

### application-prod.yml（生产环境）

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}

mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.nologging.NoLoggingImpl  # 不打印 SQL

blockchain:
  ethereum:
    rpc-url: ${ETH_RPC_URL}
    chain-id: 1  # 以太坊主网
  ton:
    rpc-url: ${TON_RPC_URL}

jwt:
  secret: ${JWT_SECRET}
  expiration: 3600000  # 1 小时（生产环境更短更安全）

logging:
  level:
    com.skillsbay: INFO
    org.springframework: WARN
```

### 启动时切换环境

```bash
# 方式1：命令行
java -jar app.jar --spring.profiles.active=prod

# 方式2：环境变量
export SPRING_PROFILES_ACTIVE=prod
java -jar app.jar

# 方式3：IDEA 中配置
# Run → Edit Configurations → Environment variables
# spring.profiles.active=dev
```

## 3. @ConfigurationProperties 绑定配置

### 方式1：@ConfigurationProperties（推荐，类型安全）

```java
package com.skillsbay.config;

import lombok.Data;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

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

    @Data
    public static class TonConfig {
        private String rpcUrl;
        private String apiKey;
    }
}

// 使用
@Service
@RequiredArgsConstructor
public class BlockchainService {

    private final BlockchainConfig config;

    public void connect() {
        String ethRpc = config.getEthereum().getRpcUrl();
        Integer chainId = config.getEthereum().getChainId();
        String tonRpc = config.getTon().getRpcUrl();
        // 用这些配置连接区块链
    }
}
```

### 方式2：@Value（简单场景）

```java
@Component
public class AppConfig {

    @Value("${server.port}")
    private int serverPort;

    @Value("${jwt.secret}")
    private String jwtSecret;

    @Value("${jwt.expiration}")
    private long jwtExpiration;

    @Value("${blockchain.ethereum.rpc-url}")
    private String ethRpcUrl;

    // 带默认值
    @Value("${blockchain.ethereum.chain-id:1}")
    private int chainId;
}
```

### 对比

| | @ConfigurationProperties | @Value |
|---|---|---|
| 绑定整个配置块 | ✅ | ❌（需一个个写） |
| 类型安全 | ✅ | ❌（全是 String） |
| 适合 | 复杂配置对象 | 单个简单值 |
| 松散绑定 | ✅ `rpc-url` → `rpcUrl` | ❌ |

**建议：三个以上配置项用 @ConfigurationProperties，一个两个用 @Value。**

## 4. 日志配置

Spring Boot 默认使用 Logback（SLF4J 的实现）。

### 使用日志

```java
// 方式1：Lombok @Slf4j（推荐！）
@Slf4j
@RestController
public class TransactionController {

    @GetMapping("/tx/{hash}")
    public Result<Transaction> getTx(@PathVariable String hash) {
        log.info("查询交易: {}", hash);           // 信息
        log.debug("详细参数: chain={}", "ETH");   // 调试
        log.warn("交易状态异常: {}", hash);       // 警告
        log.error("查询交易失败", exception);     // 错误

        // log.info("查询交易: " + hash);  // ❌ 不推荐：字符串拼接浪费性能
        // log.info("查询交易: {}", hash); // ✅ 推荐：参数化，不拼字符串
    }
}

// 方式2：手动创建 Logger
public class ManualLog {
    private static final Logger log = LoggerFactory.getLogger(ManualLog.class);
}
```

### logback-spring.xml（高级配置）

```xml
<!-- src/main/resources/logback-spring.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <!-- 控制台输出 -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <!-- 文件输出（按天滚动） -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/skillsbay.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/skillsbay-%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>  <!-- 保留 30 天 -->
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <!-- 错误日志单独文件 -->
    <appender name="ERROR_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/error.log</file>
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>ERROR</level>
        </filter>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/error-%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>90</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <!-- 环境相关 -->
    <springProfile name="dev">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
        </root>
        <logger name="com.skillsbay" level="DEBUG"/>
    </springProfile>

    <springProfile name="prod">
        <root level="WARN">
            <appender-ref ref="FILE"/>
            <appender-ref ref="ERROR_FILE"/>
        </root>
        <logger name="com.skillsbay" level="INFO"/>
    </springProfile>
</configuration>
```

## 5. 敏感配置加密（Jasypt）

私钥、API Key 等敏感信息不能明文写在配置文件里。

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.github.ulisesbocchio</groupId>
    <artifactId>jasypt-spring-boot-starter</artifactId>
    <version>3.0.5</version>
</dependency>
```

```yaml
# application.yml
jasypt:
  encryptor:
    password: ${JASYPT_ENCRYPTOR_PASSWORD}  # 从环境变量读

blockchain:
  ethereum:
    # ENC(加密后的内容)
    private-key: ENC(4s8d1f65asdf8s5f1asd5f8sd5f8sa)
```

```bash
# 加密
java -cp jasypt-1.9.3.jar org.jasypt.intf.cli.JasyptPBEStringEncryptionCLI \
  input="my-private-key" password="my-secret" algorithm=PBEWithMD5AndDES

# 运行时解密
java -jar app.jar -Djasypt.encryptor.password=my-secret
```

**Web3 特别注意**：生产环境私钥/助记词**绝不能提交到 Git**，使用 KMS（密钥管理服务）或环境变量。

## 📝 本课作业

1. **多环境配置**：创建 `application-dev.yml` 和 `application-prod.yml`
2. **配置绑定**：用 @ConfigurationProperties 绑定区块链相关配置
3. **日志**：在 Controller 和 Service 中加 @Slf4j 日志
4. **logback**：配置 logback-spring.xml，实现按天滚动和错误日志分离

## 🎯 检查点

- [ ] 能配置多环境（dev/prod）
- [ ] 会用 @ConfigurationProperties 绑定配置
- [ ] 会用 @Slf4j + log.info/error
- [ ] 理解为什么要用 `{}` 占位符而不是字符串拼接
- [ ] 知道敏感信息要放环境变量，不能提交 Git

## ⏭️ 下一课

配置学完了，接下来把这周学的所有东西整合成一个完整项目 → [第13-14课：实战项目 - SkillsBay API](./day13-14-project.md)
