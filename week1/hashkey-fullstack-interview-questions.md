# HashKey 45分钟视频面试高频题 — Java 版（含标准答案 + 代码示例）

> **适用场景**：HashKey 全栈工程师 45 分钟视频面试
> **面试特点**：实战导向 + 安全合规 + Web3 场景题 + 系统设计
> **难度**：中等偏难，看重项目细节和动手能力
> **个人定位**：6年 Vue 前端 + Python Django 经验 + Java 后端（本教程学习成果）

---

## 面试时间分配预估（45分钟）

| 阶段 | 时长 | 内容 |
|------|------|------|
| 自我介绍 | 2-3分钟 | 个人背景 + 技术栈 + 项目亮点 |
| 前端 React | 10-12分钟 | 状态管理、Hooks、性能优化、Web3 前端 |
| 后端 Java | 10-12分钟 | 并发、Spring Boot/MyBatis-Plus、JWT、异常处理 |
| Web3 综合 + 系统设计 | 10-12分钟 | 链交互、安全、订单系统设计 |
| 反问环节 | 3-5分钟 | 团队、技术栈、业务方向 |

---

## 一、自我介绍（2-3分钟，开场定调）

### 标准模板

```
面试官你好，我叫leaf，有6年前端开发经验，主要用 Vue3 全家桶
（Composition API + Pinia + Vite）做前端项目，近一年拓展到 Java 后端和 Web3 方向。

前端方面，我熟悉 Vue3 的响应式系统和组件化开发，做过多个中大型项目。
同时通过 CoderWhy 的 React 课程系统学习了 React Hooks、Redux Toolkit、
React Router，做过电商和后台管理项目，React 侧也能独立开发。

后端方面，我之前学过 Python Django，现在主攻 Java Spring Boot，
用 Spring Boot + MyBatis-Plus + Spring Security 搭建过 RESTful API 服务，
了解 JWT 认证、拦截器链、事务处理、Redis 缓存。

Web3 方面，我用 Web3j 调用过以太坊合约，了解钱包连接（Wagmi）、
交易签名、Gas 估算、多链适配，对杠杆交易系统有设计思路。

因为 HashKey 是持牌交易所，我也特别关注安全合规这块——地址校验、重放攻击防护、
nonce 管理、审计日志，这些在我的项目里都有实践。
```

### 关键技巧
- **第一句话定调**：让人知道你做过什么规模的项目
- **Vue→React 转化**：不要回避 Vue 经验，包装成"我理解前端框架的设计思想"
- **主动提安全**：HashKey 特别吃这套

---

## 二、前端 React 高频题（10-12分钟，HashKey 必问）

### Q1: 如何在大型 Web3 项目中管理钱包状态和多链状态？（最高频）

**🗣️ 口述话术**：
> "我用分层策略。钱包连接状态放 React Context，因为轻量且跨组件共享；全局业务配置比如多链信息和 Gas 价格用 Zustand，比 Redux 简洁且天然支持 selector 防重渲染；合约读写的链上数据用 RTK Query 做缓存和定时轮询，CoderWhy 电商项目里有详细讲过这套模式；组件内部的临时状态比如交易弹窗就用 useState。核心原则是——服务端状态和客户端状态分离管理。"

**回答框架**：分层状态管理

```
钱包连接状态 → Context（轻量、跨组件）
多链配置     → Redux Toolkit / Zustand（全局共享）
合约读写缓存 → React Query / RTK Query（服务端状态）
交易临时状态 → useState / useReducer（组件内部）
```

**标准答案**：

```typescript
// 1. 钱包连接层 — Context + Wagmi
// contexts/WalletContext.tsx
import { createContext, useContext, useCallback } from 'react'
import { useAccount, useConnect, useDisconnect, useChainId, useSwitchChain } from 'wagmi'

interface WalletContextType {
  address: string | undefined
  chainId: number | undefined
  isConnected: boolean
  connect: (connector: any) => Promise<void>
  disconnect: () => void
  switchChain: (chainId: number) => void
}

const WalletContext = createContext<WalletContextType>({} as WalletContextType)

export function WalletProvider({ children }: { children: React.ReactNode }) {
  const { address, isConnected } = useAccount()
  const { connectAsync } = useConnect()
  const { disconnect } = useDisconnect()
  const chainId = useChainId()
  const { switchChain } = useSwitchChain()

  const connect = useCallback(async (connector: any) => {
    await connectAsync({ connector })
  }, [connectAsync])

  return (
    <WalletContext.Provider value={{ address, chainId, isConnected, connect, disconnect, switchChain }}>
      {children}
    </WalletContext.Provider>
  )
}

export const useWallet = () => useContext(WalletContext)

// 2. 全局业务状态 — Zustand（轻量替代 Redux）
// stores/useAppStore.ts
import { create } from 'zustand'

interface ChainConfig {
  id: number
  name: string
  rpcUrl: string
  nativeCurrency: { symbol: string; decimals: number }
}

interface AppState {
  supportedChains: ChainConfig[]
  currentChain: ChainConfig | null
  gasPrice: Record<number, string>  // chainId → gasPrice
  setGasPrice: (chainId: number, price: string) => void
  switchChain: (chain: ChainConfig) => void
}

export const useAppStore = create<AppState>((set) => ({
  supportedChains: [
    { id: 1, name: 'Ethereum', rpcUrl: 'https://eth.llamarpc.com', nativeCurrency: { symbol: 'ETH', decimals: 18 } },
    { id: 56, name: 'BSC', rpcUrl: 'https://bsc-dataseed.binance.org', nativeCurrency: { symbol: 'BNB', decimals: 18 } },
  ],
  currentChain: null,
  gasPrice: {},
  setGasPrice: (chainId, price) => set((state) => ({ gasPrice: { ...state.gasPrice, [chainId]: price } })),
  switchChain: (chain) => set({ currentChain: chain }),
}))

// 3. 合约数据缓存 — RTK Query（CoderWhy 课程重点讲过）
// services/contractApi.ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react'

export const contractApi = createApi({
  reducerPath: 'contractApi',
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  endpoints: (builder) => ({
    getTokenBalance: builder.query<string, { address: string; token: string; chainId: number }>({
      query: ({ address, token, chainId }) => `/balance/${chainId}/${token}/${address}`,
      pollingInterval: 30_000,  // 每 30 秒自动刷新
    }),
  }),
})
```

**Vue 经验转化话术**：
> "我在 Vue 项目里用过 Pinia 做全局状态管理，React 这边我用 Redux Toolkit + RTK Query（CoderWhy 课程电商项目讲过），对于 Web3 场景，钱包连接用 Context 更轻量，多链配置用 Zustand 比 Redux 更简洁。"

---

### Q2: React 性能优化 — 如何优化 DApp 列表渲染和 Gas 估算页面？

**🗣️ 口述话术**：
> "我用四招。第一，React.memo 包裹纯展示组件，避免父组件更新时子组件跟着无意义重渲染；第二，useMemo 缓存 Gas 估算这类复杂计算结果，useCallback 稳定回调引用防止子组件 props 抖动；第三，交易列表这种几千条数据用 react-window 虚拟列表只渲染可视区域；第四，不同页面用 lazy + Suspense 做代码分割，首屏只加载当前路由的代码。"

**标准答案**：

```typescript
// 1. React.memo 浅比较 props
const TransactionRow = React.memo(function TransactionRow({ tx }: { tx: Transaction }) {
  return <div>{tx.hash}</div>
})

// 2. useMemo 缓存计算结果（Gas 计算可能涉及合约调用）
function GasEstimator() {
  const [amount, setAmount] = useState('')

  const estimatedGas = useMemo(() => {
    if (!amount) return null
    return calculateGas(amount)  // 复杂计算
  }, [amount])

  const handleEstimate = useCallback(async () => {
    const gas = await fetchGasEstimate(amount)
    return gas
  }, [amount])

  return <GasResult gas={estimatedGas} onReEstimate={handleEstimate} />
}

// 3. 虚拟列表 — 大交易列表
import { FixedSizeList as List } from 'react-window'

function TransactionList({ transactions }: { transactions: Transaction[] }) {
  const Row = ({ index, style }: { index: number; style: React.CSSProperties }) => (
    <div style={style}>
      <span>{transactions[index].hash}</span>
      <span>{transactions[index].amount} ETH</span>
    </div>
  )

  return (
    <List height={600} itemCount={transactions.length} itemSize={60} width="100%">
      {Row}
    </List>
  )
}

// 4. 代码分割 — 按路由懒加载
import { lazy, Suspense } from 'react'

const SwapPage = lazy(() => import('./pages/SwapPage'))
const PoolPage = lazy(() => import('./pages/PoolPage'))

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <Routes>
        <Route path="/swap" element={<SwapPage />} />
        <Route path="/pool" element={<PoolPage />} />
      </Routes>
    </Suspense>
  )
}
```

---

### Q3: useEffect 依赖数组原理？你封装过哪些自定义 Hook？

**🗣️ 口述话术**：
> "useEffect 的依赖数组本质是浅比较——React 在每次渲染后对比依赖数组里每个值是否变了，变了就重新执行 effect。空数组表示只执行一次。Web3 项目里我封装了三个核心 Hook：useWallet 封装 Wagmi 的钱包连接逻辑、useContractRead 处理合约读取的加载态和错误态、useTransaction 管理交易从 pending 到 confirmed 的完整状态流转。"

**自定义 Hook 封装（Web3 场景）**：

```typescript
// 1. useWallet — 钱包连接
function useWallet() {
  const { address, isConnected } = useAccount()
  const { connect, connectors } = useConnect()
  const { disconnect } = useDisconnect()

  const connectMetaMask = useCallback(async () => {
    const metamask = connectors.find(c => c.id === 'metaMask')
    if (metamask) await connect({ connector: metamask })
  }, [connectors, connect])

  return { address, isConnected, connectMetaMask, disconnect }
}

// 2. useContractRead — 合约读取
function useContractRead(address: string, abi: any, functionName: string, args?: any[]) {
  const [data, setData] = useState<any>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<Error | null>(null)

  const read = useCallback(async () => {
    setLoading(true)
    try {
      const result = await publicClient.readContract({ address, abi, functionName, args })
      setData(result)
      setError(null)
    } catch (e) {
      setError(e as Error)
    } finally {
      setLoading(false)
    }
  }, [address, abi, functionName, JSON.stringify(args)])

  useEffect(() => { read() }, [read])
  return { data, loading, error, refetch: read }
}

// 3. useTransaction — 交易状态管理
type TxStatus = 'idle' | 'pending' | 'confirming' | 'confirmed' | 'failed'

function useTransaction() {
  const [status, setStatus] = useState<TxStatus>('idle')
  const [hash, setHash] = useState<string | null>(null)
  const [error, setError] = useState<string | null>(null)

  const send = useCallback(async (tx: any) => {
    setStatus('pending')
    try {
      const hash = await walletClient.sendTransaction(tx)
      setHash(hash)
      setStatus('confirming')
      await publicClient.waitForTransactionReceipt({ hash })
      setStatus('confirmed')
    } catch (e: any) {
      setError(e.message)
      setStatus('failed')
    }
  }, [])

  return { status, hash, error, send }
}
```

---

### Q4: Wagmi vs 直接用 Ethers.js？什么时候用哪个？

**🗣️ 口述话术**：
> "我的选择策略很简单——标准 DApp 如 Swap 页面、资产仪表盘，直接用 Wagmi；但涉及复杂交易构造比如杠杆合约交互、精确 nonce 管理的时候，用 Viem 直接写底层逻辑。实践上通常是混合方案——Wagmi 管钱包连接和链上读，Viem 管交易发送。"

| 对比维度 | Wagmi | Ethers.js 裸用 |
|----------|-------|----------------|
| 钱包连接 | 一行代码搞定（useConnect） | 需手动处理 MetaMask API |
| React 集成 | Hooks 方式，自动响应式 | 需手动 useEffect + useState |
| 缓存和重取 | 内置（基于 TanStack Query） | 需自己实现 |
| 学习曲线 | 低 | 中 |
| 灵活度 | 一般 | 高 |

---

## 三、后端 Java 高频题（10-12分钟）

### Q5: Java 线程池 vs Go Goroutine？为什么 Java 也适合高并发交易系统？

**🗣️ 口述话术**：
> "Java 线程池的核心优势是细粒度控制和成熟生态。ThreadPoolExecutor 七个参数可以精确调优——核心线程数、最大线程数、队列容量、拒绝策略，配合 CompletableFuture 做异步编排，写出来的并发代码清晰可控。对比 Go 的 Goroutine，Java 线程更重但管理更精细——你可以精确控制同时有多少个 RPC 调用在跑，而不是无限制地 go 出去。交易所场景下，用线程池 + 有界队列 + CallerRunsPolicy，保证系统不会被突发流量打崩。再加上 JVM 的 JIT 编译，热点代码越跑越快。"

**标准答案**：

| 特性 | Java 线程池 | Go Goroutine |
|------|-----------|-------------|
| 内存占用 | ~1MB（线程栈） | ~2KB（动态增长） |
| 调度 | OS 内核态（有开销） | Go 运行时（用户态，快） |
| 可创建数量 | 数千 | 百万级 |
| 控制粒度 | 精细（7参数 + 4拒绝策略） | 较粗（semaphore 限流） |
| 异步编排 | CompletableFuture（链式） | Channel + select |
| 生态成熟度 | 极高（Spring 全家桶） | 较高 |

**实战示例**：

```java
// Java 并发查询 100 个地址的代币余额
@Service
public class BalanceQueryService {

    // 专门用于 Web3 查询的线程池
    private final ExecutorService executor = new ThreadPoolExecutor(
        10,                                    // 核心线程
        20,                                    // 最大线程
        60L, TimeUnit.SECONDS,
        new LinkedBlockingQueue<>(200),         // 有界队列
        new ThreadPoolExecutor.CallerRunsPolicy() // 拒绝策略：让调用者执行
    );

    public Map<String, BigInteger> queryBalancesConcurrent(List<String> addresses) {
        Map<String, BigInteger> result = new ConcurrentHashMap<>();
        List<CompletableFuture<Void>> futures = new ArrayList<>();

        for (String addr : addresses) {
            CompletableFuture<Void> future = CompletableFuture.runAsync(() -> {
                BigInteger balance = queryTokenBalance(addr);
                result.put(addr, balance);
            }, executor);  // 使用自定义线程池
            futures.add(future);
        }

        // 等待所有完成
        CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
        return result;
    }
}
```

**话术关键点**：
> "Go 的 Goroutine 非常轻量但不易精细控制；Java 线程池虽然线程更重，但通过精确的参数调优和有界队列可以实现更可控的并发。交易系统最关键的不是跑得多快，而是不能被突发流量打崩——这一点 Java 的 ThreadPoolExecutor 更靠谱。"

---

### Q6: Spring Boot 如何做 JWT 认证 + 拦截器？对比你之前学的 Python Django？

**🗣️ 口述话术**：
> "核心流程三步：登录时用 jjwt 库生成带地址和角色的 Token，设 24 小时过期，返回给客户端；然后写一个 OncePerRequestFilter 过滤器，从请求头的 Authorization 字段取出 Bearer Token，解析出 Claims，把用户地址存入 SecurityContextHolder，后续 Controller 通过 SecurityContextHolder.getContext().getAuthentication() 就能拿到；最后在 SecurityConfig 里配置——公开路由放行，其他要走 JWT 过滤器。对比 Django，思路完全一样——中间件取 Token、解析、注入请求对象、链式调用，只是 Spring Boot 配置更灵活但代码量多一些，Django 更开箱即用。"

**第一步：JWT 工具类**

```java
@Component
public class JwtTokenProvider {

    private final SecretKey key;
    private final long expirationMs;

    public JwtTokenProvider(
        @Value("${jwt.secret}") String secret,
        @Value("${jwt.expiration:3600000}") long expirationMs) {
        this.key = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
        this.expirationMs = expirationMs;
    }

    public String generateToken(String address) {
        Date now = new Date();
        return Jwts.builder()
            .subject(address)
            .issuedAt(now)
            .expiration(new Date(now.getTime() + expirationMs))
            .signWith(key)
            .compact();
    }

    public String getAddressFromToken(String token) {
        return Jwts.parser().verifyWith(key).build()
            .parseSignedClaims(token).getPayload().getSubject();
    }
}
```

**第二、三步：JWT 认证过滤器 + Security 配置**

```java
// JWT 过滤器
@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtTokenProvider jwtTokenProvider;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String token = extractToken(request);

        if (StringUtils.hasText(token) && jwtTokenProvider.validateToken(token)) {
            String address = jwtTokenProvider.getAddressFromToken(token);
            UsernamePasswordAuthenticationToken auth =
                new UsernamePasswordAuthenticationToken(address, null, Collections.emptyList());
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        filterChain.doFilter(request, response);
    }

    private String extractToken(HttpServletRequest request) {
        String bearer = request.getHeader("Authorization");
        if (StringUtils.hasText(bearer) && bearer.startsWith("Bearer ")) {
            return bearer.substring(7);
        }
        return null;
    }
}

// Security 配置 + 路由分组
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtFilter;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(AbstractHttpConfigurer::disable)
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**").permitAll()   // 公开
                .requestMatchers("/api/v1/public/**").permitAll()
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")  // 管理员
                .anyRequest().authenticated()                     // 其他要登录
            )
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }
}
```

**Python Django → Java Spring Boot 类比**：

| 概念 | Python Django | Java Spring Boot |
|------|--------------|-----------------|
| Web 框架 | Django REST Framework | Spring Boot Starter Web |
| 中间件 | `Middleware` 类 | Filter / Interceptor |
| 依赖注入 | 无需（动态语言） | @Autowired（IoC 容器） |
| ORM | Django ORM | MyBatis-Plus / JPA |
| 分层 | View → Serializer → Model | Controller → Service → Mapper |
| 异常处理 | `@api_view` + try-except | @RestControllerAdvice |
| 配置 | `settings.py` | `application.yml` + @ConfigurationProperties |

**补充两个加分点**：
- **双 token 方案**：access token（15分钟）+ refresh token（7天），access 过期后用 refresh 换新
- **退出登录**：JWT 无状态，用 Redis 维护 token 黑名单，退出时加入黑名单，过滤器校验时先查黑名单

---

### Q7: MyBatis-Plus 事务处理 + 复杂关联查询？

**🗣️ 口述话术**：
> "事务我用 @Transactional 注解，把扣款、加款、记录流水都包在一个方法里，任何一步抛异常就自动回滚。并发场景下用 SELECT ... FOR UPDATE 悲观锁，防止多个请求同时读到同一余额——MyBatis-Plus 的 LambdaQueryWrapper 里 .last("FOR UPDATE") 就行。关联查询用 MyBatis-Plus 的分页插件做分页，复杂嵌套查询写自定义 SQL 放在 XML 里，用 LEFT JOIN + 聚合函数一次查出，避免 N+1。"

**标准答案**：

```java
// 转账事务（保证原子性）
@Service
@RequiredArgsConstructor
public class TransferService {

    private final WalletMapper walletMapper;
    private final TransactionMapper transactionMapper;

    @Transactional(rollbackFor = Exception.class)  // 任何异常都回滚
    public void transfer(Long fromWalletId, Long toWalletId, BigDecimal amount) {
        // 1. 扣减发送方余额（悲观锁防并发）
        Wallet fromWallet = walletMapper.selectOne(
            new LambdaQueryWrapper<Wallet>()
                .eq(Wallet::getId, fromWalletId)
                .last("FOR UPDATE")  // SELECT ... FOR UPDATE
        );
        if (fromWallet.getBalance().compareTo(amount) < 0) {
            throw new BusinessException(400, "余额不足");
        }
        fromWallet.setBalance(fromWallet.getBalance().subtract(amount));
        walletMapper.updateById(fromWallet);

        // 2. 增加接收方余额
        Wallet toWallet = walletMapper.selectById(toWalletId);
        toWallet.setBalance(toWallet.getBalance().add(amount));
        walletMapper.updateById(toWallet);

        // 3. 记录交易
        Transaction record = new Transaction();
        record.setFromWalletId(fromWalletId);
        record.setToWalletId(toWalletId);
        record.setAmount(amount);
        record.setStatus("confirmed");
        transactionMapper.insert(record);
        // 如果任何一步抛异常，上面全部回滚
    }
}

// 复杂关联查询
public User getWithWalletsAndTransactions(Long userId) {
    // 简单关联用 MyBatis-Plus 分步查
    User user = userMapper.selectById(userId);

    // 钱包列表
    List<Wallet> wallets = walletMapper.selectList(
        new LambdaQueryWrapper<Wallet>()
            .eq(Wallet::getUserId, userId)
            .eq(Wallet::getChain, "ETH")
    );

    // 复杂嵌套查 SQL（写 XML）
    // SELECT u.*, w.*, t.*
    // FROM tb_user u
    // LEFT JOIN tb_wallet w ON u.id = w.user_id AND w.deleted = 0
    // LEFT JOIN tb_transaction t ON w.address = t.from_address
    //   AND t.status = 'confirmed' AND t.created_at > ?
    // WHERE u.id = ?

    return user;
}
```

**关键点**：
- `@Transactional(rollbackFor = Exception.class)` 任何异常都回滚
- 使用 `FOR UPDATE` 悲观锁防止并发读写问题
- 简单查询用 LambdaQueryWrapper，复杂查询写 SQL

---

### Q8: Java 异常处理 vs Go 错误处理？为什么 Java 也适合金融系统？

**🗣️ 口述话术**：
> "Java 的 checked exception 机制强制调用方处理已知异常，比 Go 的 error 返回值更早发现遗漏——编译期就能检查出来。金融系统最看重的是不丢异常、不错账。Spring Boot 的 @RestControllerAdvice 全局异常处理器保证所有异常都会被统一捕获和记录，而 Go 需要每个函数手动检查 error。我在项目里会自定义 BusinessException，带错误码和上下文信息，前端拿到错误码就能精确展示提示，后端日志完整追踪。另外 Java 的异常栈展开虽然比 Go 慢，但在金融系统里——准确性比性能重要。"

**标准答案**：

```java
// Java 自定义业务异常 + 全局处理
public class BusinessException extends RuntimeException {
    private final Integer code;
    private final String context;  // 额外上下文（用户ID、金额等）

    public BusinessException(Integer code, String message) {
        super(message);
        this.code = code;
        this.context = null;
    }

    public BusinessException(Integer code, String message, String context) {
        super(message);
        this.code = code;
        this.context = context;
    }

    public Integer getCode() { return code; }
    public String getContext() { return context; }
}

// 全局异常处理
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusiness(BusinessException e) {
        log.warn("业务异常 [{}]: {} | context={}", e.getCode(), e.getMessage(), e.getContext());
        return Result.error(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result<Void> handleValidation(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldErrors().stream()
            .map(FieldError::getDefaultMessage)
            .collect(Collectors.joining(", "));
        return Result.error(400, msg);
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public Result<Void> handleUnknown(Exception e) {
        log.error("系统异常", e);  // 审计关键
        return Result.error(500, "服务器内部错误");
    }
}

// 提现 - 逐层检查
public void withdraw(String userId, BigDecimal amount) {
    // KYC 检查
    if (!isKYCVerified(userId)) {
        throw new BusinessException(1001, "需要 KYC 认证",
            String.format("userId=%s, amount=%s", userId, amount));
    }
    // 余额检查
    BigDecimal balance = getBalance(userId);
    if (balance.compareTo(amount) < 0) {
        throw new BusinessException(1002,
            String.format("余额不足，当前: %s，需要: %s", balance, amount),
            String.format("userId=%s", userId));
    }
    // 限额检查
    BigDecimal dailyTotal = getDailyTotal(userId);
    if (dailyTotal.add(amount).compareTo(new BigDecimal("10000")) > 0) {
        throw new BusinessException(1003, "超过每日限额 $10,000");
    }
    // 执行
    executeWithdraw(userId, amount);
    log.info("提现成功 userId={} amount={}", userId, amount);
}
```

**为什么 Java 也适合金融系统？**
1. **编译期检查**：checked exception 强制处理已知错误
2. **全局异常兜底**：@RestControllerAdvice 保证不遗漏
3. **丰富的上下文**：异常可以携带业务信息（用户ID、金额）
4. **生态成熟**：Spring Security + 审计 + 事务管理开箱即用

---

## 四、Web3 综合 + 系统设计题（10-12分钟，重点加分）

### Q9: 如何设计一个安全的高频交易/杠杆交易订单系统？

**🗣️ 口述话术**：
> "核心链路是：API Gateway → 订单服务（校验 + 风控）→ 撮合引擎 → 结算服务，横向有风控服务和区块链交互层。下单前要过五关：杠杆倍率不能超过用户等级限制、保证金计算是否足够、KYC 是否已完成、订单价格和市价偏差不能超过 10% 防止闪崩、用户 nonce 递增防重放。持仓后，清算引擎定时扫描所有未平仓仓位，计算未实现盈亏，当净值低于维持保证金——通常是名义价值的 0.5%——就触发强平。关键数据用 Redis 做订单簿和价格缓存（毫秒级），MySQL 做持久化和审计。"

**整体架构**：
```
用户 → API Gateway → 订单服务 → 撮合引擎 → 结算服务
                   ↓           ↓
               风控服务    区块链交互层
                   ↓
              Redis（价格缓存 + 订单簿）
              MySQL（订单持久化 + 用户资产）
```

**核心代码结构**：

```java
// 订单模型
@Data
@TableName("tb_order")
public class Order {
    @TableId(type = IdType.ASSIGN_UUID)
    private String id;
    private String userId;
    private String symbol;      // "ETH/USDT"
    private String side;        // "buy" | "sell"
    private String type;        // "limit" | "market" | "stop_loss"
    private BigDecimal price;
    private BigDecimal quantity;
    private Integer leverage;   // 杠杆倍数 1-100
    private String status;      // "pending"→"open"→"partially_filled"→"filled"→"cancelled"
    private LocalDateTime createdAt;
}

// 1. 订单验证 + 风控
@Service
public class OrderService {

    public void validateAndCreate(Order order) {
        // 风控检查
        if (order.getLeverage() > getMaxLeverage(order.getUserId())) {
            throw new BusinessException(400, "杠杆倍率超过限额");
        }
        // 保证金检查
        BigDecimal margin = order.getPrice()
            .multiply(order.getQuantity())
            .divide(BigDecimal.valueOf(order.getLeverage()), 18, RoundingMode.HALF_UP);
        BigDecimal available = getAvailableMargin(order.getUserId());
        if (margin.compareTo(available) > 0) {
            throw new BusinessException(400, "保证金不足");
        }
        // KYC 检查
        if (!isKYCVerified(order.getUserId())) {
            throw new BusinessException(403, "需要完成 KYC");
        }
        // 价格偏差检查（防闪崩）
        BigDecimal marketPrice = getMarketPrice(order.getSymbol());
        BigDecimal deviation = order.getPrice().subtract(marketPrice).abs()
            .divide(marketPrice, 4, RoundingMode.HALF_UP);
        if (deviation.compareTo(new BigDecimal("0.1")) > 0) {
            throw new BusinessException(400, "价格偏差超过 10%");
        }
        orderMapper.insert(order);
    }
}

// 2. 清算引擎 — 强平逻辑
@Component
public class LiquidationEngine {

    @Scheduled(fixedDelay = 5000)  // 每 5 秒
    public void checkPositions() {
        List<Order> positions = orderMapper.selectList(
            new LambdaQueryWrapper<Order>().eq(Order::getStatus, "open")
        );

        for (Order pos : positions) {
            BigDecimal pnl = calculatePnL(pos);  // 未实现盈亏
            BigDecimal equity = pos.getMargin().add(pnl);
            BigDecimal maintenanceMargin = pos.getNotionalValue()
                .multiply(new BigDecimal("0.005"));  // 0.5% 维持保证金

            if (equity.compareTo(maintenanceMargin) < 0) {
                log.warn("强平 position={} equity={} required={}", pos.getId(), equity, maintenanceMargin);
                liquidatePosition(pos);  // 市价平仓
            }
        }
    }
}
```

**安全要点**（面试一定要说）：
1. **防重放**：nonce 递增 + 交易 Hash 去重
2. **价格保护**：限价单偏差 > 10% 拒绝
3. **清算机制**：维持保证金率 < 0.5% 触发强平
4. **审计日志**：所有操作写入不可篡改日志
5. **风控熔断**：异常波动自动暂停交易

---

### Q10: 智能合约前端交互中，如何防范常见攻击？

**🗣️ 口述话术**：
> "六道防线。第一，地址必须走 EIP-55 校验和验证；第二，交易前用 simulateContract 模拟执行，失败了直接拦掉不浪费 Gas；第三，RPC 节点至少配三个备选，请求时随机选一个；第四，滑点保护——用户设置最小输出量；第五，签名前做二次确认弹窗加 15 秒冷却期；第六，前端永远不存私钥，只用 WalletConnect 或 MetaMask。"

**安全清单**：
- 校验和地址验证（EIP-55）
- 交易前模拟执行
- RPC 节点多源 + 随机选取
- 滑点保护（最小输出量）
- 二次确认 + 冷却期
- 前端不存私钥（只用 WalletConnect/MetaMask）

---

### Q11: 多链资产统一展示怎么实现？

**🗣️ 口述话术**：
> "后端核心是接口抽象加并发查询。先定义 BlockchainService 接口，每条链各自实现。查询时用 CompletableFuture 并发请求所有链，每条链有独立的超时控制，单链挂了不影响整体。汇总后用 CoinGecko 或 Binance API 的价格折算成 USD。结果写 Redis 缓存 60 秒，因为链上余额不会秒级变化。"

```java
// 后端：多链资产聚合服务
public interface BlockchainService {
    BigInteger getBalance(String address);
    String getChain();
}

@Service
public class MultiChainAssetService {

    private final Map<String, BlockchainService> chainServices;
    private final RedisTemplate<String, Object> redisTemplate;

    public AssetSummary getTotalAssets(String address) {
        // 1. 查缓存
        String cacheKey = "assets:" + address;
        AssetSummary cached = (AssetSummary) redisTemplate.opsForValue().get(cacheKey);
        if (cached != null) return cached;

        // 2. 并发查询所有链
        List<CompletableFuture<ChainBalance>> futures = chainServices.values().stream()
            .map(service -> CompletableFuture
                .supplyAsync(() -> {
                    BigInteger balance = service.getBalance(address);
                    return new ChainBalance(service.getChain(), balance);
                })
                .orTimeout(5, TimeUnit.SECONDS)
                .exceptionally(ex -> {
                    log.warn("查询链 {} 失败: {}", service.getChain(), ex.getMessage());
                    return ChainBalance.error(service.getChain());
                })
            )
            .toList();

        // 3. 等待全部完成
        CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();

        // 4. 汇总 + 写缓存
        AssetSummary summary = new AssetSummary();
        futures.forEach(f -> summary.addBalance(f.join()));
        redisTemplate.opsForValue().set(cacheKey, summary, 60, TimeUnit.SECONDS);
        return summary;
    }
}
```

---

### Q12: 项目中最难的技术问题？怎么解决的？

**🗣️ 口述话术**（STAR 法则）：

> **S（场景）**：在做多链 DEX 聚合器时，需要同时查多个 DEX 报价，但某个 DEX 经常超时拖慢整体。
>
> **T（任务）**：需要实现一个高可用、有超时保护的并发报价系统。
>
> **A（行动）**：
> - 用 CompletableFuture.orTimeout 做超时控制，每个请求 3 秒
> - 线程池并发查询，哪个 DEX 挂了不影响其他
> - 加入简易熔断器（连续失败 3 次后 30 秒内跳过）
>
> **R（结果）**：
> - 查询耗时从 8 秒降到 1.5 秒（最优的那个返回就行）
> - 可用性从 95% 提升到 99.9%

---

## 五、Java 基础高频冷门题（快速过，1-2个）

### Q13: ArrayList vs LinkedList 的区别？HashMap 的底层原理？

**🗣️ 口述话术**：
> "ArrayList 底层是 Object[] 数组，随机访问 O(1)，尾部插入 O(1) 均摊，但头部插入要移动元素是 O(n)。LinkedList 是双向链表，随机访问 O(n)，头尾插入 O(1)。90% 场景用 ArrayList。HashMap 是数组+链表+红黑树——通过 key 的 hashCode 定位数组位置，冲突用链表，链表长度超过 8 且数组长度大于等于 64 时转红黑树。默认容量 16，负载因子 0.75，扩容到 2 倍。ConcurrentHashMap 在 JDK 1.8 用 CAS + synchronized 保证线程安全，比 1.7 的分段锁粒度更细。"

### Q14: @Transactional 失效场景？

**🗣️ 口述话术**：
> "最常见的有四种。第一，同类方法调用不经过代理，事务失效；第二，方法非 public；第三，异常被 catch 吞掉；第四，rollbackFor 设置不对——默认只回滚 RuntimeException，checked exception 不会回滚。解决方法是拆到不同 Service 或注入自身代理，设置 rollbackFor = Exception.class。"

---

## 六、反问环节（3-5分钟）

**推荐问题**（挑 2-3 个）：

1. **"团队目前前端用 React 有什么特定约定？状态管理用 Redux 还是 Zustand？"**
2. **"后端这边 Java 服务是怎么部署的？K8s 还是传统部署？"**
3. **"目前在多链支持上，团队遇到了什么技术挑战？"**
4. **"团队对新人的培养方式是怎样的？第一个月会接触什么模块？"**

---

## 七、快速记忆卡片

### 前端三连（必背）
1. **状态管理**：钱包用 Context + Wagmi，业务用 Zustand/Redux Toolkit，缓存用 RTK Query
2. **性能优化**：React.memo + useMemo + useCallback + react-window + lazy
3. **自定义 Hook**：useWallet / useContractRead / useTransaction

### 后端三连（必背）
1. **并发**：ThreadPoolExecutor 7参数 + CompletableFuture 异步编排
2. **Spring Boot**：JWT 过滤器链（OncePerRequestFilter），SecurityConfig 路由分组
3. **事务**：@Transactional(rollbackFor = Exception.class) + FOR UPDATE 悲观锁

### 安全三连（必背）
1. **地址**：EIP-55 校验和，长度 42，正则 0x[0-9a-fA-F]{40}
2. **重放**：Nonce 递增 + 交易 Hash 去重 + Redis 缓存
3. **智能合约**：交易前模拟 + 滑点保护 + 多 RPC 源 + 签名二次确认

### 设计题三连（必背）
1. **订单系统**：风控 → 保证金 → KYC → 价格偏差 → 创建订单
2. **清算**：维持保证金率 0.5%，Margin + PnL < 0.5% × NotionalValue → 强平
3. **多链**：接口抽象（BlockchainService）+ 并发查询 + Redis 缓存 + USD 折算

---

## 八、技术栈速查表

| 层级 | HashKey 偏好 | 你的经验 | 转化策略 |
|------|-------------|---------|---------|
| 前端框架 | React 18+ | Vue3 + CoderWhy React | "理解框架思想，两个都能写" |
| 状态管理 | Redux Toolkit / Zustand | Pinia + Redux Toolkit | "都用过，Web3 偏好 Zustand" |
| Web3 前端 | Wagmi + Viem | Ethers.js | "Wagmi 封装钱包，Viem 做底层" |
| 后端语言 | Java / Go | Python Django + Java | "Django 经验迁移到 Spring Boot" |
| Web 框架 | Spring Boot / Gin | Spring Boot | "分层架构一样，Spring 更企业级" |
| ORM | MyBatis-Plus / GORM | Django ORM + MyBatis-Plus | "ORM 原理相通" |
| 区块链 | Web3j / go-ethereum | Web3j | "调过合约、发过交易、听过事件" |
| 数据库 | MySQL + Redis | MySQL + Redis | "前后端都用过" |

---

**核心面试策略**：
1. **不懂的不要说"不会"，说"我了解原理，实际项目还没用到"**
2. **每个回答都结合 Web3 场景举例**
3. **主动提安全和合规**（HashKey 是持牌交易所）
4. **Vue 经验不是短板，说清楚"我理解设计模式，上手 React 很快"**

**祝你面试顺利！**
