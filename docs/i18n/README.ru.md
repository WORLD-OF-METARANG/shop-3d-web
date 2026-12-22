<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 0510546571f8 -->
<div dir="ltr" lang="ru-RU" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / shop-3d-web" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/shop-3d-web" />
  <meta itemprop="programmingLanguage" content="TypeScript, TSX, Next.js 16 App Router, Three.js, Tailwind CSS 4, Playwright" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ru-RU" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Официальные языки (7/7):** [English](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.ja.md)

> **Архитектурная роль** (`frontend-engineering` · `REPO-015`): Витрина и административный портал маркетплейса 3D-активов 3D RGB (`سه‌بعدی متا`) на Next.js 16.3.8 / React 19.2.4 / Three.js 0.185.1: 38 страниц App Router (включая 16 страниц `/admin/*`), интерактивный GLB-просмотрщик `AvatarViewer`, клиент Laravel Sanctum XSRF и 23 E2E-теста Playwright.
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `shop-3d-web` (`REPO-015`)

Официальный **фронтенд маркетплейса 3D-моделей, аватаров и текстур 3D RGB (`سه‌بعدی متا`)** (`WORLD-OF-METARANG/shop-3d-web`, `REPO-015`, `3drgb-frontend@0.1.0`, `GNU AGPL-3.0-only`), взаимодействующий с `WORLD-OF-METARANG/shop-3d-api` (`/api/v1`, OpenAPI 3.1.0). Построен на **Next.js 16.3.8** (`output: 'standalone'`), **React 19.2.4**, **TypeScript 5**, **Tailwind CSS 4**, **Three.js 0.185.1**, **Sentry Next.js** и **Playwright 1.62** и включает **38 страниц App Router** (`22` витрины и кабинета покупателя + `16` страниц администрирования `/admin/*`) и `2` Route Handlers (`/api/health`, `/api/sentry-test`).

---

## 1. Архитектурная роль и 4D-таксономия управления

| Измерение управления | Подтверждённое значение из исходного кода | Источник доказательств |
| :--- | :--- | :--- |
| **ID и слаг репозитория** | `REPO-015` · `WORLD-OF-METARANG/shop-3d-web` | `audit-engine/catalog/index-40-repos.json` |
| **Пакет и версия** | `3drgb-frontend@0.1.0` (`next@16.3.8` + `react@19.2.4` + `three@^0.185.1`) · `GNU AGPL-3.0-only` | `package.json` / `composer.json`, `LICENSE` |
| **Научная ветвь** | `frontend-engineering` (`stage5b-portals`, Wave `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **Плоскость исполнения** | `Web-Portal-SSR-SPA` · `nextjs16-standalone-threejs-storefront` | `next.config.ts` / `vite.config.js` / `Dockerfile` |
| **Критичность и готовность** | `Tier-2-Core-Domain` · **85%** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **Базовый коммит SHA (`main`)** | `f30023c647be6fef5e41de82a727929baaafe7f8` (`origin/main`) | `git rev-parse origin/main` |
| **Масштаб кодовой базы** | `238` tracked files · `15,133` non-test LOC · `342` test LOC (`15,475` total) | Direct Git + AST scan |
| **Экспортируемые символы и тесты** | **`357`** indexed symbols (`152` modules) · **`23`** test cases (`12` files) | `code-graph/snapshots/repos/shop-3d-web.symbols.json` |
| **Рабочая группа Bale** | `repo:shop-3d-web` (`github-bale-router/kv-seed.json`) | `github-bale-router/kv-seed.json` |
| **Пиры атомарной блокировки** | `shop-3d-api`, `sso-core`, `assets-3d-models`, `shared-sdk`, `i18n-engine`, `ui-ux`, `ci-actions` | `repo-topology/topology/edges.json` |

---

## 2. Межрепозиторная архитектура и потоки выполнения

### 2.1 Межрепозиторная топология и граф радиуса поражения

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

### 2.2 Последовательность запросов и аутентификации в рантайме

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

## 3. Анатомия кодовой базы и ключевые экспортируемые символы

В таблице ниже индексированы основные архитектурные точки входа, промежуточные слои безопасности, API-клиенты и крупнейшие производственные модули, извлечённые напрямую посредством AST-анализа `origin/main` (полный снимок символов хранится в `WORLD-OF-METARANG/code-graph`).

| Путь к файлу | Строк | Тип | Экспортируемые символы / назначение |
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

## 4. Матрица проверки контрактов, привязок SDK и безопасности

Все межрепозиторные контракты, схемы backend API, границы аутентификации, заголовки XSS/CSP и интеграции с экосистемой (`shared-sdk`, `i18n-engine`, `ui-ux`) проверены построчно по исходному коду без изменения производственной логики в данной волне документации.

| Контракт / аспект безопасности | Подтверждённое состояние | Ссылка аудита |
| :--- | :--- | :--- |
| **Upstream OpenAPI 3.1.0 (`shop-3d-api`)** | Consumes `/api/v1/*`, `/sanctum/csrf-cookie`, `/auth/redirect`, and rewrites `/sitemap/:path*` to `API_INTERNAL_URL || NEXT_PUBLIC_API_URL` (`lib/api-client.ts`, `next.config.ts:11-23`) | `lib/api-client.ts:32-118`, `next.config.ts:7-23` |
| **3D WebGL Viewer (`AvatarViewer.tsx`)** | Lazy-imports `three@0.185.1`, `GLTFLoader`, and `OrbitControls` via `IntersectionObserver` to load `/home-page/3dfiles/avatar.glb` at 24fps; `PERF-S3W-01`: misses geometry/material/texture GPU disposal on unmount | `components/home/AvatarViewer.tsx:16-150` |
| **HTTP Security Headers & CSP (`SEC-S3W-01`)** | Defines **0** security headers in `next.config.ts` (missing CSP, HSTS, `X-Frame-Options`, `nosniff`, `Referrer-Policy`) and permits `https://**.example.com/storage/**` in `images.remotePatterns` | `next.config.ts:4-40` |
| **HTML Sanitization (`SEC-S3W-02`)** | `ProductDetailTabs.tsx:60` uses hand-rolled regex `sanitizeHtml()` (`lib/sanitize-html.ts:134-147`) into `dangerouslySetInnerHTML` — queued to migrate to `isomorphic-dompurify` (`MR-S3W-01`); `JsonLd.tsx:13` safely escapes `<` | `lib/sanitize-html.ts:134-147` |
| **Auth & `/admin/*` Boundary (`SEC-S3W-04`)** | Next.js 16 `proxy.ts:1-24` is a no-op (`NextResponse.next()`); `/admin/*` relies on client-side `RequireAuth` (`user.role === 'admin'`) using cross-origin Sanctum cookies (`credentials: 'include'`) | `proxy.ts:10-24`, `RequireAuth.tsx:19-44` |
| **Lockfile Supply Chain (`SEC-S3W-03`)** | `package-lock.json` contains **202** `package-mirror.liara.ir` tarball URLs causing `npm ci` to fail with `EALLOWREMOTE` on npm v12; redirecting to `registry.npmjs.org` yields clean `tsc`, `lint`, and `next build` | `package-lock.json` (`202` hits) |
| **Dark-Mode, RTL & SDK Parity (`SEC-S3W-05`)** | Hardcoded `<html lang="fa-IR" dir="rtl">` (`0/7` `i18n-engine`, `0` `@world-of-metarang/shared-sdk`); `AppShell.tsx:18` initializes Light Mode (`useState(false)`) before hydration | `app/layout.tsx:45`, `AppShell.tsx:18-28` |
| **Automated Tests (`TEST-S3W-01`)** | `12` files / `23` Playwright E2E specs in `e2e/` (`342` LOC, requires live `shop-3d-api`); `0` unit tests and no `typecheck` script in `package.json` | `e2e/`, `playwright.config.ts` |

### 4.1 Эталонный фрагмент проверки и интеграции

```bash
# TypeScript check, ESLint & Next.js 16 standalone build
npx tsc --noEmit
npm run lint
npm run build

# Health endpoint check (production standalone server on :3000)
curl -fsS http://127.0.0.1:3000/api/health
```

---

## 5. Точные команды установки, синхронизации, сборки и тестирования

Используйте приведённые ниже детерминированные команды для установки зависимостей, проверки типов и стиля, производственной сборки и запуска локальных тестов.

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

## 6. Матрица переменных окружения и конфигурации рантайма

Все параметры конфигурации считываются из переменных окружения (`.env` или окружения контейнера). Никогда не фиксируйте производственные секреты, закрытые ключи или боевые DSN в Git.

| Переменная окружения | Область / обязательность | Значение по умолчанию / пример | Назначение |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | Client + Build (Required) | `http://localhost:8000` | Public browser-accessible Laravel `shop-3d-api` base origin |
| `API_INTERNAL_URL` / `INTERNAL_API_URL` | Server SSR (Docker) | `http://3drgb-api` | Internal container hostname for server-side fetches & `/sitemap/*` rewrites |
| `NEXT_PUBLIC_SITE_URL` / `SITE_URL` / `FRONTEND_URL` | Server + Metadata | `http://localhost:3000` | Canonical site origin for `metadataBase`, OpenGraph, and JSON-LD |
| `NEXT_PUBLIC_SENTRY_DSN` / `SENTRY_ORG` / `SENTRY_PROJECT` | Observability (Optional) | *(empty)* | Sentry browser/server telemetry and build-time sourcemap uploads |
| `SENTRY_AUTH_TOKEN` | CI Secret (Optional) | *(secret)* | Authenticates sourcemap upload during `next build` (`withSentryConfig`) |
| `PORT` / `HOSTNAME` | Runtime Container | `3000` / `0.0.0.0` | Next.js standalone server listening socket inside Docker |
| `DOCKER_REGISTRY` / `IMAGE_NAME` / `IMAGE_TAG` / `HOST_PORT` | Compose / Deploy | `docker.arvancloud.ir` / `3000` | Container image registry and Compose port mapping |

---

## 7. Четыре обязательных шлюза `ci-actions@v2` без исключений

Репозиторий управляется **четырьмя обязательными шлюзами `ci-actions@v2`**, обеспечивающими детерминированную безопасность, контроль управления и проверку спецификаций ИИ для каждого Pull Request.

| Слой / шлюз CI | Воркфлоу / Action | Режим проверки | Подтверждённый статус |
| :--- | :--- | :--- | :--- |
| **Слой 1 — Управление** | `reusable-pr-governance.yml@v2` | Блокирующий (без исключений) | Проверяет заголовок Conventional Commit, `Task-UID`, `Citizen-ID`, подпись DCO и связь `Closes`. |
| **Слой 2 — Auto-CI** | `reusable-auto-ci.yml@v2` | Блокирующий | Определяет стек, выполняет сборку, линтинг, проверку типов, модульные тесты и валидацию JSON/YAML. |
| **Слой 3 — Шлюз безопасности** | `reusable-security-gate.yml@v2` | Блокирующий (без исключений) | Запускает Gitleaks, Semgrep SAST, Trivy и проверку закрепления 40-символьных SHA Actions. |
| **Слой 4 — AI Spec Gate** | `reusable-ai-spec-gate.yml@v2` | Блокирующий (`gemini-spec-hard-gate`) | Сверяет diff PR с критериями приёмки `task-hub`. *(Замечание аудита: строка 37 `metarang-core.yml` использует `needs: [governance]` и запланирована к обновлению на `[governance, security-gate]`.)* |

---

## 8. Процесс Issue-First в `task-hub`, реестр XP и 5 хранилищ управления

Каждое изменение в **Метавселенной Метаранг** выполняется по процессу **Issue-First** в `WORLD-OF-METARANG/task-hub` с фиксацией в **реестре опыта XP и международного резюме**:

1. **Подтвердите утверждённый `Task-UID`:** Убедитесь в наличии подзадачи, связанной через GitHub Sub-Issues API с родительской волновой задачей (`WORLD-OF-METARANG/task-hub#101` для `MR-README-02-WAVE2`).
2. **Ветвление и подпись DCO:** Создайте ветку от `origin/main` (прямой push в `main` запрещён), подписывайте каждый коммит `git commit -s`, соблюдайте окончания строк `LF` и формат Conventional Commits с `(<TASK-UID>)`.
3. **Двуязычная передача и синхронизация 7 языков:** Оформите отчёт в `docs/tasks/<TASK-UID>/README.md` и синхронизируйте все 7 языковых версий `README` при изменении архитектуры.
4. **4-секционный шаблон PR и начисление XP:** Укажите `Task-UID`, `Citizen-ID`, ссылку на родительский Hub Issue, `Closes WORLD-OF-METARANG/<repo>#<issue>`, команды проверки и отмеченные `[x]` пункты DCO и лицензии `GNU AGPL-3.0-only`.
5. **Многоуровневая политика слияния:** Документационные PR с зелёными проверками `ci-actions@v2` следуют политике Tiered Auto-Merge из `audit-engine/FORENSIC_MASTER_PLAYBOOK.md`, а изменения рантайма и безопасности требуют явного утверждения главного архитектора.

### Синхронизированные артефакты 5 хранилищ управления (`AUDIT-v2026.12.19-R3`)

| Хранилище | Репозиторий управления | Путь к синхронизированному артефакту |
| :---: | :--- | :--- |
| **Vault 1** | `WORLD-OF-METARANG/audit-engine` | [`catalog/frontend-engineering/shop-3d-web/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/feat/forensic-catalog-stages/catalog/frontend-engineering/shop-3d-web/FORENSIC_DOSSIER.md) & `technical-analysis.json` |
| **Vault 2** | `WORLD-OF-METARANG/code-graph` | [`snapshots/repos/shop-3d-web.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/feat/mr-readme-00-intel-mesh/snapshots/repos/shop-3d-web.symbols.json) |
| **Vault 3** | `WORLD-OF-METARANG/repo-topology` | [`topology/agents-guides/shop-3d-web.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/feat/mr-readme-00-intel-mesh/topology/agents-guides/shop-3d-web.GEMINI.md) |
| **Vault 4** | `WORLD-OF-METARANG/executive-specs` | [`architecture/dossiers/frontend-engineering/shop-3d-web-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/feat/mr-readme-00-intel-mesh/architecture/dossiers/frontend-engineering/shop-3d-web-charter.md) |
| **Vault 5** | `WORLD-OF-METARANG/metarang-media` | [`geo-dossiers/shop-3d-web.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/feat/mr-readme-00-intel-mesh/geo-dossiers/shop-3d-web.md) |

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## Живой граф управления, межрепозиторной топологии и Master Sheet

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Каноническая роль и слой:** `shop-3d-web` · `frontend` / `frontend-engineering` (`ci_profile: node-nextjs`) — Next.js 16 & Three.js 3D digital marketplace for models, avatars & textures | فروشگاه آنلاین مدل‌ها و دارایی‌های سه‌بعدی متارنگ با Next.js و Three.js
- **Маршрут доставки GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Репозитории плоскости управления:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Живая Конституция `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Поставщики вверх по потоку (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`shared-sdk`](https://github.com/WORLD-OF-METARANG/shared-sdk) · [`sso-core`](https://github.com/WORLD-OF-METARANG/sso-core)
- **Потребители вниз по потоку (`LOCKSTEP`):** Нет (независимый узел)
- **Каталогизированные алгоритмы ядра (`GOV-ALGO-10`):** [`ALG-TOK-09`](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/components/checkout/CheckoutFlow.tsx#L161-L250) (CheckoutFlow) · [Центральный реестр](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Единая таблица Master Google Sheet (10 вкладок, публичные ссылки):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
