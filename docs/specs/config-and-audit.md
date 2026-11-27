<!-- Repo copy of board card F3/F4 v1.0 (D13). Written by the architecture board; do not edit. -->
# Spec F3/F4 — Audit log + Config store · v1.0 Approved · 2026-11-27 (T24, T27)

Status: **Approved (T27, D13)**. Builds on F2 (entities), W2 (gates), W4 (TSD template), D1 (role-ready), D10/T22 (built-in defaults), IR7/IR8 (reproducible, versioned templates). Repo: `docs/specs/config-and-audit.md` (this content) · `docs/build/F3.md` · `docs/build/F4.md`.

## 1. Purpose
- **F3 Audit log** — append-only history of everything that happened to a work item and to config: who, which role, what, under which versions. Feeds U2 timeline, TSD Annex A (decision log) and replay.
- **F4 Config store** — all admin-controlled settings as versioned data, each type with a built-in default so the app runs with zero configuration (T22). Every run, decision and TSD snapshot records the config versions it used. Includes F5 actors & roles as config type CT7 (A34).

## 2. Construct
```
                 ┌──────────── F4 CONFIG ─────────────┐
 built-in default│ CT1 Workflow+gates  CT5 Catalogs    │ admin (= single user now)
 (read-only, code)│ CT2 Input templates CT6 Rule set    │ edits → new version → activate
        └───────►│ CT3 TSD template    CT7 Actors      │◄──────────────
                 │ CT4 Tenants         CT8 AI runner   │
                 └──────────┬─────────────────────────┘
                 resolve: pinned version ?? active version ?? built-in default
                            │ configRef {type, id, version}
                            ▼
   W2 stage engine ── StageRun · Decision · TSD snapshot (F2 state, records configRefs)
                            │ every change emits
                            ▼
                 ┌──────── F3 AUDIT (append-only, hash-chained) ─────────┐
                 │ WI stream: data/work-items/WI-0001/audit.jsonl        │
                 │ System stream: data/audit/system.jsonl (config, actors)│
                 └──────────────────────┬────────────────────────────────┘
                     U2 timeline · TSD Annex A · replay / verify
```

## 3. F4 Config types
| ID | Type | Holds | Built-in default | Used by |
|---|---|---|---|---|
| CT1 | Workflow & gates | Stage order (from fixed enum, D8), enabled stages, GateConfig per stage: `requiredRole`, `allowedOutcomes`, `blockOn` | `WF-DEFAULT v1`: 6 stages, human gate each, `blockOn: [block]`, no auto-approve (D9) | W2 |
| CT2 | Input templates & contracts | Supported versions of IC2/IC3/IC4 templates and IC1 JSON contracts (IR8) | `IN-DEFAULT v1`: templates v0.3; IC1 none | S1 |
| CT3 | TSD template | Section/heading map → TSD data sections (TR8) | `TSD-DEFAULT v1` (TR9) | W4 |
| CT4 | Tenants | Target tenants: id, URL, env (non-prod only), alias names. **No secrets** — credentials from env only | `TEN-DEFAULT v1`: empty → S5 blocked with "no tenant configured" | S5, I2 |
| CT5 | Catalogs | IC6 design options, pattern catalog, error strategies | `CAT-DEFAULT v1`: shipped catalog (empty skeleton until S2 card) | S2 |
| CT6 | Rule set | Which rule-atom set/version is active, severity map | `RS-DEFAULT v1`: all `active` atoms | S4, G1 |
| CT7 | Actors & roles (F5) | Actors, roles held | `ACT-DEFAULT v1`: `local-user` with roles `developer, architect, admin` (D1) | W2 gates, F3 |
| CT8 | AI runner pins | Skill version + model per AI step (ER1) | `AI-DEFAULT v1`: pinned set shipped with app (placeholder until I1) | I1 |

### 3.1 Config rules
| ID | Rule |
|---|---|
| CR1 | Every config type has a built-in default in code: read-only, always valid, always available. |
| CR2 | Config versions are immutable. Change = new version (draft → active → retired). |
| CR3 | Resolution: version pinned on the work item, else active configured version, else built-in default. Result is a `configRef {type, id, version}`. |
| CR4 | Activation validates schema (zod) + cross-checks (`requiredRole` exists in CT7, stage kinds in enum, tenant env ≠ prod, ids unique). Invalid → not activatable, field-level errors. |
| CR5 | Activation and retirement are audit events (system stream) with actor + role. Later role `admin` required (D1). |
| CR6 | Pinning per work item (A33, §5). |
| CR7 | Config holds settings and layouts, never secrets and never work-item data. |
| CR8 | Format: YAML files in `config/`, one file per version, validated by zod schemas (A35). |

## 4. F3 Audit events
Event = `{id, stream, seq, at, type, actor, role, subject {workItemId?, stageRunId?, artifactId?, configRef?}, payload, configRefs[], runner? {skill, skillVersion, model}, prevHash, hash}`

| Group | Event types |
|---|---|
| Work item | `workitem.created` · `workitem.cancelled` |
| Stage | `stagerun.started` · `stagerun.failed` · `stagerun.retried` · `stagerun.awaiting` · `stage.reopened` · `stagerun.superseded` |
| Gate | `decision.made` (approve/revise/reject + comment) · `question.answered` (IC5) |
| Content | `artifact.created` · `check.recorded` · `tsd.snapshot` · `release.deployed` |
| System | `config.activated` · `config.retired` · `config.pinned` · `actor.changed` |

### 4.1 Audit rules
| ID | Rule |
|---|---|
| AR1 | Append-only JSONL; no update, no delete. Correction = new event referencing the old one. |
| AR2 | Hash chain per stream: `hash = sha256(canonical(event without hash) )`, `prevHash` = previous event's hash (genesis = `0`×64). `verify(stream)` detects edits, gaps, reorders (A31). |
| AR3 | One domain service writes the audit event and the state file together: event first, then state; a startup check reports/reconciles a missing state write. |
| AR4 | F2 state files = current truth; audit = history. Not event-sourced (A32). |
| AR5 | Every event carries actor + role (D1) and the configRefs in force. |
| AR6 | No secrets, no payload bodies — artifact IDs + hashes only. |

## 5. Pinning — reproducibility (A33)
```
WI created ──► pins CT1 workflow, CT7 actors
S1 accept  ──► pins CT2 templates
S2 start   ──► pins CT5 catalog, CT8 AI pins
S4 start   ──► pins CT6 rule set
TSD snapshot ─► uses CT3 active at snapshot time (layout only, TR8)
S5         ──► CT4 tenant resolved at release (G5 shows it)
Admin activates new version ─► affects NEW work items only
Developer "re-pin" on a WI ─► explicit action, audit event config.pinned, affected open stages re-run
```
Pins are stored on the WorkItem as `pins: {CT1: configRef, …}` (F2 additive field).

## 6. Storage
```
config/                         (admin-owned, versioned YAML, committed to git)
  workflow/WF-CUSTOM@2.yaml
  tsd-template/TSD-ACME@1.yaml
  active.yaml                   (type → id@version pointer)
packages/config/src/defaults/   (built-in defaults, read-only, in code)
data/audit/system.jsonl
data/work-items/WI-0001/audit.jsonl
```
Packages: `packages/audit` (event schema, `AuditRepo`, writer, `verify()`) · `packages/config` (schemas per CT, defaults, resolver, validator, `ConfigRepo`, activate/retire/pin).

## 7. Decisions (resolved T27, D13)
| ID | Decision |
|---|---|
| A31 | Hash chain per audit stream, `verify()` |
| A32 | State files = truth, audit = history; not event-sourced |
| A33 | Config pinned per work item at stage entry; new config affects new work items only; explicit, audited re-pin |
| A34 | F5 Actors folded into F4 as CT7; no separate F5 card in Inc 1 |
| A35 | YAML files in `config/`, zod-validated |

## 8. Acceptance criteria
1. With empty `config/`, every type resolves to its built-in default.
2. Activating an invalid version fails with field-level errors (CR4); built-in defaults cannot be modified.
3. Resolver returns pinned → active → default, always as a configRef.
4. A new active CT1 version does not change a WI pinned to the old one unless re-pinned (A33); re-pin writes `config.pinned`.
5. Every audit event carries actor, role, configRefs; `verify()` passes on a clean stream and fails on an edited, deleted or reordered line.
6. No secrets or payload bodies in audit events (scan test).
7. Tenant with env `prod` cannot be activated.
8. No UI (U4 later), no LLM, no network.

## 9. Out of scope
Config editing UI (U4) · role-based approval of config changes (later, D1) · waiver flow (G5) · rule-atom authoring (G1) · real catalog/AI-pin content (S2, I1 cards) · audit export/SIEM · DB backend.
