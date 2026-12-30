<div align="center">
  <img src="frontend/public/favicon.svg" alt="美悦沙龙花形品牌标识" width="88" height="88" />
  <h1>美悦沙龙 · Beauty Salon</h1>
  <p><strong>从预约接待、客户档案到门店销售、库存和美容师排班的美容沙龙管理工作台。</strong></p>
  <p><a href="README.md">English</a> · <strong>简体中文</strong></p>
  <p><img src="https://img.shields.io/badge/Vue-3-42b883" alt="Vue 3" /> <img src="https://img.shields.io/badge/Spring%20Boot-2.7.18-6db33f" alt="Spring Boot 2.7.18" /> <img src="https://img.shields.io/badge/UniApp-H5%20%7C%20WeChat-07c160" alt="UniApp H5 与微信小程序" /> <img src="https://img.shields.io/badge/MySQL-8-4479a1" alt="MySQL 8" /></p>
  <p><a href="docs/FEATURES.md"><strong>详细图文功能手册</strong></a> · <a href="docs/SETUP.md">部署与配置</a></p>
</div>

![美悦沙龙管理端首页：经营指标、预约和快捷入口](docs/screenshots/workspace.png)

*本地实际运行界面截图，数据为虚构演示数据。*

## 项目概览

美悦沙龙包含 Vue 管理工作台、Spring Boot 服务端与 UniApp 会员客户端。雾粉轻奢视觉规范贯穿桌面与移动端，在既有业务流程基础上统一操作体验。会员端支持浏览与预约选择流程，真实会员鉴权、短信和支付仍需接入及联验。

## 功能亮点

- **预约接待**：创建、查看、跟进预约，查看美容师日预约看板。
- **客户与会员**：客户档案、余额、积分、会员卡和充值记录。
- **门店运营**：服务项目、商品、库存出入库、订单及状态操作。
- **人员与营销**：美容师资料、排班、营销活动、优惠券。
- **系统管理**：门店管理、角色权限、操作日志与登录日志。
- **统一体验**：雾粉轻奢、36 枚原创图标、响应式导航及会员端四个 Tab。

## 截图与文档

| 文档 | 内容 |
| --- | --- |
| [详细图文功能手册](docs/FEATURES.md) | 管理端和 H5 实拍界面、操作流程及功能边界 |
| [部署与配置](docs/SETUP.md) | 本地运行、项目专属环境变量与验证 |
| [UI/UE 规范](docs/UI_GUIDELINES.md) | 品牌配色、排版、组件与图标系统 |
| [产品需求](docs/PRD.md) · [设计参考](docs/DESIGN.md) | 已有产品需求及架构设计参考 |

## 技术栈与目录

| 路径 | 技术栈 |
| --- | --- |
| `backend/` | Spring Boot 2.7.18、Maven、MyBatis-Plus 3.5.3.1、JWT、MySQL、Redis |
| `frontend/` | Vue 3、Vite 4、Element Plus、Pinia、Vue Router |
| `uniapp/` | UniApp、Vue 3、Pinia；支持 H5、微信小程序构建目标 |
| `docs/` | 功能手册、部署、UI 规范与实际截图 |

## 从源码运行

建议使用 JDK 17（已通过后端编译，Java 8 目标）、Maven、Node.js 18+、兼容的 MySQL 8 数据库和 Redis。当前仓库**不包含数据库初始化 SQL**，新建数据库须先取得并审核正确的结构脚本。

1. 按 [部署与配置](docs/SETUP.md) 设置独立的后端运行环境变量。
2. 在 `backend/` 执行 `mvn spring-boot:run`。
3. 在 `frontend/` 执行 `npm ci` 与 `npm run dev`。
4. 打开 `http://localhost:9084`，默认 API 为 `http://localhost:19084/api`。
5. 会员端 H5、小程序运行方法与已知限制见部署文档。

管理端、H5 和微信小程序构建已通过；34 项浏览器检查基于隔离的只读模拟接口，未连接正式数据库，也未进行小程序真机联验。

## 许可证

仓库没有 LICENSE 文件。原项目说明为仅供学习参考，不声称已经授予开源许可。
