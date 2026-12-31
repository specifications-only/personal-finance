# Build & Deployment Queries (`QUERIES.md`)

Resolve these concrete parameters with the user (or accept the stated defaults) before generating application code, infrastructure manifests, or deployment pipelines. Do **not** guess credentials, paid API keys, hosting providers, or authentication modes. Concrete vendor, runtime, and hosting choices live exclusively here (and in isolated reference topologies inside [operations/auth-security-and-jobs.md](operations/auth-security-and-jobs.md))—never inside core domain or pipeline contracts.

---

## 1. Implementation Target

| Query | Options / Format | Default if Unspecified |
| :--- | :--- | :--- |
| **Backend Language & Runtime** | e.g., TypeScript (Edge/Node/Bun) · Go · Rust · Python (FastAPI) · C# (.NET) | Ask user before scaffolding |
| **Frontend Framework & Bundler** | e.g., React + TypeScript + Vite · SvelteKit · Vue 3 · SolidJS · HTMX/SSR | Responsive web SPA (desktop + mobile browsers) |
| **Relational Database Engine** | e.g., SQLite (single-file / WAL / embedded) · Serverless SQLite (D1 / Turso / libSQL) · PostgreSQL 16+ | Portable ACID SQL store supporting transactions, `CHECK` constraints, and composite indexes |
| **Formal Verification Target** | `Lean 4` (prove invariants `I1`–`I10` and theorems `T1`–`T5` from [contracts/formal-invariants.md](contracts/formal-invariants.md) in CI) · `Property & invariant tests only` | `Lean 4` proof kernel alongside app core |
| **Design Exploration Mode** | Explore & compare the **5 visual design paradigms** documented in [screens/shell-and-onboarding.md](screens/shell-and-onboarding.md) (`Editorial Ledger`, `Obsidian Command`, `Mint Bento`, `Gridline Precision`, `Paycheck Horizon`) before committing vs. select one directly | `Paycheck Horizon` (or ask user whether to run a 5-direction design pass first) |

---

## 2. Hosting & Persistence

| Query | Options / Format | Default if Unspecified |
| :--- | :--- | :--- |
| **Deployment Topology** | `Serverless Edge` (e.g., Cloudflare Workers + D1 + optional R2 + KV + Cron Triggers) · `Self-Hosted Docker / VPS` (single container or Compose: App + Postgres/SQLite + local volume/MinIO + in-process cron) · `Managed PaaS` (Fly.io / Railway / Render / AWS / GCP) · `Local-Only Web App` | Self-hosted Docker or Serverless Edge (ask user) |
| **Custom Domain & TLS** | e.g., `budget.example.com` (required for `__Host-session` secure cookies in production) or `http://localhost:<port>` for local dev | HTTPS custom domain for deployed builds; `localhost` for local-only |
| **Relational Store Tier** | Managed Postgres / Serverless SQLite Free (`$0/mo`) / Local SQLite WAL volume | Free/minimal single-region tier with point-in-time recovery or daily encrypted backups |
| **Blob Store Tier (`BlobStorePort`)** | Object storage (`R2` / `S3` / `MinIO` / local encrypted directory) · `Unconfigured (graceful fallback to CacheStorePort / RelationalStorePort for staged payloads, ML weights & AI audits)` | Optional object storage with graceful cache/DB fallback |
| **Cache Store Tier (`CacheStorePort`)** | Edge KV (`Cloudflare KV`) · Redis / Valkey · In-process LRU + relational fallback table | Lightweight TTL cache backed by authoritative relational DB |
| **Scheduler Tier (`SchedulerPort`)** | Serverless Cron Triggers · OS/container cron · In-process scheduler loop | Native platform cron running hourly/daily/weekly idempotent per-user jobs |
| **Monthly Cost Ceiling** | Hard USD/month cap covering hosting + optional AI APIs (e.g., `$0/mo` free tier, `$5/mo`, `$25/mo`) | `$0/mo` (self-hosted / free edge tier + Zero-AI default) unless paid tier/LLM opted in |

---

## 3. Auth & Secrets

| Query | Options / Format | Default if Unspecified |
| :--- | :--- | :--- |
| **Authentication Model (`IdentityProviderPort`)** | `OIDC / OAuth2 PKCE` (Google, GitHub, Authentik, Keycloak, Auth0, etc.) · `Username & Password` (PBKDF2-HMAC-SHA256 `>= 100k` or Argon2id) · `Hybrid (OIDC + Password)` · `Single-User Local-Only` | `Hybrid` or `Username & Password` (OIDC optional; never hardcoded to a single vendor) |
| **Registration Policy** | `Open self-signup` · `Invite-only / Admin-provisioned` · `Closed after first user` | `Open` for multi-user SaaS; `Closed after first user` for personal/household self-host |
| **Secret Storage Location** | Cloud platform secret bindings (never in git) · `.env` (gitignored) for local dev · Docker/K8s secrets | Platform secret manager in prod; gitignored `.env` in dev |
| **Required / Optional Secret & Env Names** | - `SESSION_SIGNING_SECRET` *(if signing CSRF/state tokens; session cookies are opaque CSPRNG tokens stored hashed)*<br>- `AUTH_MODE` (`oidc` \| `password` \| `hybrid` \| `local`), `REGISTRATION_ENABLED` (`true` \| `false`), `APP_ORIGIN` (`https://...`)<br>- *(If OIDC enabled)* `OIDC_PROVIDER_ID`, `OIDC_ISSUER_URL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`<br>- *(If `BatchLlmPort` enabled)* `LLM_PROVIDER_ID`, `LLM_BASE_URL`, `LLM_MODEL_ID`, `LLM_API_KEY`<br>- *(If optional SimpleFIN Bridge enabled)* `SIMPLEFIN_ENCRYPTION_KEY` (32+ bytes high-entropy secret for AES-256-GCM)<br>- *(Optional)* `MAX_RAW_ARCHIVE_BYTES` (default `4194304` = 4 MiB) | Only populate secrets for enabled adapters; missing `LLM_API_KEY` automatically locks the app into Zero-AI Mode; missing `SIMPLEFIN_ENCRYPTION_KEY` disables SimpleFIN fail-closed |

---

## 4. Live Data & Integrations

> **Hard Policy — Zero Stub/Mock Data in Production Builds:** Production and live builds MUST parse real bank statement files, run real statistical models against real persisted user data, connect to real configured LLM/SimpleFIN endpoints when explicitly opted in, and never ship hardcoded fake demo ledgers or mocked AI responses behind production UI actions. Deterministic fixtures and mock port adapters are permitted strictly inside automated verification suites ([verification/test-and-proof-suite.md](verification/test-and-proof-suite.md)).

| Query | Options / Format | Default if Unspecified |
| :--- | :--- | :--- |
| **Primary Statement Ingestion** | Browser upload with **Bank of America** first-class profiles (Mobile/Web PDF, Checking/Savings CSV, Credit Card CSV, QFX/OFX) + **8 built-in US banks** (Chase, Capital One, American Express, Citi, Wells Fargo, Discover, Ally, Apple Card) + **Custom CSV Column-Mapping Wizard** | Always enabled (zero bank credentials stored) |
| **Optional Read-Only Bank Sync (`ReadOnlyBankSyncPort`)** | `Disabled (statement upload only)` · `Opt-in SimpleFIN Bridge` (single-use Setup Token claimed -> AES-256-GCM encrypted Access URL, strict `*.simplefin.org` HTTPS:443 SSRF allowlist, penny-exact balance calibration, zero bank passwords) | `Disabled` by default; opt-in when `SIMPLEFIN_ENCRYPTION_KEY` is configured |
| **Batch LLM Provider (`BatchLlmPort`)** | `Zero-AI Default (no outbound LLM calls; 100% local Non-AI funnel + Quick Review)` · `BYOK OpenAI-compatible / DeepSeek / Anthropic / Gemini / OpenRouter / Local Ollama` via `LLM_BASE_URL` + `LLM_MODEL_ID` + `LLM_API_KEY` | `Zero-AI Default` unless user supplies provider + model + API key; even when configured, every batch requires explicit Pre-Flight approval |
| **Default Monthly AI Call Cap** | Integer cap per user per month (e.g., `1`, `3`, `5`, `10`, `25`, `0`) or `null` (uncapped) | `5` calls/month when an LLM provider is configured (`0` in Zero-AI Default) |
| **Raw Statement Archival Policy** | `Archive raw statement in BlobStorePort (<= 4 MiB)` · `Parse-only (discard raw file after checksum verification)` · `Auto-purge raw blobs after N days` | Archive in `BlobStorePort` when configured (`<= 4 MiB`), else parse-only |

---

## 5. Delivery Target & Pre-Delivery Verification

| Query | Options / Format | Default if Unspecified |
| :--- | :--- | :--- |
| **Delivery Artifact** | `Local runnable dev/prod build` · `Container image (Docker/OCI)` · `Live deployed HTTPS URL` | Ask user (local runnable build minimum) |
| **Required Pre-Delivery Verification** | 1. **Automated Suite Green:** All unit, property, invariant, parser-corpus (BofA PDF/CSV/QFX + 8 US banks + Custom CSV), TWCNB/LogReg ML (`skip_self_labels` + sign check), 3-pass dedup, transfer pairing, budget/rollover/`Free-to-Use`/Paycheck Bridge, and multi-tenant isolation tests pass.<br>2. **Formal Proofs Green** *(if Lean 4 selected)*: All `I1`–`I10` and `T1`–`T5` proof targets compile with zero `sorry` and zero custom axioms.<br>3. **End-to-End Browser Smoke Check:** Sign up / sign in -> upload real or anonymized BofA + secondary bank statements -> pass Statement Checksum Gate -> verify 3-pass dedup on re-upload & cross-bank transfer pairing -> verify Non-AI cascade + Omnibus/P2P Quick Review bypass -> exercise Pre-Flight Approval Preview (Zero-AI Mode AND/OR real configured `BatchLlmPort`) -> inspect `Free-to-Use`, Budget Planner, Paycheck Bridge, Analytics, and AI Call Ledger -> run full JSON/CSV export and cascading account erasure.<br>4. **Security & Deployment Smoke Check** *(if deployed)*: Verify HTTPS, `__Host-session` cookie flags, CSRF `Origin`/`Sec-Fetch-Site` rejection, cross-tenant `404` isolation, and SimpleFIN SSRF rejection *(if enabled)*. | Checks 1–3 required for all builds; Check 4 required for live deployments |
