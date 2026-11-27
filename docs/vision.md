# Vision

Source: claude.ai project "BTP Integration Automatization" → `vision-mindmap.md` (T1–T6). This file is the repo copy (D3).

## From generator to workbench
```
OLD  requirement ──► /iflow ──► spec.json ──► builder ──► zip ──► upload          (one shot, review at the end)
NEW  WORK ITEM ─► spec ─► design ─► build ─► review ─► release                  (staged, human gate after each)
                    │       │         │        │          │
                    └───────┴── GATE: approve · revise · reject (+ evidence) ───┘
                    CONFIG (admin): rule atoms · guardrails · gate settings · requiredRole
                    AUDIT: actor · role · decision · evidence · versions used
```

## Personas
| Persona | Gets |
|---|---|
| Developer | Early control: reviews spec coverage, design and generated artefacts stage by stage; decides at gates |
| Architect | Patterns, policies, design review |
| Admin / moderator | Configures guardrails, policies, gates, skills and evals (control center) |
| Delivery manager | Status across work items (later) |
Single user holds all roles until roles are introduced (D1).

## Six dimensions
WHY (value, personas) · WHAT (lifecycle stages) · HOW (agents, builder, knowledge) · GUARDS (gates, non-prod, no secrets,
quality proof) · WHERE (local vs hosted) · **GOVERN** (skills and evals control center).

## GOVERN — framework
```
L2 PROCESS SKILLS (few)      design · build · review · naming · release
L1 INDEX + governance router scope tags → rule IDs (routing is itself evaluated)
L0 RULE ATOMS (many, small)  knowledge/policies/POL-xx.md   (schema: docs/specs/rule-atom-schema.md)
EVALS                        case + fixtures + checks (code / LLM judge / golden diff) + run record
CONTROL CENTER               registry · lineage · eval runs · delta review · promotion gates
FEEDBACK                     human corrections / rejected artefacts → new eval cases
```
Principles (proposed, see `decisions.md`):
- Humans review **behaviour deltas**, not skill text.
- Evals are the contract: skill, pattern and end-to-end level.
- Skills and evals derive from the same rule atoms, linked by **rule ID**; deterministic checks share one code checker.
- **Independent truth**: golden cases from real tenant exports and human-approved artefacts.
- **Separation of duties**: a skill change and an eval change are never approved together.
- Few skills, many atoms: atom = one owner, one reason to change, one eval set.
