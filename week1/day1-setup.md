# 第1课：环境搭建 + Hello World

> 学习时间：1-2小时 | 难度：⭐

## 📋 本课目标

- 安装 JDK 17 开发环境
- 配置 IntelliJ IDEA
- 理解 Maven 项目结构
- 写出第一个 Spring Boot 程序

## 🔄 前端类比

| 前端概念 | Java 对应 |
|---------|----------|
| Node.js | JDK（Java Development Kit） |
| npm / pnpm | Maven（依赖管理 + 构建） |
| `package.json` | `pom.xml` |
| `node_modules/` | Maven 本地仓库 `~/.m2/` |
| VS Code | IntelliJ IDEA |
| `npm run dev` | `mvn spring-boot:run` |
| `create-react-app` | Spring Initializr |

## 1. 安装 JDK 17

### Windows 安装

```bash
# 1. 下载 JDK 17（国内清华镜像）
# https://mirrors.tuna.tsinghua.edu.cn/Adoptium/17/jdk/x64/windows/

# 2. 双击安装，记住安装路径（例如 C:\Program Files\Eclipse Adoptium\jdk-17.0.9.9-hotspot\）

# 3. 验证安装
java -version
# 输出类似：openjdk version "17.0.9" 2023-10-17

javac -version
# 输出：javac 17.0.9
```

### 配置环境变量（Windows）

```bash
# 1. 打开"系统属性" → "环境变量"
# 2. 新建系统变量 JAVA_HOME = C:\Program Files\Eclipse Adoptium\jdk-17.0.9.9-hotspot\
# 3. 编辑 Path，添加 %JAVA_HOME%\bin
# 4. 重新打开终端验证
```

### 配置国内 Maven 镜像

创建 `C:\Users\Administrator\.m2\settings.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings>
  <mirrors>
    <!-- 阿里云 Maven 镜像 -->
    <mirror>
      <id>aliyun</id>
      <mirrorOf>central</mirrorOf>
      <name>阿里云公共仓库</name>
      <url>https://maven.aliyun.com/repository/public</url>
    </mirror>
  </mirrors>
</settings>
```

## 2. 安装 IntelliJ IDEA

### 推荐：IntelliJ IDEA Community（免费）

```bash
# 1. 下载 Community 版
# https://www.jetbrains.com/idea/download/

# 2. 安装插件（File → Settings → Plugins）
# - Spring Boot Helper（推荐）
# - MyBatisX（MyBatis-Plus 配套）
# - Lombok
# - Chinese (Simplified) Language Pack（可选中文包）
```

### 替代：VS Code（前端开发者可能更熟悉）

```bash
# 安装扩展：
# - Extension Pack for Java
# - Spring Boot Extension Pack
# - Lombok Annotations Support
```

## 3. 第一个 Spring Boot 项目

### 方式1：Spring Initializr（推荐）

打开浏览器访问 https://start.spring.io/（或国内 https://start.springboot.io/）

选择：
- Project: Maven
- Language: Java
- Spring Boot: 3.2.x
- Java: 17
- Dependencies: Spring Web, Lombok

或直接用 IDEA 创建：
`File → New → Project → Spring Initializr`

### 方式2：手动创建

```bash
# 1. 创建项目目录
cd D:\web3project\java
mkdir hello-springboot
cd hello-springboot

# 2. 创建 pom.xml（见下方）
```

### pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- Spring Boot 父工程：统一管理版本 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
    </parent>

    <groupId>com.skillsbay</groupId>
    <artifactId>hello-springboot</artifactId>
    <version>1.0.0</version>
    <name>hello-springboot</name>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- Spring Boot Web Starter：内置 Tomcat + Spring MVC -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Lombok：简化代码，告别 getter/setter -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>

        <!-- Spring Boot Test -->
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

## 4. 编写 Hello World

### 项目结构

```
hello-springboot/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/skillsbay/
    │   │       ├── HelloSpringbootApplication.java   ← 启动类
    │   │       └── controller/
    │   │           └── HelloController.java           ← 控制器
    │   └── resources/
    │       └── application.yml                        ← 配置文件
    └── test/
        └── java/
            └── com/skillsbay/
                └── HelloSpringbootApplicationTests.java
```

### HelloSpringbootApplication.java（启动类）

```java
package com.skillsbay;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * @SpringBootApplication = @Configuration + @EnableAutoConfiguration + @ComponentScan
 * 这是整个 Spring Boot 应用的入口
 */
@SpringBootApplication
public class HelloSpringbootApplication {

    public static void main(String[] args) {
        // 就这一行代码，启动整个 Web 服务！比 Django 还简单
        SpringApplication.run(HelloSpringbootApplication.class, args);
    }
}
```

### HelloController.java（控制器）

```java
package com.skillsbay.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.time.LocalDateTime;
import java.util.Map;

/**
 * @RestController = @Controller + @ResponseBody
 * 表示这个类返回 JSON 而不是页面模板
 */
@RestController
@RequestMapping("/api/v1")
public class HelloController {

    // @GetMapping 定义了 HTTP GET 请求的路由
    @GetMapping("/hello")
    public Map<String, Object> hello() {
        return Map.of(
            "message", "Hello, Java Web3!",
            "timestamp", LocalDateTime.now().toString(),
            "status", "running"
        );
    }

    // 类比 Vue Router: { path: '/api/v1/ping', name: 'ping' }
    @GetMapping("/ping")
    public String ping() {
        return "pong";
    }
}
```

### application.yml（配置文件）

```yaml
server:
  port: 8080

spring:
  application:
    name: hello-springboot
```

## 5. 运行和测试

```bash
# 方式1：命令行运行
cd D:\web3project\java\hello-springboot
mvn spring-boot:run

# 方式2：IDEA 中直接运行
# 右键 HelloSpringbootApplication.java → Run

# 方式3：打包成 jar 运行
mvn clean package -DskipTests
java -jar target/hello-springboot-1.0.0.jar
```

浏览器访问：
- http://localhost:8080/api/v1/hello
- http://localhost:8080/api/v1/ping

你应该看到：

```json
{
    "message": "Hello, Java Web3!",
    "timestamp": "2025-05-25T17:30:00",
    "status": "running"
}
```

## 📝 本课作业

1. **环境搭建**：安装 JDK 17 + IDEA + 配置 Maven 阿里云镜像
2. **Hello World**：创建一个 Spring Boot 项目，运行起来
3. **添加路由**：新增一个 `/api/v1/info` 接口，返回你的名字、年限、学习目标
4. **配置端口**：把端口改成 9090 并验证

## 🎯 检查点

- [ ] JDK 17 安装成功（`java -version`）
- [ ] Maven 配置了阿里云镜像
- [ ] 第一个 Spring Boot 项目能运行
- [ ] 能访问 http://localhost:8080/api/v1/hello
- [ ] 理解 pom.xml 结构
- [ ] 会用 IDEA 运行项目

## ⏭️ 下一课

环境搭好了，接下来学 Java 基础语法 → [第2课：变量、类型、运算符](./day2-basics.md)
