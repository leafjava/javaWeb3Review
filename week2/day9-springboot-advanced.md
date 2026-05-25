# 第9课：Spring Boot 进阶 - 拦截器、参数校验、统一异常

> 学习时间：3-4小时 | 难度：⭐⭐⭐

## 📋 本课目标

- 掌握拦截器（Interceptor）的开发
- 学会 Bean Validation 参数校验
- 实现全局异常处理
- 统一 CORS 配置
- 了解 Filter vs Interceptor 的区别

## 🔄 前端类比

| Vue / Nuxt | Spring Boot |
|-----------|------------|
| 路由守卫 `beforeEach` | HandlerInterceptor `preHandle` |
| axios 拦截器 | Filter / Interceptor |
| `defineProps` 类型校验 | `@Valid` + `@NotNull` |
| `try-catch` 全局错误边界 | `@RestControllerAdvice` |
| 表单验证 (VeeValidate) | Bean Validation |
| CORS 配置 | `WebMvcConfigurer.addCorsMappings()` |

## 1. 拦截器（Interceptor）

拦截器类似 Vue Router 的 `beforeEach` 导航守卫，可以在请求到达 Controller 之前/之后做处理。

### 定义拦截器

```java
package com.skillsbay.interceptor;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

@Slf4j
@Component
public class LogInterceptor implements HandlerInterceptor {

    /**
     * 请求到达 Controller 之前执行
     * 返回 true → 放行，false → 拦截
     */
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                             Object handler) {
        log.info("请求: {} {}", request.getMethod(), request.getRequestURI());
        long start = System.currentTimeMillis();
        request.setAttribute("startTime", start);
        return true;  // 放行
    }

    /**
     * Controller 执行完、视图渲染前执行
     */
    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response,
                           Object handler, ModelAndView modelAndView) {
        // REST API 一般不返回视图，所以这个方法用得少
    }

    /**
     * 整个请求完成后执行（视图渲染完）
     * 适合做：耗时统计、资源清理
     */
    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                                Object handler, Exception ex) {
        long start = (long) request.getAttribute("startTime");
        long duration = System.currentTimeMillis() - start;
        log.info("响应: {} {} → {}ms", request.getMethod(), request.getRequestURI(), duration);
    }
}
```

### 注册拦截器

```java
package com.skillsbay.config;

import com.skillsbay.interceptor.LogInterceptor;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebMvcConfig implements WebMvcConfigurer {

    @Autowired
    private LogInterceptor logInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(logInterceptor)
            .addPathPatterns("/api/**")        // 拦截所有 API 请求
            .excludePathPatterns("/api/v1/auth/login", "/api/v1/auth/register"); // 排除
    }
}
```

### Web3 实战：JWT 认证拦截器

```java
@Slf4j
@Component
public class JwtInterceptor implements HandlerInterceptor {

    @Autowired
    private JwtTokenProvider jwtTokenProvider;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                             Object handler) throws Exception {
        // 预检请求（OPTIONS）直接放行
        if ("OPTIONS".equalsIgnoreCase(request.getMethod())) {
            return true;
        }

        // 从 Header 获取 Token
        String token = request.getHeader("Authorization");
        if (token == null || !token.startsWith("Bearer ")) {
            response.setStatus(401);
            response.setContentType("application/json;charset=UTF-8");
            response.getWriter().write("{\"code\":401,\"message\":\"未登录\"}");
            return false;
        }

        // 验证 Token
        try {
            token = token.substring(7);  // 去掉 "Bearer " 前缀
            String address = jwtTokenProvider.getAddressFromToken(token);
            request.setAttribute("address", address);  // 传给 Controller
            return true;
        } catch (Exception e) {
            response.setStatus(401);
            response.setContentType("application/json;charset=UTF-8");
            response.getWriter().write("{\"code\":401,\"message\":\"Token 无效或已过期\"}");
            return false;
        }
    }
}
```

## 2. Filter vs Interceptor

这是面试高频题。它们都可以在请求处理前后做事情。

| | Filter（过滤器） | Interceptor（拦截器） |
|---|---|---|
| 归属 | Servlet 规范 | Spring 框架 |
| 能访问 Spring Bean | 需要额外配置 | 可以直接 @Autowired |
| 能拿到 Controller 方法 | ❌ | ✅ |
| 执行顺序 | 先执行 | 后执行 |
| 用途 | 编码、安全、日志 | 权限、日志、性能 |

```
请求 → Filter → Interceptor.preHandle → Controller → Interceptor.postHandle
                                                         → Interceptor.afterCompletion
                                                         → Filter
```

## 3. 参数校验（Bean Validation）

告别手写的 if-else 校验！

```java
// 引入依赖
// spring-boot-starter-validation 已经包含在 spring-boot-starter-web 中

// 定义 DTO（Data Transfer Object）
package com.skillsbay.dto;

import jakarta.validation.constraints.*;
import lombok.Data;

@Data
public class RegisterRequest {

    @NotBlank(message = "钱包地址不能为空")
    @Pattern(regexp = "^0x[a-fA-F0-9]{40}$", message = "无效的以太坊地址")
    private String address;

    @NotBlank(message = "用户名不能为空")
    @Size(min = 2, max = 20, message = "用户名长度 2-20 个字符")
    private String username;

    @Email(message = "邮箱格式不正确")
    private String email;

    @Min(value = 18, message = "必须满 18 岁")
    @Max(value = 120, message = "年龄不能超过 120")
    private Integer age;

    @NotBlank(message = "密码不能为空")
    @Size(min = 6, max = 20, message = "密码长度 6-20 个字符")
    private String password;
}
```

### Controller 中使用 @Valid

```java
@RestController
@RequestMapping("/api/v1/auth")
public class AuthController {

    @PostMapping("/register")
    public Result<User> register(@Valid @RequestBody RegisterRequest request) {
        // 如果 @Valid 校验不通过，会抛出 MethodArgumentNotValidException
        // 由全局异常处理器统一处理
        User user = userService.register(request);
        return Result.success(user);
    }
}
```

### 常用校验注解

| 注解 | 说明 | 例子 |
|------|------|------|
| `@NotNull` | 不能为 null | `@NotNull String name` |
| `@NotBlank` | 不能为 null 且去掉空格后不能为空字符串 | 用户名 |
| `@NotEmpty` | 不能为 null 且不能为空集合/字符串 | `@NotEmpty List<String> ids` |
| `@Size(min, max)` | 字符串/集合长度范围 | `@Size(min=2, max=20)` |
| `@Min` / `@Max` | 最小值/最大值 | `@Min(18)` |
| `@Email` | 邮箱格式 | `@Email` |
| `@Pattern` | 正则 | `@Pattern(regexp="^0x[a-fA-F0-9]{40}$")` |
| `@Positive` | 必须为正数 | BigInteger 金额 |

## 4. 全局异常处理

```java
package com.skillsbay.common;

import jakarta.validation.ConstraintViolationException;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.stream.Collectors;

@Slf4j
@RestControllerAdvice  // 全局异常处理，覆盖所有 @RestController
public class GlobalExceptionHandler {

    // ====== 业务异常 ======
    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusinessException(BusinessException e) {
        log.warn("业务异常: {}", e.getMessage());
        return Result.error(e.getCode(), e.getMessage());
    }

    // ====== 参数校验失败 ======
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Result<Void> handleValidationException(MethodArgumentNotValidException e) {
        String message = e.getBindingResult().getFieldErrors().stream()
            .map(FieldError::getDefaultMessage)
            .collect(Collectors.joining(", "));
        log.warn("参数校验失败: {}", message);
        return Result.error(400, message);
    }

    // ====== 路径参数校验失败 ======
    @ExceptionHandler(ConstraintViolationException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Result<Void> handleConstraintViolationException(ConstraintViolationException e) {
        return Result.error(400, e.getMessage());
    }

    // ====== 其他异常（兜底） ======
    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public Result<Void> handleException(Exception e) {
        log.error("系统异常", e);
        return Result.error(500, "服务器内部错误");
    }
}
```

## 5. CORS 跨域配置

前后端分离项目，Vue 前端和 Java 后端不在同一个端口，需要解决跨域问题。

```java
package com.skillsbay.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.web.filter.CorsFilter;

@Configuration
public class CorsConfig {

    @Bean
    public CorsFilter corsFilter() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowCredentials(true);  // 允许携带 Cookie
        config.addAllowedOriginPattern("*");  // 允许所有来源（生产环境要限制）
        config.addAllowedHeader("*");  // 允许所有请求头
        config.addAllowedMethod("*");  // 允许所有方法 GET/POST/PUT/DELETE
        config.addExposedHeader("Authorization");  // 暴露 Token 头

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);  // 对所有 API 生效
        return new CorsFilter(source);
    }
}
```

**Vue 端的配置**（你熟悉的）：

```javascript
// vite.config.js
export default {
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8080',  // 代理到 Java 后端
        changeOrigin: true
      }
    }
  }
}
```

## 📝 本课作业

1. **拦截器**：写一个简单的日志拦截器，记录每个请求的耗时
2. **参数校验**：给昨天的 UserController 加上 @Valid 校验
3. **全局异常**：实现 GlobalExceptionHandler，统一处理异常
4. **CORS 配置**：配置 CORS，允许 localhost:5173 的跨域请求

## 🎯 检查点

- [ ] 会写拦截器（preHandle / afterCompletion）
- [ ] 理解 Filter 和 Interceptor 的区别
- [ ] 会用 @Valid + 校验注解
- [ ] 能写全局异常处理器（@RestControllerAdvice）
- [ ] 知道怎么配 CORS 跨域

## ⏭️ 下一课

Web 层学完了，接下来连接数据库 → [第10课：MyBatis-Plus 数据库操作](./day10-mybatis-plus.md)
