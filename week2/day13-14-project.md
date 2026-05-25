# 第13-14课：实战项目 - SkillsBay API

> 学习时间：6-8小时（2天）| 难度：⭐⭐⭐⭐⭐

## 📋 本课目标

- 整合前12课所有知识
- 搭建完整的 Spring Boot 项目
- 实现用户、钱包、交易、NFT 四大模块
- 完整的 JWT 认证 + 权限控制
- 输出一个可以写进简历的项目

## 1. 项目架构总览

```
skillsbay-api/
├── pom.xml
├── src/main/java/com/skillsbay/
│   ├── SkillsBayApplication.java
│   ├── config/
│   │   ├── SecurityConfig.java          # Spring Security 配置
│   │   ├── CorsConfig.java              # CORS 跨域
│   │   ├── MyBatisPlusConfig.java       # MyBatis-Plus 分页插件
│   │   └── BlockchainConfig.java        # 区块链配置绑定
│   ├── common/
│   │   ├── Result.java                  # 统一响应
│   │   ├── PageResult.java              # 分页响应
│   │   ├── BusinessException.java       # 业务异常
│   │   └── GlobalExceptionHandler.java  # 全局异常处理
│   ├── security/
│   │   ├── JwtTokenProvider.java        # JWT 工具
│   │   └── JwtAuthenticationFilter.java # JWT 过滤器
│   ├── entity/
│   │   ├── User.java                    # 用户实体
│   │   ├── Wallet.java                  # 钱包实体
│   │   ├── Transaction.java             # 交易实体
│   │   └── Nft.java                     # NFT 实体
│   ├── dto/
│   │   ├── LoginRequest.java
│   │   ├── LoginResponse.java
│   │   ├── RegisterRequest.java
│   │   └── WalletBindRequest.java
│   ├── mapper/
│   │   ├── UserMapper.java
│   │   ├── WalletMapper.java
│   │   ├── TransactionMapper.java
│   │   └── NftMapper.java
│   ├── service/
│   │   ├── AuthService.java
│   │   ├── UserService.java
│   │   ├── WalletService.java
│   │   ├── TransactionService.java
│   │   └── NftService.java
│   └── controller/
│       ├── AuthController.java
│       ├── UserController.java
│       ├── WalletController.java
│       ├── TransactionController.java
│       └── NftController.java
└── src/main/resources/
    ├── application.yml
    ├── application-dev.yml
    └── logback-spring.xml
```

## 2. 核心代码实现

### BaseEntity（公共基类）

```java
package com.skillsbay.entity;

import com.baomidou.mybatisplus.annotation.*;
import lombok.Data;
import java.time.LocalDateTime;

@Data
public class BaseEntity {

    @TableId(type = IdType.AUTO)
    private Long id;

    @TableLogic
    private Integer deleted;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createdAt;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updatedAt;
}
```

### 实体类

```java
// User.java
@Data
@EqualsAndHashCode(callSuper = true)
@TableName("tb_user")
public class User extends BaseEntity {
    private String address;
    private String username;
    private String email;
    private String avatarUrl;
    private String bio;
}

// Wallet.java
@Data
@EqualsAndHashCode(callSuper = true)
@TableName("tb_wallet")
public class Wallet extends BaseEntity {
    private Long userId;
    private String chain;      // ETH, BSC, TON
    private String address;
    private BigInteger balance; // 链上余额（wei 单位）
}

// Transaction.java
@Data
@EqualsAndHashCode(callSuper = true)
@TableName("tb_transaction")
public class Transaction extends BaseEntity {
    private String txHash;
    private String fromAddress;
    private String toAddress;
    private BigInteger value;
    private BigInteger gasPrice;
    private BigInteger gasUsed;
    private String chain;       // ETH, BSC, TON
    private String status;      // pending, success, failed
    private Long blockNumber;
}

// Nft.java
@Data
@EqualsAndHashCode(callSuper = true)
@TableName("tb_nft")
public class Nft extends BaseEntity {
    private String tokenId;
    private String contractAddress;
    private String ownerAddress;
    private String name;
    private String symbol;
    private String metadataUrl;
    private String imageUrl;
    private String chain;       // ETH, BSC
}
```

### DTO

```java
// LoginRequest.java
@Data
public class LoginRequest {
    @NotBlank(message = "钱包地址不能为空")
    @Pattern(regexp = "^0x[a-fA-F0-9]{40}$", message = "无效地址")
    private String address;

    @NotBlank(message = "签名不能为空")
    private String signature;
}

// LoginResponse.java
@Data
@Builder
public class LoginResponse {
    private String accessToken;
    private String refreshToken;
    private Long expiresIn;
    private UserInfo user;

    @Data
    @Builder
    public static class UserInfo {
        private Long id;
        private String address;
        private String username;
        private String email;
    }
}

// WalletBindRequest.java
@Data
public class WalletBindRequest {
    @NotBlank(message = "链名不能为空")
    private String chain;

    @NotBlank(message = "地址不能为空")
    private String address;
}
```

### Common 层

```java
// Result.java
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

    public static <T> Result<T> success() {
        return new Result<>(200, "success", null);
    }

    public static <T> Result<T> error(Integer code, String message) {
        return new Result<>(code, message, null);
    }
}

// PageResult.java
@Data
@AllArgsConstructor
public class PageResult<T> {
    private Long total;
    private Integer page;
    private Integer pageSize;
    private List<T> records;

    public static <T> PageResult<T> of(Long total, Integer page, Integer pageSize, List<T> records) {
        return new PageResult<>(total, page, pageSize, records);
    }
}

// BusinessException.java
public class BusinessException extends RuntimeException {
    private final Integer code;

    public BusinessException(Integer code, String message) {
        super(message);
        this.code = code;
    }

    public Integer getCode() { return code; }

    public static BusinessException notFound(String resource) {
        return new BusinessException(404, resource + " 不存在");
    }

    public static BusinessException badRequest(String message) {
        return new BusinessException(400, message);
    }

    public static BusinessException unauthorized() {
        return new BusinessException(401, "未登录或 Token 已过期");
    }
}
```

### Controller 层

```java
// AuthController.java
@RestController
@RequestMapping("/api/v1/auth")
@RequiredArgsConstructor
@Slf4j
public class AuthController {

    private final AuthService authService;

    @PostMapping("/login")
    public Result<LoginResponse> login(@Valid @RequestBody LoginRequest request) {
        log.info("用户登录: {}", request.getAddress());
        return Result.success(authService.login(request));
    }

    @PostMapping("/register")
    public Result<LoginResponse> register(@Valid @RequestBody RegisterRequest request) {
        log.info("用户注册: {}", request.getAddress());
        return Result.success(authService.register(request));
    }
}

// UserController.java
@RestController
@RequestMapping("/api/v1/users")
@RequiredArgsConstructor
@Slf4j
public class UserController {

    private final UserService userService;

    @GetMapping("/me")
    public Result<User> getProfile() {
        String address = SecurityContextHolder.getContext()
            .getAuthentication().getPrincipal().toString();
        return Result.success(userService.findByAddress(address));
    }

    @PutMapping("/me")
    public Result<User> updateProfile(@Valid @RequestBody User user) {
        String address = SecurityContextHolder.getContext()
            .getAuthentication().getPrincipal().toString();
        user.setAddress(address);
        return Result.success(userService.update(user));
    }

    @GetMapping("/{id}")
    public Result<User> getById(@PathVariable Long id) {
        return Result.success(userService.findById(id));
    }
}

// WalletController.java
@RestController
@RequestMapping("/api/v1/wallets")
@RequiredArgsConstructor
@Slf4j
public class WalletController {

    private final WalletService walletService;

    @GetMapping
    public Result<List<Wallet>> getMyWallets() {
        String address = getCurrentAddress();
        return Result.success(walletService.findByUserAddress(address));
    }

    @PostMapping("/bind")
    public Result<Wallet> bind(@Valid @RequestBody WalletBindRequest request) {
        String address = getCurrentAddress();
        return Result.success(walletService.bind(address, request));
    }

    @GetMapping("/{chain}/balance")
    public Result<BigInteger> getBalance(@PathVariable String chain) {
        String address = getCurrentAddress();
        return Result.success(walletService.getOnChainBalance(address, chain));
    }

    private String getCurrentAddress() {
        return SecurityContextHolder.getContext()
            .getAuthentication().getPrincipal().toString();
    }
}

// TransactionController.java
@RestController
@RequestMapping("/api/v1/transactions")
@RequiredArgsConstructor
@Slf4j
public class TransactionController {

    private final TransactionService transactionService;

    @GetMapping
    public Result<PageResult<Transaction>> page(
            @RequestParam(defaultValue = "1") Integer page,
            @RequestParam(defaultValue = "20") Integer size,
            @RequestParam(required = false) String chain,
            @RequestParam(required = false) String status) {
        return Result.success(transactionService.findPage(page, size, chain, status));
    }

    @GetMapping("/{txHash}")
    public Result<Transaction> getByHash(@PathVariable String txHash) {
        return Result.success(transactionService.findByHash(txHash));
    }

    @GetMapping("/address/{address}")
    public Result<PageResult<Transaction>> getByAddress(
            @PathVariable String address,
            @RequestParam(defaultValue = "1") Integer page,
            @RequestParam(defaultValue = "20") Integer size) {
        return Result.success(transactionService.findByAddress(address, page, size));
    }

    @GetMapping("/stats")
    public Result<Map<String, Object>> getStats() {
        return Result.success(transactionService.getStats());
    }
}

// NftController.java
@RestController
@RequestMapping("/api/v1/nfts")
@RequiredArgsConstructor
@Slf4j
public class NftController {

    private final NftService nftService;

    @GetMapping
    public Result<PageResult<Nft>> page(
            @RequestParam(defaultValue = "1") Integer page,
            @RequestParam(defaultValue = "20") Integer size,
            @RequestParam(required = false) String chain) {
        return Result.success(nftService.findPage(page, size, chain));
    }

    @GetMapping("/{contractAddress}/{tokenId}")
    public Result<Nft> getByToken(
            @PathVariable String contractAddress,
            @PathVariable String tokenId) {
        return Result.success(nftService.findByToken(contractAddress, tokenId));
    }

    @GetMapping("/owner/{address}")
    public Result<PageResult<Nft>> getByOwner(
            @PathVariable String address,
            @RequestParam(defaultValue = "1") Integer page,
            @RequestParam(defaultValue = "20") Integer size) {
        return Result.success(nftService.findByOwner(address, page, size));
    }
}
```

### Service 层核心逻辑

```java
// TransactionService.java
@Service
@RequiredArgsConstructor
@Slf4j
public class TransactionService {

    private final TransactionMapper transactionMapper;

    public PageResult<Transaction> findPage(Integer page, Integer size,
                                             String chain, String status) {
        Page<Transaction> p = new Page<>(page, size);

        LambdaQueryWrapper<Transaction> wrapper = new LambdaQueryWrapper<Transaction>()
            .eq(StringUtils.hasText(chain), Transaction::getChain, chain)
            .eq(StringUtils.hasText(status), Transaction::getStatus, status)
            .orderByDesc(Transaction::getCreatedAt);

        Page<Transaction> result = transactionMapper.selectPage(p, wrapper);
        return PageResult.of(result.getTotal(), page, size, result.getRecords());
    }

    public PageResult<Transaction> findByAddress(String address, Integer page, Integer size) {
        Page<Transaction> p = new Page<>(page, size);

        LambdaQueryWrapper<Transaction> wrapper = new LambdaQueryWrapper<Transaction>()
            .eq(Transaction::getFromAddress, address)
            .or()
            .eq(Transaction::getToAddress, address)
            .orderByDesc(Transaction::getCreatedAt);

        Page<Transaction> result = transactionMapper.selectPage(p, wrapper);
        return PageResult.of(result.getTotal(), page, size, result.getRecords());
    }

    public Transaction findByHash(String txHash) {
        Transaction tx = transactionMapper.selectOne(
            new LambdaQueryWrapper<Transaction>()
                .eq(Transaction::getTxHash, txHash)
        );
        if (tx == null) {
            throw BusinessException.notFound("交易");
        }
        return tx;
    }

    public Map<String, Object> getStats() {
        Map<String, Object> stats = new HashMap<>();

        // 总交易数
        stats.put("totalTx", transactionMapper.selectCount(null));

        // 按状态统计
        List<Map<String, Object>> statusStats = transactionMapper.selectMaps(
            new QueryWrapper<Transaction>()
                .select("status, COUNT(*) as count")
                .groupBy("status")
        );
        stats.put("statusStats", statusStats);

        // 按链统计
        List<Map<String, Object>> chainStats = transactionMapper.selectMaps(
            new QueryWrapper<Transaction>()
                .select("chain, COUNT(*) as count")
                .groupBy("chain")
        );
        stats.put("chainStats", chainStats);

        return stats;
    }
}
```

## 3. 全局异常处理

```java
package com.skillsbay.common;

import jakarta.validation.ConstraintViolationException;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.stream.Collectors;

@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusiness(BusinessException e) {
        log.warn("业务异常 [{}]: {}", e.getCode(), e.getMessage());
        return Result.error(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Result<Void> handleValidation(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldErrors().stream()
            .map(FieldError::getDefaultMessage)
            .collect(Collectors.joining(", "));
        return Result.error(400, msg);
    }

    @ExceptionHandler(AccessDeniedException.class)
    @ResponseStatus(HttpStatus.FORBIDDEN)
    public Result<Void> handleAccessDenied(AccessDeniedException e) {
        return Result.error(403, "权限不足");
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public Result<Void> handleException(Exception e) {
        log.error("系统异常", e);
        return Result.error(500, "服务器内部错误");
    }
}
```

## 4. API 文档总览

| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | `/api/v1/auth/login` | 登录 | 否 |
| POST | `/api/v1/auth/register` | 注册 | 否 |
| GET | `/api/v1/users/me` | 获取个人信息 | 是 |
| PUT | `/api/v1/users/me` | 修改个人信息 | 是 |
| GET | `/api/v1/users/{id}` | 获取用户详情 | 是 |
| GET | `/api/v1/wallets` | 获取我的钱包 | 是 |
| POST | `/api/v1/wallets/bind` | 绑定钱包 | 是 |
| GET | `/api/v1/wallets/{chain}/balance` | 查询链上余额 | 是 |
| GET | `/api/v1/transactions` | 交易列表（分页） | 是 |
| GET | `/api/v1/transactions/{txHash}` | 交易详情 | 是 |
| GET | `/api/v1/transactions/address/{address}` | 地址交易记录 | 是 |
| GET | `/api/v1/transactions/stats` | 交易统计 | 是 |
| GET | `/api/v1/nfts` | NFT 列表（分页） | 是 |
| GET | `/api/v1/nfts/{contract}/{tokenId}` | NFT 详情 | 是 |
| GET | `/api/v1/nfts/owner/{address}` | 地址持有的 NFT | 是 |

## 5. 完整 pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
    </parent>

    <groupId>com.skillsbay</groupId>
    <artifactId>skillsbay-api</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>17</java.version>
        <mybatis-plus.version>3.5.6</mybatis-plus.version>
        <jjwt.version>0.12.5</jjwt.version>
    </properties>

    <dependencies>
        <!-- Spring Boot -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-redis</artifactId>
        </dependency>

        <!-- MyBatis-Plus -->
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
            <version>${mybatis-plus.version}</version>
        </dependency>

        <!-- MySQL -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- Druid 连接池 -->
        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>druid-spring-boot-3-starter</artifactId>
            <version>1.2.22</version>
        </dependency>

        <!-- JWT -->
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
            <version>${jjwt.version}</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-impl</artifactId>
            <version>${jjwt.version}</version>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-jackson</artifactId>
            <version>${jjwt.version}</version>
            <scope>runtime</scope>
        </dependency>

        <!-- Lombok -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>

        <!-- Test -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

## 📝 本课作业

1. **搭建项目骨架**：按照上面的结构创建项目
2. **实现用户模块**：注册、登录、个人信息
3. **实现钱包模块**：绑定钱包、查询余额
4. **实现交易模块**：交易列表（分页）、交易详情、交易统计
5. **实现 NFT 模块**：NFT 列表、详情
6. **联调测试**：用 Postman / Apifox 测试所有接口

## 🎯 检查点

- [ ] 项目结构清晰（config、controller、service、mapper、entity 各司其职）
- [ ] 所有接口返回统一的 Result 格式
- [ ] 用 @Valid 校验请求参数
- [ ] 全局异常处理生效
- [ ] JWT 认证拦截生效（未登录返回 401）
- [ ] 分页查询正确
- [ ] 能通过 Postman 完成完整的业务流程

## 🎉 第二周完成！

恭喜！你已经能用 Spring Boot 写一个完整的后端服务了。现在你拥有的能力：
- ✅ Spring Boot 项目搭建
- ✅ RESTful API 设计
- ✅ MyBatis-Plus 数据库操作
- ✅ JWT + Spring Security 认证
- ✅ 多环境配置 + 日志
- ✅ 完整的增删改查 + 分页

**下周开始接入真正的区块链数据！**

## ⏭️ 下一课

进入第三周：用 Web3j 调用以太坊合约 → [第15课：Web3j 调用以太坊合约](../week3/day15-ethereum.md)
