# 美悦沙龙部署与本地开发

> 适用于当前仓库，不向正式数据库写入测试数据。原 README 中的 8080/3000 和初始化脚本路径已过时。

## 环境与版本

| 组件 | 仓库配置 |
| --- | --- |
| 后端 | Spring Boot 2.7.18；Java 编译目标 1.8，本次 JDK 17 离线 Maven 编译通过 |
| 数据访问 | MyBatis-Plus 3.5.3.1；MySQL Connector/J 8.0.33；Redis Session |
| 身份 | Spring Security、JJWT 0.11.5 |
| API | Springfox 3.0.0 |
| 管理端 | Vue 3.3 / Vite 4.4 / Element Plus 2.3，按 package-lock.json 安装 |
| 会员端 | Vue 3.4、UniApp（package.json 与 lockfile 定义版本）、Vite 5.2 |
| 推荐开发工具 | OpenIDEA；移动端 HBuilderX 或微信开发者工具 |

当前源码没有 SQL 初始化/自动迁移文件，也没有 Flyway 依赖。原 README 的 `backend/src/main/resources/db/migration/V1__init_schema.sql` 已不存在，不执行旧命令。新库须先由维护者提供与当前实体及 Mapper 对应的完整 schema，以及经授权的初始管理员。不要默认使用旧文档的初始账号密码。已有库须先备份并核对 schema、门店隔离字段和角色权限，不在正式库运行合成数据。

主要表（实体和 Mapper 参考）：`sys_user`、`crm_customer`、`pos_service`、`pos_membership_card`、`appointment`、`pos_order`、`pos_order_item`，以及美容师、排班、产品、库存、门店、优惠券、充值、权限和日志相关表。该清单不是可直接执行的 DDL。

## 专属环境变量

在 OpenIDEA 的 BeautySalonApplication → 运行/调试配置 → 环境变量中设置，部署则使用 Jpom 当前项目的环境变量；不要将实际密钥写入 Git 或共享配置。

| 变量 | 说明 |
| --- | --- |
| BEAUTY_SALON_SERVER_PORT | 默认 19084 |
| BEAUTY_SALON_DB_URL | 独立 JDBC URL，例如 `jdbc:mysql://127.0.0.1:3306/beauty_salon` |
| BEAUTY_SALON_DB_USERNAME | 数据库专用账号 |
| BEAUTY_SALON_DB_PASSWORD | 数据库密码 |
| BEAUTY_SALON_REDIS_HOST | 默认 localhost |
| BEAUTY_SALON_REDIS_PORT | 默认 6379 |
| BEAUTY_SALON_REDIS_PASSWORD | Redis 密码 |
| BEAUTY_SALON_REDIS_DATABASE | 默认 0；按本项目隔离规划选择 |
| BEAUTY_SALON_CORS_ORIGINS | 允许的前端来源，逗号分隔 |
| BEAUTY_SALON_JWT_SECRET | 独立高强度随机密钥，建议至少 64 位随机字符 |
| BEAUTY_SALON_JWT_EXPIRATION | Access Token 有效期，默认 7200000 毫秒 |
| BEAUTY_SALON_JWT_REFRESH_EXPIRATION | Refresh Token 有效期，默认 604800000 毫秒 |
| BEAUTY_SALON_SWAGGER_ENABLED | 开发可开启，生产设 false |

IDE 可粘贴格式（替换尖括号占位符，**不是有效凭据**）：

```text
BEAUTY_SALON_SERVER_PORT=19084;BEAUTY_SALON_DB_URL=jdbc:mysql://127.0.0.1:3306/beauty_salon;BEAUTY_SALON_DB_USERNAME=<独立账号>;BEAUTY_SALON_DB_PASSWORD=<密码>;BEAUTY_SALON_REDIS_HOST=127.0.0.1;BEAUTY_SALON_REDIS_PORT=6379;BEAUTY_SALON_REDIS_PASSWORD=<密码>;BEAUTY_SALON_REDIS_DATABASE=0;BEAUTY_SALON_CORS_ORIGINS=http://localhost:9084,http://127.0.0.1:9084;BEAUTY_SALON_JWT_SECRET=<强随机密钥>;BEAUTY_SALON_JWT_EXPIRATION=7200000;BEAUTY_SALON_JWT_REFRESH_EXPIRATION=604800000;BEAUTY_SALON_SWAGGER_ENABLED=false
```

不要全局注入 `SERVER_PORT`、`SPRING_DATASOURCE_*`、`SPRING_REDIS_*` 等通用变量，以免覆盖项目配置。启动检查仅告警，并非强制生产安全门槛；正式部署必须禁用默认凭据、限制数据库/Redis 暴露、启用 HTTPS，并限制 CORS。

## 后端启动

OpenIDEA 导入 `backend/pom.xml`，运行 `com.beautysalon.BeautySalonApplication`，类路径模块 backend，选择 JDK 17，填入上述变量。命令行等价：

```bash
cd backend
mvn clean package
mvn spring-boot:run
```

默认接口根地址 `http://localhost:19084/api`；Swagger 打开时访问 `http://localhost:19084/api/swagger-ui/`。只在已配置隔离数据库和授权账号时启动及验收。

## 管理端启动、构建

```bash
cd frontend
npm ci
npm run dev
npm run build
```

PC 本地端口 9084，Vite 把 /api 代理到 19084；如更改后端端口需同步检查 `frontend/vite.config.js`。构建产物 `frontend/dist/`；静态部署需配置 History 路由回退和 /api 反向代理，不写入实际生产地址或密钥。

## 会员端 H5、小程序

仓库提供 `uniapp/package.json` 的脚本：`npm ci` 后 `npm run dev:h5`、`npm run build:h5`、`npm run dev:mp-weixin`、`npm run build:mp-weixin`。本次 npm 版 UniApp 依赖尚未安装验证；实际用本机 HBuilderX 5.39 的 Vue3 编译器对 `uniapp/src/` 的隔离副本构建 H5 与微信小程序，均成功。可将源码作为 HBuilderX UniApp 工程打开；小程序真机需实际 AppID、合法域名、开发者工具及权限。

`uniapp/src/utils/request.js` 原有 `BASE_URL` 为 `http://localhost:8080/api`，与后端默认 19084 不一致；运行真实会员环境前需配置专属环境地址并审核合法域名。真实会员登录、注册、SMS 和支付未联验，不以管理端管理员 token 代替会员鉴权。

## 验收记录与未覆盖范围

2026-12-30：JDK17 Maven 离线编译成功（环境变量修改）；管理端 Vite 构建成功；HBuilderX H5/微信小程序分别编译成功。Chrome 隔离只读 fixture 完成 18 管理端页面 + 10 H5 页面 + 6 预约交互，共 34/34；无未捕获异常、无写请求。未运行真实业务库、微信真机及支付。正式环境发布、数据库 schema 审核、权限和业务闭环另行验收。

## 开发说明

后端 Controller、Service、Mapper 分层，使用 MyBatis-Plus 的实体与 Mapper；前端 `src/api/` 封装接口，`src/views/` 组织管理端页面、`src/styles/` 维护视觉主题。UniApp `src/pages/`、`src/store/`、`src/api/` 对应页面、状态和接口。设计及历史需求见 [PRD](PRD.md) 与 [DESIGN](DESIGN.md)，实际交付状态以 [功能手册](FEATURES.md) 为准。


## Jpom 自动构建部署（2026-12-30）

- main 推送或手动运行 GitHub Actions 触发后端、管理端两个独立 Jpom 构建。只使用仓库 Actions Secrets `JPOM_BACKEND_TRIGGER_URL`、`JPOM_FRONTEND_TRIGGER_URL`，不将触发令牌写入源码。
- 后端正式端口 19084，Jpom 使用显式 JVM 端口及 `BEAUTY_SALON_*` 专属运行环境变量；独立 Redis DB 14；生产数据库为已存在的 beauty_salon，专属 DB 账号仅拥有本库 DML 权限。
- Jpom 后端发布 JAR 后自动重启，管理端发布静态 dist。前端以同源 /api 反代后端。不要修改全局 SERVER_PORT。
- 移动端 H5/微信小程序仍独立构建：当前移动端 API 本地地址需专门调整后才能正式发布；不纳入本次 Jpom 自动发布。
- 上述配置不会执行数据库初始化或合成业务测试数据，发布结果以 Jpom 记录及实际服务检查为准。
