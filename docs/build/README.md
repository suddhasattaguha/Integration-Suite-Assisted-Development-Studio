# Build instructions — how components get built (D4)

Every component is designed and approved on the architecture board (claude.ai project "BTP Integration Automatization")
as a **component card**. Only then a build file `docs/build/<id>.md` is written here. Claude Code builds from that file only.

```
Card (board) ──► approve (D-n) ──► docs/build/<id>.md ──► Claude Code builds ──► as-built.md ──► review on board
```

## Rules for Claude Code
1. **No build file → no code.** Build only files with status `Ready` in the table below, in the order given.
2. A build file is the instruction; `docs/specs/` and `docs/solution/live-spec.md` give context. Never change them.
3. If the build file and reality disagree (missing info, conflict, a better idea), stop that task, write it to
   `docs/open-items.md` and continue with the next task.
4. Legacy code (`C:\Users\suddg\Documents\integration-agent-studio`, read-only) may be used **only** when a build file names
   the exact path. The new app must not mirror the old app's structure or UI.
5. After each component: update `docs/solution/as-built.md` (packages, how to run/test, deviations), then ⛔ STOP and report.
6. Quality bar: `pnpm typecheck && pnpm test` green; Conventional Commits; one component per branch or commit series.

## Build file template
```
# Build <id> — <name>
Status · Card version · Decisions
1 Goal          2 Read first      3 Deliverables (packages, files)
4 Model / rules 5 Tasks (ordered checklist)   6 Acceptance tests
7 Out of scope  8 STOP
```

## Component map (from the board's build plan)
| Layer | ID | Component | Card | Build file |
|---|---|---|---|---|
| Foundation | F1 | Repo & tooling | Phase 0 | `bootstrap-tasks.md` |
| | F2 | Domain model & storage | v1.0 Approved (D7, D8) | **Ready** `F2.md` |
| | F3 | Audit log | v1.0 Approved (D13) | **Ready** `F3.md` (after F2) |
| | F4 | Config store (incl. F5 actors as CT7) | v1.0 Approved (D13) | **Ready** `F4.md` (after F3) |
| | F5 | Actors & roles | folded into F4 as CT7 (A34) | — |
| Workflow | W1 | Work item management | — | not yet |
| | W2 | Stage engine & gates | v1.0 Approved (D9) | `W2.md` — **Blocked** until F4 built and reviewed |
| | W3 | Artifact store | in F2 | — |
| | W4 | Side-by-side TSD builder | v1.0 Approved (D10) | `W4.md` — **Blocked** until W2 built |
| Stages | S1–S5 | Spec · Design · Mapping/Assembly · Review · Release | — | not yet |
| Integration | I1–I7 | LLM runtime · BTP client · iFlow engine · mapping builder · tenant config · APIM · events | — | not yet |
| Govern | G1–G5 | Rule atoms · router · eval runner · control center · waivers | — | not yet |
| UI | U1–U5 | Shell · stage timeline + gate panel (+ TSD side panel) · viewers · admin config · control center | — | not yet |

## Increments
| Inc | Goal | Components |
|---|---|---|
| 1 Walking skeleton | One work item through all stages with gates; stages stubbed | F1–F4, W1–W4, U1–U2 |
| 2 Real build path | Spec → design → mapping → assembly → upload for one interface | S1–S3, S5, I1–I4, U3 |
| 3 Review & rules | Checks and report gate the build | S4, G1, G2 |
| 4 Govern | Evals and control center | G3, G4, U5 |
| 5 Admin & scale | Config UI, waivers, mass creation | U4, G5, W1 batch |

## Order now
Phase 0 → **F2** → **F3** → **F4** → W2 → W4. Each step ends at its ⛔ STOP for review on the board.
