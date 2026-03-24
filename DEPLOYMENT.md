# 毕设排课系统详细部署文档

本文档面向“全新设备”的完整部署流程，目标是让开发者在没有历史环境的情况下，从零搭建并成功运行本项目。

## 1. 部署目标与项目组成

本仓库包含两个主要子项目：

- 后端：`Course-Arrangement/Course-Arrangement`（Spring Boot + Maven + MySQL）
- 前端：`course-crrangement-console`（Vue2 + Vue CLI）

运行后访问关系：

- 后端接口默认：`http://localhost:8081`
- 前端开发服务器默认：`http://localhost:8080`
- 前端通过 Axios 请求后端 `8081` 端口

## 2. 新设备基础要求

请先准备以下软件（建议版本）：

- Git `2.30+`
- JDK `1.8`（必须，项目 `pom.xml` 使用 `1.8`）
- Maven `3.6+`（建议 `3.8+`）
- MySQL `8.0`
- Node.js `18+`（建议 LTS 版本）与 npm

Windows 与 Linux/macOS 均可部署，命令示例优先给出通用写法，并补充 Windows PowerShell 示例。

## 3. 第一步：安装与校验基础环境

安装完成后，打开终端执行：

```bash
git --version
java -version
javac -version
mvn -version
mysql --version
node -v
npm -v
```

验收标准：

- `java`/`javac` 均显示 `1.8.x`
- `mvn -version` 能正确识别 JDK 路径
- `mysql` 命令可用
- `node`/`npm` 可用

如果 `mvn` 报找不到 JDK，请检查 `JAVA_HOME` 与 `PATH`。

## 4. 第二步：获取项目代码

```bash
git clone <你的远程仓库URL>
cd <仓库目录>
```

建议先查看根目录关键文件是否存在：

- `.gitignore`
- `README.md`
- `DEPLOYMENT.md`
- `Course-Arrangement/`
- `course-crrangement-console/`

## 5. 第三步：初始化数据库（MySQL）

### 5.1 创建数据库

登录 MySQL：

```bash
mysql -u root -p
```

在 MySQL 命令行中执行：

```sql
CREATE DATABASE IF NOT EXISTS course_arrangement
DEFAULT CHARACTER SET utf8mb4
COLLATE utf8mb4_general_ci;
```

### 5.2 导入初始化脚本

项目 SQL 文件路径：

- `Course-Arrangement/sql/course_arrangement.sql`

方式 A（先进入 mysql 再导入）：

```sql
USE course_arrangement;
SOURCE Course-Arrangement/sql/course_arrangement.sql;
```

方式 B（命令行一次性导入）：

```bash
mysql -u root -p course_arrangement < Course-Arrangement/sql/course_arrangement.sql
```

Windows PowerShell 示例：

```powershell
mysql -u root -p course_arrangement < .\Course-Arrangement\sql\course_arrangement.sql
```

## 6. 第四步：配置后端参数

后端配置文件：

- `Course-Arrangement/Course-Arrangement/src/main/resources/application.yml`

请重点检查并修改以下项：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/course_arrangement?serverTimezone=GMT%2b8
    username: root
    password: root

server:
  port: 8081

files:
  upload:
    path: D:/code/Course Arrangement/upload/
```

注意事项：

- `spring.datasource.*` 必须与你本机 MySQL 实际账号密码一致。
- `files.upload.path` 必须改成“当前设备存在且可写”的目录。
- 若路径不存在，请先手动创建目录。

推荐做法（避免敏感信息入库）：

- 保留仓库内通用配置；
- 本机私有账号密码写入 `application-local.yml`（该文件已被 `.gitignore` 忽略）；
- 启动时使用 `--spring.profiles.active=local`。

## 7. 第五步：启动后端服务

进入后端目录并构建：

```bash
cd Course-Arrangement/Course-Arrangement
mvn clean package -DskipTests
```

启动方式一（开发常用）：

```bash
mvn spring-boot:run
```

启动方式二（使用打包产物）：

```bash
java -jar target/CourseArrangement-0.0.1-SNAPSHOT.jar
```

后端启动成功标志：

- 控制台出现 Spring Boot 启动完成日志
- 浏览器访问 `http://localhost:8081`（接口项目通常不是页面，返回 404 也可能是正常现象，关键是服务在监听）

## 8. 第六步：启动前端服务

新开一个终端，进入前端目录：

```bash
cd course-crrangement-console
npm install
npm run serve
```

启动成功后通常会提示本地地址（通常 `http://localhost:8080`）。

本项目前端默认请求后端：

- `http://localhost:8081`

因此请确保后端已先启动，且端口保持一致。

## 9. 第七步：联调验证清单

建议按以下顺序验证：

1. 前端页面可访问（`http://localhost:8080`）
2. 登录接口请求成功（浏览器开发者工具 Network 可见）
3. 关键列表页可正常加载（课程/班级/教师/学生等）
4. 文件上传、导入导出等功能可访问到后端
5. 数据变更后，数据库中可查询到对应记录

## 10. 可选：生产环境部署思路

当前仓库更偏向开发/教学场景。若用于生产，建议最少做以下增强：

- 使用独立配置文件区分 `dev/test/prod`
- 数据库账号最小权限化，禁用 root 直连业务
- 前后端分离部署（Nginx 反向代理 + 后端 jar 服务）
- 增加 HTTPS、日志归档、健康检查与自动重启策略
- 引入 CI/CD（构建、测试、发布流水线）

## 11. 常见问题与处理

### 11.1 `Communications link failure` / 数据库连接失败

排查方向：

- MySQL 是否启动
- 端口是否为 `3306`
- 数据库名 `course_arrangement` 是否存在
- 用户名密码是否正确

### 11.2 `Access denied for user`

- 修正 `application.yml` 中账号密码
- 为该用户授予 `course_arrangement` 库权限

### 11.3 前端白屏或接口 404/500

- 确认后端已启动并监听 `8081`
- 检查前端请求地址是否仍是 `localhost:8081`
- 查看后端控制台报错栈定位接口异常

### 11.4 上传失败

- 检查 `files.upload.path` 目录是否存在
- 检查进程对该目录的写权限
- 避免路径中包含权限受限目录

### 11.5 Maven 下载依赖慢

- 配置可用 Maven 镜像源（团队统一 settings.xml）
- 清理损坏缓存后重试：删除本地仓库异常目录再构建

## 12. 新设备快速复现（最短路径）

如果你只想尽快跑起来，按这 8 条执行即可：

1. 安装 JDK8、Maven、MySQL8、Node18、Git
2. `git clone` 并进入仓库
3. 创建 `course_arrangement` 数据库
4. 导入 `Course-Arrangement/sql/course_arrangement.sql`
5. 修改后端 `application.yml` 的数据库账号密码与上传路径
6. 在后端目录执行 `mvn clean package -DskipTests && mvn spring-boot:run`
7. 在前端目录执行 `npm install && npm run serve`
8. 打开 `http://localhost:8080` 验证功能

---

如需，我可以继续给你补一份“生产环境发布版”文档（包含 Nginx、systemd/Windows 服务、日志切割、备份与回滚策略）。
