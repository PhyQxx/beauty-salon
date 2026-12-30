<div align="center">
  <img src="frontend/public/favicon.svg" alt="Beauty Salon floral mark" width="88" height="88" />
  <h1>Beauty Salon</h1>
  <p><strong>A beauty salon management workspace, from appointments and customer profiles to sales, inventory and staff scheduling.</strong></p>
  <p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>
  <p><img src="https://img.shields.io/badge/Vue-3-42b883" alt="Vue 3" /> <img src="https://img.shields.io/badge/Spring%20Boot-2.7.18-6db33f" alt="Spring Boot 2.7.18" /> <img src="https://img.shields.io/badge/UniApp-H5%20%7C%20WeChat-07c160" alt="UniApp H5 and WeChat" /> <img src="https://img.shields.io/badge/MySQL-8-4479a1" alt="MySQL 8" /></p>
  <p><a href="docs/FEATURES.md"><strong>Illustrated feature guide (中文)</strong></a> · <a href="docs/SETUP.md">Setup &amp; deployment</a></p>
</div>

![Beauty Salon dashboard with appointment and operation panels](docs/screenshots/workspace.png)

*Actual local browser capture using fictional demonstration data.*

## Overview

Beauty Salon combines a Vue management workspace, a Spring Boot API and a UniApp member-facing client. The Mist Rose visual system unifies the desktop and mobile experience while keeping the existing workflows. The member client supports browsing and the appointment selection flow; real member authentication, SMS and live payment still require integration.

## Highlights

- **Appointment operations** — create, review and track appointments; inspect the daily beautician timeline.
- **CRM & membership** — customer profiles, balances, points, membership cards and recharge records.
- **Store operations** — services, products, stock movements, and orders with status-aware actions.
- **Staff & campaigns** — beautician records, scheduling, campaigns and coupons.
- **Administration** — store management, role permissions, and operation and login logs.
- **Unified UI** — rose-tinted design, 36 original icons, responsive management navigation and four mobile tabs.

## Screenshots and documentation

| Resource | Description |
| --- | --- |
| [Illustrated feature guide](docs/FEATURES.md) | Management and H5 screens, workflows and current limitations |
| [Setup & deployment](docs/SETUP.md) | Local configuration, project-specific environment variables and validation |
| [UI guidelines](docs/UI_GUIDELINES.md) | Color, typography, components and icon system |
| [PRD](docs/PRD.md) · [Design](docs/DESIGN.md) | Existing product and architecture design references |

## Technology and repository layout

| Path | Stack |
| --- | --- |
| `backend/` | Spring Boot 2.7.18, Maven, MyBatis-Plus 3.5.3.1, JWT, MySQL, Redis |
| `frontend/` | Vue 3, Vite 4, Element Plus, Pinia, Vue Router |
| `uniapp/` | UniApp, Vue 3, Pinia; H5 and WeChat Mini Program targets |
| `docs/` | User guide, setup, UI guidelines and actual screenshots |

## Run from source

Use JDK 17 for the verified backend compilation (Java 8 target), Maven, Node.js 18+, a compatible MySQL 8 schema and Redis. The current repository **does not contain a database initialization SQL script**. Obtain a reviewed schema before running against a new database.

1. Configure the isolated backend environment as described in [Setup & deployment](docs/SETUP.md).
2. From `backend/`, run `mvn spring-boot:run`.
3. From `frontend/`, run `npm ci` and `npm run dev`.
4. Open `http://localhost:9084`; the default API is `http://localhost:19084/api`.
5. For the member client, see the H5/Mini Program instructions and limitations in the setup guide.

The management production build, H5 and WeChat Mini Program builds passed; the 34 browser checks used isolated read-only fixtures, not a production database or a real Mini Program device.

## License

No LICENSE file is present. The existing project README stated that the project is for learning/reference; no open-source license grant is asserted.
