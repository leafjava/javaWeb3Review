# 第7课：并发编程：线程、线程池、CompletableFuture

> 学习时间：3-4小时 | 难度：⭐⭐⭐⭐⭐

## 📋 本课目标

- 理解 Java 多线程基本概念
- 掌握线程池的使用（重要！）
- 学会用 CompletableFuture 处理异步
- 理解线程安全问题
- 知道 Web3 中并发调用的最佳实践

## 🔄 前端类比

| JavaScript | Java |
|-----------|------|
| `Promise.all([p1, p2, p3])` | `CompletableFuture.allOf(f1, f2, f3)` |
| `async/await` | `CompletableFuture.supplyAsync(...)` |
| `Promise.then(...)` | `.thenApply(...)` / `.thenAccept(...)` |
| `setTimeout(() => ..., 1000)` | `Thread.sleep(1000)` (不推荐) |
| `Event Loop` (单线程) | 真正的多线程并发 |
| `Web Worker` | 线程池 |

**核心区别**：JS 是单线程 + 事件循环，Java 是真正的多线程并行执行。这是你从前端转后端最重要的思维转变。

## 1. 创建线程

```java
public class ThreadDemo {

    public static void main(String[] args) {
        // 方式1：继承 Thread（不推荐）
        Thread t1 = new Thread() {
            @Override
            public void run() {
                System.out.println("Thread 1: " + Thread.currentThread().getName());
            }
        };
        t1.start();

        // 方式2：实现 Runnable（推荐的基础方式）
        Runnable task = () -> {
            System.out.println("Thread 2: " + Thread.currentThread().getName());
        };
        Thread t2 = new Thread(task);
        t2.start();

        // 方式3：使用线程池（最推荐！）
        ExecutorService executor = Executors.newFixedThreadPool(4);
        executor.submit(() -> {
            System.out.println("Thread 3: " + Thread.currentThread().getName());
        });
        executor.shutdown();
    }
}
```

## 2. 线程池（ThreadPoolExecutor）

**为什么用线程池**：创建/销毁线程很贵，线程池可以复用线程。

### 核心参数（面试必考！）

```java
/**
 * 线程池 7 个参数：
 *    corePoolSize    — 核心线程数（一直存活）
 *    maximumPoolSize — 最大线程数
 *    keepAliveTime   — 空闲线程存活时间
 *    unit            — 时间单位
 *    workQueue       — 任务队列（满了才创建新线程直到 maximum）
 *    threadFactory   — 线程工厂（给线程起名字）
 *    handler         — 拒绝策略（队列满了且线程也满了怎么办）
 */
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    4,                                    // 核心线程数
    8,                                    // 最大线程数
    60L, TimeUnit.SECONDS,                // 空闲线程 60s 后回收
    new LinkedBlockingQueue<>(200),       // 任务队列容量 200
    new ThreadPoolExecutor.CallerRunsPolicy() // 队列满了让调用者线程执行
);
```

### 执行流程（面试必考！）

```
任务进来 → 核心线程有空的？ → 直接执行
                ↓ 都忙
           队列没满？ → 放入队列等待
                ↓ 满了
           还没到最大线程数？ → 创建新线程执行
                ↓ 到了
           执行拒绝策略
```

### 常用线程池

```java
// Java 自带的快捷创建（了解即可，生产环境不推荐）
Executors.newFixedThreadPool(10);   // 固定大小线程池
Executors.newCachedThreadPool();    // 弹性线程池（动态扩缩）
Executors.newSingleThreadExecutor();// 单线程（顺序执行）
Executors.newScheduledThreadPool(5);// 定时任务

// ⚠️ 面试考点：为什么不推荐用 Executors？
// 因为 newFixedThreadPool 的队列是 Integer.MAX_VALUE，会 OOM！
// 生产必须用 ThreadPoolExecutor 显式指定参数
```

### Web3 实战：多线程批量查询余额

```java
@Service
public class BalanceService {

    // 专门用于 Web3 查询的线程池
    private final ExecutorService executor = new ThreadPoolExecutor(
        Runtime.getRuntime().availableProcessors(),
        Runtime.getRuntime().availableProcessors() * 2,
        60L, TimeUnit.SECONDS,
        new LinkedBlockingQueue<>(500),
        new ThreadPoolExecutor.CallerRunsPolicy()
    );

    /**
     * 批量查询多个地址的余额（并行）
     */
    public Map<String, BigInteger> getBalances(List<String> addresses) {
        Map<String, BigInteger> result = new ConcurrentHashMap<>();

        // 为每个地址创建一个查询任务
        List<Future<?>> futures = new ArrayList<>();

        for (String addr : addresses) {
            Future<?> future = executor.submit(() -> {
                BigInteger balance = queryBalance(addr);
                result.put(addr, balance);  // ConcurrentHashMap 线程安全
            });
            futures.add(future);
        }

        // 等待所有查询完成
        for (Future<?> future : futures) {
            try {
                future.get(30, TimeUnit.SECONDS);  // 最多等 30s
            } catch (TimeoutException e) {
                System.out.println("查询超时");
            } catch (Exception e) {
                System.out.println("查询出错: " + e.getMessage());
            }
        }

        return result;
    }

    private BigInteger queryBalance(String address) {
        // 模拟 RPC 查询
        return BigInteger.valueOf(address.hashCode() % 1000);
    }
}
```

## 3. CompletableFuture（重点！前端同学的 Promise）

CompletableFuture 是 Java 8+ 的异步编程神器，就是 Java 版的 Promise。

### Promise vs CompletableFuture

```javascript
// JavaScript Promise
fetchBalance("0xAAA...")
    .then(balance => balance * 2)
    .then(doubled => console.log(doubled))
    .catch(err => console.error(err));

Promise.all([
    fetchBalance("0xAAA"),
    fetchBalance("0xBBB"),
    fetchBalance("0xCCC")
]).then(([b1, b2, b3]) => {
    console.log(b1 + b2 + b3);
});
```

```java
// Java CompletableFuture（语法更像，效果完全一样！）
CompletableFuture
    .supplyAsync(() -> fetchBalance("0xAAA..."))
    .thenApply(balance -> balance.multiply(BigInteger.TWO))
    .thenAccept(doubled -> System.out.println(doubled))
    .exceptionally(err -> {
        System.err.println(err.getMessage());
        return null;
    });

// 并行查询多个地址
CompletableFuture<BigInteger> f1 = CompletableFuture.supplyAsync(() -> fetchBalance("0xAAA"));
CompletableFuture<BigInteger> f2 = CompletableFuture.supplyAsync(() -> fetchBalance("0xBBB"));
CompletableFuture<BigInteger> f3 = CompletableFuture.supplyAsync(() -> fetchBalance("0xCCC"));

BigInteger total = CompletableFuture.allOf(f1, f2, f3)
    .thenApply(v -> {
        BigInteger sum = BigInteger.ZERO;
        sum = sum.add(f1.join());
        sum = sum.add(f2.join());
        sum = sum.add(f3.join());
        return sum;
    })
    .join();  // 阻塞等待结果（相当于 await Promise.all(...)）
```

### 常用方法速查

```java
// 创建
CompletableFuture.supplyAsync(() -> compute());        // 有返回值
CompletableFuture.runAsync(() -> saveToDb());          // 无返回值

// 转换（类比 .then()）
.thenApply(result -> transform(result))                // 有返回
.thenAccept(result -> System.out.println(result))      // 无返回（消费）
.thenRun(() -> System.out.println("done"))             // 不关心结果

// 组合（类比 Promise.all / Promise.race）
CompletableFuture.allOf(f1, f2, f3)                     // 全部完成
CompletableFuture.anyOf(f1, f2, f3)                     // 任意一个完成

// 异常处理（类比 .catch()）
.exceptionally(ex -> fallbackValue)
.handle((result, ex) -> ex != null ? fallback : result)

// 阻塞等待（类比 await）
.join()           // 等待完成，返回结果
.get(5, TimeUnit.SECONDS)  // 带超时的等待
```

### Web3 实战：并行调用多链

```java
@Service
public class MultiChainService {

    /**
     * 并行查询多个链上的余额（ETH + BSC + Polygon）
     */
    public UserBalances getMultiChainBalances(String address) {
        // 并行发起 3 个链的查询
        CompletableFuture<BigInteger> ethBalance = CompletableFuture.supplyAsync(
            () -> queryEthBalance(address)
        );

        CompletableFuture<BigInteger> bscBalance = CompletableFuture.supplyAsync(
            () -> queryBscBalance(address)
        );

        CompletableFuture<BigInteger> polygonBalance = CompletableFuture.supplyAsync(
            () -> queryPolygonBalance(address)
        );

        // 等待所有查询完成
        CompletableFuture.allOf(ethBalance, bscBalance, polygonBalance).join();

        // 组装结果
        return UserBalances.builder()
            .eth(ethBalance.join())
            .bsc(bscBalance.join())
            .polygon(polygonBalance.join())
            .build();
    }

    // 带重试和超时的查询
    private BigInteger queryWithRetry(String chain, String address) {
        return CompletableFuture
            .supplyAsync(() -> doQuery(chain, address))
            .orTimeout(10, TimeUnit.SECONDS)              // Java 9+
            .exceptionally(ex -> {
                log.warn("{} 查询失败，返回 0: {}", chain, ex.getMessage());
                return BigInteger.ZERO;
            })
            .join();
    }

    private BigInteger queryEthBalance(String address) { /* ... */ return BigInteger.TEN; }
    private BigInteger queryBscBalance(String address) { /* ... */ return BigInteger.TEN; }
    private BigInteger queryPolygonBalance(String address) { /* ... */ return BigInteger.TEN; }
    private BigInteger doQuery(String chain, String address) { return BigInteger.TEN; }
}

@Data @Builder
class UserBalances {
    private BigInteger eth;
    private BigInteger bsc;
    private BigInteger polygon;
}
```

## 4. 线程安全

### 什么是线程安全问题？

```java
// ❌ 线程不安全：多个线程同时 counter++ 会导致数据错乱
public class UnsafeCounter {
    private int count = 0;

    public void increment() {
        count++;  // 不是原子操作！实际上是 读→改→写 三步
    }
}
```

### 解决方案

```java
// 方案1：synchronized（最简单）
public synchronized void increment() {
    count++;
}

// 方案2：ReentrantLock（更灵活）
private final ReentrantLock lock = new ReentrantLock();
public void increment() {
    lock.lock();
    try {
        count++;
    } finally {
        lock.unlock();
    }
}

// 方案3：AtomicInteger（最高效，推荐！）
private final AtomicInteger count = new AtomicInteger(0);
public void increment() {
    count.incrementAndGet();  // 原子操作，CAS 实现
}

// 方案4：ConcurrentHashMap（Map 的线程安全版本）
private final Map<String, BigInteger> cache = new ConcurrentHashMap<>();
```

### 并发集合速查

| 非线程安全 | 线程安全 | 说明 |
|-----------|---------|------|
| `HashMap` | `ConcurrentHashMap` | 分段锁，性能好 |
| `ArrayList` | `CopyOnWriteArrayList` | 写时复制，读多写少用 |
| `HashSet` | `ConcurrentHashMap.newKeySet()` | 基于 ConcurrentHashMap |
| `int` | `AtomicInteger` | 原子操作 |
| `long` | `AtomicLong` | 原子操作 |

## 📝 本课作业

1. **线程池练习**：创建一个固定大小 5 的线程池，提交 10 个任务，观察执行顺序
2. **CompletableFuture 练习**：用 CompletableFuture 并行查询 3 个地址的余额，汇总结果
3. **实战**：改造第4课的余额批量查询方法，使用 CompletableFuture + 线程池实现

[第7课的作业代码](../homework/day7/)

## 🎯 检查点

- [ ] 能创建线程池（用 ThreadPoolExecutor，不是 Executors）
- [ ] 理解线程池 7 个参数和执行流程
- [ ] 会用 CompletableFuture 做异步编排
- [ ] 理解 `allOf`、`thenApply`、`thenAccept`、`exceptionally`
- [ ] 会用 `AtomicInteger` 和 `ConcurrentHashMap`
- [ ] 知道什么时候有线程安全问题

## 🎉 第一周完成！

恭喜！你已经掌握了 Java 最核心的 80% 内容：
- ✅ 环境搭建 + 基础语法
- ✅ 面向对象（类、继承、接口）
- ✅ 集合框架（List、Set、Map）
- ✅ 泛型 + Lambda + Stream API
- ✅ 异常处理 + 注解
- ✅ 并发编程（线程池 + CompletableFuture）

**下周就开始用 Spring Boot 写真实的后端 API！**

## ⏭️ 下一课

进入第二周：Spring Boot 框架 → [第8课：Spring Boot 框架入门](../week2/day8-springboot-intro.md)
