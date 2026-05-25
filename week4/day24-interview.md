# 第24课：Java 面试高频题

> 精选 Web3 后端开发最常见的 Java 面试题 | 理论 + 代码实战

## 📋 本课目标

- 掌握 Java 面试中的高频考点
- 理解底层原理，不只是背答案
- 能用代码演示关键概念
- 为 Web3 Java 后端面试做准备

---

## 1. 集合类

### Q1: HashMap 底层原理？

**JDK 1.8 HashMap = 数组 + 链表 + 红黑树**

```java
// 默认容量 16，负载因子 0.75
// put 流程：
//   1. 计算 key.hashCode()，高位运算得到 hash
//   2. (n-1) & hash 得到数组下标
//   3. 该位置为空 → 直接放
//   4. 该位置有值 → 判断 key 是否相等
//      - 相等 → 覆盖
//      - 不等 → 链表追加（链表长度 >= 8 且数组长度 >= 64 → 转红黑树）
//   5. size > 阈值(16*0.75=12) → 扩容为 2 倍

// 为什么用红黑树不用 AVL？
// 红黑树插入删除比 AVL 快，HashMap 的读写比例更接近，且红黑树旋转次数少

// 为什么负载因子是 0.75？
// 太小 → 浪费空间
// 太大 → 冲突概率高
// 0.75 是空间和时间的折中，泊松分布下的最优解
```

### Q2: ConcurrentHashMap 如何保证线程安全？

```java
// JDK 1.7：分段锁（Segment），并发度 = Segment 数量（默认 16）
// JDK 1.8：CAS + synchronized

// put 流程（1.8）：
//   1. 计算 hash，找到数组位置
//   2. 如果该位置为空 → CAS 尝试放入（无锁）
//   3. 如果该位置有值 → synchronized 锁住头节点
//   4. 链表/红黑树插入

// 为什么 1.8 改成 CAS + synchronized？
//   - synchronized 在 JDK 1.6+ 经过大量优化（偏向锁、轻量级锁）
//   - Segment 粒度太粗，CAS 粒度更细
//   - 减少内存开销
```

### Q3: ArrayList 和 LinkedList 区别？

| | ArrayList | LinkedList |
|---|---|---|
| 底层 | Object[] 数组 | 双向链表 |
| 随机访问 | O(1) | O(n) |
| 头部增删 | O(n)（要移动） | O(1) |
| 尾部增删 | O(1)（均摊） | O(1) |
| 内存 | 连续内存 | 离散内存 + 指针开销 |
| 遍历 | 快（缓存友好） | 慢（指针跳转） |

```java
// 面试官问：什么时候用 ArrayList？什么时候用 LinkedList？
// 答：90% 的场景用 ArrayList
// LinkedList 只在频繁头部插入删除且不需要随机访问时考虑
// ArrayList 的尾部插入也是 O(1)，且缓存友好 + 内存紧凑

// ArrayList 扩容机制：
// 默认容量 10，扩容为 1.5 倍（oldCapacity + oldCapacity >> 1）
// new ArrayList<>() 不传初始容量时，第一次 add 时才分配 10
```

---

## 2. 并发编程

### Q4: 线程池 7 个参数和执行流程？

```java
ThreadPoolExecutor(
    int corePoolSize,       // 1. 核心线程数（一直存活，除非 allowCoreThreadTimeOut）
    int maximumPoolSize,    // 2. 最大线程数
    long keepAliveTime,     // 3. 空闲线程存活时间
    TimeUnit unit,          // 4. 时间单位
    BlockingQueue<Runnable> workQueue,  // 5. 任务队列
    ThreadFactory threadFactory,        // 6. 线程工厂
    RejectedExecutionHandler handler    // 7. 拒绝策略
);

// 执行流程（面试卡你）：
//   新任务 → 核心线程有空闲？→ 执行
//          ↓ 都忙
//          队列没满？→ 入队等待
//          ↓ 满了
//          还没到最大线程数？→ 创建新线程
//          ↓ 到了
//          执行拒绝策略

// 4 种拒绝策略：
//   AbortPolicy：抛异常 RejectedExecutionException（默认）
//   CallerRunsPolicy：调用者线程自己执行（推荐！不丢任务）
//   DiscardPolicy：静默丢弃（不推荐）
//   DiscardOldestPolicy：丢弃队列最老的任务
```

### Q5: synchronized 和 ReentrantLock 区别？

| | synchronized | ReentrantLock |
|---|---|---|
| 实现 | JVM 层面（monitor） | JDK 层面（AQS） |
| 锁释放 | 自动（代码块结束/异常） | 手动（finally unlock） |
| 可中断 | 不支持 | lockInterruptibly() |
| 超时获取 | 不支持 | tryLock(timeout) |
| 公平锁 | 非公平 | 可选公平/非公平 |
| 条件变量 | wait/notify（1个） | Condition（多个） |
| 性能 | JDK 6+ 优化后差不多 | 差不多 |

```java
// 什么时候用 ReentrantLock？
// 1. 需要超时获取：if (lock.tryLock(1, SECONDS)) { ... }
// 2. 需要可中断：lock.lockInterruptibly()
// 3. 需要公平锁：new ReentrantLock(true)
// 4. 需要多个条件变量：lock.newCondition()
// 其他情况用 synchronized 就够
```

### Q6: volatile 的作用？

```java
// volatile 两大作用：
// 1. 保证可见性：一个线程修改了，其他线程立刻看到
// 2. 禁止指令重排：通过内存屏障实现

// volatile 不保证原子性！
public class Counter {
    private volatile int count = 0;

    public void increment() {
        count++;  // ❌ 不是原子的！读-改-写 三步
    }
}

// 正确用法1：状态标志
private volatile boolean running = true;
public void stop() { running = false; }

// 正确用法2：DCL 单例（Double Check Locking）
public class Singleton {
    private static volatile Singleton instance;  // ← 必须 volatile

    public static Singleton getInstance() {
        if (instance == null) {          // 第一次检查
            synchronized (Singleton.class) {
                if (instance == null) {  // 第二次检查
                    instance = new Singleton();  // 非原子操作（分配内存、初始化、赋值）
                }
            }
        }
        return instance;
    }
}
// 为什么 DCL 需要 volatile？
// new Singleton() 可能被重排序：先赋值再初始化
// 另一个线程读到 instance != null，拿到未初始化的对象 → BUG
// volatile 禁止了重排序
```

---

## 3. Spring 核心

### Q7: Spring IoC 和 DI 是什么意思？

```java
// IoC（控制反转）：对象的创建和管理交给 Spring 容器，而不是你 new
// DI（依赖注入）：容器自动把依赖注入到需要的地方

// 没有 Spring 的世界：
public class UserController {
    private UserService service = new UserServiceImpl();  // 你控制创建
}

// 有 Spring 的世界：
@RestController
public class UserController {
    @Autowired
    private UserService service;  // 容器注入，你不需要管创建
}

// Spring 如何做到？
// 1. 启动时扫描 @Component/@Service/@Controller，创建 Bean 放入容器
// 2. 遇到 @Autowired，从容器中找到对应的 Bean，反射注入
// 3. 默认单例（整个容器只有一个实例）
```

### Q8: Spring Boot 自动配置原理？

```java
// @SpringBootApplication = @Configuration + @EnableAutoConfiguration + @ComponentScan

// @EnableAutoConfiguration 是核心：
//   1. 通过 @Import(AutoConfigurationImportSelector.class) 加载配置
//   2. 读取 META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
//   3. 根据 @Conditional 注解判断要不要装配
//   4. 例如：classpath 有 DataSource → 自动配置数据源
//           classpath 有 spring-boot-starter-web → 自动配置 DispatcherServlet

// 怎么关掉自动配置？
@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})
```

### Q9: Spring 事务 @Transactional 失效场景？

```java
// 场景1：同类方法调用（最常见！）
@Service
public class UserService {
    public void methodA() {
        methodB();  // ❌ 直接调用，不经过代理，@Transactional 失效
    }

    @Transactional
    public void methodB() { }
}

// 原因：@Transactional 基于 AOP 代理，同类调用 this.xxx 不经过代理

// 解决：
// 1. 注入自己（不推荐）: @Autowired private UserService self; self.methodB()
// 2. 拆到不同类（推荐）: 把 methodB 移到另一个 Service

// 场景2：方法非 public
@Transactional
private void doSomething() { }  // ❌ 不生效

// 场景3：异常被 catch 吞掉
@Transactional
public void doSomething() {
    try {
        // 操作数据库...
    } catch (Exception e) {
        log.error("异常了", e);  // ❌ 异常被 catch，事务不回滚！
    }
}

// 场景4：rollbackFor 设置不对
@Transactional  // 默认只回滚 RuntimeException 和 Error
public void doSomething() throws Exception {
    throw new Exception("checked exception");  // ❌ 不会回滚！
}

@Transactional(rollbackFor = Exception.class)  // ✅ 所有异常都回滚
```

---

## 4. JVM

### Q10: JVM 内存模型和 GC？

```java
// JVM 内存分区（JDK 8+）：
//
// 线程共享：
//   堆（Heap）：存放对象，GC 主战场
//     - 新生代（Young Gen）：Eden + Survivor0 + Survivor1 (8:1:1)
//     - 老年代（Old Gen）
//   元空间（Metaspace）：类的元数据（替代永久代），使用本地内存
//
// 线程私有：
//   程序计数器、虚拟机栈、本地方法栈

// GC 流程：
// 1. 新对象 → Eden 区
// 2. Eden 满了 → Minor GC，存活对象 → Survivor（年龄+1）
// 3. Survivor 中年龄到 15 → 晋升老年代
// 4. 老年代满了 → Full GC（STW，Stop The World）
//
// 常见 GC 算法：
//   - 标记-清除（Mark-Sweep）：碎片多
//   - 标记-整理（Mark-Compact）：慢但无碎片
//   - 复制（Copying）：快但浪费空间（新生代用这个）

// 常用 GC 收集器：
//   Serial：单线程（客户端用）
//   Parallel：吞吐量优先（JDK 8 默认）
//   CMS：低延迟（已被 G1 取代）
//   G1：JDK 9+ 默认，平衡吞吐量和延迟
//   ZGC：超低延迟 < 1ms（JDK 17 可用）
```

---

## 5. Web3 特有面试题

### Q11: 如何在 Java 中安全地管理私钥？

```java
// 分层管理：
// 1. 开发环境：环境变量（不要硬编码）
// 2. 测试环境：加密存数据库
// 3. 生产环境：KMS（AWS KMS / 阿里云 KMS）

// 绝对禁止：
// ❌ String privateKey = "0xabc123...";  // 硬编码
// ❌ git 提交包含私钥的配置文件
// ❌ 日志打印私钥

// 推荐做法：
@Value("${blockchain.private-key}")  // 从环境变量读
private String privateKey;

// 生产：使用 KMS 签名（私钥永不离开 KMS）
```

### Q12: 如何处理区块链 RPC 调用失败？

```java
// 多层容错策略：
public BigInteger getBalanceWithFailover(String address) {
    // 1. 主 RPC
    try {
        return queryRpc(PRIMARY_RPC, address);
    } catch (Exception e) {
        log.warn("主 RPC 失败，切换备用");
    }

    // 2. 备用 RPC
    try {
        return queryRpc(BACKUP_RPC, address);
    } catch (Exception e) {
        log.warn("备用 RPC 失败，尝试缓存");
    }

    // 3. 缓存兜底
    BigInteger cached = cacheService.get(address);
    if (cached != null) return cached;

    // 4. 彻底失败
    throw new BusinessException(500, "查询失败，请稍后重试");
}
```

---

## 📝 本课作业

1. 用自己的话说出 HashMap 的 put 流程
2. 写出线程池 7 个参数并解释执行流程
3. 解释 @Transactional 为什么同类调用会失效
4. 画 JVM 内存结构图

## 🎯 检查点

- [ ] 能讲清楚 HashMap 底层（数组+链表+红黑树）
- [ ] 能解释线程池执行流程
- [ ] 理解 Spring IoC/DI 和自动配置
- [ ] 知道 @Transactional 失效的几种场景
- [ ] 了解 JVM 内存分区和 GC 流程
- [ ] 能回答 Web3 特有的安全和容错问题

## ⏭️ 下一课

面试准备完了，最后完成毕业项目 → [第25-28课：毕业项目 - 完整 Web3 后端](./day25-28-final-project.md)
