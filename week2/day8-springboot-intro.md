# 第8课：Spring Boot 框架入门

> 学习时间：3-4小时 | 难度：⭐⭐⭐

## 📋 本课目标

- 理解 Spring IoC 和 DI（控制反转和依赖注入）
- 搭建第一个 Spring Boot Web 服务
- 掌握 Controller 层的写法
- 学会返回 JSON 响应

## 🔄 前端类比

| Vue 3 | Spring Boot |
|-------|------------|
| `createApp(App).mount('#app')` | `SpringApplication.run(...)` |
| `ref()` / `reactive()` | `@Autowired` (依赖注入) |
| `<script setup>` 组件 | `@RestController` Controller |
| Vue Router `/user/:id` | `@GetMapping("/user/{id}")` |
| `app.use(corsMiddleware)` | `WebMvcConfigurer.addCorsMappings()` |
| `provide/inject` | IoC 容器（ApplicationContext） |
| Pinia Store | `@Service` + `@Autowired` |

## 1. IoC 和 DI 是什么？

这是 Spring 最核心的概念，也是前端同学最容易困惑的地方。

### 传统方式（自己 new）

```java
// ❌ 传统方式：自己创建依赖
public class UserController {
    private UserService userService = new UserService();  // 紧耦合！
    private EmailService emailService = new EmailService();
}
```

### Spring 方式（容器管理）

```java
// ✅ Spring 方式：容器注入依赖
@RestController
public class UserController {

    @Autowired  // Spring 自动帮你注入！不需要 new
    private UserService userService;

    @Autowired
    private EmailService emailService;
}

@Service  // 标记为 Spring Bean，容器会自动管理
public class UserService {
    // ...
}
```

**类比 Vue**：`@Autowired` 就像 `inject()`，从容器里拿已经创建好的实例。

### 理解容器

```
ApplicationContext（IoC 容器）
├── userController （@RestController）
│   ├── userService → 自动注入
│   └── emailService → 自动注入
├── userService （@Service）
├── emailService （@Service）
└── userMapper （@Mapper）

你只需要声明"我需要什么"(@Autowired)
容器负责创建、组装、管理每个 Bean 的生命周期
```

## 2. 创建 Spring Boot 项目

### 项目结构

```
skillsbay-api/
├── pom.xml
├── src/main/java/com/skillsbay/
│   ├── SkillsBayApplication.java        # 启动类
│   ├── controller/
│   │   └── UserController.java          # 控制器
│   ├── service/
│   │   ├── UserService.java             # 接口
│   │   └── impl/
│   │       └── UserServiceImpl.java     # 实现
│   └── entity/
│       └── User.java                    # 实体
└── src/main/resources/
    └── application.yml                   # 配置
```

### pom.xml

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
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

## 3. 第一个 Controller

```java
package com.skillsbay.controller;

import com.skillsbay.entity.User;
import org.springframework.web.bind.annotation.*;

import java.util.*;

/**
 * @RestController = @Controller + @ResponseBody
 * 表示所有方法的返回值都直接序列化成 JSON
 */
@RestController
@RequestMapping("/api/v1/users")  // 统一前缀
public class UserController {

    // 模拟数据库
    private final Map<Long, User> userMap = new HashMap<>();

    // ====== GET 请求 ======

    @GetMapping
    public List<User> list() {
        return new ArrayList<>(userMap.values());
    }

    @GetMapping("/{id}")  // 路径参数
    public User getById(@PathVariable Long id) {
        User user = userMap.get(id);
        if (user == null) {
            throw new RuntimeException("用户不存在: " + id);
        }
        return user;
    }

    // ====== POST 请求 ======

    @PostMapping
    public User create(@RequestBody User user) {  // JSON → 对象
        user.setId((long) (userMap.size() + 1));
        userMap.put(user.getId(), user);
        return user;
    }

    // ====== PUT 请求 ======

    @PutMapping("/{id}")
    public User update(@PathVariable Long id, @RequestBody User user) {
        user.setId(id);
        userMap.put(id, user);
        return user;
    }

    // ====== DELETE 请求 ======

    @DeleteMapping("/{id}")
    public String delete(@PathVariable Long id) {
        userMap.remove(id);
        return "删除成功";
    }

    // ====== 查询参数 ======

    @GetMapping("/search")
    public List<User> search(@RequestParam String keyword) {
        // GET /api/v1/users/search?keyword=linshen
        return userMap.values().stream()
            .filter(u -> u.getUsername().contains(keyword))
            .toList();
    }
}
```

### HTTP 方法对应注解

| HTTP | 注解 | 用途 |
|------|------|------|
| GET | `@GetMapping` | 查询 |
| POST | `@PostMapping` | 新增 |
| PUT | `@PutMapping` | 全量更新 |
| PATCH | `@PatchMapping` | 部分更新 |
| DELETE | `@DeleteMapping` | 删除 |

## 4. 统一响应格式

```java
package com.skillsbay.common;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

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

// 改造 Controller
@RestController
@RequestMapping("/api/v1/users")
public class UserController {

    @GetMapping("/{id}")
    public Result<User> getById(@PathVariable Long id) {
        User user = userMap.get(id);
        if (user == null) {
            return Result.error(404, "用户不存在");
        }
        return Result.success(user);
    }
}
```

## 5. 三层架构

```
请求 → Controller（接收请求、返回响应）
       ↓ 调用
     Service（业务逻辑）
       ↓ 调用
     Mapper/Repository（数据库操作）
```

```java
// Controller 层：只做参数接收和响应返回，不写业务逻辑
@RestController
@RequestMapping("/api/v1/users")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping("/{id}")
    public Result<User> getById(@PathVariable Long id) {
        return Result.success(userService.findById(id));
    }

    @PostMapping
    public Result<User> create(@RequestBody User user) {
        return Result.success(userService.create(user));
    }
}

// Service 接口（面向接口编程）
public interface UserService {
    User findById(Long id);
    User create(User user);
    List<User> findAll();
}

// Service 实现：写所有业务逻辑
@Service
public class UserServiceImpl implements UserService {

    @Autowired
    private UserMapper userMapper;  // 第10课学

    @Override
    public User findById(Long id) {
        return userMapper.selectById(id);
    }

    @Override
    public User create(User user) {
        // 业务校验
        if (user.getAddress() == null || !user.getAddress().startsWith("0x")) {
            throw new BusinessException(400, "无效的钱包地址");
        }
        userMapper.insert(user);
        return user;
    }

    @Override
    public List<User> findAll() {
        return userMapper.selectList(null);
    }
}
```

## 📝 本课作业

1. **启动项目**：用 Spring Initializr 创建一个 Spring Boot 3.2 项目并运行
2. **CRUD API**：写一个用户管理 Controller，包含增删改查
3. **统一响应**：封装 Result 类，改造所有接口返回 Result
4. **三层架构**：把 Controller 中的逻辑移到 Service 层

## 🎯 检查点

- [ ] 理解 IoC 容器和 @Autowired 依赖注入
- [ ] 能创建 Spring Boot 项目并运行
- [ ] 会写 @RestController + @GetMapping/@PostMapping
- [ ] 能接收 @PathVariable 和 @RequestBody
- [ ] 理解 Controller → Service → Mapper 三层架构

## ⏭️ 下一课

掌握了基础，接下来学拦截器、参数校验、全局异常 → [第9课：Spring Boot 进阶](./day9-springboot-advanced.md)
