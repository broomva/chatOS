# chatOS

Turborepo monorepo: AI chatbot + multi-platform bot + docs.

## Project Goal

- Product objective: Best-in-class AI chatbot monorepo template with multi-platform bot support
- Quality objective: All packages type-safe, all apps buildable, E2E passing
- Reliability objective: Deterministic builds, cached pipelines, zero flaky tests

## Control Commands

| Intent | Command |
|---|---|
| Install deps | `bun install` |
| Build everything | `turbo build` |
| Dev (all apps) | `turbo dev` |
| Quick environment and build sanity | `make smoke` |
| Static quality gates | `make check` |
| Full verification | `make test` |
| Web integration E2E | `make web-e2e` |
| Install git hooks | `make hooks-install` |
| Recovery playbook | `make recover` |
| Metalayer audit | `make control-audit` |

## Workspace Layout

| Path | Description | Port |
|---|---|---|
| `apps/web` | Next.js AI chatbot | 3000 |
| `apps/bot` | Chat SDK multi-platform bot | 3001 |
| `apps/docs` | Fumadocs documentation | 3002 |
| `packages/config` | Shared tsconfig, biome, tailwind presets | — |
| `packages/types` | Shared TypeScript types | — |
| `packages/db` | Drizzle ORM schema + queries | — |
| `packages/auth` | Better Auth config | — |
| `packages/ai` | AI SDK models, tools, streaming | — |
| `packages/ui` | shadcn/ui shared components | — |

## Dependency Graph

```
packages/config, packages/types (leaf — no deps)
  → packages/db (config, types)
  → packages/auth (config, types, db)
  → packages/ai (config, types)
  → packages/ui (config, types)
    → apps/web (ui, db, ai, auth)
    → apps/bot (ai, db, auth)
    → apps/docs (config, ui)
```

## Conventions

- **Package manager**: Bun. Never npm/yarn/pnpm.
- **Lint + format**: Biome. Never eslint/prettier.
- **Database**: PostgreSQL + Drizzle ORM. Schema in `packages/db/src/schema.ts`.
- **Auth**: Better Auth. Config in `packages/auth/`.
- **AI**: Vercel AI SDK + AI Gateway. Models in `packages/ai/src/models.ts`.
- **UI**: shadcn/ui + Radix + Tailwind v4. Components in `packages/ui/`.
- **API**: tRPC for type-safe routes in `apps/web`.
- **Streaming**: Resumable streams via Redis in `packages/ai/src/streaming.ts`.

## Rules

- Never bypass `check` or `test` without explicit escalation.
- Do not merge features without corresponding test coverage.
- Keep changes scoped to one plan objective at a time.
- Update control docs and policy when behavior changes.
- Escalate to human when retry budget is exhausted.
- Use Bun exclusively as package manager. Never npm/yarn/pnpm.
- Use Biome for lint+format. Never eslint/prettier.
- All new packages must follow the `packages/{name}` convention with proper exports.

## Before Committing

1. `make smoke` — environment + build sanity
2. `make check` — lint + typecheck
3. `make test` — full verification

## Execution Plans

- For tasks > 30 minutes, update `PLANS.md` before coding.
- Record checkpoints and final verification commands.

## Observability

- Include `run_id`, `trace_id`, and `task_id` in major workflow logs.
- Use structured logging in all API routes.

## Skills

- Project skills: `./skills/` — development guidance for agents
- Published: `broomva/agent-control-metalayer-skill`, `broomva/harness-engineering-skill`
