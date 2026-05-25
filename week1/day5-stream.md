# 第5课：泛型 + Lambda + Stream API（重点）

> 学习时间：3-4小时 | 难度：⭐⭐⭐⭐

## 📋 本课目标

- 理解泛型的作用和用法
- 掌握 Lambda 表达式（写起来像 JS 箭头函数）
- 熟练使用 Stream API 处理集合
- 能一行代码替代以前的 for 循环

## 🔄 前端类比

| JavaScript | Java |
|-----------|------|
| `arr.map(x => x * 2)` | `list.stream().map(x -> x * 2)` |
| `arr.filter(x => x > 5)` | `list.stream().filter(x -> x > 5)` |
| `arr.reduce((a, b) => a + b)` | `list.stream().reduce(0, (a, b) -> a + b)` |
| `arr.find(x => x > 5)` | `list.stream().filter(x -> x > 5).findFirst()` |
| `arr.some(x => x > 5)` | `list.stream().anyMatch(x -> x > 5)` |
| `arr.sort((a, b) => a - b)` | `list.sort((a, b) -> a.compareTo(b))` |
| TypeScript `<T>` | Java `<T>` 泛型 |

前端同学注意：如果你用过 `Array.map/.filter/.reduce`，Stream API 就是 Java 版本，**语法几乎一样**。

## 1. 泛型（Generics）

泛型让代码更安全，像 TypeScript 的泛型。

```java
// ❌ 没有泛型之前（Java 5 以前）
List list = new ArrayList();
list.add("hello");
list.add(123);       // 什么都能加，不安全
String s = (String) list.get(0);  // 必须强制转换

// ✅ 有了泛型之后
List<String> list = new ArrayList<>();
list.add("hello");
// list.add(123);  // ❌ 编译错误！类型安全
String s = list.get(0);  // 不需要强制转换
```

### 自定义泛型类

```java
/**
 * 统一 API 响应封装
 * T 是类型参数，使用时指定具体类型
 */
@Data
@AllArgsConstructor
public class Result<T> {
    private Integer code;
    private String message;
    private T data;

    // 静态泛型方法
    public static <T> Result<T> success(T data) {
        return new Result<>(200, "success", data);
    }

    public static <T> Result<T> error(Integer code, String message) {
        return new Result<>(code, message, null);
    }
}

// 使用
Result<User> userResult = Result.success(new User("0x...", "linshen"));
Result<List<Transaction>> txListResult = Result.success(txList);
Result<Void> emptyResult = Result.error(404, "User not found");
```

### Web3 实战：泛型分页

```java
@Data
@AllArgsConstructor
public class PageResult<T> {
    private Long total;        // 总记录数
    private Integer page;      // 当前页
    private Integer pageSize;  // 每页大小
    private List<T> records;   // 数据列表

    public static <T> PageResult<T> of(Long total, Integer page, Integer pageSize, List<T> records) {
        return new PageResult<>(total, page, pageSize, records);
    }
}

// 使用：泛型自动推断
PageResult<Transaction> txPage = PageResult.of(100L, 1, 20, txList);
PageResult<User> userPage = PageResult.of(50L, 1, 10, userList);
```

## 2. Lambda 表达式

Lambda 就是匿名函数的简写，前端同学把它理解为 JS 的箭头函数即可。

### 语法对比

```javascript
// JavaScript 箭头函数
const add = (a, b) => a + b;
const greet = name => `Hello, ${name}`;
const noArg = () => console.log("Hello");
```

```java
// Java Lambda（长得几乎一样！）
BinaryOperator<Integer> add = (a, b) -> a + b;
Function<String, String> greet = name -> "Hello, " + name;
Runnable noArg = () -> System.out.println("Hello");

// 写法演变
// 最完整写法           → 简写
(String x) -> { return x.length(); }   // 完整
(String x) -> x.length()               // 去掉 {} 和 return
(x) -> x.length()                      // 自动推断类型
x -> x.length()                        // 单参数省略括号
```

### 常用函数式接口

| 接口 | 输入 | 输出 | 例子 |
|------|------|------|------|
| `Function<T, R>` | T | R | `x -> x.length()` |
| `Consumer<T>` | T | void | `x -> System.out.println(x)` |
| `Predicate<T>` | T | boolean | `x -> x > 5` |
| `Supplier<T>` | 无 | T | `() -> new User()` |
| `BiFunction<T, U, R>` | T, U | R | `(a, b) -> a + b` |

```java
// Function：一对一转换（类比 arr.map 的回调）
Function<String, Integer> strLen = String::length;  // 方法引用
System.out.println(strLen.apply("hello"));  // 5

// Predicate：断言（类比 arr.filter 的回调）
Predicate<String> isEthAddr = addr -> addr.startsWith("0x");
System.out.println(isEthAddr.test("0x123..."));  // true

// Consumer：消费者（类比 arr.forEach 的回调）
Consumer<String> print = s -> System.out.println("地址: " + s);
print.accept("0xAAA...");

// Supplier：提供者
Supplier<BigInteger> zeroBalance = () -> BigInteger.ZERO;
```

### 方法引用 ::

```java
// Lambda 的进一步简写：方法引用
list.forEach(x -> System.out.println(x));   // Lambda
list.forEach(System.out::println);           // 方法引用（更简洁）

list.stream().map(x -> x.toUpperCase());    // Lambda
list.stream().map(String::toUpperCase);      // 方法引用
```

## 3. Stream API（重点！前端的 Array 方法来了）

Stream 是 Java 8 最重要的特性，让你用 JS 的方式操作集合。

```java
// 准备数据
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// ---- JS 风格操作 ----
List<Integer> result = numbers.stream()
    .filter(n -> n % 2 == 0)         // 过滤偶数       JS: arr.filter(n => n % 2 === 0)
    .map(n -> n * n)                 // 平方           JS: arr.map(n => n * n)
    .sorted((a, b) -> b - a)         // 倒序           JS: arr.sort((a, b) => b - a)
    .limit(3)                        // 取前3          JS: arr.slice(0, 3)
    .toList();                        // 收集成List     JS: 不需要

System.out.println(result);  // [100, 64, 36]
```

### 完整的 Stream 操作分类

```java
public class StreamDemo {

    public static void main(String[] args) {
        List<String> names = List.of("linshen", "alice", "bob", "charlie");

        // ====== 中间操作（返回 Stream，链式调用）======

        // filter：过滤
        names.stream().filter(n -> n.length() > 4).toList();  // [linshen, charlie]

        // map：一对一转换
        names.stream().map(String::toUpperCase).toList();  // [LINSHEN, ALICE, BOB, CHARLIE]

        // flatMap：一对多展开（把嵌套变平）
        List<List<String>> nested = List.of(
            List.of("0xAAA", "0xBBB"),
            List.of("0xCCC")
        );
        List<String> flat = nested.stream()
            .flatMap(List::stream)   // 把嵌套列表拍平
            .toList();                // [0xAAA, 0xBBB, 0xCCC]

        // sorted：排序
        names.stream().sorted().toList();  // 自然排序

        // distinct：去重
        List.of(1, 2, 2, 3, 3, 3).stream().distinct().toList();  // [1, 2, 3]

        // limit / skip：分页
        names.stream().skip(1).limit(2).toList();  // [alice, bob]

        // ====== 终端操作（返回结果，Stream 结束）======

        // collect / toList：收集
        List<String> result = names.stream().filter(n -> n.length() > 4).toList();

        // forEach：遍历
        names.stream().forEach(System.out::println);

        // count：计数
        long count = names.stream().filter(n -> n.length() > 4).count();  // 2

        // anyMatch / allMatch / noneMatch
        boolean any = names.stream().anyMatch(n -> n.startsWith("a"));  // true
        boolean all = names.stream().allMatch(n -> n.length() > 2);     // true

        // reduce：归约（类比 JS reduce）
        Integer sum = numbers.stream().reduce(0, (a, b) -> a + b);  // 求和
        Integer sum2 = numbers.stream().reduce(0, Integer::sum);     // 同上

        // findFirst / findAny
        String first = names.stream().filter(n -> n.length() > 4).findFirst().orElse(null);
    }
}
```

### Web3 实战：Stream 处理交易数据

```java
public class TransactionAnalyzer {

    // 分析交易列表
    public void analyze(List<EthTransaction> txs) {

        // 1. 找出所有大额交易（> 1 ETH）
        BigInteger oneEth = new BigInteger("1000000000000000000");
        List<EthTransaction> bigTxs = txs.stream()
            .filter(tx -> tx.getValue().compareTo(oneEth) > 0)
            .toList();

        // 2. 获取所有不重复的地址
        Set<String> addresses = txs.stream()
            .flatMap(tx -> Stream.of(tx.getFrom(), tx.getTo()))
            .collect(Collectors.toSet());

        // 3. 按地址分组交易
        Map<String, List<EthTransaction>> byAddress = txs.stream()
            .flatMap(tx -> Stream.of(
                Map.entry(tx.getFrom(), tx),
                Map.entry(tx.getTo(), tx)
            ))
            .collect(Collectors.groupingBy(
                Map.Entry::getKey,
                Collectors.mapping(Map.Entry::getValue, Collectors.toList())
            ));

        // 4. 统计每个地址的交易次数
        Map<String, Long> txCount = txs.stream()
            .flatMap(tx -> Stream.of(tx.getFrom(), tx.getTo()))
            .collect(Collectors.groupingBy(addr -> addr, Collectors.counting()));

        // 5. 计算总交易额
        BigInteger totalValue = txs.stream()
            .map(EthTransaction::getValue)
            .reduce(BigInteger.ZERO, BigInteger::add);

        // 6. 找出交易最多的地址（Top 5）
        List<Map.Entry<String, Long>> top5 = txCount.entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .limit(5)
            .toList();

        // 7. 金额求和
        BigInteger totalGas = txs.stream()
            .map(tx -> tx.getGasPrice().multiply(tx.getGasUsed()))
            .reduce(BigInteger.ZERO, BigInteger::add);

        // 8. 找出最早的交易
        EthTransaction earliest = txs.stream()
            .min(Comparator.comparing(EthTransaction::getTimestamp))
            .orElse(null);
    }
}
```

### Stream 性能注意

```java
// ❌ 不好：Stream 中做 IO 操作
list.stream().map(item -> {
    return rpcClient.getBalance(item);  // 每次 map 都调 RPC，串行慢
}).toList();

// ✅ 更好：批量查询或异步
List<String> addresses = list.stream().map(Item::getAddress).toList();
Map<String, BigInteger> balances = rpcClient.getBalancesBatch(addresses);  // 批量查
```

## 📝 本课作业

1. **泛型练习**：写一个泛型方法 `firstOrNull(List<T> list)`，返回第一个元素或 null
2. **Stream 练习**：用 Stream 处理一个 `List<Integer>`，过滤出 > 10 的数，排序，取前 5 个
3. **实战 1**：给 `TransactionAnalyzer` 加一个方法，按金额分组（小额 < 0.1 ETH，中额 0.1-1 ETH，大额 > 1 ETH）
4. **实战 2**：写一个方法，把交易列表转成 CSV 格式字符串（hash,from,to,value，每行一个交易）

[第5课的作业代码](../homework/day5/)

## 🎯 检查点

- [ ] 理解泛型 `<T>` 的用法
- [ ] 会写 Lambda 表达式（和 JS 箭头函数对比记忆）
- [ ] 能用 `filter`、`map`、`sorted`、`toList()`
- [ ] 能用 `collect(Collectors.groupingBy(...))`
- [ ] 能用 `reduce` 做归约计算
- [ ] 知道方法引用 `::` 怎么用

## ⏭️ 下一课

Stream 学完了，接着学异常处理和注解 → [第6课：异常处理 + 注解 + 反射](./day6-exception-annotation.md)
