# 第10课：MyBatis-Plus 数据库操作

> 学习时间：3-4小时 | 难度：⭐⭐⭐⭐

## 📋 本课目标

- 配置 MySQL + MyBatis-Plus
- 掌握 BaseMapper 的 CRUD 操作
- 学会条件构造器（QueryWrapper / LambdaQueryWrapper）
- 理解分页查询
- 掌握事务管理 @Transactional

## 🔄 前端类比

| Vue / JS | MyBatis-Plus |
|----------|-------------|
| `axios.get('/api/users')` | `userMapper.selectList(null)` |
| `axios.get('/api/users/1')` | `userMapper.selectById(1L)` |
| `axios.post('/api/users', data)` | `userMapper.insert(user)` |
| `array.filter(item => item.age > 18)` | `LambdaQueryWrapper.eq(User::getAge, 18)` |
| `array.sort((a,b) => a.age - b.age)` | `wrapper.orderByDesc(User::getAge)` |
| Pagination 分页组件 | `Page<User> page = new Page<>(1, 20)` |

## 1. 环境配置

### 添加依赖

```xml
<!-- pom.xml 中添加 -->
<!-- MySQL 驱动 -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>

<!-- MyBatis-Plus -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.6</version>
</dependency>

<!-- Druid 连接池（阿里出品，推荐） -->
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid-spring-boot-3-starter</artifactId>
    <version>1.2.22</version>
</dependency>
```

### application.yml 配置

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/skillsbay?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai&useSSL=false
    username: root
    password: ${DB_PASSWORD:root}
    driver-class-name: com.mysql.cj.jdbc.Driver
    type: com.alibaba.druid.pool.DruidDataSource

mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl  # 打印 SQL（开发用）
    map-underscore-to-camel-case: true  # 下划线转驼峰
  global-config:
    db-config:
      id-type: auto  # 主键自增
      logic-delete-field: deleted  # 逻辑删除字段
      logic-delete-value: 1
      logic-not-delete-value: 0
```

### MySQL 建表

```sql
CREATE DATABASE IF NOT EXISTS skillsbay DEFAULT CHARSET utf8mb4;

USE skillsbay;

CREATE TABLE tb_user (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    address VARCHAR(42) NOT NULL UNIQUE COMMENT '钱包地址',
    username VARCHAR(50) NOT NULL COMMENT '用户名',
    email VARCHAR(100) COMMENT '邮箱',
    avatar_url VARCHAR(255) COMMENT '头像',
    deleted TINYINT DEFAULT 0 COMMENT '逻辑删除 0未删除 1已删除',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_address (address),
    INDEX idx_username (username)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';

CREATE TABLE tb_wallet (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL COMMENT '用户ID',
    chain VARCHAR(20) NOT NULL COMMENT '链名 ETH/BSC/TON',
    address VARCHAR(128) NOT NULL COMMENT '钱包地址',
    balance DECIMAL(65,0) DEFAULT 0 COMMENT '余额(wei)',
    deleted TINYINT DEFAULT 0,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_address (address)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='钱包表';

CREATE TABLE tb_transaction (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    tx_hash VARCHAR(66) NOT NULL UNIQUE COMMENT '交易哈希',
    from_address VARCHAR(42) NOT NULL,
    to_address VARCHAR(42) NOT NULL,
    value DECIMAL(65,0) NOT NULL COMMENT '金额(wei)',
    gas_price DECIMAL(65,0) COMMENT 'Gas Price',
    gas_used DECIMAL(65,0) COMMENT 'Gas Used',
    chain VARCHAR(20) NOT NULL COMMENT '链名',
    status VARCHAR(20) DEFAULT 'pending' COMMENT 'pending/success/failed',
    block_number BIGINT COMMENT '区块号',
    deleted TINYINT DEFAULT 0,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_from (from_address),
    INDEX idx_to (to_address),
    INDEX idx_hash (tx_hash)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='交易记录表';
```

## 2. 实体类 + Mapper

### 实体类

```java
package com.skillsbay.entity;

import com.baomidou.mybatisplus.annotation.*;
import lombok.Data;
import java.math.BigInteger;
import java.time.LocalDateTime;

@Data
@TableName("tb_user")  // 映射表名
public class User {

    @TableId(type = IdType.AUTO)  // 主键自增
    private Long id;

    private String address;   // 自动驼峰转下划线 → address
    private String username;
    private String email;
    private String avatarUrl;  // → avatar_url

    @TableLogic  // 逻辑删除（delete → update deleted=1）
    private Integer deleted;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createdAt;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updatedAt;
}
```

### Mapper 接口

```java
package com.skillsbay.mapper;

import com.baomidou.mybatisplus.core.mapper.BaseMapper;
import com.skillsbay.entity.User;
import org.apache.ibatis.annotations.Mapper;

/**
 * 继承 BaseMapper 后，自带以下方法：
 *   insert、deleteById、updateById、selectById、selectList、selectPage...
 *
 * 不需要写任何 SQL！除非你写复杂查询。
 */
@Mapper
public interface UserMapper extends BaseMapper<User> {
    // 空接口即可，CRUD 全有了
}
```

## 3. CRUD 操作

```java
@Service
public class UserService {

    @Autowired
    private UserMapper userMapper;

    // ====== 增 ======
    public User create(User user) {
        userMapper.insert(user);  // SQL: INSERT INTO tb_user (...) VALUES (...)
        return user;  // 主键会自动回填到 user.id
    }

    // ====== 删 ======
    public void delete(Long id) {
        userMapper.deleteById(id);  // 逻辑删除：UPDATE tb_user SET deleted=1 WHERE id=?
    }

    // ====== 改 ======
    public User update(User user) {
        userMapper.updateById(user);  // SQL: UPDATE tb_user SET ... WHERE id=?
        return user;
    }

    // ====== 查 ======
    public User findById(Long id) {
        return userMapper.selectById(id);  // SQL: SELECT * FROM tb_user WHERE id=? AND deleted=0
    }

    public List<User> findAll() {
        return userMapper.selectList(null);  // null = 无条件
    }
}
```

## 4. 条件构造器（核心！）

### LambdaQueryWrapper（推荐，类型安全）

```java
@Service
public class UserQueryService {

    @Autowired
    private UserMapper userMapper;

    // ====== 等值查询 ======
    public User findByAddress(String address) {
        return userMapper.selectOne(
            new LambdaQueryWrapper<User>()
                .eq(User::getAddress, address)
        );
    }

    // ====== 模糊查询 ======
    public List<User> searchByUsername(String keyword) {
        return userMapper.selectList(
            new LambdaQueryWrapper<User>()
                .like(User::getUsername, keyword)  // WHERE username LIKE '%keyword%'
        );
    }

    // ====== 区间查询 ======
    public List<User> findByIdRange(Long startId, Long endId) {
        return userMapper.selectList(
            new LambdaQueryWrapper<User>()
                .ge(User::getId, startId)   // >=
                .le(User::getId, endId)     // <=
        );
    }

    // ====== 排序 ======
    public List<User> findLatest(int limit) {
        return userMapper.selectList(
            new LambdaQueryWrapper<User>()
                .orderByDesc(User::getCreatedAt)
                .last("LIMIT " + limit)  // ⚠️ 注意 SQL 注入风险，生产环境用 Page
        );
    }

    // ====== 组合条件 ======
    public List<User> findByCondition(String username, String email) {
        return userMapper.selectList(
            new LambdaQueryWrapper<User>()
                .eq(StringUtils.hasText(username), User::getUsername, username)  // 条件为 true 才加
                .eq(StringUtils.hasText(email), User::getEmail, email)
        );
    }

    // ====== 只查部分字段 ======
    public List<User> findAddressesOnly() {
        return userMapper.selectList(
            new LambdaQueryWrapper<User>()
                .select(User::getId, User::getAddress)  // 只查 id 和 address
        );
    }
}
```

### 常用条件方法速查

| 方法 | SQL | 说明 |
|------|-----|------|
| `eq(User::getName, "linshen")` | `name = 'linshen'` | 等于 |
| `ne(User::getStatus, 0)` | `status <> 0` | 不等于 |
| `gt(User::getAge, 18)` | `age > 18` | 大于 |
| `ge(User::getAge, 18)` | `age >= 18` | 大于等于 |
| `lt(User::getAge, 60)` | `age < 60` | 小于 |
| `le(User::getAge, 60)` | `age <= 60` | 小于等于 |
| `like(User::getName, "shen")` | `name LIKE '%shen%'` | 模糊查询 |
| `in(User::getId, ids)` | `id IN (1,2,3)` | IN 查询 |
| `between(User::getAge, 18, 60)` | `age BETWEEN 18 AND 60` | 区间 |
| `isNull(User::getEmail)` | `email IS NULL` | 判空 |
| `orderByAsc(User::getId)` | `ORDER BY id ASC` | 升序 |
| `orderByDesc(User::getCreatedAt)` | `ORDER BY created_at DESC` | 降序 |

## 5. 分页查询

```java
// 1. 配置分页插件
@Configuration
public class MyBatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL));
        return interceptor;
    }
}

// 2. 使用分页
@Service
public class TransactionService {

    @Autowired
    private TransactionMapper transactionMapper;

    public PageResult<Transaction> pageByAddress(String address, Integer pageNum, Integer pageSize) {
        // 创建分页对象
        Page<Transaction> page = new Page<>(pageNum, pageSize);

        // 条件查询
        LambdaQueryWrapper<Transaction> wrapper = new LambdaQueryWrapper<Transaction>()
            .eq(Transaction::getFromAddress, address)
            .or()
            .eq(Transaction::getToAddress, address)
            .orderByDesc(Transaction::getCreatedAt);

        // 执行分页查询
        Page<Transaction> result = transactionMapper.selectPage(page, wrapper);

        // 转换成统一分页结果
        return PageResult.of(
            result.getTotal(),
            pageNum,
            pageSize,
            result.getRecords()
        );
    }
}
```

## 6. 事务管理 @Transactional

```java
@Service
public class TransferService {

    @Autowired
    private WalletMapper walletMapper;
    @Autowired
    private TransactionMapper transactionMapper;

    /**
     * @Transactional：要么全部成功，要么全部回滚
     * 类比数据库事务的 BEGIN...COMMIT/ROLLBACK
     */
    @Transactional(rollbackFor = Exception.class)  // 任何异常都回滚
    public void transfer(String fromAddr, String toAddr, BigInteger amount) {
        // 1. 扣减发送方余额
        Wallet fromWallet = walletMapper.selectOne(
            new LambdaQueryWrapper<Wallet>().eq(Wallet::getAddress, fromAddr)
        );
        fromWallet.setBalance(fromWallet.getBalance().subtract(amount));
        walletMapper.updateById(fromWallet);

        // 2. 增加接收方余额
        Wallet toWallet = walletMapper.selectOne(
            new LambdaQueryWrapper<Wallet>().eq(Wallet::getAddress, toAddr)
        );
        toWallet.setBalance(toWallet.getBalance().add(amount));
        walletMapper.updateById(toWallet);

        // 3. 记录交易
        Transaction tx = new Transaction();
        tx.setFromAddress(fromAddr);
        tx.setToAddress(toAddr);
        tx.setValue(amount);
        tx.setStatus("success");
        transactionMapper.insert(tx);

        // 如果任何一步抛异常，前三步都会回滚
    }
}
```

### @Transactional 的坑

```java
// ❌ 错误：同类方法调用不生效
@Service
public class UserService {

    public void methodA() {
        this.methodB();  // 直接调用，不经过 Spring 代理，@Transactional 失效！
    }

    @Transactional
    public void methodB() {
        // ...
    }
}

// ✅ 正确：注入自己，通过代理调用
@Service
public class UserService {

    @Autowired
    private UserService self;  // 注入代理对象

    public void methodA() {
        self.methodB();  // 通过代理调用，@Transactional 生效
    }

    @Transactional
    public void methodB() {
        // ...
    }
}
```

## 📝 本课作业

1. **环境搭建**：安装 MySQL，创建 database，配置好 MyBatis-Plus
2. **CRUD 练习**：写 UserService，实现用户的增删改查
3. **条件查询**：用 LambdaQueryWrapper 实现：按用户名搜索、按地址精确查询、按创建时间排序
4. **分页**：实现用户列表分页查询接口
5. **事务**：在转账方法上加 @Transactional，测试异常回滚

## 🎯 检查点

- [ ] 能配置 MySQL + MyBatis-Plus
- [ ] 会用 BaseMapper 的 CRUD 方法
- [ ] 会用 LambdaQueryWrapper 写条件查询
- [ ] 能实现分页查询
- [ ] 理解 @Transactional 和它的限制

## ⏭️ 下一课

数据库操做学完了，接下来学安全认证 → [第11课：JWT 认证 + Spring Security](./day11-jwt-security.md)
