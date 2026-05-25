# 常见问题解答（FAQ）

## 学习相关

### Q1: 我有 Vue 前端经验，学 Java 后端需要多久？

**A:** 根据你的情况：
- **Java 基础强化**：3-5 天（你有过 Java 经验，主要补 Stream/Lambda 和并发）
- **Spring Boot 开发**：1 周（Spring Boot 的分层思想和 Vue 组件化很像）
- **Web3 集成**：1 周（主要是熟悉 Web3j 等库）
- **实战项目**：1 周

**总计：4 周可以达到能独立开发的水平**

### Q2: Java 和 JavaScript/TypeScript 最大的区别是什么？

**A:** 主要区别：

| 特性 | JavaScript | Java |
|------|-----------|------|
| 类型系统 | 动态类型 | 静态强类型 |
| 编译方式 | JIT 即时编译 | 预编译成字节码 |
| 并发模型 | 单线程 + 事件循环 | 多线程 + 线程池 |
| 继承 | 原型链 | 类继承 + 接口 |
| 依赖管理 | npm / pnpm | Maven / Gradle |
| 运行时 | 浏览器 / Node.js | JVM |
| 注解/装饰器 | @Decorator（实验性） | @Annotation（原生） |

### Q3: 学完这个教程能找到 Web3 Java 后端的工作吗？

**A:** 可以，但需要：
1. **完成毕业项目**（SkillsBay 或类似项目）
2. **刷 LeetCode**（Java 版本，50-100 题）
3. **准备面试题**（第24课的内容）
4. **有 GitHub 项目展示**
5. **结合你的前端和 Web3 经验**（这是你的核心优势：全栈 + Web3）

### Q4: Java 和 Python 在 Web3 开发上有什么区别？

**A:**

| 特性 | Python | Java |
|------|--------|------|
| Web3 库 | web3.py | Web3j |
| Web 框架 | Django / FastAPI | Spring Boot |
| 性能 | 较慢 | 快（JIT 编译） |
| 类型安全 | 弱（类型注解可选） | 强（编译时检查） |
| 生态成熟度 | Web3 工具更多 | 企业级更成熟 |
| 学习曲线 | 平缓 | 较陡峭 |
| 适合场景 | 脚本/数据分析 | 企业级后端服务 |

**建议**：两者都会更好，Web3 脚本用 Python，后端服务用 Java。

## 技术问题

### Q5: JDK 版本怎么选？

**A:** 建议 JDK 17（LTS 长期支持版本）：
- JDK 17 是当前最广泛使用的 LTS 版本
- Spring Boot 3.x 要求 JDK 17+
- 性能比 JDK 8 有明显提升
- 支持现代 Java 特性（Record、Sealed Class、Pattern Matching）

### Q6: IntelliJ IDEA vs VS Code，用哪个？

**A:**
- **IntelliJ IDEA Community（免费版）**：强烈推荐，Java 开发的事实标准
- **VS Code + Extension Pack for Java**：轻量，前端开发者可能更熟悉
- **Spring Tools 4（基于 Eclipse）**：也免费，Spring 官方支持

**建议用 IDEA Community**，对 Spring Boot 的支持远超 VS Code。

### Q7: Maven 还是 Gradle？

**A:**
- **Maven**：更广泛使用，文档更全，推荐新手使用
- **Gradle**：更灵活，构建更快（Android 项目用得多）

**本教程使用 Maven**。原因：生态更大，遇到问题更容易搜到答案。

### Q8: MyBatis-Plus 和 JPA 选哪个？

**A:**

| 特性 | MyBatis-Plus | JPA / Hibernate |
|------|-------------|-----------------|
| 学习难度 | ⭐⭐ | ⭐⭐⭐ |
| SQL 控制力 | 强（手写 SQL） | 弱（自动生成） |
| 复杂查询 | 灵活 | 较复杂 |
| 国内流行度 | 非常高 | 中等 |
| 自动 CRUD | ✅ | ✅ |

**本教程使用 MyBatis-Plus**。原因：国内企业用得最多，SQL 控制力强，适合 Web3 复杂查询场景。

### Q9: 什么时候用 synchronized，什么时候用 ReentrantLock？

**A:**

```java
// synchronized：简单场景，不需要超时/中断
public synchronized void increment() {
    count++;
}

// ReentrantLock：需要 tryLock、超时、公平锁
private final ReentrantLock lock = new ReentrantLock();

public void increment() {
    if (lock.tryLock(1, TimeUnit.SECONDS)) {
        try {
            count++;
        } finally {
            lock.unlock();
        }
    }
}
```

**简单规则**：能用 synchronized 就用 synchronized，需要高级特性时才用 ReentrantLock。

### Q10: @Transactional 失效的场景有哪些？

**A:** 常见失效场景：
1. **同类方法调用**（不经过代理）
2. **方法非 public**
3. **异常被 catch 吞掉**
4. **数据库引擎不支持事务**（MyISAM）
5. **rollbackFor 设置不正确**

```java
// ❌ 错误：同类调用不经过代理
public void methodA() {
    this.methodB();  // @Transactional 不生效
}

@Transactional
public void methodB() { }

// ✅ 正确：通过代理调用
@Service
public class ServiceA {
    @Autowired
    private ServiceB serviceB;  // 注入的是代理对象

    public void methodA() {
        serviceB.methodB();  // @Transactional 生效
    }
}
```

### Q11: 如何在 Spring Boot 中管理私钥？

**A:** 私钥绝对不能硬编码在代码里！

```yaml
# application.yml
blockchain:
  ethereum:
    private-key: ${ETH_PRIVATE_KEY}  # 从环境变量读取
```

更大的项目可以用：
- **Jasypt** 加密配置文件中的敏感字段
- **HashiCorp Vault** 集中式密钥管理
- **AWS KMS / 阿里云 KMS** 云密钥管理

### Q12: 如何选择合适的线程池大小？

**A:**

```java
// CPU 密集型：核心数 + 1
int cpuCores = Runtime.getRuntime().availableProcessors();
ExecutorService cpuPool = Executors.newFixedThreadPool(cpuCores + 1);

// IO 密集型（Web3 调用多是 IO 密集型）：核心数 * 2
ExecutorService ioPool = Executors.newFixedThreadPool(cpuCores * 2);

// 推荐：使用 ThreadPoolExecutor 显式指定参数
new ThreadPoolExecutor(
    cpuCores,
    cpuCores * 2,
    60L, TimeUnit.SECONDS,
    new LinkedBlockingQueue<>(1000),
    new ThreadPoolExecutor.CallerRunsPolicy()  // 拒绝策略
);
```

## 学习进阶

### Q13: 学完这个教程后，下一步学什么？

**A:** 进阶路线：
1. **微服务**：Spring Cloud Alibaba（Nacos、Sentinel、Seata）
2. **性能优化**：JVM 调优、SQL 优化、缓存策略
3. **中间件**：深入 Redis、RocketMQ、Elasticsearch
4. **区块链深入**：智能合约开发（Solidity）、MEV、Layer2
5. **架构**：DDD 领域驱动设计、CQRS、事件驱动

### Q14: 有推荐的练手项目吗？

**A:** 按难度递增：
1. ⭐ **SkillsBay API**（本教程配套）
2. ⭐⭐ **Gas 价格监控 + 预警通知**
3. ⭐⭐⭐ **多链 NFT 聚合查询平台**
4. ⭐⭐⭐⭐ **链上数据分析仪表盘**
5. ⭐⭐⭐⭐⭐ **DeFi 策略回测平台**
