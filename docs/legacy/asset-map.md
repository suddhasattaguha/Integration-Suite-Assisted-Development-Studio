# Asset map — old app → new workspace

Old repo (read-only): `C:\Users\suddg\Documents\integration-agent-studio`

## Already copied (by the architecture board)
| Old | New | Status |
|---|---|---|
| `knowledge/guidelines/naming.md`, `review-checklist.md` | `knowledge/guidelines/` | As-is. Later → rule atoms (A15b) |
| `knowledge/patterns/README.md` | `knowledge/patterns/` | As-is |
| `.claude/skills/naming/` | `.claude/skills/naming/` | Active |
| `.claude/skills/iflow/` (+ `reference/`), `.claude/agents/iflow-modeler.md` | `reference/legacy-skills/` | Inactive; rework in stage-skill cards |
| `templates/specs/*` (v0.3) | `templates/specs/` | As-is |
| `specs/*` (generated) | `reference/legacy-outputs/` | Not golden truth |
| `Context/*.zip`, `IntegrationContent.edmx`, `sample-iflow/`, `Z_HTTP_Message_Forward_Mail(1)/` | `reference/tenant-exports/` (the last renamed without `(1)`) | Independent truth |
| `spec-inputs/INT-0042.md` | `spec-inputs/` | Sample, git-ignored |
| `evals/cases/*.json` | `evals/cases/legacy/` | Old format; migrate later |
| `docs/architecture.md`, `backlog.md`, ADR 0001 | `docs/legacy/` | Reference only |
| `.editorconfig`, `.gitattributes`, `tsconfig.base.json`, `btp-tenants.example.json` | root | As-is |

## Candidate code (use only when an approved build file in `docs/build/` names the exact path)
| Old path | New package | Notes |
|---|---|---|
| `apps/web/lib/iflow/**` (builder, blocks, catalog, validate, xml, package, library/*.groovy, tests, fixtures) | `packages/iflow-builder` | Keep tests green. Remove Next.js coupling. `catalog.md` moves with it |
| `apps/web/lib/spec-input/**` (docx → spec md) | `packages/spec-input` | With tests |
| `apps/web/lib/btp/**` (client, tenants) | `packages/btp-client` | Non-prod guard stays mandatory |
| `packages/shared/src/index.ts` | `packages/domain` (merge) | Only types still needed |

## Not ported (parked or retired)
| Old | Why |
|---|---|
| `apps/orchestrator`, `packages/mcp-ipaas` | Dormant; parked until A1/A2 |
| `apps/web/app/**` (UI) | Rebuilt around work items and stages |
| `.vscode/settings.json` | Personal editor settings |
| `.env`, `btp-tenants.json` | Secrets/local config — recreate by hand |
| `repo.bundle`, extracted folders that duplicate a zip (`Test-Demo-iFlow*`) | Not needed |
