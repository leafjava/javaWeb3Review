# 第23课：Docker + CI/CD

> 学习时间：3-4小时 | 难度：⭐⭐⭐

## 📋 本课目标

- 编写 Spring Boot 项目的 Dockerfile（多阶段构建）
- 用 Docker Compose 编排 MySQL + Redis + App
- 配置 GitHub Actions 自动构建和部署
- 了解阿里云容器镜像服务（国内友好）

## 🔄 前端类比

| Vue / 前端 | Java 后端 |
|-----------|----------|
| `npm run build` → `dist/` | `mvn package` → `.jar` |
| Vercel / Netlify 部署 | Docker + 云服务器 |
| `docker-compose.yml`（前端 + Nginx） | `docker-compose.yml`（App + MySQL + Redis）|
| GitHub Actions 自动部署到 Vercel | GitHub Actions 自动构建 Docker 镜像 |
| `.env.production` | 环境变量 / `application-prod.yml` |

## 1. Dockerfile（多阶段构建）

```dockerfile
# Dockerfile
# 第一阶段：构建（用 Maven 编译成 jar）
FROM maven:3.9-eclipse-temurin-17-alpine AS builder

WORKDIR /app
COPY pom.xml .
# 利用 Docker 缓存，先下载依赖
RUN mvn dependency:go-offline -B

COPY src ./src
RUN mvn clean package -DskipTests -B

# 第二阶段：运行（只需要 JRE，镜像更小）
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# 创建非 root 用户（安全）
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# 从第一阶段复制 jar
COPY --from=builder /app/target/*.jar app.jar

# 暴露端口
EXPOSE 8080

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1

# 启动
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### .dockerignore

```
target/
.idea/
*.iml
logs/
*.log
.git/
.gitignore
README.md
```

### 构建和推送

```bash
# 构建镜像
docker build -t skillsbay-api:1.0.0 .

# 运行
docker run -d \
  -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e DB_URL=jdbc:mysql://host.docker.internal:3306/skillsbay \
  -e DB_USERNAME=root \
  -e DB_PASSWORD=password \
  skillsbay-api:1.0.0

# 推送到阿里云容器镜像服务（国内快）
docker tag skillsbay-api:1.0.0 registry.cn-shenzhen.aliyuncs.com/skillsbay/api:1.0.0
docker push registry.cn-shenzhen.aliyuncs.com/skillsbay/api:1.0.0
```

## 2. Docker Compose（一键启动全部服务）

```yaml
# docker-compose.yml
version: '3.8'

services:
  # ====== MySQL ======
  mysql:
    image: mysql:8.0
    container_name: skillsbay-mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD:-root}
      MYSQL_DATABASE: skillsbay
      MYSQL_CHARSET: utf8mb4
      TZ: Asia/Shanghai
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
      - ./sql/init.sql:/docker-entrypoint-initdb.d/init.sql  # 初始化 SQL
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ====== Redis ======
  redis:
    image: redis:7-alpine
    container_name: skillsbay-redis
    command: redis-server --appendonly yes
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ====== Spring Boot App ======
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: skillsbay-api
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/skillsbay?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai
      - SPRING_DATASOURCE_USERNAME=root
      - SPRING_DATASOURCE_PASSWORD=${DB_PASSWORD:-root}
      - SPRING_DATA_REDIS_HOST=redis
      - JWT_SECRET=${JWT_SECRET}
      - ETH_RPC_URL=${ETH_RPC_URL}
      - TZ=Asia/Shanghai
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

volumes:
  mysql_data:
  redis_data:
```

```bash
# 启动全部服务
docker compose up -d

# 查看日志
docker compose logs -f app

# 停止
docker compose down

# 重新构建
docker compose up -d --build
```

## 3. GitHub Actions CI/CD

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  # ====== 1. 编译 + 测试 ======
  build-and-test:
    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: test123
          MYSQL_DATABASE: skillsbay_test
        ports:
          - 3306:3306
        options: >-
          --health-cmd "mysqladmin ping -h localhost"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: maven

      - name: Build with Maven
        run: mvn clean package -B

      - name: Run Tests
        run: mvn test -B
        env:
          SPRING_DATASOURCE_URL: jdbc:mysql://localhost:3306/skillsbay_test
          SPRING_DATASOURCE_USERNAME: root
          SPRING_DATASOURCE_PASSWORD: test123

      - name: Upload Test Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: target/surefire-reports/

  # ====== 2. 构建 Docker 镜像 ======
  docker-build:
    needs: build-and-test
    if: github.ref == 'refs/heads/main'  # 仅 main 分支
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Build Docker Image
        run: |
          docker build -t skillsbay-api:${{ github.sha }} .
          docker tag skillsbay-api:${{ github.sha }} skillsbay-api:latest

      # 推送到阿里云容器镜像服务
      - name: Login to Alibaba Cloud ACR
        uses: aliyun/acr-login@v1
        with:
          login-server: registry.cn-shenzhen.aliyuncs.com
          username: ${{ secrets.ALIYUN_DOCKER_USERNAME }}
          password: ${{ secrets.ALIYUN_DOCKER_PASSWORD }}

      - name: Push Docker Image
        run: |
          docker tag skillsbay-api:${{ github.sha }} registry.cn-shenzhen.aliyuncs.com/skillsbay/api:${{ github.sha }}
          docker push registry.cn-shenzhen.aliyuncs.com/skillsbay/api:${{ github.sha }}
```

## 4. 国内部署建议

### 阿里云 ECS 部署

```bash
# 1. 登录 ECS
ssh root@your-server-ip

# 2. 安装 Docker
curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun
systemctl start docker
systemctl enable docker

# 3. 安装 Docker Compose
curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

# 4. 拉取并运行
mkdir /opt/skillsbay && cd /opt/skillsbay
# 复制 docker-compose.yml
docker compose up -d

# 5. 配置 Nginx 反向代理（可选）
# /etc/nginx/conf.d/skillsbay.conf
# server {
#     listen 80;
#     server_name api.skillsbay.com;
#     location / {
#         proxy_pass http://localhost:8080;
#         proxy_set_header Host $host;
#         proxy_set_header X-Real-IP $remote_addr;
#     }
# }
```

## 📝 本课作业

1. **Dockerfile**：给你的 Spring Boot 项目写一个多阶段构建的 Dockerfile
2. **Docker Compose**：编写 docker-compose.yml，编排 App + MySQL + Redis
3. **本地验证**：用 `docker compose up` 在本地跑起来
4. **GitHub Actions**：配置 CI 流程（编译 + 测试 + 构建镜像）

## 🎯 检查点

- [ ] 能写多阶段构建的 Dockerfile
- [ ] 会用 Docker Compose 编排服务
- [ ] 理解 HEALTHCHECK 和 depends_on
- [ ] 了解 GitHub Actions 的基本配置
- [ ] 能把项目容器化运行起来

## ⏭️ 下一课

部署搞定了，接下来准备面试 → [第24课：Java 面试高频题](./day24-interview.md)
