<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 0510546571f8 -->
<div dir="ltr" lang="zh-CN" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / shop-3d-web" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/shop-3d-web" />
  <meta itemprop="programmingLanguage" content="TypeScript, TSX, Next.js 16 App Router, Three.js, Tailwind CSS 4, Playwright" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="zh-CN" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**官方语言 (7/7):** [English](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.ja.md)

> **架构角色** (`frontend-engineering` · `REPO-015`): 基于 Next.js 16.3.8 / React 19.2.4 / Three.js 0.185.1 构建的 3D RGB（`سه‌بعدی متا`）3D 数字资产商城前台与管理后台，包含 38 个 App Router 页面（含 16 个 `/admin/*` 管理页）、交互式 GLB 3D 预览器（`AvatarViewer`）、Laravel Sanctum XSRF 客户端与 23 个 Playwright E2E 测试。
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `shop-3d-web` (`REPO-015`)

**3D RGB（`سه‌بعدی متا`）3D 模型、虚拟化身与材质数字资产商城官方前端**（`WORLD-OF-METARANG/shop-3d-web`，编号 `REPO-015`，包名 `3drgb-frontend@0.1.0`，协议 `GNU AGPL-3.0-only`），对接 `WORLD-OF-METARANG/shop-3d-api`（`/api/v1`，OpenAPI 3.1.0）。基于 **Next.js 16.3.8**（`output: 'standalone'`）、**React 19.2.4**、**TypeScript 5**、**Tailwind CSS 4**、**Three.js 0.185.1**、**Sentry Next.js** 与 **Playwright 1.62** 构建，覆盖 **38 个 App Router 页面**（22 个商城与买家中心页 + 16 个 `/admin/*` 管理后台页）及 2 个路由处理器（`/api/health`、`/api/sentry-test`）。

---

## 1. 架构角色与 4D 治理分类矩阵

| 治理维度 | 源码核验基准值 | 证据来源 |
| :--- | :--- | :--- |
| **仓库编号与标识** | `REPO-015` · `WORLD-OF-METARANG/shop-3d-web` | `audit-engine/catalog/index-40-repos.json` |
| **包名与版本** | `3drgb-frontend@0.1.0` (`next@16.3.8` + `react@19.2.4` + `three@^0.185.1`) · `GNU AGPL-3.0-only` | `package.json` / `composer.json`, `LICENSE` |
| **科学分支** | `frontend-engineering` (`stage5b-portals`, Wave `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **执行平面** | `Web-Portal-SSR-SPA` · `nextjs16-standalone-threejs-storefront` | `next.config.ts` / `vite.config.js` / `Dockerfile` |
| **关键等级与就绪度** | `Tier-2-Core-Domain` · **85%** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **基线提交 SHA (`main`)** | `f30023c647be6fef5e41de82a727929baaafe7f8` (`origin/main`) | `git rev-parse origin/main` |
| **代码库规模** | `238` tracked files · `15,133` non-test LOC · `342` test LOC (`15,475` total) | Direct Git + AST scan |
| **导出符号与自动化测试** | **`357`** indexed symbols (`152` modules) · **`23`** test cases (`12` files) | `code-graph/snapshots/repos/shop-3d-web.symbols.json` |
| **映射的 Bale 工作组** | `repo:shop-3d-web` (`github-bale-router/kv-seed.json`) | `github-bale-router/kv-seed.json` |
| **原子锁关联仓库** | `shop-3d-api`, `sso-core`, `assets-3d-models`, `shared-sdk`, `i18n-engine`, `ui-ux`, `ci-actions` | `repo-topology/topology/edges.json` |

---

## 2. 跨仓库架构与运行时执行流

### 2.1 跨仓库拓扑与爆炸半径流程图

```mermaid
flowchart LR
    subgraph Browser["3D Marketplace Browser (Next.js 16.3.8 / React 19.2.4)"]
        STORE["Storefront & Checkout UI (22 Pages)\nProducts · Categories · Cart · Orders · Tickets"]
        ADMIN["Admin Backoffice UI (16 /admin/* Pages)\nRequireAuth Client Gate (user.role === 'admin')"]
        WEBGL["Three.js 0.185.1 AvatarViewer\nWebGLRenderer · GLTFLoader · OrbitControls (.glb)"]
        CLIENT["API Client (lib/api-client.ts)\nSanctum XSRF-TOKEN + credentials: include"]
    end

    subgraph NextHost["Next.js Standalone Server (:3000)"]
        PRX["proxy.ts (Pass-Through Matcher)"]
        RW["next.config.ts Rewrites (/sitemap/* -> API)"]
        APIH["Route Handlers (/api/health, /api/sentry-test)"]
    end

    subgraph Backend["Upstream Marketplace & Identity"]
        S3API["shop-3d-api (Laravel 13 OpenAPI 3.1.0 /api/v1)"]
        SSO["sso-core (Time-Tunnel OAuth /auth/redirect)"]
        ASSETS["assets-3d-models (GLB / Texture Storage)"]
    end

    STORE --> CLIENT --> S3API
    ADMIN --> CLIENT
    STORE --> WEBGL --> ASSETS
    CLIENT -. "OAuth Redirect" .-> SSO
    NextHost --> S3API
```

### 2.2 运行时请求与身份认证时序图

```mermaid
sequenceDiagram
    autonumber
    participant User as Buyer / Admin Browser
    participant App as shop-3d-web (Next.js 16 App Router)
    participant API as shop-3d-api (Laravel /api/v1)
    participant SSO as sso-core (Time-Tunnel OAuth)
    participant GLB as Three.js AvatarViewer

    User->>App: GET /products/[sku]
    App->>API: Server Fetch /api/v1/products/{sku} (API_INTERNAL_URL)
    API-->>App: Product JSON + long_description + 3D previews
    App->>GLB: IntersectionObserver triggers GLTFLoader (/home-page/3dfiles/avatar.glb)
    User->>App: Click Login or navigate to /admin/dashboard
    App->>API: GET /auth/redirect?intended=...
    API-->>SSO: Time-Tunnel OAuth Authorization Flow
    SSO-->>API: Authorized Session Cookie (laravel_session)
    App->>API: GET /sanctum/csrf-cookie -> POST /api/v1/cart (X-XSRF-TOKEN + credentials: include)
    API-->>App: { data: CartResource, message: "..." }
```

---

## 3. 代码库解剖与核心导出符号总表

下表基于 `origin/main` 静态 AST 扫描结果，索引了主要架构入口、安全中间件、API 客户端及核心生产模块（完整符号快照归档于 `WORLD-OF-METARANG/code-graph`）。

| 文件路径 | 代码行数 | 类型 | 导出符号 / 核心职责 |
| :--- | :---: | :--- | :--- |
| `.github/workflows/metarang-core.yml` | 60 | `workflow` | `MetaRang Unified Governance & CI` |
| `next.config.ts` | 54 | `ts` | *(entrypoint / config)* |
| `proxy.ts` | 24 | `ts` | `proxy`, `config` |
| `app/layout.tsx` | 57 | `tsx` | `generateMetadata`, `RootLayout` |
| `app/page.tsx` | 215 | `tsx` | `metadata`, `HomePage` |
| `app/products/page.tsx` | 132 | `tsx` | `metadata`, `ProductsPage` |
| `app/products/[sku]/page.tsx` | 126 | `tsx` | `generateMetadata`, `ProductDetailsPage` |
| `app/cart/page.tsx` | 10 | `tsx` | `metadata`, `Page` |
| `app/checkout/page.tsx` | 10 | `tsx` | `metadata`, `CheckoutPage` |
| `app/admin/dashboard/page.tsx` | 15 | `tsx` | `metadata`, `AdminDashboardPage` |
| `app/api/health/route.ts` | 19 | `ts` | `dynamic`, `GET` |
| `app/api/sentry-test/route.ts` | 21 | `ts` | `dynamic`, `GET` |
| `lib/api-client.ts` | 131 | `ts` | `ApiEnvelope`, `ApiError`, `apiFetch`, `getApiBaseUrl`, `prepareCsrfForUpload` |
| `lib/auth.ts` | 69 | `ts` | `AuthUser`, `getUser`, `logout`, `loginRedirect`, `registerRedirect` |
| `lib/auth-context.tsx` | 88 | `tsx` | `AuthProvider`, `useAuth` |
| `lib/sanitize-html.ts` | 147 | `ts` | `sanitizeHtml` |
| `components/auth/RequireAuth.tsx` | 44 | `tsx` | `RequireAuth` |
| `components/home/AvatarViewer.tsx` | 162 | `tsx` | `AvatarViewer` |
| `components/layout/AppShell.tsx` | 113 | `tsx` | `AppShell` |
| `components/admin/ProductForm.tsx` | 647 | `tsx` | `ProductForm` |
| `components/layout/SideNav.tsx` | 593 | `tsx` | `SideNav` |
| `components/product/ProductGalleryActions.tsx` | 475 | `tsx` | `ProductGalleryActions` |
| `components/admin/ProductFileUpload.tsx` | 442 | `tsx` | `ProductFileUpload` |
| `lib/seo.ts` | 419 | `ts` | `getSiteUrl`, `organizationId`, `websiteId`, `absoluteUrl`, `publicAssetUrl`, `createOrganizationSchema` |
| `components/product/Reviews.tsx` | 411 | `tsx` | `Reviews` |
| `app/tickets/[ticket]/ShowTicketPageClient.tsx` | 360 | `tsx` | `ShowTicketPageClient` |

---

## 4. 跨仓库契约、SDK 绑定与安全核验矩阵

本次文档波次在不改动任何生产运行代码的前提下，逐行核验了所有跨仓库契约、后端 API 协议、认证边界、XSS/CSP 防护以及生态库（`shared-sdk`、`i18n-engine`、`ui-ux`）接入状态。

| 契约 / 安全核验维度 | 源码实测状态 | 审计定位 |
| :--- | :--- | :--- |
| **Upstream OpenAPI 3.1.0 (`shop-3d-api`)** | Consumes `/api/v1/*`, `/sanctum/csrf-cookie`, `/auth/redirect`, and rewrites `/sitemap/:path*` to `API_INTERNAL_URL || NEXT_PUBLIC_API_URL` (`lib/api-client.ts`, `next.config.ts:11-23`) | `lib/api-client.ts:32-118`, `next.config.ts:7-23` |
| **3D WebGL Viewer (`AvatarViewer.tsx`)** | Lazy-imports `three@0.185.1`, `GLTFLoader`, and `OrbitControls` via `IntersectionObserver` to load `/home-page/3dfiles/avatar.glb` at 24fps; `PERF-S3W-01`: misses geometry/material/texture GPU disposal on unmount | `components/home/AvatarViewer.tsx:16-150` |
| **HTTP Security Headers & CSP (`SEC-S3W-01`)** | Defines **0** security headers in `next.config.ts` (missing CSP, HSTS, `X-Frame-Options`, `nosniff`, `Referrer-Policy`) and permits `https://**.example.com/storage/**` in `images.remotePatterns` | `next.config.ts:4-40` |
| **HTML Sanitization (`SEC-S3W-02`)** | `ProductDetailTabs.tsx:60` uses hand-rolled regex `sanitizeHtml()` (`lib/sanitize-html.ts:134-147`) into `dangerouslySetInnerHTML` — queued to migrate to `isomorphic-dompurify` (`MR-S3W-01`); `JsonLd.tsx:13` safely escapes `<` | `lib/sanitize-html.ts:134-147` |
| **Auth & `/admin/*` Boundary (`SEC-S3W-04`)** | Next.js 16 `proxy.ts:1-24` is a no-op (`NextResponse.next()`); `/admin/*` relies on client-side `RequireAuth` (`user.role === 'admin'`) using cross-origin Sanctum cookies (`credentials: 'include'`) | `proxy.ts:10-24`, `RequireAuth.tsx:19-44` |
| **Lockfile Supply Chain (`SEC-S3W-03`)** | `package-lock.json` contains **202** `package-mirror.liara.ir` tarball URLs causing `npm ci` to fail with `EALLOWREMOTE` on npm v12; redirecting to `registry.npmjs.org` yields clean `tsc`, `lint`, and `next build` | `package-lock.json` (`202` hits) |
| **Dark-Mode, RTL & SDK Parity (`SEC-S3W-05`)** | Hardcoded `<html lang="fa-IR" dir="rtl">` (`0/7` `i18n-engine`, `0` `@world-of-metarang/shared-sdk`); `AppShell.tsx:18` initializes Light Mode (`useState(false)`) before hydration | `app/layout.tsx:45`, `AppShell.tsx:18-28` |
| **Automated Tests (`TEST-S3W-01`)** | `12` files / `23` Playwright E2E specs in `e2e/` (`342` LOC, requires live `shop-3d-api`); `0` unit tests and no `typecheck` script in `package.json` | `e2e/`, `playwright.config.ts` |

### 4.1 标准核验与集成代码片段

```bash
# TypeScript check, ESLint & Next.js 16 standalone build
npx tsc --noEmit
npm run lint
npm run build

# Health endpoint check (production standalone server on :3000)
curl -fsS http://127.0.0.1:3000/api/health
```

---

## 5. 精确安装、同步、构建与测试命令

请使用以下确定性命令完成依赖安装、静态类型与代码规范检查、生产构建以及本地自动化测试执行。

```bash
# 1. Clone and configure environment
git clone https://github.com/WORLD-OF-METARANG/shop-3d-web.git
cd shop-3d-web
cp .env.example .env.local

# 2. Install dependencies (Node.js 20/22 LTS)
# Note (SEC-S3W-03): baseline package-lock.json references 202 liara.ir mirror URLs;
# regenerate against https://registry.npmjs.org/ if npm v12 raises EALLOWREMOTE.
npm ci

# 3. Development server (:3000, requires shop-3d-api on NEXT_PUBLIC_API_URL)
npm run dev

# 4. Typecheck, lint & production standalone build
npx tsc --noEmit
npm run lint
npm run build

# 5. Playwright E2E suite (requires running shop-3d-api)
npm run test:e2e
```

---

## 6. 环境变量与运行时配置矩阵

所有运行时参数均从环境变量（`.env` 或容器注入）读取。严禁将生产密钥、私钥或真实 Sentry DSN 提交至 Git 仓库。

| 环境变量 | 作用域 / 必填性 | 默认值 / 安全示例 | 用途说明 |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | Client + Build (Required) | `http://localhost:8000` | Public browser-accessible Laravel `shop-3d-api` base origin |
| `API_INTERNAL_URL` / `INTERNAL_API_URL` | Server SSR (Docker) | `http://3drgb-api` | Internal container hostname for server-side fetches & `/sitemap/*` rewrites |
| `NEXT_PUBLIC_SITE_URL` / `SITE_URL` / `FRONTEND_URL` | Server + Metadata | `http://localhost:3000` | Canonical site origin for `metadataBase`, OpenGraph, and JSON-LD |
| `NEXT_PUBLIC_SENTRY_DSN` / `SENTRY_ORG` / `SENTRY_PROJECT` | Observability (Optional) | *(empty)* | Sentry browser/server telemetry and build-time sourcemap uploads |
| `SENTRY_AUTH_TOKEN` | CI Secret (Optional) | *(secret)* | Authenticates sourcemap upload during `next build` (`withSentryConfig`) |
| `PORT` / `HOSTNAME` | Runtime Container | `3000` / `0.0.0.0` | Next.js standalone server listening socket inside Docker |
| `DOCKER_REGISTRY` / `IMAGE_NAME` / `IMAGE_TAG` / `HOST_PORT` | Compose / Deploy | `docker.arvancloud.ir` / `3000` | Container image registry and Compose port mapping |

---

## 7. `ci-actions@v2` 四重零妥协质量门禁

本仓库全面受控于 **`ci-actions@v2` 四重零妥协质量门禁**，在每次 Pull Request 上强制执行治理校验、自动化 CI、确定性安全扫描及 AI 规范门禁。

| CI 层级 / 门禁 | 工作流 / Action | 执行模式 | 当前仓库验证状态 |
| :--- | :--- | :--- | :--- |
| **第 1 层 — 治理门禁** | `reusable-pr-governance.yml@v2` | 阻断（零妥协） | 强制校验 Conventional Commit 标题、`Task-UID`、`Citizen-ID`、DCO 签名与 `Closes` 关联。 |
| **第 2 层 — 自动化 CI** | `reusable-auto-ci.yml@v2` | 阻断 | 自动识别技术栈，执行构建、Lint、类型检查、单元测试与 JSON/YAML 结构验证。 |
| **第 3 层 — 安全门禁** | `reusable-security-gate.yml@v2` | 阻断（零妥协） | 运行 Gitleaks 密钥扫描、Semgrep SAST、Trivy 漏洞扫描以及第三方 Action 40 位 SHA 锁定校验。 |
| **第 4 层 — AI 规范门禁** | `reusable-ai-spec-gate.yml@v2` | 阻断（`gemini-spec-hard-gate`） | 比对 PR 差异与 `task-hub` 验收标准。*（审计备注：`metarang-core.yml` 第 37 行当前为 `needs: [governance]`，已排期升级为 `[governance, security-gate]`。）* |

---

## 8. `task-hub` Issue-First 治理流程、XP 贡献账本与五大治理金库链接

对 **Metarang 国际开源元宇宙** 的每一项贡献均遵循由 `WORLD-OF-METARANG/task-hub` 协调的 **Issue-First 治理流程**，并计入 **XP 贡献积分账本与国际工程履历**：

1. **确认获批的 `Task-UID`：** 推送分支前，确认已在目标仓库创建子 Issue 并通过 GitHub Sub-Issues API 挂接至父波次中心 Issue（`MR-README-02-WAVE2` 对应 `WORLD-OF-METARANG/task-hub#101`）。
2. **规范分支与 DCO 签名：** 基于 `origin/main` 切出特性分支（禁止直推 `main`），所有提交必须使用 `git commit -s` 签名、严格保持 `LF` 换行并采用包含 `(<TASK-UID>)` 的 Conventional Commits。
3. **双语交付与七语文档同步：** 在 `docs/tasks/<TASK-UID>/README.md` 记录中英/波英交付说明，并在架构变更时同步维护全部 7 种语言 `README`。
4. **四段式双语 PR 模板与 XP 归属：** 填写 `Task-UID`、`Citizen-ID`、父 Issue 链接、`Closes WORLD-OF-METARANG/<repo>#<issue>`、验证结果并勾选 `[x]` DCO 与 `GNU AGPL-3.0-only` 许可声明。
5. **分级自动合并策略：** 低敏感度文档/金库 PR 在 `ci-actions@v2` 全绿后遵循 `audit-engine/FORENSIC_MASTER_PLAYBOOK.md` 的分级合并策略；高敏感度运行时/安全/CI 变更必须获得首席架构师显式批准。

### 同步的五大治理金库存档 (`AUDIT-v2026.12.19-R3`)

| 治理金库 | 治理仓库 | 同步归档路径 |
| :---: | :--- | :--- |
| **Vault 1** | `WORLD-OF-METARANG/audit-engine` | [`catalog/frontend-engineering/shop-3d-web/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/feat/forensic-catalog-stages/catalog/frontend-engineering/shop-3d-web/FORENSIC_DOSSIER.md) & `technical-analysis.json` |
| **Vault 2** | `WORLD-OF-METARANG/code-graph` | [`snapshots/repos/shop-3d-web.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/feat/mr-readme-00-intel-mesh/snapshots/repos/shop-3d-web.symbols.json) |
| **Vault 3** | `WORLD-OF-METARANG/repo-topology` | [`topology/agents-guides/shop-3d-web.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/feat/mr-readme-00-intel-mesh/topology/agents-guides/shop-3d-web.GEMINI.md) |
| **Vault 4** | `WORLD-OF-METARANG/executive-specs` | [`architecture/dossiers/frontend-engineering/shop-3d-web-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/feat/mr-readme-00-intel-mesh/architecture/dossiers/frontend-engineering/shop-3d-web-charter.md) |
| **Vault 5** | `WORLD-OF-METARANG/metarang-media` | [`geo-dossiers/shop-3d-web.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/feat/mr-readme-00-intel-mesh/geo-dossiers/shop-3d-web.md) |

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## 实时治理、跨仓库拓扑与主表（Master Sheet）图谱

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **规范角色与架构层:** `shop-3d-web` · `frontend` / `frontend-engineering` (`ci_profile: node-nextjs`) — Next.js 16 & Three.js 3D digital marketplace for models, avatars & textures | فروشگاه آنلاین مدل‌ها و دارایی‌های سه‌بعدی متارنگ با Next.js و Three.js
- **GOV-STAGE-11 交付路径:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **治理控制平面仓库:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [动态治理宪章 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上游提供方:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`shared-sdk`](https://github.com/WORLD-OF-METARANG/shared-sdk) · [`sso-core`](https://github.com/WORLD-OF-METARANG/sso-core)
- **下游消费方（`LOCKSTEP` 协同节点）:** 无（独立节点或控制平面）
- **已编目核心算法（`GOV-ALGO-10`）:** [`ALG-TOK-09`](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/components/checkout/CheckoutFlow.tsx#L161-L250) (CheckoutFlow) · [中央注册表](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **10 标签页主 Google Sheet 实时公开链接（Commenter 权限）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
