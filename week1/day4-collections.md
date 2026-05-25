# 第4课：集合框架：List、Set、Map

> 学习时间：3-4小时 | 难度：⭐⭐⭐

## 📋 本课目标

- 掌握 ArrayList、LinkedList 的区别
- 理解 HashMap 的基本原理
- 会用 HashSet 去重
- 知道什么时候用什么集合

## 🔄 前端类比

| JavaScript | Java |
|-----------|------|
| `const arr = [1, 2, 3]` | `List<Integer> list = new ArrayList<>()` |
| `arr.push(4)` | `list.add(4)` |
| `arr.map(x => x * 2)` | `list.stream().map(x -> x * 2)` |
| `new Set([1, 2, 2])` | `new HashSet<>(list)` |
| `new Map()` / `{}` | `Map<K, V> map = new HashMap<>()` |
| `map.set("key", "val")` | `map.put("key", "val")` |
| `[...arr]` (浅拷贝) | `new ArrayList<>(list)` |
| `arr.filter(x => x > 2)` | `list.stream().filter(x -> x > 2)` |

## 1. List — 有序可重复

### ArrayList（最常用，90% 场景用它）

```java
import java.util.ArrayList;
import java.util.List;

public class ArrayListDemo {

    public static void main(String[] args) {
        // 创建（Java 7+ 钻石操作符 <> 类型推断）
        List<String> addresses = new ArrayList<>();

        // 增
        addresses.add("0xAAAA...");
        addresses.add("0xBBBB...");
        addresses.add("0xCCCC...");

        // 删
        addresses.remove("0xBBBB...");     // 按内容删
        addresses.remove(0);                // 按下标删

        // 改
        addresses.set(0, "0xDDDD...");

        // 查
        String first = addresses.get(0);    // 按下标取
        boolean has = addresses.contains("0xAAAA...");
        int size = addresses.size();

        // 遍历
        for (String addr : addresses) {
            System.out.println("地址: " + addr);
        }

        // 也可以用 forEach（Java 8+）
        addresses.forEach(addr -> System.out.println(addr));
    }
}
```

### LinkedList — 频繁插入删除时用

```java
List<String> list = new LinkedList<>();

// 头部插入很快（ArrayList 慢）
list.addFirst("high priority tx");

// 尾部插入也快
list.addLast("low priority tx");
```

### ArrayList vs LinkedList

| | ArrayList | LinkedList |
|---|---|---|
| 底层 | 数组 | 双向链表 |
| 随机访问 get(i) | O(1) 快 | O(n) 慢 |
| 头部插入 | O(n) 慢 | O(1) 快 |
| 尾部插入 | O(1) | O(1) |
| 内存 | 紧凑 | 额外存前后指针 |
| **推荐** | 90% 的场景 | 频繁头部操作/队列 |

### Web3 实战：交易列表

```java
public class TransactionListDemo {

    public static void main(String[] args) {
        List<EthTransaction> txs = new ArrayList<>();

        // 模拟查询到的交易
        txs.add(new EthTransaction("0xABC...", "0x111...", "0x222...", BigInteger.valueOf(100)));
        txs.add(new EthTransaction("0xDEF...", "0x333...", "0x444...", BigInteger.valueOf(200)));

        // 按金额排序
        txs.sort((a, b) -> a.getValue().compareTo(b.getValue()));

        // 过滤大于 150 wei 的交易
        List<EthTransaction> bigTxs = new ArrayList<>();
        for (EthTransaction tx : txs) {
            if (tx.getValue().compareTo(BigInteger.valueOf(150)) > 0) {
                bigTxs.add(tx);
            }
        }
        System.out.println("大额交易数: " + bigTxs.size());
    }
}
```

## 2. Set — 无序不重复

```java
import java.util.HashSet;
import java.util.Set;

public class SetDemo {

    public static void main(String[] args) {
        // HashSet：无序，不重复
        Set<String> uniqueAddresses = new HashSet<>();
        uniqueAddresses.add("0xAAA...");
        uniqueAddresses.add("0xBBB...");
        uniqueAddresses.add("0xAAA...");  // 重复了，不会加进去
        System.out.println(uniqueAddresses.size());  // 2

        // 判断是否存在（O(1) 快！）
        boolean exists = uniqueAddresses.contains("0xAAA...");

        // 遍历（顺序不保证）
        for (String addr : uniqueAddresses) {
            System.out.println(addr);
        }
    }
}
```

### Web3 实战：地址去重

```java
// 场景：统计今天所有交易涉及的唯一地址数
public class UniqueAddressCounter {

    public long countUniqueAddresses(List<EthTransaction> txs) {
        Set<String> addresses = new HashSet<>();

        for (EthTransaction tx : txs) {
            addresses.add(tx.getFrom());
            addresses.add(tx.getTo());
        }

        return addresses.size();  // 去重后的地址数
    }
}
```

## 3. Map — 键值对

### HashMap（最常用）

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapDemo {

    public static void main(String[] args) {
        // 创建
        Map<String, BigInteger> balances = new HashMap<>();

        // 增/改
        balances.put("0xAAA...", new BigInteger("1000000000000000000"));
        balances.put("0xBBB...", new BigInteger("500000000000000000"));

        // 查
        BigInteger balance = balances.get("0xAAA...");           // 返回 value 或 null
        BigInteger balance2 = balances.getOrDefault("0xCCC...", BigInteger.ZERO); // 不存在返回 0
        boolean has = balances.containsKey("0xAAA...");
        int size = balances.size();

        // 删
        balances.remove("0xBBB...");

        // 遍历方式1：entrySet（推荐）
        for (Map.Entry<String, BigInteger> entry : balances.entrySet()) {
            System.out.println(entry.getKey() + " → " + entry.getValue());
        }

        // 遍历方式2：forEach（Java 8+）
        balances.forEach((addr, bal) ->
            System.out.println(addr + " → " + bal)
        );
    }
}
```

### HashMap 底层原理（面试高频！）

```
JDK 1.8 HashMap = 数组 + 链表 + 红黑树

1. put(key, value)：
   - 计算 key.hashCode()
   - 通过 hash 找到数组位置
   - 如果位置为空 → 直接放
   - 如果冲突 → 链表追加（链表长度 > 8 → 转红黑树）

2. get(key)：
   - 计算 hash → 找到数组位置
   - 如果是链表 → 遍历比较
   - 如果是红黑树 → O(log n) 查找

3. 扩容：
   - 默认容量 16，负载因子 0.75
   - 超过 16 * 0.75 = 12 时扩容到 32
```

**内存技巧**：`HashMap` 念作"哈希卖普"，不要念 "Hash map"。

### Web3 实战：地址余额缓存

```java
public class BalanceCache {
    // 内存缓存：地址 → 余额
    private final Map<String, BigInteger> cache = new HashMap<>();

    // 缓存代币信息
    private final Map<String, TokenInfo> tokenCache = new HashMap<>();

    public BigInteger getBalance(String address) {
        // 先从缓存取
        BigInteger cached = cache.get(address);
        if (cached != null) {
            return cached;  // 缓存命中
        }

        // 缓存没命中，查链上
        BigInteger onchain = queryOnChain(address);
        cache.put(address, onchain);  // 放入缓存
        return onchain;
    }

    private BigInteger queryOnChain(String address) {
        // 模拟链上查询（实际会调 RPC）
        return BigInteger.valueOf(100);
    }
}

class TokenInfo {
    String symbol;
    int decimals;
}
```

## 4. 集合选型速查表

| 场景 | 用什么 | 例子 |
|------|-------|------|
| 存列表，需要按下标访问 | `ArrayList` | 交易记录列表 |
| 需要去重 | `HashSet` | 唯一地址统计 |
| KV 存储，快速查找 | `HashMap` | 地址→余额 |
| 需要排序 | `TreeMap` | 按金额排序 |
| 线程安全 | `ConcurrentHashMap` | 多线程共享缓存 |
| FIFO 队列 | `LinkedList` (Queue) | 待处理交易队列 |

## 📝 本课作业

1. **List 练习**：创建一个存 5 个钱包地址的 ArrayList，然后遍历打印
2. **Set 练习**：统计一组交易中出现了多少个不同的地址
3. **Map 练习**：用 HashMap 模拟一个地址余额表，实现存钱、查余额、转账功能
4. **实战**：写一个方法，接收 List<Transaction>，返回 Map<String（地址）, List<Transaction>>（地址→该地址的交易列表）

## 🎯 检查点

- [ ] 能用 ArrayList 存数据并遍历
- [ ] 知道什么时候用 ArrayList vs LinkedList
- [ ] 能用 Set 去重
- [ ] 能用 HashMap 做 KV 缓存
- [ ] 理解 HashMap 底层（数组+链表+红黑树）
- [ ] 知道线程安全用 ConcurrentHashMap

## ⏭️ 下一课

集合学完了，接下来学 Java 最强大的特性之一 → [第5课：泛型 + Lambda + Stream API](./day5-stream.md)
