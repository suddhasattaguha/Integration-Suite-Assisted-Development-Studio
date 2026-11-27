# Diagram index — solution document (D12)

Every map and schematic of the solution, in Mermaid or ASCII. Written by the architecture board; Claude Code does not edit.
Synced 2026-11-27.

| # | Diagram | Status | Source |
|---|---|---|---|
| 1 | Input contract | Agreed (D5) | live-spec §2 |
| 2 | Execution model AI vs code | Proposed | live-spec §3 |
| 3 | Mapping-first flow | Agreed (D6) | live-spec §3.5, W2 |
| 4 | Stage workflow + gates | Agreed (D9) | W2 |
| 5 | Mapping slots order | Agreed (D9) | W2 §4.1 |
| 6 | Entity map | Agreed (D8) | F2 |
| 7 | StageRun lifecycle | Agreed (D8) | F2 |
| 8 | Side-by-side TSD | Agreed (D10) | W4 |
| 9 | Config + audit construct | Agreed (D13) | card F3/F4 |
| 10 | Config pinning timeline | Agreed (D13) | card F3/F4 |
| 12 | Audit hash chain | Agreed (D13, A31) | card F3/F4 §4.1 |
| 13 | Build order | Agreed (D4) | build/README |
| 11 | Design-to-build flow | Agreed (D4, D11) | build/README |

## 1. Input contract (D5)
```
            ACCEPTED                                    REJECTED
 ┌─────────────────────────────────┐        ┌───────────────────────────┐
 │ IC1 Ecosystem tools (JSON)      │        │ free-text prompts / chat  │
 │ IC2 Interface spec (Word tmpl)  │        │ emails, meeting notes     │
 │ IC3 Mapping spec (Excel tmpl)   │──► S1  │ screenshots, untemplated  │
 │ IC4 Config data (Excel/YAML)    │  Spec  │ documents                 │
 │ IC5 Clarification answers       │ intake │ "build me an interface    │
 │ IC6 Design instructions (catalog)│       │  that does X"             │
 └─────────────────────────────────┘        └───────────────────────────┘
 + IC7 mapping sample pairs (extra sheet in IC3) → S3a
```

## 2. Execution model
```
Template input ─► [DET parse + validate] ─► [AI interpret / propose] ─► [DET schema + rule check] ─► gate (human) ─► [DET generate / deploy]
```

## 3. Mapping-first (D6)
```
IC3 mapping spec + IC7 samples ─► AI writes logic ─► CODE: compile · rules · run samples · row coverage ─► GM gate ─► locked version ─► iFlow assembly
```

## 4. Stage workflow + gates (D9)
```mermaid
flowchart LR
  S1[S1 Spec] -->|G1| S2[S2 Design]
  S2 -->|G2| S3a[S3a Mapping per slot]
  S3a -->|GM| S3b[S3b Assembly]
  S3b -->|G3| S4[S4 Review]
  S4 -->|G4| S5[S5 Release]
  S5 -->|G5 before deploy| D((deployed))
```
Every gate: approve · revise (new attempt) · reject. No auto-approve.

## 5. Mapping slots order
```
S2 Design (iFlow first)                     S3a Mapping track (per slot)           S3b Assembly
iFlow steps + MAPPING SLOTS ─► G2 ─► M1 build · rules · samples ─GM─► lock ─┐
  slot = position · in/out schema           M2 build · rules · samples ─GM─► lock ─┼─► bind XSLT into slot ─► package
         type · single | chain + rationale  ...                                    ┘
```

## 6. Entity map (D8)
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

## 7. StageRun lifecycle (D8)
```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> running
  running --> failed
  failed --> running : retry
  running --> awaiting_decision
  awaiting_decision --> approved
  awaiting_decision --> revise : new attempt n+1
  awaiting_decision --> rejected
  approved --> superseded : earlier stage reopened
  approved --> [*]
  rejected --> [*]
```

## 8. Side-by-side TSD (D10)
```
 BUILD (left)                          TSD (right, live)
 S1 Spec ──────── G1 ✔ ───────────►    1 Overview & requirements · Q&A
 S2 Design ────── G2 ✔ ───────────►    2 Solution design · slots + rationale
 S3a Mapping ──── GM ✔ ───────────►    3 Mappings · sample results · versions
 S3b Assembly ─── G3 ✔ ───────────►    4 Build artifacts · config
 S4 Review ────── G4 ✔ ───────────►    5 Quality · checks · waivers
 S5 Release ───── G5 ✔ ───────────►    6 Deployment  → TSD v1.0 frozen + hashed
                                       Annex: decision log · traceability · versions
          TSD template = F4 config · built-in TSD-DEFAULT v1
```

## 9. Config + audit construct (D13)
```
 built-in defaults (code, read-only) ─┐
 config/ (admin, versioned YAML) ─────┼─► resolve: pinned ?? active ?? default ─► configRef ─► StageRun · Decision · TSD snapshot
                                      │                                                     │
                                      └── activate/retire ──► audit system stream           ▼
                                                                  audit work-item stream (append-only, hashed)
```

## 10. Config pinning timeline (D13)
```
WI created ──► pins CT1 workflow, CT7 actors
S1 accept  ──► pins CT2 templates
S2 start   ──► pins CT5 catalog, CT8 AI pins
S4 start   ──► pins CT6 rule set
TSD snapshot ─► CT3 active at snapshot time (layout only)
S5         ──► CT4 tenant resolved at release
New config version ─► new work items only · explicit re-pin = audit event
```

## 11. Design-to-build flow (D4, D11)
```
Card (board) ──► approve (D-n) ──► docs/build/<id>.md ──► Claude Code builds ──► as-built.md ──► review on board
```

## 12. Audit hash chain (A31)
```
genesis 000…0 ─► event 1 (prevHash=000…, hash=h1) ─► event 2 (prevHash=h1, hash=h2) ─► event 3 (prevHash=h2, hash=h3)
edit / delete / reorder any line ─► chain breaks ─► verify(stream) fails at first bad seq
```

## 13. Build order (D4)
```
Phase 0 ─► F2 domain+store ─► F3 audit ─► F4 config ─► W2 stage engine ─► W4 TSD   (⛔ review on board after each)
```

