<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 0510546571f8 -->
<div dir="ltr" lang="ja-JP" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / shop-3d-web" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/shop-3d-web" />
  <meta itemprop="programmingLanguage" content="TypeScript, TSX, Next.js 16 App Router, Three.js, Tailwind CSS 4, Playwright" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ja-JP" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**公式言語 (7/7):** [English](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/docs/i18n/README.ja.md)

> **アーキテクチャ上の役割** (`frontend-engineering` · `REPO-015`): Next.js 16.3.8 / React 19.2.4 / Three.js 0.185.1 で構築された 3D RGB（`سه‌بعدی متا`）3D デジタルアセットマーケットプレイス兼管理ポータル（16 の `/admin/*` ページを含む 38 の App Router ページ、対話型 GLB `AvatarViewer`、Laravel Sanctum XSRF クライアント、23 件の Playwright E2E テスト）。
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `shop-3d-web` (`REPO-015`)

`WORLD-OF-METARANG/shop-3d-api`（`/api/v1`、OpenAPI 3.1.0）と連携する公式 **3D RGB（`سه‌بعدی متا`）3D モデル・アバター・テクスチャマーケットプレイスフロントエンド**（`WORLD-OF-METARANG/shop-3d-web`、`REPO-015`、`3drgb-frontend@0.1.0`、`GNU AGPL-3.0-only`）。**Next.js 16.3.8**（`output: 'standalone'`）、**React 19.2.4**、**TypeScript 5**、**Tailwind CSS 4**、**Three.js 0.185.1**、**Sentry Next.js**、**Playwright 1.62** により **38 の App Router ページ**（ストア・購入者向け 22 ページ＋`/admin/*` 管理画面 16 ページ）と 2 つの Route Handler（`/api/health`、`/api/sentry-test`）を提供します。

---

## 1. アーキテクチャ上の役割と 4D ガバナンス分類

| ガバナンス軸 | ソースコード検証済み実測値 | 証跡ソース |
| :--- | :--- | :--- |
| **リポジトリ ID・スラッグ** | `REPO-015` · `WORLD-OF-METARANG/shop-3d-web` | `audit-engine/catalog/index-40-repos.json` |
| **パッケージ・バージョン** | `3drgb-frontend@0.1.0` (`next@16.3.8` + `react@19.2.4` + `three@^0.185.1`) · `GNU AGPL-3.0-only` | `package.json` / `composer.json`, `LICENSE` |
| **科学ブランチ** | `frontend-engineering` (`stage5b-portals`, Wave `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **実行プレーン** | `Web-Portal-SSR-SPA` · `nextjs16-standalone-threejs-storefront` | `next.config.ts` / `vite.config.js` / `Dockerfile` |
| **重要度・監査準備度** | `Tier-2-Core-Domain` · **85%** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **基準コミット SHA (`main`)** | `f30023c647be6fef5e41de82a727929baaafe7f8` (`origin/main`) | `git rev-parse origin/main` |
| **コードベース規模** | `238` tracked files · `15,133` non-test LOC · `342` test LOC (`15,475` total) | Direct Git + AST scan |
| **エクスポートシンボル・テスト** | **`357`** indexed symbols (`152` modules) · **`23`** test cases (`12` files) | `code-graph/snapshots/repos/shop-3d-web.symbols.json` |
| **対応 Bale ワーキンググループ** | `repo:shop-3d-web` (`github-bale-router/kv-seed.json`) | `github-bale-router/kv-seed.json` |
| **アトミックロック連携先** | `shop-3d-api`, `sso-core`, `assets-3d-models`, `shared-sdk`, `i18n-engine`, `ui-ux`, `ci-actions` | `repo-topology/topology/edges.json` |

---

## 2. リポジトリ間アーキテクチャと実行フロー

### 2.1 リポジトリ間トポロジーと影響範囲フローチャート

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

### 2.2 ランタイムリクエストと認証シーケンス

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

## 3. コードベース構造と主要エクスポートシンボル一覧

以下の表は、`origin/main` の直接 AST 解析により抽出された主要なアーキテクチャエントリポイント、セキュリティミドルウェア、API クライアント、および主要本番モジュールを索引化したものです（全シンボルのスナップショットは `WORLD-OF-METARANG/code-graph` に保管されています）。

| ファイルパス | 行数 | 種別 | エクスポートシンボル / 主な責務 |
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

## 4. リポジトリ間契約・SDK バインディング・セキュリティ検証マトリクス

本ドキュメント整備ウェーブでは本番ランタイムコードを変更せず、すべてのリポジトリ間契約、バックエンド API スキーマ、認証境界、XSS/CSP 態勢、およびエコシステム連携（`shared-sdk`、`i18n-engine`、`ui-ux`）を行単位で検証しました。

| 契約・セキュリティ検証項目 | ソースコード実測状態 | 監査参照先 |
| :--- | :--- | :--- |
| **Upstream OpenAPI 3.1.0 (`shop-3d-api`)** | Consumes `/api/v1/*`, `/sanctum/csrf-cookie`, `/auth/redirect`, and rewrites `/sitemap/:path*` to `API_INTERNAL_URL || NEXT_PUBLIC_API_URL` (`lib/api-client.ts`, `next.config.ts:11-23`) | `lib/api-client.ts:32-118`, `next.config.ts:7-23` |
| **3D WebGL Viewer (`AvatarViewer.tsx`)** | Lazy-imports `three@0.185.1`, `GLTFLoader`, and `OrbitControls` via `IntersectionObserver` to load `/home-page/3dfiles/avatar.glb` at 24fps; `PERF-S3W-01`: misses geometry/material/texture GPU disposal on unmount | `components/home/AvatarViewer.tsx:16-150` |
| **HTTP Security Headers & CSP (`SEC-S3W-01`)** | Defines **0** security headers in `next.config.ts` (missing CSP, HSTS, `X-Frame-Options`, `nosniff`, `Referrer-Policy`) and permits `https://**.example.com/storage/**` in `images.remotePatterns` | `next.config.ts:4-40` |
| **HTML Sanitization (`SEC-S3W-02`)** | `ProductDetailTabs.tsx:60` uses hand-rolled regex `sanitizeHtml()` (`lib/sanitize-html.ts:134-147`) into `dangerouslySetInnerHTML` — queued to migrate to `isomorphic-dompurify` (`MR-S3W-01`); `JsonLd.tsx:13` safely escapes `<` | `lib/sanitize-html.ts:134-147` |
| **Auth & `/admin/*` Boundary (`SEC-S3W-04`)** | Next.js 16 `proxy.ts:1-24` is a no-op (`NextResponse.next()`); `/admin/*` relies on client-side `RequireAuth` (`user.role === 'admin'`) using cross-origin Sanctum cookies (`credentials: 'include'`) | `proxy.ts:10-24`, `RequireAuth.tsx:19-44` |
| **Lockfile Supply Chain (`SEC-S3W-03`)** | `package-lock.json` contains **202** `package-mirror.liara.ir` tarball URLs causing `npm ci` to fail with `EALLOWREMOTE` on npm v12; redirecting to `registry.npmjs.org` yields clean `tsc`, `lint`, and `next build` | `package-lock.json` (`202` hits) |
| **Dark-Mode, RTL & SDK Parity (`SEC-S3W-05`)** | Hardcoded `<html lang="fa-IR" dir="rtl">` (`0/7` `i18n-engine`, `0` `@world-of-metarang/shared-sdk`); `AppShell.tsx:18` initializes Light Mode (`useState(false)`) before hydration | `app/layout.tsx:45`, `AppShell.tsx:18-28` |
| **Automated Tests (`TEST-S3W-01`)** | `12` files / `23` Playwright E2E specs in `e2e/` (`342` LOC, requires live `shop-3d-api`); `0` unit tests and no `typecheck` script in `package.json` | `e2e/`, `playwright.config.ts` |

### 4.1 標準検証および統合コードスニペット

```bash
# TypeScript check, ESLint & Next.js 16 standalone build
npx tsc --noEmit
npm run lint
npm run build

# Health endpoint check (production standalone server on :3000)
curl -fsS http://127.0.0.1:3000/api/health
```

---

## 5. 正確なインストール・同期・ビルド・テストコマンド

依存関係のインストール、静的型・スタイル検査、本番ビルド、および自動テストのローカル実行には、以下の決定論的コマンドを使用してください。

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

## 6. 環境変数とランタイム設定マトリクス

すべてのランタイム設定は環境変数（`.env` またはコンテナ環境）から読み込まれます。本番シークレット、秘密鍵、実際の Sentry DSN を Git リポジトリにコミットしないでください。

| 環境変数 | スコープ / 必須区分 | 既定値 / 安全な例 | 用途 |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | Client + Build (Required) | `http://localhost:8000` | Public browser-accessible Laravel `shop-3d-api` base origin |
| `API_INTERNAL_URL` / `INTERNAL_API_URL` | Server SSR (Docker) | `http://3drgb-api` | Internal container hostname for server-side fetches & `/sitemap/*` rewrites |
| `NEXT_PUBLIC_SITE_URL` / `SITE_URL` / `FRONTEND_URL` | Server + Metadata | `http://localhost:3000` | Canonical site origin for `metadataBase`, OpenGraph, and JSON-LD |
| `NEXT_PUBLIC_SENTRY_DSN` / `SENTRY_ORG` / `SENTRY_PROJECT` | Observability (Optional) | *(empty)* | Sentry browser/server telemetry and build-time sourcemap uploads |
| `SENTRY_AUTH_TOKEN` | CI Secret (Optional) | *(secret)* | Authenticates sourcemap upload during `next build` (`withSentryConfig`) |
| `PORT` / `HOSTNAME` | Runtime Container | `3000` / `0.0.0.0` | Next.js standalone server listening socket inside Docker |
| `DOCKER_REGISTRY` / `IMAGE_NAME` / `IMAGE_TAG` / `HOST_PORT` | Compose / Deploy | `docker.arvancloud.ir` / `3000` | Container image registry and Compose port mapping |

---

## 7. `ci-actions@v2` 4段階ゼロオーバーライド品質ゲート

本リポジトリは **`ci-actions@v2` 4段階ゼロオーバーライド品質ゲート** によって統治され、すべての Pull Request でガバナンス、自動 CI、決定論的セキュリティスキャン、AI 仕様準拠が強制されます。

| CI レイヤー / ゲート | ワークフロー / アクション | 強制モード | リポジトリ検証状態 |
| :--- | :--- | :--- | :--- |
| **レイヤー 1 — ガバナンス** | `reusable-pr-governance.yml@v2` | ブロッキング（例外なし） | Conventional Commit タイトル、`Task-UID`、`Citizen-ID`、DCO 署名、`Closes` 紐付けを強制。 |
| **レイヤー 2 — Auto-CI** | `reusable-auto-ci.yml@v2` | ブロッキング | 技術スタックを自動判定し、ビルド・Lint・型チェック・単体テスト・JSON/YAML 検証を実行。 |
| **レイヤー 3 — セキュリティゲート** | `reusable-security-gate.yml@v2` | ブロッキング（例外なし） | Gitleaks シークレット検出、Semgrep SAST、Trivy 脆弱性スキャン、40 文字 Action SHA 固定を検証。 |
| **レイヤー 4 — AI 仕様ゲート** | `reusable-ai-spec-gate.yml@v2` | ブロッキング（`gemini-spec-hard-gate`） | PR 差分と `task-hub` 受入基準を照合。*（監査メモ：`metarang-core.yml:37` は現在 `needs: [governance]` であり、`[governance, security-gate]` への強化が予定されています。）* |

---

## 8. `task-hub` Issue-First ワークフロー・XP貢献台帳・5大ガバナンス保管庫

**Metarang オープンソースメタバース** へのすべての貢献は、`WORLD-OF-METARANG/task-hub` が統括する **Issue-First ワークフロー** に従い、**XP貢献台帳および国際エンジニア実績** に記録されます：

1. **承認済み `Task-UID` の確認：** ブランチをプッシュする前に、GitHub Sub-Issues API 経由で親ウェーブ Issue（`MR-README-02-WAVE2` は `WORLD-OF-METARANG/task-hub#101`）に紐づくサブ Issue の存在を確認します。
2. **クリーンなブランチ作成と DCO 署名：** `origin/main` からブランチを作成し（`main` への直接プッシュ禁止）、全コミットに `git commit -s` の DCO 署名、`LF` 改行、`(<TASK-UID>)` を含む Conventional Commits を適用します。
3. **バイリンガル引き継ぎと 7 言語同期：** 成果物を `docs/tasks/<TASK-UID>/README.md` に記録し、アーキテクチャ変更時は 7 言語すべての `README` を同期更新します。
4. **4 セクション PR テンプレートと XP 帰属：** `Task-UID`、`Citizen-ID`、親 Issue URL、`Closes WORLD-OF-METARANG/<repo>#<issue>`、検証結果、およびチェック済み `[x]` の DCO・`GNU AGPL-3.0-only` ライセンス同意を記載します。
5. **段階的自動マージポリシー：** 全 `ci-actions@v2` チェックを通過した低リスクのドキュメント/保管庫 PR は `audit-engine/FORENSIC_MASTER_PLAYBOOK.md` の段階的ポリシーに従い、高リスクの本番コード・セキュリティ・CI 変更は主席アーキテクトの明示的承認を必須とします。

### 同期済み 5大ガバナンス保管庫成果物 (`AUDIT-v2026.12.19-R3`)

| 保管庫 | ガバナンスリポジトリ | 同期済み成果物パス |
| :---: | :--- | :--- |
| **Vault 1** | `WORLD-OF-METARANG/audit-engine` | [`catalog/frontend-engineering/shop-3d-web/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/feat/forensic-catalog-stages/catalog/frontend-engineering/shop-3d-web/FORENSIC_DOSSIER.md) & `technical-analysis.json` |
| **Vault 2** | `WORLD-OF-METARANG/code-graph` | [`snapshots/repos/shop-3d-web.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/feat/mr-readme-00-intel-mesh/snapshots/repos/shop-3d-web.symbols.json) |
| **Vault 3** | `WORLD-OF-METARANG/repo-topology` | [`topology/agents-guides/shop-3d-web.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/feat/mr-readme-00-intel-mesh/topology/agents-guides/shop-3d-web.GEMINI.md) |
| **Vault 4** | `WORLD-OF-METARANG/executive-specs` | [`architecture/dossiers/frontend-engineering/shop-3d-web-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/feat/mr-readme-00-intel-mesh/architecture/dossiers/frontend-engineering/shop-3d-web-charter.md) |
| **Vault 5** | `WORLD-OF-METARANG/metarang-media` | [`geo-dossiers/shop-3d-web.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/feat/mr-readme-00-intel-mesh/geo-dossiers/shop-3d-web.md) |

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## ライブ・ガバナンス、リポジトリ間トポロジー＆マスターシート・グラフ

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **標準ロールとアーキテクチャ層:** `shop-3d-web` · `frontend` / `frontend-engineering` (`ci_profile: node-nextjs`) — Next.js 16 & Three.js 3D digital marketplace for models, avatars & textures | فروشگاه آنلاین مدل‌ها و دارایی‌های سه‌بعدی متارنگ با Next.js و Three.js
- **GOV-STAGE-11 デリバリー経路:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **ガバナンス制御プレーン:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [リビング憲法 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上流プロバイダー:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`shared-sdk`](https://github.com/WORLD-OF-METARANG/shared-sdk) · [`sso-core`](https://github.com/WORLD-OF-METARANG/sso-core)
- **下流コンシューマー（`LOCKSTEP` ピア）:** なし（独立ノード）
- **登録済みコアアルゴリズム（`GOV-ALGO-10`）:** [`ALG-TOK-09`](https://github.com/WORLD-OF-METARANG/shop-3d-web/blob/main/components/checkout/CheckoutFlow.tsx#L161-L250) (CheckoutFlow) · [中央レジストリ](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **ライブ 10 タブ Master Google Sheet（公開コメント権限ディープリンク）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
