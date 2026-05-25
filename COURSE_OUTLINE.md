# Java Web3 全栈速成教程 - 完整大纲

## 第一周：Java 基础强化 + 核心特性

已规划：
- [ ] 第1课：环境搭建 + Hello World
- [ ] 第2课：变量、类型、运算符
- [ ] 第3课：面向对象：类、继承、接口
- [ ] 第4课：集合框架：List、Set、Map
- [ ] 第5课：泛型 + Lambda + Stream API（重点）
- [ ] 第6课：异常处理 + 注解 + 反射
- [ ] 第7课：并发编程：线程、线程池、CompletableFuture

## 第二周：Web 开发核心（Spring Boot + MyBatis-Plus）

### 第8课：Spring Boot 框架入门

**学习内容：**
- Spring Boot 核心概念（IoC、DI、AOP）
- 创建第一个 Spring Boot 项目
- 项目结构解析
- 第一个 RESTful API
- `application.yml` 配置

**实战：**

```java
@RestController
@RequestMapping("/api/v1")
public class HelloController {

    @GetMapping("/hello")
    public Result<String> hello() {
        return Result.success("Hello, Spring Boot!");
    }
}
```

### 第9课：Spring Boot 进阶 - 中间件、参数校验、统一响应

**学习内容：**
- 拦截器（HandlerInterceptor）
- 过滤器（Filter）
- CORS 跨域配置
- 参数校验（Bean Validation）
- 统一响应格式
- 全局异常处理

**实战：**

```java
// 统一响应格式
@Data
@AllArgsConstructor
@NoArgsConstructor
public class Result<T> {
    private Integer code;
    private String message;
    private T data;

    public static <T> Result<T> success(T data) {
        return new Result<>(200, "success", data);
    }

    public static <T> Result<T> error(Integer code, String message) {
        return new Result<>(code, message, null);
    }
}

// 全局异常处理
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusinessException(BusinessException e) {
        return Result.error(e.getCode(), e.getMessage());
    }
}
```

### 第10课：MyBatis-Plus 数据库操作

**学习内容：**
- MyBatis-Plus 安装和配置
- 实体类定义（@TableName、@TableId）
- BaseMapper CRUD 操作
- 条件构造器（QueryWrapper、LambdaQueryWrapper）
- 关联查询（一对一、一对多、多对多）
- 分页查询
- 事务管理（@Transactional）

**实战：**

```java
@Data
@TableName("tb_user")
public class User {
    @TableId(type = IdType.AUTO)
    private Long id;
    private String address;    // 钱包地址
    private String username;
    private String email;
    private LocalDateTime createdAt;
}

@Mapper
public interface UserMapper extends BaseMapper<User> {
    // 继承 BaseMapper 后自带 CRUD，无需写 XML
}

// 使用
@Service
public class UserService {
    @Autowired
    private UserMapper userMapper;

    public User getByAddress(String address) {
        return userMapper.selectOne(
            new LambdaQueryWrapper<User>()
                .eq(User::getAddress, address)
        );
    }
}
```

### 第11课：JWT 认证 + Spring Security

**学习内容：**
- JWT 原理和实现（jjwt 库）
- Spring Security 基础配置
- 用户注册和登录
- Token 生成和验证
- 刷新 Token
- 权限注解（@PreAuthorize）

**实战：**

```java
// 注册
POST /api/v1/auth/register
{
    "username": "linshen",
    "email": "linshen@example.com",
    "password": "password123"
}

// 登录响应
{
    "code": 200,
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIs...",
        "refreshToken": "...",
        "expiresIn": 3600
    }
}
```

### 第12课：配置管理 + 日志

**学习内容：**
- `application.yml` 多环境配置
- `@ConfigurationProperties` 配置绑定
- `@Value` 注入
- Logback 日志框架
- 日志分级和归档
- 敏感配置加密（Jasypt）

**实战：**

```yaml
# application.yml
server:
  port: 8080

spring:
  profiles:
    active: dev
  datasource:
    url: jdbc:mysql://localhost:3306/skillsbay?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai
    username: root
    password: ${DB_PASSWORD:root}
    driver-class-name: com.mysql.cj.jdbc.Driver

mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
  global-config:
    db-config:
      id-type: auto
      logic-delete-field: deleted

blockchain:
  ethereum:
    rpc-url: https://eth.llamarpc.com
  ton:
    rpc-url: https://toncenter.com/api/v2

jwt:
  secret: ${JWT_SECRET:your-secret-key}
  expiration: 3600000
```

### 第13-14课：实战项目 - SkillsBay API

**项目功能：**
1. 用户系统
   - 注册/登录
   - 个人信息管理
   - 钱包绑定

2. 钱包管理
   - 多链钱包支持
   - 余额查询
   - 转账记录

3. 交易系统
   - 交易查询
   - 交易统计
   - Gas 估算

4. NFT 系统
   - NFT 列表
   - NFT 详情
   - 所有权转移

**项目结构：**

```
skillsbay-api/
├── pom.xml
├── src/main/java/com/skillsbay/
│   ├── SkillsBayApplication.java
│   ├── config/
│   │   ├── SecurityConfig.java
│   │   ├── CorsConfig.java
│   │   └── MyBatisPlusConfig.java
│   ├── controller/
│   │   ├── AuthController.java
│   │   ├── UserController.java
│   │   ├── WalletController.java
│   │   ├── TransactionController.java
│   │   └── NftController.java
│   ├── service/
│   │   ├── UserService.java
│   │   ├── WalletService.java
│   │   ├── TransactionService.java
│   │   └── BlockchainService.java
│   ├── mapper/
│   │   ├── UserMapper.java
│   │   ├── WalletMapper.java
│   │   └── TransactionMapper.java
│   ├── entity/
│   │   ├── User.java
│   │   ├── Wallet.java
│   │   ├── Transaction.java
│   │   └── Nft.java
│   ├── dto/
│   │   ├── LoginRequest.java
│   │   ├── RegisterRequest.java
│   │   └── WalletBindRequest.java
│   ├── common/
│   │   ├── Result.java
│   │   ├── BusinessException.java
│   │   └── GlobalExceptionHandler.java
│   ├── security/
│   │   ├── JwtTokenProvider.java
│   │   ├── JwtAuthenticationFilter.java
│   │   └── UserDetailsServiceImpl.java
│   └── utils/
│       └── Web3Utils.java
└── src/main/resources/
    ├── application.yml
    └── application-dev.yml
```

## 第三周：Web3 后端开发

### 第15课：Web3j 调用以太坊合约

**学习内容：**
- Web3j 依赖引入
- 连接以太坊节点
- 查询 ETH 余额
- 发送交易
- 调用智能合约
- 事件监听

**实战代码：**

```java
import org.web3j.protocol.Web3j;
import org.web3j.protocol.core.DefaultBlockParameterName;
import org.web3j.protocol.core.methods.response.EthGetBalance;
import org.web3j.protocol.http.HttpService;
import org.web3j.utils.Convert;

// 连接节点
Web3j web3j = Web3j.build(new HttpService("https://eth.llamarpc.com"));

// 查询余额
EthGetBalance balance = web3j.ethGetBalance(
    "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
    DefaultBlockParameterName.LATEST
).send();

BigInteger wei = balance.getBalance();
BigDecimal ether = Convert.fromWei(new BigDecimal(wei), Convert.Unit.ETHER);
System.out.println("余额: " + ether + " ETH");
```

### 第16课：TON 区块链集成

**学习内容：**
- ton4j 库使用
- TON 钱包操作
- TON 交易查询
- Jetton 代币
- NFT 操作

### 第17课：交易构建、签名、发送

**学习内容：**
- 交易结构解析
- 私钥安全管理
- 交易签名（RawTransaction）
- Gas 估算（EthGasPrice）
- Nonce 管理
- 交易重试与加速

### 第18课：事件监听 + Gas 估算

**学习内容：**
- 合约事件监听（Log）
- 区块轮询
- 实时通知（WebSocket）
- Gas Price 预测
- 交易状态追踪

### 第19课：Redis 缓存 + 消息队列

**学习内容：**
- Spring Data Redis 集成
- 缓存策略（@Cacheable / @CacheEvict）
- RedisTemplate 操作
- RabbitMQ / RocketMQ 消息队列
- 异步任务（@Async + @EnableAsync）
- 定时任务（@Scheduled）

### 第20-21课：实战 - 区块链交互服务

**项目功能：**
1. 多链余额查询服务
2. 交易监控和通知
3. Gas Price 预测
4. 交易加速服务

## 第四周：工程化 + 面试准备

### 第22课：单元测试 JUnit 5 + Mockito

**学习内容：**
- JUnit 5 基础（@Test、@BeforeEach、@ParameterizedTest）
- Mockito Mock 测试
- Spring Boot Test（@SpringBootTest、@WebMvcTest）
- 断言库 AssertJ
- 测试覆盖率 Jacoco
- 性能测试 JMH

### 第23课：Docker + CI/CD

**学习内容：**
- Dockerfile 编写（多阶段构建）
- Docker Compose（MySQL + Redis + App）
- GitHub Actions 自动化构建
- 阿里云容器镜像服务

### 第24课：Java 面试高频题

**核心知识点：**
1. HashMap 底层原理（数组+链表+红黑树）
2. ConcurrentHashMap 线程安全机制
3. ArrayList vs LinkedList 区别
4. Spring IoC 和 AOP 原理
5. Spring Boot 自动配置原理
6. MyBatis 执行流程
7. JVM 内存模型和 GC
8. 线程池 7 个参数
9. synchronized vs ReentrantLock
10. Redis 缓存穿透/击穿/雪崩

### 第25-28课：毕业项目

**选择一个完整项目：**
1. SkillsBay 后端服务（Spring Boot 版）
2. 多链钱包管理系统
3. DeFi 数据聚合平台
4. NFT 交易市场后端

**项目要求：**
- 完整的 RESTful API
- JWT + Spring Security 认证
- 数据库设计（MySQL + MyBatis-Plus）
- 区块链集成（Web3j / ton4j）
- 单元测试（JUnit 5 + Mockito）
- Docker 部署
- Swagger / Knife4j API 文档

## 学习资源

### 官方文档
- [Spring Boot 官方文档](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [MyBatis-Plus 文档](https://baomidou.com/pages/24112f/)
- [Web3j 文档](https://docs.web3j.io/)

### 推荐书籍
- 《Java 核心技术 卷 I》
- 《Effective Java》（第3版）
- 《Spring 实战》（第6版）
- 《凤凰架构：构建可靠的大型分布式系统》

### 视频教程
- 黑马程序员 Spring Boot（B站）
- 尚硅谷 Spring Boot 3（B站）
- 动力节点 MyBatis-Plus（B站）

### 实战项目参考
- [RuoYi-Vue](https://github.com/yangzongzhuan/RuoYi-Vue)（Spring Boot + Vue）
- [eladmin](https://github.com/elunez/eladmin)
- [mall](https://github.com/macrozheng/mall)

## 学习建议

1. **每天坚持 2-4 小时**
2. **一定要动手写代码** - 看懂和能写之间差100遍练习
3. **完成每天的作业** - 即使你觉得已经懂了
4. **第2周开始就要做项目** - 语法无边，项目是岸
5. **多看优秀开源项目的代码** - RuoYi、eladmin 都是很好的学习对象

## 毕业标准

完成以下任一项目即可毕业：
1. SkillsBay 后端服务（Spring Boot 版）
2. 多链钱包管理系统
3. DeFi 数据聚合平台
4. 自定义 Web3 项目

**项目必须包含：**
- ✅ 完整的 API 接口
- ✅ 数据库设计和实现
- ✅ JWT + Spring Security 认证
- ✅ 区块链集成
- ✅ 单元测试（覆盖率 > 60%）
- ✅ Docker 部署
- ✅ README 文档

---

**现在就开始学习吧！** → [第1课：环境搭建](./week1/day1-setup.md)
