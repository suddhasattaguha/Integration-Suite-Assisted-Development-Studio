# Decisions and open questions

Mirror of the architecture board (`vision-mindmap.md`). Synced 2026-11-27 (D11). D = decided, A = open.
Do not implement open or proposed items as decided.

## Decided
| ID | Date | Decision | Consequence |
|---|---|---|---|
| D1 (A9) | 2026-11-27 | Single-user app now; role-based later | No approval routing yet. Keep `owner`, `role`, `approvedBy`, `requiredRole` in the data model |
| D2 (A17) | 2026-11-27 | New workspace, design-first; port proven assets from the old app | Old repo frozen read-only until parity. ADR 0001 |
| D3 (A19, T6) | 2026-11-27 | Design in claude.ai project, build in Claude Code (VS Code). Repo `docs/` is source of truth for specs | Project keeps vision/handoff/decision log only |
| D4 (T8) | 2026-11-27 | Component by component: card designed and approved on the board before any build instruction | Bootstrap = Phase 0 only; build files in `docs/build/<id>.md`; new app must not mirror the old app |
| D5 (T12) | 2026-11-27 | Controlled input only: ecosystem-tool JSON or templated Word/Excel/defined formats, plus typed clarifying questions; no open natural-language intent | S1 validates every input against a template/schema; gaps → typed questions (live spec §2) |
| D6 (T17) | 2026-11-27 | Mapping-first: mappings built standalone, validated by rules and sample input/output tests, locked, then embedded into the iFlow | S3a mapping track (gate GM) before S3b assembly; IC7 sample pairs; expected outputs never from AI |
| D7 (A18e, T19) | 2026-11-27 | Work item = one interface bundle (iFlow + mappings + config + API across branches A/B/C) | One spec input set, one release record per interface; Artifact carries `branch` |
| D8 (A18a–d, T19) | 2026-11-27 | Domain model approved: 6 fixed stage kinds (spec · design · mapping · assembly · review · release); revise = new attempt of same stage, explicit reopen supersedes downstream; thin batch; checks in any stage | `docs/specs/domain-model.md` v1.0, `docs/build/F2.md` |
| D9 (W2a–e, T19) | 2026-11-27 | Workflow approved: G5 before deploy · S4 separate · no auto-approve · mapping chain shape proposed by S2 as best fit with rationale, decided by the developer at G2 (no cap) | `docs/build/W2.md`; slot `rationale` field |
| D10 (A27–A30, T20–T22) | 2026-11-27 | Side-by-side TSD per interface, built from stage data and decisions; template = app config (F4), content later; built-in `TSD-DEFAULT v1` when nothing configured; AI narrative limited; HTML now, Word later; attempts only in decision log | `docs/build/W4.md`; F4 gets TSD template config type |
| D11 (T23) | 2026-11-27 | Board → repo sync: decisions and approved specs copied to repo `docs/`; "approved, not synced" until written | This file and `docs/build/` are the synced copies |
| D12 (T23) | 2026-11-27 | Living solution document in `docs/solution/` (live spec + diagrams), updated by the board at every design step; Claude Code fills `as-built.md` only | See CLAUDE.md documentation rules |
| D13 (A31–A35, T27) | 2026-11-27 | Card F3/F4 approved: audit hash chain per stream (A31) · state files = truth, audit = history (A32) · config pinned per work item at stage entry, new config → new work items only, audited re-pin (A33) · F5 actors folded into F4 as CT7 (A34) · config as YAML in `config/`, zod-validated (A35) | `docs/specs/config-and-audit.md`, `docs/build/F3.md`, `docs/build/F4.md`; W2 after F4 |
| A25 | 2026-11-27 | Accepted: IC7 mapping sample pairs = extra sheet in the IC3 mapping Excel template | |
| A26 | 2026-11-27 | Accepted: mapping test runner = local Saxon first | |

## Proposed (not yet decided)
| ID | Topic | Proposal |
|---|---|---|
| A10 | Eval granularity | Skill + pattern + end-to-end |
| A11 | Promotion model | draft → candidate (evals pass) → active (human approves delta) |
| A12 | Separation of duties | Skill change and eval change never in one approval |
| A13 | Shared key | Rule IDs link knowledge, skills, evals |
| A14 | Granularity | Few skills, many rule atoms, one index/router |
| A15 | Rule-atom schema | `docs/specs/rule-atom-schema.md` (pending A15a severity scale, A15b naming.md migration) |

## Open
| ID | Topic |
|---|---|
| A1 | Single headless agent vs orchestrated subagents |
| A2 | MCP vendor-neutral layer: keep, park, drop (parked) |
| A3 | Agent as designer vs translator (leaning: designer) |
| A4 | Builder coverage vs design freedom |
| A5 | Knowledge locations — one source of truth |
| A6 | Lifecycle depth (design-time only vs deploy/monitor) |
| A7 | Runtime/hosting (local vs hosted multi-user) |
| A8 | How quality is proven |
| A15a | Severity scale MUST/SHOULD/MAY → block/warn/info |
| A15b | Migrate `naming.md` into atoms or keep grouped |
| A16 | Policy waivers/exceptions |
| A20 | iFlow engine (I3): port old builder as a library vs rewrite (recommendation: port) |
| A21 | Legacy skill/docs in `reference/`: keep as study material or remove |
| A22 | Input contracts for Pattern Bench and Registry tool |
| A23 | Free-text "additional instructions" outside template fields: allowed or catalog only |
| A24 | Mapping (IC3) and config (IC4) Excel templates: reuse v0.3 or define new |
| A27a | TSD template content (later, as F4 config) |
