# HashKey 45分钟视频面试高频题 — 延伸版（进阶 + 冷门 + 行为题）Java版

> **定位**：第一部分已覆盖核心高频题，本文档补充**追问深挖 + 冷门但可能考的题 + 行为面试题**
> **使用建议**：先背熟第一部分，本文档作为加分储备，能答上 2-3 个延伸题会非常亮眼

---

## 一、Java 进阶深挖（面试官追问"还有呢？"时的回答）

### Q-EX1: CompletableFuture 在 Web3 项目中的使用场景有哪些？

**🗣️ 口述话术**：
> "CompletableFuture 在 Web3 后端有四个核心场景。一是并发查询——多链余额查询、多 DEX 报价聚合，用 allOf 等所有结果；二是超时控制——链上 RPC 调用不能无限等待，用 orTimeout 设 3 秒上限；三是异步回调——交易发送后异步等收据，用 thenApply / thenAccept 处理结果，不阻塞主线程；四是非阻塞降级——exceptionally 兜底，一个 RPC 挂了自动切备用。记住四个原则：用自定义线程池不要用默认的 ForkJoinPool、链式调用不要嵌套、异常处理必须兜底、join 要谨慎。"

**标准答案**：

```java
// 场景1：多链并发查询 + 超时控制
public MultiChainBalances queryAllChains(String address) {
    // 以太坊查询
    CompletableFuture<BigInteger> ethFuture = CompletableFuture
        .supplyAsync(() -> ethereumService.getBalance(address), executor)
        .orTimeout(3, TimeUnit.SECONDS)
        .exceptionally(ex -> {
            log.warn("ETH 查询失败: {}", ex.getMessage());
            return BigInteger.ZERO;
        });

    // TON 查询
    CompletableFuture<BigInteger> tonFuture = CompletableFuture
        .supplyAsync(() -> tonService.getBalance(address), executor)
        .orTimeout(3, TimeUnit.SECONDS)
        .exceptionally(ex -> BigInteger.ZERO);

    // BSC 查询
    CompletableFuture<BigInteger> bscFuture = CompletableFuture
        .supplyAsync(() -> bscService.getBalance(address), executor)
        .orTimeout(3, TimeUnit.SECONDS)
        .exceptionally(ex -> BigInteger.ZERO);

    // 等待全部完成
    CompletableFuture.allOf(ethFuture, tonFuture, bscFuture).join();

    return new MultiChainBalances(ethFuture.join(), tonFuture.join(), bscFuture.join());
}

// 场景2：异步交易追踪（不阻塞请求线程）
public void sendAndTrack(Transaction tx) {
    CompletableFuture
        .supplyAsync(() -> web3j.ethSendRawTransaction(tx.getSignedHex()).send())
        .thenApply(EthSendTransaction::getTransactionHash)
        .thenAccept(hash -> {
            log.info("交易已发送: {}", hash);
            // 异步等待确认
            waitForConfirmationAsync(hash);
        })
        .exceptionally(ex -> {
            log.error("交易发送失败", ex);
            return null;
        });
}

// 场景3：多个数据源组合（商品详情页：基本信息 + 链上数据 + 价格）
public ProductDetail getProductDetail(Long productId) {
    CompletableFuture<Product> productFuture = CompletableFuture
        .supplyAsync(() -> productMapper.selectById(productId));

    CompletableFuture<BigInteger> priceFuture = CompletableFuture
        .supplyAsync(() -> oracleService.getPrice("ETH"));

    CompletableFuture<Boolean> onChainFuture = CompletableFuture
        .supplyAsync(() -> verifyOnChain(productId));

    // 组合结果
    return CompletableFuture.allOf(productFuture, priceFuture, onChainFuture)
        .thenApply(v -> {
            Product product = productFuture.join();
            product.setPrice(priceFuture.join());
            product.setOnChainVerified(onChainFuture.join());
            return product;
        })
        .join();
}
```

---

### Q-EX2: Java 的 ConcurrentHashMap 有哪些容易踩的坑？

**🗣️ 口述话术**：
> "ConcurrentHashMap 五个常见坑。第一，它的复合操作不是原子的——putIfAbsent 是原子的，但 get + put 两步之间可能被其他线程插入；第二，size() 返回值是估算值不是精确值，因为分片统计有并发开销；第三，迭代器是弱一致性——遍历时如果有并发修改可能看到重复或漏掉元素；第四，key 和 value 都不能为 null，和 HashMap 不一样；第五，computeIfAbsent 里递归调用自己会导致死锁。总结一句——复合操作要用 compute/merge 这些原子方法，不要自己 get + put。"

**标准答案**：

```java
// 坑1：复合操作不是原子的
ConcurrentHashMap<String, BigInteger> balances = new ConcurrentHashMap<>();

// ❌ 错误：get + put 两步间可能被其他线程修改
BigInteger old = balances.get("0xAAA...");
if (old == null) {
    balances.put("0xAAA...", BigInteger.ZERO);  // 可能覆盖其他线程刚 put 的值
}

// ✅ 正确：用原子方法
balances.putIfAbsent("0xAAA...", BigInteger.ZERO);

// 或 computeIfAbsent（不存在时计算后放入，整个过程原子）
BigInteger bal = balances.computeIfAbsent("0xAAA...",
    addr -> ethereumService.getBalance(addr));

// 坑2：key 和 value 不能为 null
balances.put("0xBBB...", null);  // ❌ NullPointerException

// 坑3：迭代器是弱一致性
for (Map.Entry<String, BigInteger> entry : balances.entrySet()) {
    // 遍历过程中其他线程可能删除了这个元素
    // 但迭代器不会抛 ConcurrentModificationException
}

// 坑4：computeIfAbsent 递归死锁
balances.computeIfAbsent("key1", k -> {
    return balances.computeIfAbsent("key2", k2 -> {  // ❌ 死锁！
        return BigInteger.TEN;
    });
});
```

---

### Q-EX3: synchronized vs ReentrantLock vs StampedLock 什么时候用哪个？

**🗣️ 口述话术**：
> "三种锁各司其职。synchronized 最通用，语法简单，JVM 层面做了大量优化——偏向锁、轻量锁、锁粗化，大多数场景够用了。ReentrantLock 需要 tryLock 超时、可中断、公平锁等高级特性时用。StampedLock 是 Java 8 新增的，适合读多写少的场景——乐观读模式下读操作不加锁，性能比 ReentrantReadWriteLock 更好，但不可重入且使用更复杂。大多数情况下 synchronized 够用，需要超时或公平锁时用 ReentrantLock。"

```java
// 决策树：
// 读写均衡 / 简单场景       → synchronized
// 需要 tryLock/timeout/公平  → ReentrantLock
// 读多写少 + 高并发          → StampedLock

// 1. synchronized — 最通用
public synchronized void increment() { count++; }

// 2. ReentrantLock — 需要超时
private final ReentrantLock lock = new ReentrantLock();
public void transfer() {
    if (lock.tryLock(1, TimeUnit.SECONDS)) {
        try { /* 转账 */ }
        finally { lock.unlock(); }
    }
}

// 3. StampedLock — 读多写少
private final StampedLock stampedLock = new StampedLock();
public BigDecimal readBalance() {
    long stamp = stampedLock.tryOptimisticRead();  // 乐观读，无锁
    BigDecimal balance = this.balance;
    if (!stampedLock.validate(stamp)) {  // 验证是否被写操作修改过
        stamp = stampedLock.readLock();  // 降级为悲观读
        try { balance = this.balance; }
        finally { stampedLock.unlockRead(stamp); }
    }
    return balance;
}
```

---

### Q-EX4: 如何实现一个高效的本地缓存？（加分题）

**🗣️ 口述话术**：
> "用 ConcurrentHashMap 做底层存储，ScheduledExecutorService 做定时清理过期数据。核心思路是每个缓存条目存一个过期时间戳，读取时检查是否过期，写入时顺便触发一次清理。如果要更高级的——LRU 淘汰就用 LinkedHashMap 的 accessOrder 模式重写 removeEldestEntry，或者直接上 Caffeine（Spring Boot 默认缓存库），它是目前 Java 最快的本地缓存，结合了 LRU 和 LFU。"

```java
// 简易本地缓存
public class LocalCache<K, V> {
    private final ConcurrentHashMap<K, CacheEntry<V>> cache = new ConcurrentHashMap<>();

    public V get(K key) {
        CacheEntry<V> entry = cache.get(key);
        if (entry == null) return null;
        if (entry.isExpired()) {
            cache.remove(key);
            return null;
        }
        return entry.value;
    }

    public void put(K key, V value, long ttl, TimeUnit unit) {
        cache.put(key, new CacheEntry<>(value, System.currentTimeMillis() + unit.toMillis(ttl)));
    }

    private record CacheEntry<V>(V value, long expireAt) {
        boolean isExpired() { return System.currentTimeMillis() > expireAt; }
    }

    // 定时清理过期数据
    @Scheduled(fixedDelay = 60000)
    public void cleanExpired() {
        cache.entrySet().removeIf(e -> e.getValue().isExpired());
    }
}
```

---

## 二、React 进阶深挖

### Q-EX5: React 18 的并发特性（Concurrent Features）你了解多少？

**🗣️ 口述话术**：
> "React 18 的核心突破是渲染可以被中断了。useTransition 标记低优先级更新，高优先级任务不会被低优先级卡住；useDeferredValue 允许组件先用旧值渲染，空闲后再更新；Suspense 独立加载不同区块。对 Web3 来说特别有用——钱包状态用高优先级保持响应，历史交易列表用低优先级慢慢加载。"

```typescript
// useTransition — 搜索输入不受结果列表加载影响
function SearchPage() {
  const [query, setQuery] = useState('')
  const [isPending, startTransition] = useTransition()

  const handleChange = (e) => {
    setQuery(e.target.value)  // 输入框立即更新（高优先级）
    startTransition(() => {
      setSearchResults(fetchResults(e.target.value))  // 结果延迟（低优先级）
    })
  }

  return (
    <>
      <input value={query} onChange={handleChange} />
      {isPending && <Spinner />}
      <SearchResults />
    </>
  )
}
```

---

### Q-EX6: React 中的闭包陷阱（Stale Closure）怎么解决？

**🗣️ 口述话术**：
> "闭包陷阱的本质是——useEffect 的回调在创建时捕获了当时的 state 值。三种解法：最简单的，setState 用函数式更新 prev => prev + 1；第二种，把最新值存到 useRef 里；第三种，正确填写依赖数组。Web3 里最典型的是——钱包地址变了但旧的 effect 还在用老地址查 RPC。"

```typescript
// ✅ 方案1：函数式更新
useEffect(() => {
  const timer = setInterval(() => {
    setCount(prev => prev + 1)  // 不依赖外部 count
  }, 1000)
  return () => clearInterval(timer)
}, [])

// ✅ 方案2：useRef 保存最新值
const countRef = useRef(count)
countRef.current = count  // 始终保持最新
useEffect(() => {
  const timer = setInterval(() => {
    setCount(countRef.current + 1)
  }, 1000)
  return () => clearInterval(timer)
}, [])
```

---

### Q-EX7: React 高阶组件（HOC）vs Render Props vs 自定义 Hook？

**🗣️ 口述话术**：
> "现代 React 里，自定义 Hook 是首选——最干净。HOC 适合给组件增强能力。Render Props 基本被 Hook 取代了。优先级：Hook > HOC > Render Props。"

```typescript
// 1. HOC — 包装组件
function withWallet(Component) {
  return function WalletWrapper(props) {
    const { address, isConnected } = useAccount()
    if (!isConnected) return <ConnectWallet />
    return <Component {...props} address={address} />
  }
}

// 2. 自定义 Hook — 首选
function useWalletRequired() {
  const { address, isConnected } = useAccount()
  if (!isConnected) throw new Error('请先连接钱包')
  return { address }
}
```

---

## 三、数据库 + 性能优化深挖

### Q-EX8: 交易所数据库如何设计索引？查询很慢怎么办？

**🗣️ 口述话术**：
> "交易所最核心的三张表——订单表在 (user_id, status) 和 (symbol, created_at) 上建联合索引；交易记录表给 from_address、to_address 和 hash 分别建索引；钱包表 user_id + chain 联合索引。排查慢查询：先 EXPLAIN 看执行计划，检查 type 是不是 ALL，避免 WHERE 里对列套函数导致索引失效，热点数据用 Redis 缓存。"

```sql
-- 交易所核心索引设计
-- 订单表
CREATE INDEX idx_orders_user_status ON tb_order(user_id, status);
CREATE INDEX idx_orders_symbol_created ON tb_order(symbol, created_at DESC);

-- 交易记录表
CREATE INDEX idx_tx_from ON tb_transaction(from_address);
CREATE INDEX idx_tx_to ON tb_transaction(to_address);
CREATE UNIQUE INDEX idx_tx_hash ON tb_transaction(tx_hash);

-- 钱包表
CREATE INDEX idx_wallets_user_chain ON tb_wallet(user_id, chain);
```

```java
// 慢查询排查
// ❌ 避免 SELECT *（只查需要的字段）
userMapper.selectList(
    new LambdaQueryWrapper<User>()
        .select(User::getId, User::getAddress, User::getUsername)
        .eq(User::getStatus, "active")
);

// ❌ 避免在 WHERE 中对列做函数操作（索引失效）
// wrapper.apply("DATE(created_at) = '2024-01-01'")  // 索引失效！
// ✅ 正确
wrapper.ge(User::getCreatedAt, LocalDate.of(2024, 1, 1).atStartOfDay())
      .lt(User::getCreatedAt, LocalDate.of(2024, 1, 2).atStartOfDay());

// Redis 缓存热点数据
// - 用户余额缓存 60 秒
// - 市场行情缓存 5 秒
// - Gas 价格缓存 15 秒
```

---

### Q-EX9: 如何用 Redis 实现分布式锁？有什么坑？

**🗣️ 口述话术**：
> "用 Redis 的 SETNX 做加锁——SET key value NX EX ttl，原子操作不分裂。解锁用 Lua 脚本先 GET 比较 value 再 DEL。三个坑：必须设 TTL 防止死锁；解锁前验证 value 防止删错；主从架构下主节点宕机锁没同步导致脑裂——用 Redlock 解决。"

```java
// 分布式锁
@Component
@RequiredArgsConstructor
public class RedisLock {

    private final StringRedisTemplate redisTemplate;

    public boolean tryLock(String key, String value, long ttl, TimeUnit unit) {
        return Boolean.TRUE.equals(
            redisTemplate.opsForValue()
                .setIfAbsent(key, value, ttl, unit)  // SET key value NX EX ttl
        );
    }

    public void unlock(String key, String value) {
        // Lua 脚本保证原子性（检查和删除一步完成）
        String script = """
            if redis.call('GET', KEYS[1]) == ARGV[1] then
                return redis.call('DEL', KEYS[1])
            else
                return 0
            end
            """;
        redisTemplate.execute(
            new DefaultRedisScript<>(script, Long.class),
            List.of(key), value
        );
    }
}
```

**三个坑**：
1. **死锁**：锁必须设 TTL
2. **误删**：锁过期后被别人获取，你删了别人的锁 → 用唯一 value + Lua 验证
3. **主从延迟**：主宕机锁未同步 → 用 Redlock（多独立节点）

---

### Q-EX10: Web3 项目如何做 API 限流？

**🗣️ 口述话术**：
> "轻量级用 Guava RateLimiter 令牌桶，给每个用户维护一个限流器，超过返回 429。对精度要求高的比如提现接口，用 Redis 滑动窗口——ZSET 存请求时间戳，Lua 脚本保证原子性。"

```java
// 方案1：Guava 令牌桶（轻量级）
@Component
public class RateLimitInterceptor implements HandlerInterceptor {

    private final ConcurrentHashMap<String, RateLimiter> limiters = new ConcurrentHashMap<>();

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                             Object handler) throws Exception {
        String userId = SecurityContextHolder.getContext().getAuthentication().getName();
        RateLimiter limiter = limiters.computeIfAbsent(userId,
            k -> RateLimiter.create(10.0));  // 每秒 10 个

        if (!limiter.tryAcquire()) {
            response.setStatus(429);
            response.getWriter().write("{\"code\":429,\"message\":\"请求过于频繁\"}");
            return false;
        }
        return true;
    }
}

// 方案2：Redis 滑动窗口（精确控制）
public boolean slidingWindowLimit(String userId, int limit, long windowSeconds) {
    String key = "rate:" + userId;
    long now = System.currentTimeMillis();
    long windowStart = now - windowSeconds * 1000;

    String script = """
        redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[1])
        local count = redis.call('ZCARD', KEYS[1])
        if count < tonumber(ARGV[3]) then
            redis.call('ZADD', KEYS[1], ARGV[2], ARGV[2])
            redis.call('EXPIRE', KEYS[1], ARGV[4])
            return 1
        end
        return 0
        """;

    Long result = redisTemplate.execute(new DefaultRedisScript<>(script, Long.class),
        List.of(key),
        String.valueOf(windowStart), String.valueOf(now),
        String.valueOf(limit), String.valueOf(windowSeconds + 1));

    return Long.valueOf(1).equals(result);
}
```

---

## 四、Web3 进阶深挖

### Q-EX11: EIP-1559 的 Gas 机制是什么样的？

**🗣️ 口述话术**：
> "EIP-1559 把 Gas 费拆成两部分——BaseFee 是网络自动计算的，会根据区块利用率动态调整，这部分会被销毁造成通缩；PriorityFee 是给矿工的小费，用户自己设，越高越快被打包。前端处理时从最新区块读取 BaseFee，上浮 12.5% 作为安全值，给三档选择——慢速 0.5、普通 1.5、快速 3 Gwei。Gas Limit 用 estimateGas + 上浮 20%。"

```
旧模型：Gas Price = 矿工报价（用户猜）
新模型：Gas Fee = (BaseFee + PriorityFee) × GasUsed
  - BaseFee：网络自动计算，会被销毁（通缩机制）
  - PriorityFee：给矿工的小费（加速交易）
```

### Q-EX12: MEV（矿工可提取价值）是什么？如何防护？

**🗣️ 口述话术**：
> "MEV 就是矿工或验证者利用排序交易的权力来获利。最常见的是三明治攻击——看到你在 DEX 上大单买入，抢在你前面买入推高价格，等你成交后再卖出赚差价。防护手段：前端必须设滑点保护；大额交易走 Flashbots 私有交易池；价格预言机用 TWAP 时间加权平均价而不是即时现货价。"

**攻击类型**：
- 三明治攻击（Sandwich）——当你买入时前后夹击
- 抢跑（Frontrunning）——复制你的交易用更高 Gas 抢先
- 清算抢跑——抢先清算赚奖金

**防护清单**：
- 滑点保护（最小输出量 ≥ 预期的 99.5%）
- Flashbots 私有交易池（绕过公开内存池）
- TWAP 时间加权平均价格
- 链下限价单（通过 Gelato / Keep3r）

### Q-EX13: 多签钱包（Gnosis Safe）的原理是什么？

**🗣️ 口述话术**：
> "多签就是 m-of-n——n 个所有者中至少 m 人同意才能执行交易。流程是：任意 owner 提交交易，其他 owner 用 EIP-712 标准做链下签名确认，签够阈值后上链执行。核心是节省 Gas——签名在链下完成，只在执行时花一次 Gas。HashKey 这种持牌交易所，资产管理大概率用多签方案。"

---

## 五、行为面试题（Behavioral）

### Q-B1: 你和后端/合约开发有分歧时怎么处理？

**🗣️ 口述话术**（STAR）：
> **S**：DApp 项目中合约接口返回复杂嵌套数组，前端解析困难。
> **T**：需要找到既方便前端展示、又不增加合约 Gas 的方案。
> **A**：主动画前端数据流图解释问题，同时了解合约侧 Gas 限制。折中方案：合约多暴露一个扁平化视图函数。
> **R**：前端代码量减少 40%，合约同事也觉得对第三方集成有帮助。

### Q-B2: 为什么从 Vue 转 Java 后端？

**🗣️ 口述话术**：
> "我是结果导向选技术栈的。做前端 6 年，Vue 非常熟了，但一直想补齐后端能力做真正的全栈。之前学过 Python Django 对后端分层有了概念，后来发现 Web3 后端需要高性能、强类型、企业级生态，Java Spring Boot 在这个领域非常成熟。结合我的 Vue 前端经验，做全栈 Web3 开发的竞争力更强。HashKey 的技术栈正好符合我的方向。"

### Q-B3: 你怎么保持技术学习？

**🗣️ 口述话术**：
> "三个习惯：每天写代码不只看——学完 CompletableFuture 就用它写多链余额并发查询；研究优秀开源项目——最近在看 Uniswap V4 的 Hook 机制和 Spring Boot 源码；用输出倒逼输入——我把学 Java 的过程整理成了一套教程放在 GitHub 上。目前在深入 Layer2 技术差异和 Spring Cloud 微服务。"

### Q-B4: 如果线上出了生产事故，你怎么处理？

**🗣️ 口述话术**（5步法）：
> "第一步止损——确认影响范围，必要时用 Feature Flag 关掉相关功能。第二步定位——通过 traceId 串起日志，在 staging 复现确认根因。第三步修复——staging 验证 → 灰度发布 → 监控指标。第四步复盘——写 Postmortem，重点查为什么测试没发现、监控为什么没预警。第五步改进——补测试用例、加告警规则。资产显示这类问题，第一时间同步客服准备好用户沟通口径。"

---

## 六、快速记忆补充卡片

### Java 并发口诀
```
ThreadPoolExecutor 七参数：
coreSize → maxSize → keepAlive → unit → queue → factory → rejectHandler
执行流程：先核心 → 再入队 → 扩最大 → 拒策略
拒绝四策略：Abort抛异常 CallerRuns自己跑 Discard静默丢 DiscardOldest丢最老
```

### React 性能优化口诀
```
列表不卡 → react-window / virtuoso
组件不重算 → React.memo + useMemo
回调不重建 → useCallback
大组件按需 → lazy + Suspense
紧急/不紧急分开 → useTransition / useDeferredValue
```

### 安全防御口诀
```
地址校验 → EIP-55 校验和
交易防重 → Nonce + Hash 去重
签名安全 → 模拟执行 + 二次确认
RPC 可靠 → 多节点 + 随机选取
合约交互 → 滑点保护 + Gas Limit 上限
```

### 数据库索引口诀
```
WHERE 条件列 → 建索引
ORDER BY 列 → 建索引
联合索引 → 最左匹配原则
JOIN 列 → 建索引
经常更新的列 → 慎建索引
区分度低的列 → 不建索引
```

---

## 七、面试话术模版（遇到不会的题）

### 策略1：关联已知知识
> "这个我目前还没有在项目里直接用过，但根据我对 XX 的了解，核心思路应该是..."

### 策略2：承认但展示学习能力
> "说实话这块我经验不多，但我可以说说我的理解，如果有偏差请您纠正——"

### 策略3：反客为主
> "这个问题涉及挺深的。在实际业务中，我可能更关注的是 XX 场景下的实际效果，您在实际项目中遇到过什么坑吗？"

---

**记住**：HashKey 面试看重的是**解决实际问题的能力**，不是背答案。把每个问题都用 Web3 场景举例，你就赢了。
