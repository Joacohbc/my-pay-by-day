# AGENTS.md — My Pay By Day

Single-user, self-hosted personal finance PWA tracking income, expenses, transfers, budgets, subscriptions, payment plans, and multi-currency conversions via a hidden double-entry accounting engine. Stack: **Java 17 + Quarkus 3 + SQLite/Flyway** (`mypaybyday/`), **React 19 + TypeScript + Vite + Tailwind CSS** (`frontend/`), **Node 22 + Hono + Vercel AI SDK** (`chatbot/`), and **Alloy + Loki + Grafana** (`docker/observability/`).

This file holds the rules an agent must follow. Detailed documentation lives in `.docs/` (Neutral Spanish) and the domain vocabulary in `.docs/context.md`.

## Where to look

| Need | Read |
| --- | --- |
| Product purpose, actors, end-to-end flows | `.docs/product.md` |
| System topology, boundaries, pipelines, decisions `D1–D12` | `.docs/architecture.md` |
| Entities, golden rules, DataTransfer, Flyway/SQLite migrations | `.docs/domain-model.md` |
| Domain vocabulary (ubiquitous language) | `.docs/context.md` |
| AI chatbot, OpenAPI client, tool manifest, prompts, attachments | `.docs/ai-chatbot.md` |
| `hbc-code-design`, Java/Quarkus & React/TS conventions, formatting | `.docs/code-conventions.md` |
| Cross-stack EN/ES localization and CI audit | `.docs/i18n.md` |
| Logging vocabulary, logs-only metrics, `rumReporter`, dashboards | `.docs/observability.md` |
| UI design tokens, typography, shapes, components | `.docs/design.md` |
| Local dev, devcontainer, Docker Compose, deployment, troubleshooting | `.docs/dev-environment.md` |
| Test suites, ArchUnit, schema baseline, contract checks | `.docs/testing.md` |

## Commands

- **Backend build & tests**: `(cd mypaybyday && ./mvnw clean compile && ./mvnw verify)`
- **Backend schema baseline check**: `./mypaybyday/scripts/verify-schema-baseline.sh`
- **Backend import sort check**: `(cd mypaybyday && ./mvnw impsort:check)`
- **OpenAPI + AI tool contract sync**: `(cd mypaybyday && ./mvnw package -DskipTests) && (cd chatbot && pnpm gen:api && pnpm gen:tools && pnpm typecheck)`
- **Frontend lint & build**: `(cd frontend && pnpm lint && pnpm build)`
- **Cross-stack i18n audit**: `(cd frontend && node scripts/i18n-audit.mjs --ci --summary) && (cd mypaybyday && node scripts/i18n-audit.mjs --ci --summary) && (cd chatbot && node scripts/i18n-audit.mjs --ci --summary)`
- **Full local stack**: `docker compose -f docker-compose.local.yml up -d --build`

## Architecture in five lines

- **Wrapper Isolation**: UI exposes only `Events` and `Templates`; `mypaybyday` exclusively owns `Transactions` and `LineItems` and enforces Zero-Sum (`Origins = Destinations`).
- **Single Ledger Owner**: `mypaybyday` is the sole write-owner of financial data (`SQLite` + Flyway + field-level encryption); `chatbot` accesses it strictly via typed `openapi-fetch`.
- **Generated Contracts**: `chatbot/src/backend/schema.d.ts` (from backend OpenAPI) and `frontend/src/lib/chat/toolManifest.generated.ts` (from `KindedTool.ui`) are generated, never hand-edited.
- **Hybrid Timezone & Context**: Audit timestamps are UTC `Instant`; business dates are wall-clock `LocalDateTime`/`LocalDate`; `api.ts` translates timezones and sends `X-Timezone`, `X-Language`, `X-Currency`.
- **Logs-Only Observability**: All 3 stacks share `silent|error|warn|info|debug|trace` (default `info`); Alloy normalizes logs to Loki for 4 Grafana dashboards—no Prometheus/metrics backend.

## MUST

- **Layered Backend**: `resource/` calls `service/` only; public `service/` methods use DTOs only, call `*Validator.validate(...)`, and declare `throws BusinessException` explicitly.
- **OpenAPI & Error Envelope**: Every JAX-RS endpoint declares `@Operation` + `@APIResponse` (with `ErrorResponseDto` for 4xx/5xx, enforced by `ResourceOpenApiArchTest`); map statuses via `MsgKey` naming (`*_NOT_FOUND`, `*_IN_USE`), never in resources.
- **Flyway & DataTransfer**: Every JPA schema change ships with a new `V{n}__*.sql` migration, passes `verify-schema-baseline.sh`, and updates `DataTransferDto`/`DataTransferService` when entity fields or aggregates change.
- **Cross-Stack Sync**: Keep EN/ES i18n in sync across all 3 stacks; run `pnpm gen:api` on API changes and `pnpm gen:tools` on chatbot tool changes; sync `TextAction` with `AiSettingsPage.tsx` and `aiPromptsStore.ts`.
- **AI Prompts & Attachments**: Include `formattingGuidance` (or `styleBlock`) and `memoriesBlock` in agentic prompts; pass attachments as backend `fileIds` via `resolveBackendFiles`; log LLM usage per step in `onStepFinish`.
- **Frontend Standards**: Use `@/` absolute imports, `<Icon />` / named wrappers from `@/components/ui/Icon` (Material Symbols Outlined), `logger`/`apiLogger` (not `console.*`), and `pnpm tsc -b`.
- **Observability**: Add any new log signal field to `stage.structured_metadata` in `docker/observability/config.alloy` in the same change.
- **Code Design & Tests**: Follow `hbc-code-design` (no explanatory comments, max 2 nesting levels, constructor DI); ship a reproducing test for every bug fix; update affected `.docs/` files and `.docs/context.md` in the same change.

## NEVER

- Never expose raw `Transaction`/`LineItem` to the UI or hard-delete a `FinanceNode` with `LineItems` (archive only).
- Never catch exceptions or build error HTTP responses inside `resource/` classes, nor pass raw strings to `BusinessException`/`Messages`.
- Never edit an already-applied Flyway migration (`V1..Vn`) or hand-edit `schema.d.ts` / `toolManifest.generated.ts`.
- Never run `tsc --noEmit` in `frontend/` (silently checks zero files due to `"files": []`).
- Never pass default fallback strings to `t('key', 'Default')`, use raw `console.*` in frontend, or accept raw Base64 attachments in new AI endpoints.
- Never put high-cardinality fields in Alloy `stage.labels`, add runtime metrics to heartbeats, or compute LLM cost in `onFinish`.

## Languages

- Code, identifiers, logs, API paths/annotations, commits, `AGENTS.md`, skills, subagents: **English**.
- `.docs/*.md`, `README.md`, user conversation: **Spanish** (standard neutral Spanish; no regionalisms or voseo).
- Commits follow Conventional Commits (`feat`, `fix`, `refactor`, `test`, `docs`, `build`, `chore`) and explain the *why*.

## Skills (`.agents/skills/`)

| Skill | Use when |
| --- | --- |
| `4y-load-context` | Loading only the `.docs/` sections and action skills governing a change |
| `4y-task` | End-to-end 4-phase delivery (`plan \| approve \| review \| finish`) |
| `4y-fix` | Small, localized surgical fix with escalation guardrail |
| `4y-explain` | Read-only high-level explanation with Mermaid diagrams |
| `4y-validate-idea` | Read-only critical audit of a raw idea against `.docs/` |
| `4y-big-plan` | Multi-step DAG initiative with stacked PRs and parallel worktrees |
| `4y-compress` | Auditing or compressing `.docs/` and `AGENTS.md` for token efficiency |
| `4y-best-practices` | Stack standards, tooling gates, and dependency update protocol |
| `4y-run-local` | Booting local dev, Docker Compose stack, and running verification suites |
| `4y-add-endpoint` | Adding or changing a Quarkus REST endpoint and syncing OpenAPI client |
| `4y-add-migration` | Evolving SQLite schema with Flyway and verifying baseline parity |
| `4y-add-ai-tool` | Adding or changing a chatbot tool, `TextAction`, or AI prompt/route |
| `4y-add-i18n-key` | Adding or changing localized keys across Backend, Frontend, or Chatbot |
| `4y-add-telemetry` | Adding a log signal, Alloy structured metadata, or Grafana panel |

## Subagents (`.agents/agents/`)

| Agent | Use when |
| --- | --- |
| `test-runner` | Running backend, frontend, chatbot, schema, contract, and i18n checks |
| `code-reviewer` | Clean-context SPEC + `.docs/` + diff review (no conversation history) |
| `doc-editor` | Syncing `.docs/*.md`, `README.md`, `AGENTS.md`, skills, and subagents |
| `migration-verifier` | Auditing Flyway/SQLite migrations, entity rules, and `verify-schema-baseline.sh` |
| `contract-auditor` | Auditing OpenAPI, `schema.d.ts`, `toolManifest.generated.ts`, `TextAction`, i18n |
| `design-reviewer` | Auditing frontend UI changes against `.docs/design.md` and i18n/icon rules |
| `docker-optimizer` | Auditing Dockerfiles, Compose stacks, UID `10001` permissions, and Alloy config |

## Workflow

- Standard task: `/4y-task plan` → `/4y-task approve` → `/4y-task review` → `/4y-task finish`
- Small surgical fix: `/4y-fix`
- Multi-step / parallel initiative: `/4y-big-plan`
- Discovery & comprehension: `/4y-validate-idea`, `/4y-explain`
- Doc deduplication & token optimization: `/4y-compress`
- Stack standards & dependency updates: `/4y-best-practices`
