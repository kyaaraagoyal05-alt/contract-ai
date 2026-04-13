# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **AI**: Anthropic Claude via Replit AI Integrations (`@workspace/integrations-anthropic-ai`)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### ContractAI Word Add-in (`artifacts/word-addin`)
- Preview path: `/`
- React + Vite frontend with Office.js-style task pane UI
- Three tabs: Analyze, Redline, Clause Insights
- Shows RAG clause library at the bottom
- Security banner: no data stored, ephemeral processing

### API Server (`artifacts/api-server`)
- Routes under `/api`
- Contract analysis endpoints:
  - `POST /api/contract/analyze` — AI clause risk analysis with RAG context
  - `POST /api/contract/redline` — Redline suggestions by perspective (buyer/seller/neutral)
  - `POST /api/contract/comment` — Word comment generation
  - `POST /api/rag/insights` — Clause variants (market standard / aggressive / fallback)
  - `GET /api/rag/library` — In-memory clause library categories

## Security Architecture

- **Zero data retention**: No contract text, prompts, or responses are stored
- **Ephemeral processing**: All data exists only for the duration of the HTTP request
- **Private RAG**: In-memory clause library (`artifacts/api-server/src/lib/rag.ts`)
- **No model training**: Anthropic API called in stateless mode
- **Client-controlled**: The clause library is a static, replaceable in-memory dataset

## Orby Python API (`artifacts/orby-api`)

FastAPI backend for the Orby multi-tenant platform. Runs on port 8000.

### Files
- `vertical_config.py` — Vertical config (insurance, commercial, legal) with contract types, colors, prompt file paths
- `auth_middleware.py` — `get_current_tenant()` FastAPI dependency: validates Supabase JWT, fetches tenant + account_controls, raises 401/403
- `account_middleware.py` — `check_usage_limit()`: enforces trial expiry (402) and monthly limits (429)
- `tenant_service.py` — `create_tenant()`, `get_tenant_by_user()`, `increment_usage()` using Supabase Python client
- `supabase_client.py` — Lazy Supabase client (initialized on first call, 503 if credentials missing)
- `main.py` — FastAPI app with endpoints:
  - `POST /api/v1/auth/register` — Create Supabase user + tenant
  - `POST /api/v1/auth/login` — Authenticate, return access_token + tenant info
  - `GET /api/v1/config/vertical` — Vertical config for authenticated tenant
  - `GET /api/v1/account/status` — Full account_controls for authenticated tenant
  - `GET /api/v1/health` — Health check

### Required Secrets (add via Replit Secrets tab — lock icon in sidebar)
| Secret | Where to get it |
|---|---|
| `SUPABASE_URL` | Supabase → Settings → API → Project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase → Settings → API → service_role key |
| `SUPABASE_DB_URL` | Supabase → Settings → Database → Connection string |
| `ADMIN_SECRET_KEY` | Any long random string you invent |
| `STRIPE_SECRET_KEY` | Stripe Dashboard → Developers → API keys → Secret key |
| `STRIPE_WEBHOOK_SECRET` | Stripe Dashboard → Developers → Webhooks → signing secret |
| `RESEND_API_KEY` | resend.com → API Keys |
| `FRONTEND_URL` | Your Railway deployment URL (e.g. https://orby.railway.app) |

### Supabase Schema (run in Supabase SQL editor)
Tables: `tenants`, `account_controls`, `knowledge_items`, `playbooks`, `analysis_results`, `usage_events`
Extensions: `pgvector` (for embeddings)
RLS policies on all tables using `auth.uid()`

## Anthropic Integration

- Uses Replit AI Integrations proxy (no user API key required)
- Model: `claude-sonnet-4-6` for analysis/redline/insights, `claude-haiku-4-5` for comments
- Integration library: `lib/integrations-anthropic-ai`
- Env vars: `AI_INTEGRATIONS_ANTHROPIC_BASE_URL`, `AI_INTEGRATIONS_ANTHROPIC_API_KEY` (auto-provisioned)
