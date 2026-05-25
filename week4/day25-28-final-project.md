# 第25-28课：毕业项目 - 完整 Web3 后端

> 学习时间：16-20小时（4天）| 难度：⭐⭐⭐⭐⭐

## 📋 项目目标

独立完成一个完整的 Web3 后端服务，整合四周所有知识，可以写进简历。

## 🎯 可选项目

### 项目1：SkillsBay 后端服务（推荐）

自由职业者技能交易平台的后端，支持用户、订单、评价、钱包绑定。

### 项目2：多链钱包管理系统

一个支持 ETH + TON 的多链钱包管理后台，支持余额查询、交易历史、Gas 追踪。

### 项目3：DeFi 数据聚合平台

聚合 DeFi 协议数据，提供 TVL、APY、代币价格查询。

### 项目4：自定义项目

你自己的想法，和我讨论后确定。

---

## 🏗️ 项目1 详情：SkillsBay 后端

### 功能模块

```
SkillsBay API
├── 用户模块
│   ├── Web3 钱包注册（地址 + 签名）
│   ├── 登录 / 刷新 Token
│   ├── 个人资料 CRUD
│   └── 技能标签管理
├── 钱包模块
│   ├── 多链钱包绑定
│   ├── 余额查询（ETH + TON + ERC20）
│   └── 余额缓存（Redis）
├── 订单模块
│   ├── 创建订单
│   ├── 接单 / 交付 / 完成
│   ├── 订单状态流转
│   └── 评价系统
├── 交易模块
│   ├── 交易查询（分页 + 筛选）
│   ├── 交易统计
│   └── Gas 估算
└── NFT 模块
    ├── NFT 作品上传
    ├── NFT 列表
    └── NFT 详情（链上查询）
```

### 数据库设计（5张核心表）

```sql
-- 用户表
tb_user (id, address, username, email, avatar_url, bio, deleted, created_at, updated_at)

-- 钱包表
tb_wallet (id, user_id, chain, address, balance, deleted, created_at, updated_at)

-- 订单表
tb_order (id, buyer_id, seller_id, title, description, price, currency,
          status[open/in_progress/delivered/completed/cancelled],
          deadline, deleted, created_at, updated_at)

-- 交易记录表
tb_transaction (id, tx_hash, order_id, from_address, to_address, value, gas_price,
               gas_used, chain, status, block_number, deleted, created_at, updated_at)

-- NFT 作品表
tb_nft (id, user_id, token_id, contract_address, name, description, image_url,
       metadata_url, chain, price, deleted, created_at, updated_at)
```

### API 接口设计

```
# 认证
POST   /api/v1/auth/login              # 钱包登录
POST   /api/v1/auth/register           # 注册
POST   /api/v1/auth/refresh            # 刷新 Token

# 用户
GET    /api/v1/users/me                # 我的信息
PUT    /api/v1/users/me                # 修改信息
GET    /api/v1/users/{id}              # 用户详情

# 钱包
GET    /api/v1/wallets                 # 我的钱包列表
POST   /api/v1/wallets/bind            # 绑定钱包
DELETE /api/v1/wallets/{id}            # 解绑钱包
GET    /api/v1/wallets/{chain}/balance # 查链上余额

# 订单
GET    /api/v1/orders                  # 订单列表（分页，支持筛选）
POST   /api/v1/orders                  # 创建订单
GET    /api/v1/orders/{id}             # 订单详情
PUT    /api/v1/orders/{id}/status      # 更新订单状态
POST   /api/v1/orders/{id}/review      # 评价

# 交易
GET    /api/v1/transactions            # 交易列表
GET    /api/v1/transactions/{txHash}   # 交易详情
GET    /api/v1/transactions/stats      # 交易统计

# NFT
GET    /api/v1/nfts                    # NFT 列表
GET    /api/v1/nfts/{id}               # NFT 详情
POST   /api/v1/nfts                    # 上传 NFT

# 区块链
GET    /api/v1/blockchain/balances     # 多链余额
GET    /api/v1/blockchain/gas/current  # 当前 Gas
```

### 技术栈清单

```yaml
核心框架: Spring Boot 3.2.x
数据库: MySQL 8.0 + MyBatis-Plus 3.5.x
缓存: Redis + Spring Cache
认证: Spring Security + JWT (jjwt 0.12.x)
区块链: Web3j 4.11.x + TON HTTP API
连接池: Druid 1.2.x
工具: Lombok, Hutool
文档: Knife4j (Swagger 增强版)

测试: JUnit 5 + Mockito + AssertJ
部署: Docker + Docker Compose
CI/CD: GitHub Actions
```

### 项目结构

```
skillsbay-api/
├── pom.xml
├── Dockerfile
├── docker-compose.yml
├── .github/workflows/ci.yml
├── sql/
│   └── init.sql
└── src/
    ├── main/
    │   ├── java/com/skillsbay/
    │   │   ├── SkillsBayApplication.java
    │   │   ├── config/
    │   │   │   ├── SecurityConfig.java
    │   │   │   ├── CorsConfig.java
    │   │   │   ├── MyBatisPlusConfig.java
    │   │   │   ├── RedisConfig.java
    │   │   │   └── BlockchainConfig.java
    │   │   ├── common/
    │   │   │   ├── Result.java
    │   │   │   ├── PageResult.java
    │   │   │   ├── BusinessException.java
    │   │   │   └── GlobalExceptionHandler.java
    │   │   ├── security/
    │   │   │   ├── JwtTokenProvider.java
    │   │   │   └── JwtAuthenticationFilter.java
    │   │   ├── entity/
    │   │   │   ├── BaseEntity.java
    │   │   │   ├── User.java
    │   │   │   ├── Wallet.java
    │   │   │   ├── Order.java
    │   │   │   ├── Transaction.java
    │   │   │   └── Nft.java
    │   │   ├── dto/
    │   │   │   ├── LoginRequest.java
    │   │   │   ├── LoginResponse.java
    │   │   │   ├── RegisterRequest.java
    │   │   │   ├── CreateOrderRequest.java
    │   │   │   └── UpdateOrderStatusRequest.java
    │   │   ├── mapper/
    │   │   │   ├── UserMapper.java
    │   │   │   ├── WalletMapper.java
    │   │   │   ├── OrderMapper.java
    │   │   │   ├── TransactionMapper.java
    │   │   │   └── NftMapper.java
    │   │   ├── service/
    │   │   │   ├── AuthService.java
    │   │   │   ├── UserService.java
    │   │   │   ├── WalletService.java
    │   │   │   ├── OrderService.java
    │   │   │   ├── TransactionService.java
    │   │   │   └── NftService.java
    │   │   ├── service/impl/
    │   │   │   └── ...
    │   │   ├── controller/
    │   │   │   ├── AuthController.java
    │   │   │   ├── UserController.java
    │   │   │   ├── WalletController.java
    │   │   │   ├── OrderController.java
    │   │   │   ├── TransactionController.java
    │   │   │   ├── NftController.java
    │   │   │   └── BlockchainController.java
    │   │   └── blockchain/
    │   │       ├── ether/
    │   │       │   └── EthereumService.java
    │   │       ├── ton/
    │   │       │   └── TonApiService.java
    │   │       └── cache/
    │   │           └── BalanceCacheService.java
    │   └── resources/
    │       ├── application.yml
    │       ├── application-dev.yml
    │       └── logback-spring.xml
    └── test/
        └── java/com/skillsbay/
            ├── service/
            │   ├── UserServiceTest.java
            │   ├── OrderServiceTest.java
            │   └── TransferServiceTest.java
            └── controller/
                ├── AuthControllerTest.java
                └── UserControllerIT.java
```

## 📋 毕业检查清单

### 功能完整性
- [ ] 用户注册 + 登录（JWT）
- [ ] 用户信息 CRUD
- [ ] 钱包绑定 + 余额查询
- [ ] 订单创建 + 状态流转
- [ ] 交易查询 + 统计
- [ ] NFT 列表 + 详情

### 代码质量
- [ ] Service/Controller 分层清晰
- [ ] 统一 Result 响应格式
- [ ] 参数校验（@Valid）
- [ ] 全局异常处理
- [ ] 日志（@Slf4j）
- [ ] 没有硬编码的私钥/密码

### 技术深度
- [ ] 分页查询
- [ ] 事务管理（@Transactional）
- [ ] Redis 缓存
- [ ] 异步任务（@Async，可选）
- [ ] 至少一个 Web3j/TON 链上查询

### 测试
- [ ] 至少 5 个单元测试
- [ ] 至少 2 个 Mock 测试
- [ ] 至少 1 个集成测试

### 部署
- [ ] Dockerfile
- [ ] docker-compose.yml
- [ ] 本地能跑起来

### 文档
- [ ] README.md（项目介绍 + 启动说明）
- [ ] API 文档（Knife4j / Swagger 自动生成）

## 🎓 毕业寄语

恭喜你完成了 4 周的 Java Web3 全栈速成！

从零开始的旅程：
- **第1周**：Java 基础 → 能写工具类和数据处理
- **第2周**：Spring Boot → 能写 RESTful API
- **第3周**：Web3 集成 → 能调区块链
- **第4周**：工程化 → 能写生产级代码

你已经具备了独立开发 Web3 后端服务的能力。接下来：
1. 把毕业项目部署上线
2. 开源到 GitHub（写上 README）
3. 在简历上写下 SkillsBay 项目经验
4. 继续深入：微服务、智能合约开发、链上数据分析

**Vue 前端 + Java 后端 + Web3 = 全栈 Web3 开发者，这个组合市场上很少见。善用你的前端经验，做真正的全栈工程师！**

---

**🚀 去吧，Web3 的世界需要你！**
