# Spec — Workbench domain model (A18)

- Status: **Approved v1.0** (2026-11-27, D7 + D8). Build file: `docs/build/F2.md`.
- Source: board card F2 v1.0. Do not edit here; changes come from the architecture board.

## 1. Purpose
One typed model for a work item moving through stages, with human decisions at gates, versioned artifacts and
role-ready fields (D1). Stored in files behind a repository interface (ADR 0002) so a DB can replace it later.

**Work item = one interface bundle (D7):** one interface (e.g. INT-0042) = one spec input set, many artifacts across
branches A/B/C (iFlow, mappings, config, API proxy), one release record.

## 2. Entity map
```mermaid
erDiagram
  BATCH ||--o{ WORK_ITEM : groups
  WORK_ITEM ||--o{ STAGE_RUN : has
  STAGE_RUN ||--o{ ARTIFACT : produces
  STAGE_RUN }o--o{ ARTIFACT : consumes
  STAGE_RUN ||--o{ CHECK_RESULT : records
  STAGE_RUN ||--o| DECISION : "closed by"
  GATE_CONFIG ||--o{ DECISION : "rule at time of"
  ACTOR ||--o{ DECISION : makes
```

| Entity | Key fields | Owner |
|---|---|---|
| WorkItem | `id` WI-0001 · `title` · `interfaceId` INT-0042 · `status` · `currentStage` · `batchId?` · `targetTenant` · `createdBy` · `createdAt` · `rev` | F2 |
| StageRun | `id` · `workItemId` · `stage` · `slotId?` (mapping runs) · `attempt` · `status` · `inputs[]` · `outputs[]` · `runner {skill, skillVersion, model}` · `supersededBy?` · `startedAt/endedAt` | F2 |
| Artifact | `id` · `stageRunId` · `kind` · `branch` A/B/C · `version` · `sha256` · `path` · `derivedFrom[]` · `specRefs[]` (FR/BR/EX ids) | F2 (W3 stores) |
| CheckResult | `id` · `stageRunId` · `ruleId` POL-xx · `severity` · `outcome` pass/fail/n.a. · `evidence` · `waiverId?` | F2 (G1 fills) |
| Decision | `id` · `stageRunId` · `outcome` approve/revise/reject · `actor` · `role` · `comment` · `gateConfigVersion` · `at` | F2 (F3 audits) |
| GateConfig | `stage` · `requiredRole` · `allowedOutcomes` · `blockOn` severities · `version` | F4 (referenced only) |
| Actor | `id` · `roles[]` (single user = all roles) | F5 / F4 (referenced only) |
| Batch | `id` · `title` · `itemIds[]` — reserved, no logic in v1 | W1 later |

Stage enum: `spec · design · mapping · assembly · review · release`.

Additive (D13, built in F4): WorkItem gets optional `pins` — configRef per config type (see `config-and-audit.md` §5).

## 3. Lifecycles
```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> running
  running --> failed
  failed --> running : retry (same attempt)
  running --> awaiting_decision
  awaiting_decision --> approved
  awaiting_decision --> revise : new attempt n+1
  awaiting_decision --> rejected
  approved --> superseded : earlier stage reopened
  approved --> [*]
  rejected --> [*]
```
WorkItem status: `draft → in-progress(stage) → released | rejected | cancelled`. Derived from its stage runs, never set by hand.

## 4. Decisions
| ID | Decision |
|---|---|
| A18a | Fixed stage kinds as enum (6); order + gate settings in F4 config. New kinds only by code change |
| A18b | Revise = new attempt of the same stage, decision comment as input. Reopen earlier stage = explicit action → downstream runs `superseded` |
| A18c | Thin Batch: groups items, each item runs alone. Batch gate later |
| A18d | Checks run in any stage → CheckResult on the run. Gate blocks approve while a `blockOn` fail is unwaived. S4 = full review |
| A18e | Work item = interface bundle (D7) |

## 5. Storage (file store, behind interfaces)
```
data/
  work-items/WI-0001/
    work-item.json
    runs/design-02/run.json
    runs/mapping-M1-01/run.json        (per slot)
    runs/design-02/checks.json
    runs/design-02/decision.json
    artifacts/<artifactId>/<file> + meta.json   (sha256)
  batches/B-001.json
```
Interfaces: `WorkItemRepo · StageRunRepo · ArtifactRepo · DecisionRepo`. Optimistic lock via `rev`.
Writes atomic (temp + rename). Artifacts immutable; new version = new id.
