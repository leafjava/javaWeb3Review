# 第3课：面向对象：类、继承、接口

> 学习时间：3-4小时 | 难度：⭐⭐⭐

## 📋 本课目标

- 理解 Java 面向对象三大特性：封装、继承、多态
- 掌握类的定义、构造方法、this
- 理解继承和接口的区别
- 会写 Web3 相关的实体类

## 🔄 前端类比

| JavaScript/TypeScript | Java |
|----------------------|------|
| `class User { ... }` | `public class User { ... }` |
| `constructor()` | 构造方法 `public User() {}` |
| `this.name` | `this.name` |
| `static method()` | `static` 静态方法 |
| `extends` | `extends` |
| `interface` | `interface`（更像 TS 的 interface） |
| `get fullName() {}` | Lombok `@Getter` |
| `#privateField` | `private` |

## 1. 类和对象

### 基本语法

```java
/**
 * 用户类
 * 一个 .java 文件只能有一个 public class，且文件名必须和类名相同
 */
public class User {
    // ========== 字段（成员变量）==========
    private String address;     // 钱包地址
    private String username;
    private String email;
    private int age;

    // ========== 构造方法 ==========
    // 无参构造（默认提供的，但如果你写了有参构造就会消失）
    public User() {
    }

    // 有参构造
    public User(String address, String username) {
        this.address = address;  // this 指向当前对象
        this.username = username;
    }

    // ========== Getter / Setter（封装）==========
    public String getAddress() {
        return address;
    }

    public void setAddress(String address) {
        // 可以在这里做校验
        if (address != null && address.startsWith("0x")) {
            this.address = address;
        }
    }

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }
}

// 使用
User user = new User("0x742d...0bEb", "linshen");
System.out.println(user.getAddress());  // "0x742d...0bEb"
```

### Lombok 简化（推荐！）

上面的代码有几十行，用 Lombok 只需要几行：

```java
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data                      // 自动生成 getter、setter、toString、equals、hashCode
@NoArgsConstructor         // 无参构造
@AllArgsConstructor        // 全参构造
public class User {
    private String address;
    private String username;
    private String email;
    private Integer age;
}

// 使用（完全一样）
User user = new User();
user.setAddress("0x742d...0bEb");
user.setUsername("linshen");
System.out.println(user.getAddress());
System.out.println(user);  // User(address=0x742d...0bEb, username=linshen, ...)
```

**前端同学的舒适区**：Lombok `@Data` 就像 Vue 的 `reactive()`，自动帮你做了很多事情。

## 2. 访问修饰符

| 修饰符 | 本类 | 同包 | 子类 | 任何地方 |
|--------|-----|------|------|---------|
| `private` | ✅ | ❌ | ❌ | ❌ |
| 默认（不写） | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

```java
public class Wallet {
    private String privateKey;    // 私钥：绝对私有！
    public String address;        // 地址：外部可读

    // 私钥只能内部访问
    public String signTransaction(String txData) {
        // 使用 this.privateKey 签名
        return "signed_" + txData;
    }
}

Wallet wallet = new Wallet();
// wallet.privateKey;  // ❌ 编译错误
wallet.address;         // ✅ OK
wallet.signTransaction("data"); // ✅ OK
```

## 3. 继承（extends）

Java 是单继承（一个类只能有一个父类），这点和 JS 一样。

```java
// 父类
public class BaseEntity {
    private Long id;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;

    // getter/setter...
}

// 子类继承父类
@Data
@EqualsAndHashCode(callSuper = true)  // 包含父类字段
public class User extends BaseEntity {
    private String address;
    private String username;
}

// User 现在有：id, createdAt, updatedAt, address, username

// ============ Web3 实战：交易模型继承 ============

// 基础交易
@Data
public class BaseTransaction {
    private String txHash;
    private String from;
    private String to;
    private BigInteger value;
    private BigInteger gasPrice;
    private BigInteger gasUsed;
}

// ETH 交易
@Data
@EqualsAndHashCode(callSuper = true)
public class EthTransaction extends BaseTransaction {
    private BigInteger nonce;
    private String inputData;      // 合约调用数据
}

// TON 交易
@Data
@EqualsAndHashCode(callSuper = true)
public class TonTransaction extends BaseTransaction {
    private Long seqno;
    private String bounce;
}
```

### 方法重写（Override）

```java
public class Animal {
    public void makeSound() {
        System.out.println("动物叫");
    }
}

public class Dog extends Animal {
    @Override  // 注解：告诉编译器我在重写父类方法
    public void makeSound() {
        System.out.println("汪汪汪");
    }
}

// 多态：父类引用指向子类对象
Animal animal = new Dog();
animal.makeSound();  // "汪汪汪"（调用的是子类的方法！）
```

## 4. 接口（interface）

接口就是**行为契约**，很像 TypeScript 的 interface，但 Java 接口可以有默认实现。

```java
// 定义接口：规定 "能做什么"
public interface BlockchainService {
    // 抽象方法（没有方法体）
    BigInteger getBalance(String address);
    String sendTransaction(String from, String to, BigInteger amount);
    BigInteger estimateGas(String from, String to);

    // 默认方法（Java 8+，接口可以有默认实现！）
    default boolean isValidAddress(String address) {
        return address != null && address.startsWith("0x") && address.length() == 42;
    }
}

// 实现接口
@Service  // Spring 注解，标记为 Service 组件
public class EthereumService implements BlockchainService {

    @Override
    public BigInteger getBalance(String address) {
        // 调用以太坊节点查询余额
        System.out.println("查询 ETH 余额: " + address);
        return BigInteger.ZERO;
    }

    @Override
    public String sendTransaction(String from, String to, BigInteger amount) {
        // 构建并发送交易
        System.out.println("ETH 转账: " + amount + " wei");
        return "0xTransactionHash...";
    }

    @Override
    public BigInteger estimateGas(String from, String to) {
        return BigInteger.valueOf(21000);  // 标准 ETH 转账 gas
    }
}

// 另一个实现：TON
@Service
public class TonService implements BlockchainService {

    @Override
    public BigInteger getBalance(String address) {
        System.out.println("查询 TON 余额: " + address);
        return BigInteger.ZERO;
    }

    @Override
    public String sendTransaction(String from, String to, BigInteger amount) {
        System.out.println("TON 转账: " + amount);
        return "TON_TX_HASH...";
    }

    @Override
    public BigInteger estimateGas(String from, String to) {
        return BigInteger.valueOf(100000);
    }
}
```

### 接口 vs 抽象类

| | interface | abstract class |
|---|---|---|
| 关键字 | `interface` | `abstract class` |
| 多实现 | 一个类可实现多个接口 | 只能继承一个 |
| 方法 | 默认是 public abstract | 可以有具体实现 |
| 字段 | 只能有常量 | 可以有实例变量 |
| 构造方法 | 没有 | 有 |
| 何时用 | "能做什么"（行为） | "是什么"（共性） |

```java
// interface：定义能力
public interface Signable {
    String sign(String data);
}

public interface Verifiable {
    boolean verify(String data, String signature);
}

// abstract class：定义共性
public abstract class AbstractWallet implements Signable, Verifiable {
    protected String address;

    // 子类共有的方法
    public String getAddress() {
        return address;
    }

    // 让子类实现具体签名逻辑
    @Override
    public abstract String sign(String data);
}

// 具体实现
public class EthWallet extends AbstractWallet {
    private String privateKey;

    @Override
    public String sign(String data) {
        // 以太坊特定签名逻辑
        return "eth_signed_" + data;
    }

    @Override
    public boolean verify(String data, String signature) {
        // 以太坊验证逻辑
        return true;
    }
}
```

## 📝 本课作业

1. **实体类**：用 Lombok 定义一个 `Nft` 类，包含字段：tokenId、contractAddress、owner、metadataUrl、price
2. **继承练习**：定义 `BaseEntity`（id、createdAt），让 `Nft` 继承它
3. **接口练习**：定义 `Transferable` 接口，有一个 `transfer(String from, String to)` 方法，让 `Nft` 实现它
4. **实战**：写一个 `EthTransaction` 类和 `TonTransaction` 类，都继承 `BaseTransaction`

## 🎯 检查点

- [ ] 会用 Lombok `@Data` 简化代码
- [ ] 理解 private/protected/public 的区别
- [ ] 能写继承关系（extends）
- [ ] 能写接口并实现（implements）
- [ ] 理解多态：父类引用指向子类对象
- [ ] 会用 `@Override` 注解

## ⏭️ 下一课

面向对象学完了，接着学 Java 最强大的数据结构 → [第4课：集合框架：List、Set、Map](./day4-collections.md)
