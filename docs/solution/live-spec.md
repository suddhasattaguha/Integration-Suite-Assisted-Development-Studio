# Integration Suite Assisted Development Studio — Live Spec (v0.11 · 2026-11-27)

> Repo copy of the architecture board's live spec (D11, D12). Written by the board only — Claude Code does not edit this file.
> Status per section: Draft · Proposed · Agreed. Only **Agreed** content with a `Ready` build file may be implemented.
> Diagrams index: `docs/solution/diagrams.md` · As-built: `docs/solution/as-built.md`.

## Contents
1. Purpose & scope — Draft
2. Input boundaries (input contract) — **Agreed principle (D5)**, details Proposed
3. Execution model: AI reasoning vs deterministic — Proposed; mapping-first **Agreed (D6)**
4. Workflow: work item, stages, gates — **Agreed (D7–D9)**
5. What the app builds (artifact scope) — Proposed
6. Solution documentation: side-by-side TSD — **Agreed (D10)**; template content open
7. Configuration & audit — **Agreed (D13)** (card F3/F4 v1.0)
8. Roles — placeholder (D1); actors = config CT7 (D13)
9. Governance: rules, evals, waivers — placeholder
10. Glossary
11. Change log

---

## 1. Purpose & scope
The app turns **controlled, structured input** into SAP Integration Suite delivery artifacts (iFlows, mappings, scripts, config, APIs) through staged generation with a human decision at every gate, and documents every step in a TSD built side by side. Single user now, role-based later (D1). Non-prod tenants only.

Out of scope now (parked feature sets): P1 Test & prove · P2 Connectivity · P3 B2B.

## 2. Input boundaries (input contract)
### 2.1 Principle (D5)
Nothing starts from open or loosely specified natural-language text. Every input is either machine-readable from an ecosystem tool or a document in a defined template. Gaps are closed by structured clarifying questions, never by guessing.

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
```

### 2.2 Input channels
| ID | Channel | Format | Content | Enters at |
|---|---|---|---|---|
| IC1 | Ecosystem tools — Pattern Bench, Registry tool | Versioned JSON contract (schema per tool) | Chosen pattern, interface metadata, IDs | S1 |
| IC2 | Interface spec | Word template (v0.3) with fixed sections | Scenario, systems, FR/BR/EX/NFR items with IDs | S1 |
| IC3 | Mapping spec | Excel template | Source field · target field · rule · mandatory · value mapping ref | S1 |
| IC4 | Config data | Excel template or YAML | Externalized parameters per tenant, value-mapping lists, number ranges, alias names | S1 |
| IC5 | Clarification answers | Typed answers to app-generated questions | Choice · boolean · number · constrained text | S1, S2 gates |
| IC6 | Design instructions | Selection from a catalog (pattern options, error strategy, mapping type) | Defined option IDs, not prose | S2 |
| IC7 | Mapping sample pairs | Sample input + expected output — extra sheet in IC3 template (A25) | Test pairs per mapping, linked to mapping row IDs | S3a |

### 2.3 Input rules
| ID | Rule |
|---|---|
| IR1 | Every input is validated against its template/schema before S1 accepts it. Invalid → rejected with a field-level error report. |
| IR2 | Every accepted input is stored as an immutable, hashed artifact with template version. |
| IR3 | Every requirement item carries an ID (FR/BR/EX/NFR, mapping row ID, config key). Everything generated traces back to at least one ID. |
| IR4 | Missing or conflicting information → clarifying question (IC5). The app never fills gaps silently. |
| IR5 | Clarifying questions are typed: id, linked spec ID, type, options, default, reason. Answers are recorded with actor and time. |
| IR6 | Free text is allowed only inside defined template fields. The LLM may interpret it there, but its output must cite the source ID. |
| IR7 | Same inputs + same template, knowledge, skill and model versions → same design, or a reported diff. |
| IR8 | Template and contract versions are config (F4, type CT2); an input on an unsupported version is rejected. |

### 2.4 Clarification loop
```
Input set ─► S1 validate ─► gap/conflict? ──no──► structured spec ─► S2
                               │yes
                               ▼
                    typed questions (IC5) ─► user answers ─► recorded ─► re-validate
```

### 2.5 Open
A22 Pattern Bench / Registry contracts · A23 free-text instructions outside template fields · A24 IC3/IC4 Excel templates.

## 3. Execution model: AI reasoning vs deterministic (Proposed)
### 3.1 Principle
**AI proposes, code decides and executes.** AI only where judgment or interpretation of a template text field is needed. AI output is structured JSON against a schema, cites source IDs, and is validated by code before use. Release is never AI.
```
Template input ─► [DET parse + validate] ─► [AI interpret / propose] ─► [DET schema + rule check] ─► gate (human) ─► [DET generate / deploy]
```

### 3.2 Per stage
| Stage | AI (reasoning) | Deterministic (code) |
|---|---|---|
| S1 Spec | Read BR/EX free-text fields · draft clarifying questions | Parse templates · schema validation · ID index · gap rules |
| S2 Design | Pattern only if not given by IC1 · step choice · artifact BOM · mapping slots (single/chain, best fit + rationale) | Catalog constraint · BOM validation · coverage · slot checks |
| S3a Mapping | XSLT / mapping logic from mapping rows | Compile · rules · run IC7 samples · row coverage |
| S3b Assembly | Groovy body from BR rows | iFlow XML (I3) · bind locked mappings · schemas · value mappings · parameters · API proxy · packaging |
| S4 Review | LLM judge for judgment rules | Rule-atom checks · naming · lint · coverage |
| S5 Release | — | Upload · deploy · alias existence check · non-prod guard |
| All (TSD) | Narrative text only (TR3) | Assemble TSD sections (W4) |

### 3.3 Per artifact (groups 1–3)
| Item | AI | Deterministic |
|---|---|---|
| A1 iFlow | Choose steps within pattern | Generate XML (I3) |
| A2 Schemas | — | Import / convert |
| A3 XSLT | Logic from mapping rows | Skeleton, run on sample, coverage |
| A4 Groovy | Logic from BR | Template, lint, forbidden-API check, unit run |
| A5 Graphical mapping | Field logic | .mmap generation |
| A6 Value mapping | — | From IC4 Excel |
| A7 Script collection | — | Reference pinned version |
| B1 Parameters | — | From IC4 + externalize rules |
| B2 Alias refs | — | Name rule + existence check |
| B3–B5 Data store, number range, JMS | — | From design + naming rules |
| C1 API proxy | Policy proposal if spec unclear | Template + policy catalog |
| C2 Events | Topic proposal | Naming rule + config |

### 3.4 Control rules
| ID | Rule |
|---|---|
| ER1 | Every AI call has a fixed skill, schema-bound output, and records skill version + model (pins = config CT8). |
| ER2 | AI output failing schema or rule checks is retried once, then shown at the gate as failed — never silently fixed. |
| ER3 | AI never writes final XML packages, never deploys, never sees secrets. |
| ER4 | Each AI step has evals; deterministic steps have unit tests. |

### 3.5 Mapping-first rule (D6)
```
IC3 mapping spec + IC7 samples ─► AI writes logic ─► CODE: compile · rules · run samples · row coverage ─► GM gate ─► locked version ─► iFlow assembly
```
Expected outputs come from the user/spec, never from AI. Order: iFlow design first defines mapping slots → each slot built and validated in the mapping track → locked XSLT bound into its slot. Chain shape uncapped: S2 proposes best fit + rationale, developer decides at G2 (D9). Local Saxon runner first (A26).

## 4. Workflow: work item, stages, gates (Agreed, D7–D9)
```
Work item = 1 interface bundle (D7)
S1 Spec ─G1─► S2 Design ─G2─► S3a Mapping (per slot) ─GM─► S3b Assembly ─G3─► S4 Review ─G4─► S5 Release (G5 before deploy)
Every gate: human approve · revise (same stage, new attempt) · reject. No auto-approve.
```
| Rule | Value |
|---|---|
| Stage kinds | Fixed enum: spec · design · mapping · assembly · review · release; order + gate settings in F4 config (CT1) |
| Revise / reopen | Revise = new attempt of same stage; reopen earlier stage supersedes later runs |
| Checks | Any stage; gate blocks approve on unwaived blocking fail; S4 = full review |
| Batch | Thin group only; items run independently |

Build files: `docs/build/F2.md` · `docs/build/W2.md`.

## 5. What the app builds
Three branches after Design: A Integration Suite (iFlow, schemas, XSLT, Groovy, mappings) · B Runtime config (parameters, alias refs, data stores, number ranges, JMS) · C API & events. All artifacts of one interface belong to one work item (D7). Plus the TSD (§6).

## 6. Solution documentation: side-by-side TSD (Agreed, D10)
```
 BUILD (left)                          TSD (right, live)
 S1 Spec ──────── G1 ✔ ───────────►    1 Overview & requirements · Q&A
 S2 Design ────── G2 ✔ ───────────►    2 Solution design · slots + rationale
 S3a Mapping ──── GM ✔ ───────────►    3 Mappings · sample results · versions
 S3b Assembly ─── G3 ✔ ───────────►    4 Build artifacts · config
 S4 Review ────── G4 ✔ ───────────►    5 Quality · checks · waivers
 S5 Release ───── G5 ✔ ───────────►    6 Deployment  → TSD v1.0 frozen + hashed
                                       Annex: decision log · traceability · versions
                     ▲
          TSD template = app config (F4 CT3, versioned)
```
| Rule | Value |
|---|---|
| Source | View of the domain model, assembled by code; never hand-edited |
| AI | Narrative only; cited, labelled "AI-drafted", approved with the gate |
| Versions | Snapshot per gate; reopened stage replaces its section; frozen + hashed at release |
| Template | App config (F4), versioned; layout only. Content later (A27a) |
| Default | Built-in `TSD-DEFAULT v1`, read-only, when no template configured |
| Formats | In-app HTML now; Word export at Inc 2 |
| Attempts | Revised/rejected attempts in the decision log only |

Build file: `docs/build/W4.md`.

## 7. Configuration & audit (Agreed, D13)
```
 built-in defaults (code, read-only) ─┐
 config/ (admin, versioned YAML) ─────┼─► resolve: pinned ?? active ?? default ─► configRef ─► StageRun · Decision · TSD snapshot
                                      │                                                     │
                                      └── activate/retire ──► F3 system stream              ▼
                                                                      F3 work-item stream (append-only, hashed)
                                                                      → U2 timeline · TSD Annex A · replay
```
| Config type | Default |
|---|---|
| CT1 Workflow & gates | `WF-DEFAULT v1` — 6 stages, human gates, no auto-approve |
| CT2 Input templates & contracts | `IN-DEFAULT v1` — templates v0.3 |
| CT3 TSD template | `TSD-DEFAULT v1` |
| CT4 Tenants (no secrets, non-prod only) | empty → S5 blocked "no tenant" |
| CT5 Catalogs | shipped catalog |
| CT6 Rule set | all active rule atoms |
| CT7 Actors & roles (F5) | `local-user`, all roles |
| CT8 AI runner pins | shipped skill + model pins |

Rules: immutable config versions · validated before activation · YAML in `config/` (A35) · config pinned per work item at stage entry, new config → new work items only, audited re-pin (A33) · state files = truth, audit = history (A32) · audit hash-chained per stream (A31) · actors = CT7 (A34) · no secrets.

Pinning timeline:
```
WI created ─► CT1, CT7 · S1 ─► CT2 · S2 ─► CT5, CT8 · S4 ─► CT6 · snapshot ─► CT3 · S5 ─► CT4
new config version ─► new work items only · re-pin = audit event config.pinned
```
Spec: `docs/specs/config-and-audit.md` · Build files: `docs/build/F3.md`, `docs/build/F4.md`.

## 8. Roles
Placeholder. Single user `local-user` holds roles developer, architect, admin; gates carry `requiredRole` (D1). Actors = config CT7 (D13).

## 9. Governance
Placeholder. Rule atoms, evals, control center. Active rule set = config CT6.

## 10. Glossary
| Term | Meaning |
|---|---|
| Work item | One interface (bundle of all its artifacts) moving through the stages |
| Stage run | One attempt of one stage (mapping: one per slot) |
| Gate | Human decision point at the end of a stage |
| Artifact | Immutable, versioned output or input file |
| Mapping slot | Place in the iFlow where a mapping (single or chain) sits, with in/out contract |
| TSD | Technical specification document per interface, built side by side |
| TSD template | Versioned app config that sets the TSD layout |
| Input channel (IC) | One accepted, defined input type |
| Clarifying question | Typed question the app asks when input has a gap |
| AI step | Schema-bound reasoning call, validated by code before use |
| Config type (CT) | One kind of admin setting, versioned, with a built-in default |
| configRef | `{type, id, version}` of the config used by a run, decision or snapshot |
| Pinning | Fixing config versions on a work item |
| Audit stream | Append-only, hash-chained event log |

## 11. Change log
| Date | Version | Change |
|---|---|---|
| 2026-11-27 | 0.1–0.4 | Input boundaries (D5), execution model, mapping-first (D6), mapping slots |
| 2026-11-27 | 0.5 | Workflow agreed (D7–D9) |
| 2026-11-27 | 0.6–0.8 | Side-by-side TSD agreed (D10), built-in default template |
| 2026-11-27 | 0.9 | Living solution doc rule (D12) |
| 2026-11-27 | 0.10 | §7 Configuration & audit (proposal); first repo sync |
| 2026-11-27 | 0.11 | §7 Agreed (D13): A31–A35; resolver pinned → active → default; F3/F4 build files |
