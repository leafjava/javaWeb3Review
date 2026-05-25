# 第2课：变量、类型、运算符

> 学习时间：2-3小时 | 难度：⭐⭐

## 📋 本课目标

- 掌握 Java 变量声明方式
- 理解 8 种基本类型和引用类型
- 熟悉常用运算符
- 理解 String 不可变性

## 🔄 前端类比

| JavaScript | Java |
|-----------|------|
| `let x = 1` | `int x = 1;` |
| `const NAME = "linshen"` | `final String NAME = "linshen";` |
| `typeof x` | 编译时就知道类型 |
| `` `Hello ${name}` `` | `"Hello " + name` 或 `String.format()` |
| `x == "hello"` | `x.equals("hello")` ⚠️ |
| `!!x` (布尔转换) | 没有！必须显式写 `x != null` |

## 1. 变量声明

```java
public class VariableDemo {

    public static void main(String[] args) {
        // 方式1：声明 + 赋值分开
        int age;
        age = 25;

        // 方式2：声明 + 赋值一起（最常用）
        String name = "linshen";

        // 方式3：用 var 自动推断（Java 10+，只能在方法内用）
        var city = "Shenzhen";  // 编译器知道是 String
        var count = 100;        // 编译器知道是 int

        // 常量：final 关键字，类似 JavaScript 的 const
        final double PI = 3.14159;
        final String ETH_RPC = "https://eth.llamarpc.com";
        // ETH_RPC = "xxx";  // ❌ 编译错误

        // ⚠️ Java 变量必须先初始化才能使用
        int x;
        // System.out.println(x);  // ❌ 编译错误
        x = 10;
        System.out.println(x);     // ✅ OK
    }
}
```

### JS vs Java 变量对比

```javascript
// JavaScript（动态类型）
let x = 1;
x = "hello";  // ✅ 可以，类型变了
x = true;     // ✅ 可以
```

```java
// Java（静态类型）
int x = 1;
// x = "hello";  // ❌ 编译错误！类型必须一致
// x = true;     // ❌ 编译错误
String s = "hello";
boolean b = true;
```

## 2. 8 种基本类型（Primitive Types）

```java
public class PrimitiveTypes {

    public static void main(String[] args) {
        // 整数类型（4种）
        byte b = 127;           // 1字节，-128 ~ 127
        short s = 32767;        // 2字节
        int i = 2147483647;     // 4字节，最常用 ← Web3 中的 nonce、blockNumber
        long l = 9000000000L;   // 8字节，注意加 L

        // 浮点类型（2种）
        float f = 3.14f;        // 4字节，注意加 f
        double d = 3.1415926;   // 8字节，默认的浮点类型

        // 字符类型
        char c = 'A';           // 2字节，Unicode
        char cn = '中';         // 支持中文

        // 布尔类型
        boolean flag = true;    // 只能是 true 或 false（不是 1/0）

        // 打印
        System.out.println("int: " + i);
        System.out.printf("double: %.2f\n", d);  // 格式化输出
    }
}
```

### Web3 实战：用对类型

```java
// ❌ 错误：用 int 存 ETH 金额会导致溢出
int balance = 1000000000000000000;  // 溢出了！

// ✅ 正确：用 BigInteger 存链上金额
import java.math.BigInteger;

BigInteger balance = new BigInteger("1000000000000000000");  // 1 ETH (in wei)
BigInteger gasPrice = new BigInteger("50000000000");         // 50 gwei

// ✅ 用 long 存 block number（够用到地球爆炸）
long blockNumber = 18500000L;
```

## 3. 包装类型（Wrapper Types）

每个基本类型都有对应的包装类：

| 基本类型 | 包装类 | 用途 |
|---------|-------|------|
| `int` | `Integer` | 泛型、null 值、集合 |
| `long` | `Long` | 同上 |
| `double` | `Double` | 同上 |
| `boolean` | `Boolean` | 同上 |

```java
public class WrapperDemo {

    public static void main(String[] args) {
        // 自动装箱（int → Integer）
        Integer num = 100;

        // 自动拆箱（Integer → int）
        int n = num;

        // 包装类可以为 null（基本类型不行）
        Integer balance = null;  // 数据库没查到就是 null

        // ⚠️ 常见坑：Integer 缓存 -128 ~ 127
        Integer a = 127;
        Integer b = 127;
        System.out.println(a == b);   // true（缓存范围内）

        Integer c = 128;
        Integer d = 128;
        System.out.println(c == d);   // false！（超出缓存范围）
        System.out.println(c.equals(d)); // true（用 equals 就对了）

        // 🎯 记住：包装类比较值，永远用 .equals()
    }
}
```

## 4. 字符串 String

```java
public class StringDemo {

    public static void main(String[] args) {
        // 创建字符串
        String s1 = "hello";
        String s2 = new String("hello");  // 不推荐

        // ⚠️ 字符串比较：永远用 equals，不要用 ==
        String addr1 = "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb";
        String addr2 = "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb";
        System.out.println(addr1 == addr2);      // true（字符串池）
        System.out.println(addr1.equals(addr2)); // true（内容比较）
        // 但如果是动态构建的字符串，== 会是 false！

        // 常用方法（和 JS 很像）
        String tx = "0xABC123...";
        System.out.println(tx.length());              // 长度
        System.out.println(tx.toLowerCase());         // 转小写
        System.out.println(tx.startsWith("0x"));      // 是否以 0x 开头
        System.out.println(tx.substring(0, 6));       // 截取 "0xABC1"
        System.out.println(tx.contains("ABC"));       // 是否包含

        // 字符串不可变！
        String name = "linshen";
        name.toUpperCase();       // 返回新字符串 "LINSHEN"
        System.out.println(name); // 还是 "linshen"！原来的没变
        name = name.toUpperCase(); // 重新赋值才变
    }
}
```

### Web3 实战：地址校验

```java
public class AddressValidator {

    public static boolean isValidEthAddress(String address) {
        // 检查长度：0x + 40个十六进制字符 = 42
        if (address == null || address.length() != 42) {
            return false;
        }
        // 检查前缀
        if (!address.startsWith("0x")) {
            return false;
        }
        // 检查是否全是十六进制字符
        return address.substring(2).matches("[0-9a-fA-F]{40}");
    }

    public static void main(String[] args) {
        System.out.println(isValidEthAddress("0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb")); // true
        System.out.println(isValidEthAddress("0x123"));     // false
        System.out.println(isValidEthAddress("not-an-address")); // false
    }
}
```

## 5. 运算符

```java
public class OperatorDemo {

    public static void main(String[] args) {
        // 算术运算符（和 JS 一样）
        int a = 10, b = 3;
        System.out.println(a + b);   // 13
        System.out.println(a - b);   // 7
        System.out.println(a * b);   // 30
        System.out.println(a / b);   // 3（整数除法，截断）
        System.out.println(a % b);   // 1（取余）

        // 比较运算符
        System.out.println(a > b);   // true
        System.out.println(a == b);  // false
        System.out.println(a != b);  // true

        // 逻辑运算符
        boolean x = true, y = false;
        System.out.println(x && y);  // false（AND）
        System.out.println(x || y);  // true（OR）
        System.out.println(!x);      // false（NOT）

        // 三元运算符（和 JS 完全一样）
        int gas = 50;
        String status = gas > 30 ? "Gas 费贵" : "Gas 费便宜";
        System.out.println(status);  // "Gas 费贵"
    }
}
```

## 📝 本课作业

1. **基础练习**：声明所有 8 种基本类型的变量并打印
2. **地址校验器**：完善上面的 `AddressValidator`，支持校验大小写混合的地址
3. **类型转换**：把 `"123456"` 字符串转成 int，把 `3.14159` 字符串转成 double
4. **String 练习**：写一个方法，把钱包地址格式化为 `0x742d...0bEb`（只显示前6后4）

## 🎯 检查点

- [ ] 理解 Java 是静态类型语言（和 JS 最大的不同）
- [ ] 能用 8 种基本类型声明变量
- [ ] 知道 Integer 缓存 -128~127 的坑
- [ ] 字符串比较永远用 equals()
- [ ] 能写出简单的地址校验方法

## ⏭️ 下一课

掌握了基础语法，接下来学 Java 的核心——面向对象 → [第3课：面向对象：类、继承、接口](./day3-oop.md)
