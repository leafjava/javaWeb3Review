# HashKey Web3 全栈高频面试题 — Java 版

> **面试特点**：HashKey（持牌交易所）全栈面试偏实战 + 安全 + 性能 + 合规
> **难度**：中等偏难，喜欢问项目细节 + 系统设计 + Web3 特定场景

---

## 📚 目录

- [第1课：环境搭建 + Hello World](#第1课环境搭建--hello-world)
- [第2课：变量、类型、运算符](#第2课变量类型运算符)
- [第3课：面向对象：类、继承、接口](#第3课面向对象类继承接口)
- [第4课：集合框架：List、Set、Map](#第4课集合框架listsetmap)

---

## 第1课：环境搭建 + Hello World

### 🔥 高频面试题

#### Q1: Java 的编译和运行有什么区别？在生产环境中应该如何部署？

**考察点**：基础理解 + 生产实践

**参考答案**：

```bash
# 编译：javac 把 .java 编译成 .class 字节码
javac Main.java

# 运行：java 启动 JVM 执行字节码
java Main

# Maven 构建（开发环境）
mvn spring-boot:run

# Maven 打包（生产环境）
mvn clean package -DskipTests
java -jar target/app-1.0.0.jar
```

**生产部署要点**：
1. **JVM 调优**：`java -Xms512m -Xmx2g -jar app.jar`
2. **GC 选择**：JDK 17 默认 G1，也可选 ZGC（超低延迟）
3. **环境隔离**：`--spring.profiles.active=prod`
4. **跨平台**：JVM 保证一次编译到处运行

**HashKey 关注点**：
- 如何确保部署的 jar 没有被篡改？（校验和、签名）
- 如何实现灰度发布和回滚？

---

#### Q2: Maven 是什么？为什么要使用国内镜像？

**考察点**：依赖管理 + 安全意识

**参考答案**：

```xml
<!-- pom.xml 依赖管理 -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <version>3.2.5</version>
    </dependency>
    <dependency>
        <groupId>org.web3j</groupId>
        <artifactId>core</artifactId>
        <version>4.11.3</version>
    </dependency>
</dependencies>
```

**Maven 作用**：
1. **依赖管理**：类似 npm 的 package.json
2. **版本管理**：父 POM 统一管理版本号
3. **生命周期**：compile → test → package → deploy

**国内镜像配置**：

```xml
<!-- ~/.m2/settings.xml -->
<mirrors>
  <mirror>
    <id>aliyun</id>
    <mirrorOf>central</mirrorOf>
    <name>阿里云公共仓库</name>
    <url>https://maven.aliyun.com/repository/public</url>
  </mirror>
</mirrors>
```

**HashKey 安全考量**：
- ⚠️ **供应链攻击**：依赖包可能被投毒
- ✅ **解决方案**：
  1. 使用企业私有 Maven 仓库（Nexus）
  2. 定期审计依赖漏洞（`mvn dependency-check:check`）
  3. 锁定依赖版本，避免自动更新
  4. 使用 `mvn verify` 验证依赖完整性

---

#### Q3: 如何验证以太坊地址的有效性？（实战题）

**考察点**：字符串处理 + Web3 基础 + 安全意识

**参考答案**：

```java
public class AddressValidator {

    private static final Pattern ETH_ADDRESS = Pattern.compile("^0x[0-9a-fA-F]{40}$");

    // 基础验证
    public static boolean isValidEthAddress(String address) {
        if (address == null || address.length() != 42) return false;
        if (!address.startsWith("0x")) return false;
        return ETH_ADDRESS.matcher(address).matches();
    }

    // 进阶：EIP-55 校验和验证
    public static boolean validateChecksumAddress(String address) {
        // 使用 Web3j 的 Keys 工具类
        // 大小写混合提供额外校验层
        return Keys.toChecksumAddress(address).equals(address);
    }
}
```

**HashKey 追问**：
1. **如何防止地址投毒攻击？**
   - 显示完整地址，不要只显示前后几位
   - 二次确认机制
   - 地址白名单

2. **如何处理不同链的地址格式？**
   ```java
   public interface AddressValidator {
       boolean validate(String address);
   }

   public class EthValidator implements AddressValidator { /* 0x + 40 hex */ }
   public class TonValidator implements AddressValidator { /* 完全不同格式 */ }
   ```

---

### 💼 项目实战题

#### Q4: 设计一个交易所的健康检查系统（Spring Boot Actuator）

**场景**：HashKey 交易所需要监控多个服务的健康状态

```java
@Component
public class BlockchainHealthIndicator implements HealthIndicator {

    private final Web3j web3j;

    @Override
    public Health health() {
        try {
            EthBlockNumber blockNumber = web3j.ethBlockNumber().send();
            return Health.up()
                .withDetail("blockNumber", blockNumber.getBlockNumber())
                .withDetail("rpcUrl", "https://eth.llamarpc.com")
                .build();
        } catch (Exception e) {
            return Health.down()
                .withDetail("error", e.getMessage())
                .build();
        }
    }
}

// 配置文件中启用所有端点
// management.endpoints.web.exposure.include=health,info,metrics
// 访问: GET /actuator/health
```

---

## 第2课：变量、类型、运算符

### 🔥 高频面试题

#### Q1: Java 基本类型和包装类型的区别？在 Web3 开发中如何避免精度损失？

**考察点**：类型系统 + 安全意识

```java
// ❌ 危险：用 double 做金额计算
double balance = 0.1 + 0.2;  // 0.30000000000000004（精度丢失！）

// ✅ 安全：用 BigInteger 存 Wei，BigDecimal 做精确计算
BigInteger weiBalance = new BigInteger("1500000000000000000");  // 1.5 ETH
BigDecimal ethBalance = new BigDecimal(weiBalance)
    .divide(new BigDecimal("1000000000000000000"), 18, RoundingMode.HALF_UP);
// 或者用 Convert（Web3j 工具类）
BigDecimal ether = Convert.fromWei(new BigDecimal(weiBalance), Convert.Unit.ETHER);
```

**包装类型的坑**：

```java
// ⚠️ Integer 缓存 -128 ~ 127
Integer a = 127; Integer b = 127;
System.out.println(a == b);   // true（缓存范围内）

Integer c = 128; Integer d = 128;
System.out.println(c == d);   // false！（超出缓存范围）
System.out.println(c.equals(d)); // true（用 equals 就对了）

// 🎯 记住：包装类比较值，永远用 .equals()
```

**HashKey 追问**：
1. **数据库 NULL 值怎么处理？** → 用 `Long` 而不是 `long`，null 表示"未设置"
2. **金融系统金额精度？** → 一律用 `BigInteger`(wei) 或 `BigDecimal`，禁止 `float/double`

---

#### Q2: 枚举在权限系统中的应用？

```java
// 简单枚举 — 交易状态
public enum TxStatus {
    PENDING, CONFIRMED, FAILED, CANCELLED
}

// 位运算权限（RBAC 基础）⭐
public enum Permission {
    NONE(0),
    VIEW_BALANCE(1 << 0),  // 1
    DEPOSIT(1 << 1),       // 2
    WITHDRAW(1 << 2),      // 4
    TRADE(1 << 3),         // 8
    API_ACCESS(1 << 4),    // 16
    ADMIN(1 << 5);         // 32

    private final int mask;
    Permission(int mask) { this.mask = mask; }

    public boolean has(int permissions) { return (permissions & mask) == mask; }
}

// 使用
int userPerms = Permission.VIEW_BALANCE.mask | Permission.TRADE.mask;
Permission.WITHDRAW.has(userPerms);  // false

// 合规检查
public boolean canWithdraw(int permissions) {
    return Permission.WITHDRAW.has(permissions) && Permission.KYC.has(permissions);
}
```

---

### 💼 项目实战题

#### Q3: 设计一个 Gas 价格监控系统

```java
@Slf4j
@Service
public class GasPriceMonitor {

    private final Web3j web3j;
    private BigDecimal currentPrice;
    private BigDecimal alertThreshold;  // Gwei

    public GasPriceMonitor(@Value("${gas.alert-threshold:30}") double threshold) {
        this.alertThreshold = BigDecimal.valueOf(threshold);
    }

    @Scheduled(fixedDelay = 15000)  // 每 15 秒
    public void monitorGasPrice() {
        try {
            EthGasPrice gasPrice = web3j.ethGasPrice().send();
            BigDecimal newPrice = Convert.fromWei(
                new BigDecimal(gasPrice.getGasPrice()), Convert.Unit.GWEI);

            // 检查价格变化
            if (currentPrice != null) {
                BigDecimal change = newPrice.subtract(currentPrice)
                    .divide(currentPrice, 4, RoundingMode.HALF_UP)
                    .multiply(BigDecimal.valueOf(100));
                if (change.abs().compareTo(BigDecimal.TEN) > 0) {
                    log.warn("⚠️ Gas 价格变化 {:.2f}%", change);
                }
            }

            // 检查是否低于阈值
            if (newPrice.compareTo(alertThreshold) < 0) {
                log.info("🔔 Gas 低于阈值: {} Gwei", newPrice);
            }

            currentPrice = newPrice;
        } catch (IOException e) {
            log.error("Gas 查询失败", e);
        }
    }
}
```

---

## 第3课：Java 异常处理 + Spring Boot 全局异常

### 🔥 高频面试题

#### Q1: Java 异常处理 vs Go 错误处理？哪个更适合金融系统？

| 特性 | Java Exception | Go error |
|------|---------------|----------|
| 处理方式 | try-catch-finally | 显式返回值 |
| 编译期检查 | checked exception 强制处理 | 无 |
| 性能 | 栈展开有开销 | 普通值传递，快 |
| 可预测性 | 可能被空 catch 吞掉 | 必须显式检查 |
| 上下文 | 可携带丰富信息 | fmt.Errorf %w 包装 |

**Java 适合金融系统的理由**：
1. **全局兜底**：@RestControllerAdvice 保证所有异常被记录
2. **编译期检查**：checked exception 强制处理已知异常
3. **丰富上下文**：异常可携带 userId、金额、操作类型等审计信息
4. **事务集成**：@Transactional + 异常自动回滚

**实战**：

```java
// 自定义业务异常（含错误码 + 上下文）
public class BusinessException extends RuntimeException {
    private final Integer code;
    private final String context;

    public BusinessException(Integer code, String message, String context) {
        super(message);
        this.code = code;
        this.context = context;
    }
    public Integer getCode() { return code; }
    public String getContext() { return context; }
}

// 全局异常处理（兜底）
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusiness(BusinessException e) {
        log.warn("业务异常 [{}]: {} | context={}", e.getCode(), e.getMessage(), e.getContext());
        return Result.error(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public Result<Void> handleUnknown(Exception e) {
        log.error("系统异常", e);  // 审计关键
        return Result.error(500, "服务器内部错误");
    }
}
```

---

#### Q2: try-with-resources 的原理和最佳实践？

```java
// Java 7+ 自动关闭资源（实现了 AutoCloseable 接口的都可以）
// 不需要 finally 手动关闭

// ✅ 正确：try-with-resources
try (FileInputStream fis = new FileInputStream("config.json")) {
    // 使用 fis
} catch (IOException e) {
    log.error("读取失败", e);
}
// fis 自动关闭，finally 不需要了

// 等价于传统写法
FileInputStream fis = null;
try {
    fis = new FileInputStream("config.json");
    // 使用 fis
} catch (IOException e) {
    log.error("读取失败", e);
} finally {
    if (fis != null) {
        try { fis.close(); } catch (IOException e) { /* 忽略 */ }
    }
}
```

---

### 💼 项目实战题

#### Q3: 设计一个交易重放攻击防护系统

```java
@Component
public class NonceManager {

    private final ConcurrentHashMap<String, AtomicLong> userNonces = new ConcurrentHashMap<>();
    private final ConcurrentHashMap<String, Set<Long>> usedNonces = new ConcurrentHashMap<>();

    public synchronized void validateNonce(String userId, Long nonce) {
        Long currentNonce = userNonces.getOrDefault(userId, 0L);

        if (nonce <= currentNonce) {
            throw new BusinessException(400, "无效的 nonce",
                String.format("userId=%s, nonce=%d, current=%d", userId, nonce, currentNonce));
        }

        Set<Long> used = usedNonces.computeIfAbsent(userId, k -> ConcurrentHashMap.newKeySet());
        if (!used.add(nonce)) {
            throw new BusinessException(400, "nonce 已被使用",
                String.format("userId=%s, nonce=%d", userId, nonce));
        }

        userNonces.put(userId, nonce);
    }

    @Scheduled(fixedDelay = 3600000)  // 每小时清理
    public void cleanupOldNonces() {
        userNonces.forEach((userId, currentNonce) -> {
            Set<Long> used = usedNonces.get(userId);
            if (used != null) {
                used.removeIf(n -> n < currentNonce - 1000);
            }
        });
    }
}
```

**HashKey 追问**：
1. **分布式 nonce 管理？** → Redis + Lua 脚本
2. **nonce 耗尽？** → 滑动窗口 + 定期清理
3. **审计？** → 每次验证写日志

---

## 第4课：面向对象与接口

### 🔥 高频面试题

#### Q1: 接口的隐式实现有什么优势？如何设计好的接口？

**Go 接口是隐式实现（无需 implements 关键字），Java 是显式实现。各自的优势？**

```java
// Java 接口设计原则：小而专注（和 Go 的哲学一致）
// ❌ 大接口
public interface BadBlockchainService {
    BigInteger getBalance(String address);
    String sendTransaction(String from, String to, BigInteger amount);
    long getBlockNumber();
    TransactionReceipt getTransaction(String hash);
    List<Log> getLogs(LogFilter filter);
    BigInteger estimateGas(Transaction tx);
}

// ✅ 小接口（接口隔离原则 ISP）
public interface BalanceReader {
    BigInteger getBalance(String address);
}

public interface TransactionSender {
    String sendTransaction(String from, String to, BigInteger amount);
}

public interface BlockReader {
    long getBlockNumber();
}

// 组合接口
public interface FullBlockchainService
    extends BalanceReader, TransactionSender, BlockReader {
}
```

**HashKey 实战：多链钱包接口设计**

```java
// 基础接口
public interface ChainReader {
    long getChainId();
    long getBlockNumber();
}

public interface BalanceQuerier {
    BigInteger getBalance(String address);
}

// 组合：只读链
public interface ReadOnlyChain extends ChainReader, BalanceQuerier {
}

// 以太坊实现
@Service
public class EthereumService implements ReadOnlyChain, TransactionSender {

    private final Web3j web3j;

    @Override
    public long getChainId() {
        try {
            return web3j.ethChainId().send().getChainId().longValue();
        } catch (IOException e) {
            throw new RuntimeException("获取 Chain ID 失败", e);
        }
    }

    @Override
    public BigInteger getBalance(String address) {
        try {
            return web3j.ethGetBalance(address, DefaultBlockParameterName.LATEST)
                .send().getBalance();
        } catch (IOException e) {
            throw new RuntimeException("查询余额失败", e);
        }
    }

    // TransactionSender 实现...
}

// 使用接口的函数
public void displayBalance(BalanceQuerier reader, String address) {
    BigInteger balance = reader.getBalance(address);
    System.out.println("余额: " + balance);
}
```

---

#### Q2: 抽象类和接口的区别？什么时候用哪个？

| | abstract class | interface |
|---|---|---|
| 继承 | 单继承 | 多实现 |
| 字段 | 可以有实例变量 | 只能有常量 |
| 构造方法 | 有 | 无 |
| 默认实现 | 可有具体方法 | Java 8+ default 方法 |
| 何时用 | "是什么"（共性） | "能做什么"（行为） |

```java
// abstract class：定义实体共性
@Data
@EqualsAndHashCode(callSuper = true)
public abstract class BaseEntity {
    @TableId(type = IdType.AUTO)
    private Long id;

    @TableLogic
    private Integer deleted;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createdAt;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updatedAt;
}

// interface：定义能力
public interface Auditable {
    void addAuditLog(String action);
    List<String> getAuditLogs();
}

// 具体类：继承抽象类 + 实现接口
@Data
@EqualsAndHashCode(callSuper = true)
@TableName("tb_user")
public class User extends BaseEntity implements Auditable {
    private String address;
    private String username;

    @TableField(exist = false)
    private List<String> auditLogs = new ArrayList<>();

    @Override
    public void addAuditLog(String action) {
        auditLogs.add(String.format("[%s] %s", LocalDateTime.now(), action));
    }

    @Override
    public List<String> getAuditLogs() { return auditLogs; }
}
```

---

### 💼 项目实战题

#### Q3: 设计一个多链 DEX 聚合器

```java
// DEX 接口
public interface DEX {
    String getName();
    Quote getQuote(String tokenIn, String tokenOut, BigDecimal amountIn);
}

@Data @AllArgsConstructor
public class Quote {
    private String dexName;
    private String tokenIn;
    private String tokenOut;
    private BigDecimal amountIn;
    private BigDecimal amountOut;
    private BigDecimal gasCost;  // ETH
    private LocalDateTime timestamp;
}

// Uniswap 实现
@Service
public class UniswapService implements DEX {
    @Override
    public String getName() { return "Uniswap V3"; }

    @Override
    public Quote getQuote(String tokenIn, String tokenOut, BigDecimal amountIn) {
        // 实际调用 Uniswap Quoter 合约
        return new Quote("Uniswap V3", tokenIn, tokenOut, amountIn,
            amountIn.multiply(new BigDecimal("2000")), new BigDecimal("0.005"), LocalDateTime.now());
    }
}

// DEX 聚合器
@Service
@RequiredArgsConstructor
public class DEXAggregator {

    private final List<DEX> dexes;
    private final ExecutorService executor = Executors.newFixedThreadPool(10);

    // 并发查询所有 DEX，找最优价格
    public Quote getBestQuote(String tokenIn, String tokenOut, BigDecimal amountIn) {
        List<CompletableFuture<Quote>> futures = dexes.stream()
            .map(dex -> CompletableFuture.supplyAsync(
                () -> dex.getQuote(tokenIn, tokenOut, amountIn), executor
            ).orTimeout(5, TimeUnit.SECONDS)
             .exceptionally(ex -> {
                 log.warn("DEX {} 查询失败: {}", dex.getName(), ex.getMessage());
                 return null;
             }))
            .toList();

        CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();

        return futures.stream()
            .map(CompletableFuture::join)
            .filter(Objects::nonNull)
            .max(Comparator.comparing(q ->
                q.getAmountOut().subtract(q.getGasCost())))
            .orElseThrow(() -> new BusinessException(500, "所有 DEX 查询失败"));
    }
}

// 使用
@RestController
@RequestMapping("/api/v1/dex")
@RequiredArgsConstructor
public class DEXController {

    private final DEXAggregator aggregator;

    @GetMapping("/best-quote")
    public Result<Quote> getBestQuote(
            @RequestParam String tokenIn,
            @RequestParam String tokenOut,
            @RequestParam BigDecimal amountIn) {
        return Result.success(aggregator.getBestQuote(tokenIn, tokenOut, amountIn));
    }
}
```

**HashKey 追问**：

1. **如何处理超时？** → `CompletableFuture.orTimeout(5, TimeUnit.SECONDS)`
2. **如何实现缓存？** → `@Cacheable(value = "quotes", key = "#tokenIn + #tokenOut")`
3. **如何处理滑点？** → 前端传入 `minAmountOut`，合约层 `require(amountOut >= minAmountOut)`

---

## 🎯 总结

### HashKey 面试核心考察点

1. **安全意识** ⭐⭐⭐
   - 输入验证（地址、金额、nonce）
   - 异常处理（@RestControllerAdvice 全局兜底）
   - 并发安全（ConcurrentHashMap、@Transactional）
   - 重放攻击防护（nonce 递增 + Hash 去重）

2. **性能优化** ⭐⭐⭐
   - 线程池 + CompletableFuture 并发
   - Redis 缓存策略
   - 数据库索引设计
   - JVM 调优

3. **系统设计** ⭐⭐⭐
   - 接口设计（小接口 + 组合）
   - 三层架构（Controller → Service → Mapper）
   - 扩展性（接口隔离 + 策略模式）
   - 可测试性（依赖注入 + Mock）

4. **合规要求** ⭐⭐
   - 审计日志（每个操作都有记录）
   - 权限管理（RBAC + 位运算）
   - KYC/AML
   - 数据保护

### 准备建议

1. **深入理解 Java 特性**
   - 不要只会写代码，要理解为什么这样设计
   - 对比 Python、JavaScript 的差异

2. **关注 Web3 场景**
   - 地址验证、Gas 计算、交易处理
   - 多链支持、DEX 聚合
   - 钱包管理、安全防护

3. **强调安全和合规**
   - 每个设计都要考虑安全性
   - 了解金融监管要求
   - 审计日志、权限控制

4. **准备项目细节**
   - 能深入讲解你做过的项目
   - 遇到的问题和解决方案
   - 性能优化的具体数据

### 推荐学习资源

- [廖雪峰 Java 教程](https://www.liaoxuefeng.com/wiki/1252599548343744)
- [JavaGuide 面试指南](https://javaguide.cn/)
- [Spring Boot 官方文档](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [MyBatis-Plus 文档](https://baomidou.com/)
- [Web3j 文档](https://docs.web3j.io/)

---

**💪 祝你面试成功！记住：HashKey 看重的是解决实际问题的能力，而不是背诵答案。**
