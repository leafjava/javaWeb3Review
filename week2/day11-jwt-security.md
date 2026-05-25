# 第11课：JWT 认证 + Spring Security

> 学习时间：3-4小时 | 难度：⭐⭐⭐⭐

## 📋 本课目标

- 理解 JWT 的组成和工作原理
- 实现用户注册和登录
- 用 Spring Security + JWT 做认证
- 实现 Token 刷新机制
- 理解 @PreAuthorize 权限控制

## 🔄 前端类比

| Vue / JS | Java Spring |
|----------|------------|
| `localStorage.setItem('token', ...)` | 服务端生成 JWT 返回给前端 |
| `axios.interceptors.request` 加 Authorization | JwtAuthenticationFilter |
| Vue Router `beforeEach` 检查登录 | Spring Security Filter Chain |
| `localStorage.removeItem('token')` | 退出登录（Blacklist Token） |
| Pinia `userStore` | SecurityContextHolder |
| 路由 `meta: { roles: ['admin'] }` | `@PreAuthorize("hasRole('ADMIN')")` |

## 1. JWT 是什么？

JWT（JSON Web Token）是前后端分离项目最常用的认证方式。

```
JWT = Header.Payload.Signature

Header:  {"alg": "HS256", "typ": "JWT"}
Payload: {"sub": "0xABC...", "iat": 1700000000, "exp": 1700003600}
Signature: HMACSHA256(base64(Header) + "." + base64(Payload), secret)

最终 Token: eyJhbGciOi... .eyJzdWIiOi... .SflKxwRJ...
```

**为什么用 JWT 而不是 Session？**
- Session：服务端需要存状态（内存/Redis）
- JWT：无状态，Token 本身就包含用户信息
- Web3 场景：钱包签名后生成 JWT，天然适配

## 2. 添加依赖

```xml
<!-- pom.xml -->
<!-- JWT -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.5</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.5</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.5</version>
    <scope>runtime</scope>
</dependency>

<!-- Spring Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

## 3. JWT 工具类

```java
package com.skillsbay.security;

import io.jsonwebtoken.*;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.util.Date;

@Component
public class JwtTokenProvider {

    private final SecretKey key;
    private final long expirationMs;

    // 从配置文件读取
    public JwtTokenProvider(
        @Value("${jwt.secret}") String secret,
        @Value("${jwt.expiration:3600000}") long expirationMs) {

        // 密钥至少 256 bits（32 字节）
        this.key = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
        this.expirationMs = expirationMs;
    }

    /**
     * 生成 Token
     * @param address 钱包地址（作为用户唯一标识）
     */
    public String generateToken(String address) {
        Date now = new Date();
        Date expiryDate = new Date(now.getTime() + expirationMs);

        return Jwts.builder()
            .subject(address)                           // 用户标识
            .issuedAt(now)                              // 签发时间
            .expiration(expiryDate)                     // 过期时间
            .claim("address", address)                  // 自定义字段
            .signWith(key)                              // 签名
            .compact();
    }

    /**
     * 从 Token 中获取钱包地址
     */
    public String getAddressFromToken(String token) {
        return parseClaims(token).getSubject();
    }

    /**
     * 验证 Token 是否有效
     */
    public boolean validateToken(String token) {
        try {
            parseClaims(token);
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            return false;
        }
    }

    private Claims parseClaims(String token) {
        return Jwts.parser()
            .verifyWith(key)
            .build()
            .parseSignedClaims(token)
            .getPayload();
    }
}
```

## 4. JWT 认证过滤器

```java
package com.skillsbay.security;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.Collections;

@Slf4j
@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtTokenProvider jwtTokenProvider;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String token = getTokenFromRequest(request);

        if (StringUtils.hasText(token) && jwtTokenProvider.validateToken(token)) {
            String address = jwtTokenProvider.getAddressFromToken(token);

            // 将用户信息存入 SecurityContext（后续 Controller 可以拿到）
            UsernamePasswordAuthenticationToken authentication =
                new UsernamePasswordAuthenticationToken(address, null, Collections.emptyList());

            SecurityContextHolder.getContext().setAuthentication(authentication);
        }

        filterChain.doFilter(request, response);
    }

    private String getTokenFromRequest(HttpServletRequest request) {
        String bearerToken = request.getHeader("Authorization");
        if (StringUtils.hasText(bearerToken) && bearerToken.startsWith("Bearer ")) {
            return bearerToken.substring(7);
        }
        return null;
    }
}
```

## 5. Spring Security 配置

```java
package com.skillsbay.config;

import com.skillsbay.security.JwtAuthenticationFilter;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity  // 开启 @PreAuthorize
@RequiredArgsConstructor
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthenticationFilter;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            // 禁用 CSRF（前后端分离项目不需要）
            .csrf(AbstractHttpConfigurer::disable)
            // 无状态（不创建 Session）
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            // 权限配置
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**").permitAll()  // 登录注册放开
                .requestMatchers("/api/v1/public/**").permitAll()
                .anyRequest().authenticated()                     // 其他都要登录
            )
            // 添加 JWT 过滤器（在 UsernamePasswordAuthenticationFilter 之前）
            .addFilterBefore(jwtAuthenticationFilter,
                UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

## 6. 认证接口

```java
package com.skillsbay.dto;

import jakarta.validation.constraints.NotBlank;
import lombok.Data;

@Data
public class LoginRequest {
    @NotBlank(message = "钱包地址不能为空")
    private String address;

    @NotBlank(message = "签名不能为空")
    private String signature;  // 钱包签名（Web3 场景用签名代替密码）

    @NotBlank(message = "消息不能为空")
    private String message;    // 签名的原始消息
}

@Data
public class RegisterRequest {
    @NotBlank(message = "钱包地址不能为空")
    private String address;

    @NotBlank(message = "用户名不能为空")
    private String username;

    private String email;
}

@Data
@Builder
public class LoginResponse {
    private String accessToken;
    private String refreshToken;
    private Long expiresIn;
    private String address;
    private String username;
}
```

```java
package com.skillsbay.controller;

import com.skillsbay.common.Result;
import com.skillsbay.dto.LoginRequest;
import com.skillsbay.dto.LoginResponse;
import com.skillsbay.dto.RegisterRequest;
import com.skillsbay.service.AuthService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthService authService;

    @PostMapping("/login")
    public Result<LoginResponse> login(@Valid @RequestBody LoginRequest request) {
        return Result.success(authService.login(request));
    }

    @PostMapping("/register")
    public Result<LoginResponse> register(@Valid @RequestBody RegisterRequest request) {
        return Result.success(authService.register(request));
    }

    @PostMapping("/refresh")
    public Result<LoginResponse> refresh(@RequestHeader("Authorization") String refreshToken) {
        return Result.success(authService.refreshToken(refreshToken));
    }
}
```

```java
package com.skillsbay.service;

@Service
@RequiredArgsConstructor
@Slf4j
public class AuthService {

    private final UserMapper userMapper;
    private final JwtTokenProvider jwtTokenProvider;

    /**
     * Web3 风格登录：钱包地址 + 签名，不需要密码
     */
    public LoginResponse login(LoginRequest request) {
        // 1. 验证签名（Web3 特有步骤）
        if (!verifySignature(request.getAddress(), request.getMessage(), request.getSignature())) {
            throw new BusinessException(401, "签名验证失败");
        }

        // 2. 查找或创建用户
        User user = userMapper.selectOne(
            new LambdaQueryWrapper<User>().eq(User::getAddress, request.getAddress())
        );
        if (user == null) {
            throw new BusinessException(404, "用户不存在，请先注册");
        }

        // 3. 生成 Token
        String accessToken = jwtTokenProvider.generateToken(user.getAddress());
        String refreshToken = jwtTokenProvider.generateRefreshToken(user.getAddress());

        return LoginResponse.builder()
            .accessToken(accessToken)
            .refreshToken(refreshToken)
            .expiresIn(3600L)
            .address(user.getAddress())
            .username(user.getUsername())
            .build();
    }

    public LoginResponse register(RegisterRequest request) {
        // 检查地址是否已注册
        User existing = userMapper.selectOne(
            new LambdaQueryWrapper<User>().eq(User::getAddress, request.getAddress())
        );
        if (existing != null) {
            throw new BusinessException(400, "该地址已注册");
        }

        // 创建用户
        User user = new User();
        user.setAddress(request.getAddress());
        user.setUsername(request.getUsername());
        user.setEmail(request.getEmail());
        userMapper.insert(user);

        // 注册后直接登录
        String accessToken = jwtTokenProvider.generateToken(user.getAddress());

        return LoginResponse.builder()
            .accessToken(accessToken)
            .address(user.getAddress())
            .username(user.getUsername())
            .expiresIn(3600L)
            .build();
    }

    private boolean verifySignature(String address, String message, String signature) {
        // 调用 Web3j 验证签名（第15课会详细讲）
        // 这里先返回 true 让流程跑通
        return true;
    }
}
```

## 7. 在 Controller 中获取当前用户

```java
@RestController
@RequestMapping("/api/v1/user")
public class UserController {

    @GetMapping("/profile")
    public Result<User> getProfile() {
        // 从 SecurityContext 获取当前用户的钱包地址
        String address = (String) SecurityContextHolder.getContext()
            .getAuthentication().getPrincipal();

        User user = userService.findByAddress(address);
        return Result.success(user);
    }
}

// 或者更简洁的方式：
@RestController
@RequestMapping("/api/v1/user")
public class UserController {

    @GetMapping("/profile")
    public Result<User> getProfile(@AuthenticationPrincipal String address) {
        User user = userService.findByAddress(address);
        return Result.success(user);
    }
}
```

## 8. 权限控制 @PreAuthorize

```java
// 需要管理员角色
@PreAuthorize("hasRole('ADMIN')")
@DeleteMapping("/users/{id}")
public Result<Void> deleteUser(@PathVariable Long id) {
    // 只有管理员能删用户
}

// 只能操作自己的资源
@PreAuthorize("#address == authentication.principal")
@GetMapping("/wallets/{address}")
public Result<List<Wallet>> getMyWallets(@PathVariable String address) {
    // 只能查自己的钱包
}
```

## 📝 本课作业

1. **JWT 工具**：实现 JwtTokenProvider 的生成和验证
2. **登录注册**：完成 AuthService 的登录和注册功能
3. **Security 配置**：配置 Spring Security，放行 `/auth/**`，其他需要登录
4. **获取当前用户**：在 UserController 中写一个接口，返回当前登录用户的信息

## 🎯 检查点

- [ ] 理解 JWT 的 Header.Payload.Signature 结构
- [ ] 能生成和验证 JWT Token
- [ ] 会配置 Spring Security Filter Chain
- [ ] 理解无状态认证（STSATELESS）
- [ ] 能从 SecurityContext 获取当前用户
- [ ] 知道 @PreAuthorize 怎么用

## ⏭️ 下一课

认证学完了，接下来学配置和日志 → [第12课：配置管理 + 日志](./day12-config-log.md)
