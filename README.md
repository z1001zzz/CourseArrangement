# 毕设排课系统（Course Arrangement）

一个基于 Spring Boot + MyBatis-Plus + MySQL 的高校排课管理系统，支持课程、班级、教室、教师、学生、课表与通知等模块管理，并提供排课相关约束下的数据维护与查询能力。  
仓库同时包含后端服务（Java）和前端管理台（Vue2）。

## 1. 项目简介

本项目主要用于高校教学排课场景，核心能力包括：

- 课表数据管理与查询（按角色/维度查看）
- 教学基础数据管理（班级、课程、教师、教室、学生）
- 系统管理（角色、菜单、字典、用户）
- 通知公告管理
- 文件上传/导入导出（如 Excel）

后端默认端口为 `8081`，前端通过 HTTP 调用后端接口（默认 `http://localhost:8081`）。

## 2. 技术栈与架构

### 后端（`Course-Arrangement/Course-Arrangement`）

- Java `8`
- Spring Boot `2.6.13`
- Maven
- MyBatis + MyBatis-Plus
- MySQL `8.x`
- Sa-Token（认证鉴权）
- Swagger（Springfox）

后端入口类（Main Class）：

- `com.chen.coursearrangement.CourseArrangementApplication`

### 前端（`course-crrangement-console`）

- Vue `2.6`
- Vue CLI `5`
- Element UI
- Axios

## 3. 前置环境要求

请先安装以下环境：

- JDK `1.8`
- Maven `3.6+`（建议 `3.8+`）
- MySQL `8.0`
- Node.js `18+`（建议与 npm 配套）
- Git `2.30+`

## 4. 数据库准备

项目提供 SQL 初始化脚本：

- `Course-Arrangement/sql/course_arrangement.sql`

请先创建数据库并导入脚本（示例）：

```bash
# 登录 MySQL
mysql -u root -p

# 在 MySQL 中执行
CREATE DATABASE IF NOT EXISTS course_arrangement DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
USE course_arrangement;
SOURCE Course-Arrangement/sql/course_arrangement.sql;
```

> Windows PowerShell 下也可以直接：
>
> ```powershell
> mysql -u root -p course_arrangement < .\Course-Arrangement\sql\course_arrangement.sql
> ```

## 5. 本地配置说明（重要）

后端配置文件位于：

- `Course-Arrangement/Course-Arrangement/src/main/resources/application.yml`

至少需要确认以下配置与你本机一致：

- `spring.datasource.url`
- `spring.datasource.username`
- `spring.datasource.password`
- `files.upload.path`（上传目录建议改为你本机可写路径）

## 6. 快速开始（从 clone 到运行）

### 6.1 克隆仓库

```bash
git clone <你的仓库地址>
cd <仓库目录>
```

### 6.2 启动后端

```bash
cd Course-Arrangement/Course-Arrangement
mvn clean package -DskipTests
mvn spring-boot:run
```

或使用 jar 运行：

```bash
cd Course-Arrangement/Course-Arrangement
mvn clean package -DskipTests
java -jar target/CourseArrangement-0.0.1-SNAPSHOT.jar
```

后端默认地址：

- `http://localhost:8081`

### 6.3 启动前端（可选，但推荐）

新开一个终端：

```bash
cd course-crrangement-console
npm install
npm run serve
```

前端默认开发地址（Vue CLI 通常为）：

- `http://localhost:8080`

## 7. 项目结构说明

```text
.
├─ Course-Arrangement/
│  ├─ Course-Arrangement/                 # Spring Boot 后端主工程
│  │  ├─ pom.xml                          # Maven 构建配置
│  │  ├─ src/main/java/com/chen/coursearrangement
│  │  │  ├─ controller/                   # 接口层
│  │  │  ├─ service/                      # 业务层
│  │  │  ├─ mapper/                       # MyBatis Mapper 接口
│  │  │  ├─ entity/                       # 实体类
│  │  │  ├─ config/                       # 配置类（MyBatis、Sa-Token、Swagger 等）
│  │  │  └─ CourseArrangementApplication.java  # 启动入口
│  │  └─ src/main/resources
│  │     ├─ application.yml               # 应用配置
│  │     └─ mapper/                       # Mapper XML
│  └─ sql/
│     └─ course_arrangement.sql           # 数据库初始化脚本
└─ course-crrangement-console/            # Vue2 前端工程
   ├─ package.json
   └─ src/
```

## 8. 常见问题

- 后端启动失败：先检查 MySQL 是否已启动、数据库是否已导入、`application.yml` 账号密码是否正确。
- 文件上传失败：检查 `files.upload.path` 是否存在且可写。
- 前端请求失败：确认后端已在 `8081` 端口运行。

## 9. 许可证

如需开源发布，建议补充 `LICENSE` 文件（例如 MIT）。
