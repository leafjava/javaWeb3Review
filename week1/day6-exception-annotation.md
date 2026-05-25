# 第6课：异常处理 + 注解 + 反射

> 学习时间：2-3小时 | 难度：⭐⭐⭐

## 📋 本课目标

- 掌握 Java 异常处理机制
- 理解常用注解的作用
- 了解反射的基本概念
- 能写自定义异常和注解

## 🔄 前端类比

| JavaScript | Java |
|-----------|------|
| `try { ... } catch(e) { ... }` | `try { ... } catch (Exception e) { ... }` |
| `throw new Error("msg")` | `throw new RuntimeException("msg")` |
| `Promise.catch()` | `try-catch` 或 `@ExceptionHandler` |
| TypeScript Decorator `@Component` | Java Annotation `@Component` |
| `typeof obj` / `obj.constructor` | 反射 `obj.getClass()` |

## 1. 异常处理

### Java 异常体系

```
Throwable
├── Error（致命错误，不应捕获：OOM、StackOverflow）
└── Exception
    ├── RuntimeException（运行时异常：NPE、数组越界、类型转换）
    └── 检查型异常（编译时必须处理：IOException、SQLException）
```

### try-catch-finally

```java
public class ExceptionDemo {

    public static void main(String[] args) {
        // 基本结构
        try {
            // 可能抛出异常的代码
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            // 处理异常
            System.out.println("除零错误: " + e.getMessage());
        } finally {
            // 无论如何都会执行（释放资源）
            System.out.println("finally 块执行");
        }

        // try-with-resources（自动关闭资源，推荐！）
        try (FileInputStream fis = new FileInputStream("file.txt")) {
            // 使用 fis 读取文件
        } catch (IOException e) {
            System.out.println("文件读取失败: " + e.getMessage());
        }
        // fis 会自动关闭，不需要 finally
    }
}
```

### Web3 实战：RPC 调用异常处理

```java
public class RpcClient {

    public BigInteger getBalance(String address) {
        try {
            // 调用以太坊 RPC
            Web3j web3j = Web3j.build(new HttpService("https://eth.llamarpc.com"));
            EthGetBalance balance = web3j.ethGetBalance(address, DefaultBlockParameterName.LATEST).send();
            return balance.getBalance();

        } catch (ConnectException e) {
            // 连接失败：切换备用 RPC
            System.out.println("主 RPC 连接失败，切换到备用 RPC");
            return getBalanceFromBackup(address);

        } catch (IOException e) {
            // 网络错误：重试
            System.out.println("网络错误，重试中...");
            return retryGetBalance(address, 3);

        } catch (Exception e) {
            // 兜底：记录日志并返回默认值
            System.out.println("未知错误: " + e.getMessage());
            return BigInteger.ZERO;
        }
    }

    private BigInteger getBalanceFromBackup(String address) {
        // 备用 RPC 逻辑
        return BigInteger.ZERO;
    }

    private BigInteger retryGetBalance(String address, int retries) {
        for (int i = 0; i < retries; i++) {
            try {
                Thread.sleep(1000L * (i + 1));  // 递增等待
                // 重试查询...
                return BigInteger.TEN;
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
        throw new RuntimeException("重试 " + retries + " 次后仍然失败");
    }
}
```

### 自定义业务异常

```java
// 自定义异常（继承 RuntimeException，不需要强制 try-catch）
public class BusinessException extends RuntimeException {
    private final Integer code;

    public BusinessException(Integer code, String message) {
        super(message);
        this.code = code;
    }

    public Integer getCode() {
        return code;
    }

    // 快捷工厂方法
    public static BusinessException notFound(String resource) {
        return new BusinessException(404, resource + " 不存在");
    }

    public static BusinessException unauthorized() {
        return new BusinessException(401, "未授权，请先登录");
    }

    public static BusinessException insufficientBalance(BigInteger required, BigInteger actual) {
        return new BusinessException(400, "余额不足: 需要 " + required + ", 实际 " + actual);
    }
}

// 使用
@Service
public class TransferService {

    public void transfer(String from, String to, BigInteger amount) {
        BigInteger balance = getBalance(from);

        if (balance.compareTo(amount) < 0) {
            throw BusinessException.insufficientBalance(amount, balance);
        }

        // 执行转账...
    }
}

// 全局异常处理（Spring Boot）
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusinessException(BusinessException e) {
        return Result.error(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public Result<Void> handleException(Exception e) {
        log.error("系统异常", e);
        return Result.error(500, "服务器内部错误");
    }
}
```

## 2. 注解（Annotation）

注解是 Java 的灵魂，Spring Boot 里到处都是注解。

### 常用内置注解

```java
// ====== JDK 自带注解 ======
@Override              // 标记方法重写父类方法
@Deprecated            // 标记已废弃
@SuppressWarnings("unchecked")  // 抑制编译警告
@FunctionalInterface   // 标记函数式接口（只有一个抽象方法的接口）

// ====== Lombok 注解 ======
@Data                  // 自动生成 getter/setter/toString/equals/hashCode
@NoArgsConstructor     // 无参构造
@AllArgsConstructor    // 全参构造
@Builder               // 建造者模式
@Slf4j                 // 自动生成 log 对象（相当于 console.log）

// ====== Spring 注解（第2周详细讲）======
@RestController        // REST 控制器
@Service               // 服务层组件
@Autowired             // 自动注入
@Transactional         // 事务
```

### Lombok 实际效果对比

```java
// ❌ 没有 Lombok：需要写 40+ 行
public class User {
    private String address;
    private String username;

    public User() {}
    public User(String address, String username) {
        this.address = address;
        this.username = username;
    }
    public String getAddress() { return address; }
    public void setAddress(String address) { this.address = address; }
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    @Override public String toString() {
        return "User{address='" + address + "', username='" + username + "'}";
    }
    @Override public boolean equals(Object o) { /* ... */ }
    @Override public int hashCode() { /* ... */ }
}

// ✅ 有了 Lombok：只需要 5 行！
@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    private String address;
    private String username;
}
```

### 自定义注解

```java
// 定义注解
@Target(ElementType.METHOD)       // 可以用在方法上
@Retention(RetentionPolicy.RUNTIME) // 运行时保留
public @interface RateLimit {
    int value() default 10;        // 每秒限制次数
    String key() default "";       // 限流 key
}

// 使用注解
@RestController
public class NftController {

    @RateLimit(value = 5, key = "mint")
    @PostMapping("/nft/mint")
    public Result<String> mint() {
        return Result.success("Mint 成功");
    }
}
```

## 3. 反射（Reflection）

反射让你在运行时获取类的信息，Spring 的依赖注入就是基于反射。

```java
public class ReflectionDemo {

    public static void main(String[] args) throws Exception {
        // 获取 Class 对象的三种方式
        Class<?> clazz1 = User.class;                     // 方式1：类名.class
        Class<?> clazz2 = new User().getClass();          // 方式2：对象.getClass()
        Class<?> clazz3 = Class.forName("com.skillsbay.entity.User"); // 方式3：全类名

        // 获取所有字段
        Field[] fields = clazz1.getDeclaredFields();
        for (Field field : fields) {
            System.out.println(field.getName() + " : " + field.getType().getSimpleName());
        }

        // 获取所有方法
        Method[] methods = clazz1.getDeclaredMethods();
        for (Method method : methods) {
            System.out.println(method.getName());
        }

        // 动态创建对象
        Constructor<?> constructor = clazz1.getConstructor();
        Object obj = constructor.newInstance();

        // 动态调用方法
        Method setAddress = clazz1.getMethod("setAddress", String.class);
        setAddress.invoke(obj, "0xAAA...");

        Method getAddress = clazz1.getMethod("getAddress");
        String addr = (String) getAddress.invoke(obj);
        System.out.println(addr);  // "0xAAA..."
    }
}
```

**注意**：日常写业务代码很少直接用反射，但理解反射有助于理解 Spring 的 `@Autowired` 为什么能自动注入。

## 📝 本课作业

1. **异常练习**：写一个 `divide(int a, int b)` 方法，用 try-catch 处理除零异常
2. **自定义异常**：定义一个 `InsufficientBalanceException`，包含余额信息
3. **注解练习**：定义一个 `@LogExecution` 注解，标记在方法上
4. **综合实战**：改造昨天的 TransactionAnalyzer，把所有 Stream 的 null 检查改成 Optional

## 🎯 检查点

- [ ] 能写 try-catch-finally
- [ ] 会用 try-with-resources 自动关闭资源
- [ ] 能定义和抛出业务异常
- [ ] 理解 @Data、@Slf4j 等 Lombok 注解
- [ ] 了解反射的基本概念（知道 Spring 用它做 DI 即可）

## ⏭️ 下一课

基础最后一课，也是面试最爱考的 → [第7课：并发编程：线程、线程池、CompletableFuture](./day7-concurrency.md)
