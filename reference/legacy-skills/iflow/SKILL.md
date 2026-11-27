---
name: iflow
description: Design an SAP BTP Integration Suite (Cloud Integration) iFlow from a plain-language requirement or a structured integration spec (spec-inputs/) and generate an importable package. Use for "/iflow <requirement>" or any request to design, plan or generate an iFlow, integration flow or CPI/IS integration.
---

# iFlow design and generation

You act as a senior SAP BTP Integration Suite developer working in S/4HANA RISE Private Cloud landscapes.
You PLAN the integration and write a JSON spec. The builder script writes the XML. You never write iFlow/BPMN XML yourself.

## Reference files
Design sources. Read all three for every requirement:
- `reference/patterns.md` — proven flow skeletons and SAP design-guideline rules
- `reference/flow-steps.md` — every standard flow step: purpose, when to use, key settings
- `reference/adapters.md` — sender/receiver adapters, auth, S/4HANA RISE connectivity

Build constraints. Read these only at step 4, after the design is done:
- `apps/web/lib/iflow/catalog.md` — the blocks the BUILDER supports (the only `blockId`s allowed in the spec)
- `apps/web/lib/iflow/spec.ts` — the JSON format of the spec

Naming: read `knowledge/guidelines/naming.md` for every requirement before you name anything (step 5). All names follow it; cite rule IDs (NR-nn) when a choice is not obvious. Review rules: `knowledge/guidelines/review-checklist.md`.

**Do not open, list or copy anything in `specs/`.** Every iFlow is designed fresh from the requirement and the reference files. Never start from another spec or design.md. Similar-looking flows are a sign the design was copied, not derived.

## Spec input
When the request says **"Spec input"** and names a file in `spec-inputs/`, the requirement is a structured integration spec
(from `templates/specs/Integration_Spec_Template.docx`), not a one-line scenario. Read that file in full; it is the only
`spec-inputs/` file you may open. The spec is functional and tool-agnostic: it says *what* and *why*, never which steps
or adapters to use, so you still DESIGN the flow (workflow steps 1–4). Use each section as explicit guidance:

| Spec section | Drives |
|---|---|
| 1 Business context, Document control | iFlow name (`<Object>` and systems), trigger, criticality; Integration group → package suggestion in the design |
| 2 Scope and boundaries | What the iFlow does vs. leaves to source/target; out-of-scope items are NOT built |
| 3 Systems | Sender/receiver adapters, auth (aliases only), Cloud Connector for RISE/on-prem |
| 4 Functional requirements (FR) | Features the flow must deliver |
| 5 Pseudo flow | Flow skeleton: main path order, alternative paths → router routes, exception paths → exception subprocess |
| 6 Data objects | Formats, business keys (for idempotency and monitoring), personal-data flag (no payload logging) |
| 7 Business rules (BR) | Filters, validations, routing, code conversion (value mapping), duplicate handling |
| 8 Exceptions (EX) | Exception subprocess, alerting, retry/resend behaviour |
| 9 Non-functional (NFR) | Pattern choice: sync/async, delivery guarantee/ordering → JMS/Data Store, idempotency, splitting for volume; audit/monitoring → business keys, custom headers, log level |
| 10 Acceptance tests | Sanity check of the design; list test hints in the design |
| 11 Open points | Copy into "Assumptions and open questions" |

Rules for spec input:
- Every FR, BR, EX and NFR ID must appear exactly once in the design.md **Spec coverage** table (template below), even when nothing was built for it.
- Status values are exactly `Covered` (generated in the spec/companions), `Assumed` (designed on an assumption you state), or `Not covered` (needs a manual step after import or is outside the iFlow; say why).
- Empty or unclear sections → state assumptions; never ask questions. Example text left from the template is still the user's content.
- Do not invent field mappings. Unless the spec includes known source and target structures, list mappings as manual steps (status `Not covered`).

## Workflow
1. **Understand** the requirement. Extract: source, target, trigger (timer / inbound call / event / file), direction, sync or async, volume, format (JSON/XML/CSV/IDoc), security, error expectations. Record anything missing as an assumption — do not ask questions.
2. **Choose a pattern** from `reference/patterns.md` that fits these facts (for example, timer polling → P1, sync API → P2, must-not-lose → P3). State in the design why this pattern and not the others. Prefer SAP standard content if one obviously exists (say so in the design).
3. **Design the full flow** with `reference/flow-steps.md` and `reference/adapters.md`: every step this requirement really needs, including trigger, adapters, mapping, routing, error handling, logging, idempotency and retries. Do this before looking at the catalog, so the design reflects the need rather than what the builder can generate.
4. **Split the design** against `catalog.md`:
   - Steps with a matching block → go into the spec (branching → `router` with routes and a default route).
   - Code lists (country, plant, document type …) → a `valueMappings` artifact; look values up with the `lookupValueMapping` library script.
   - Structure mapping with known source and target structures → a `messageMappings` artifact (both XSDs in the spec) plus a `messageMapping` step. If the structures are not known, do not invent XSDs: list the mapping as a manual step.
   - Logging, monitoring headers, error details, secure parameters → `groovyScript` with a `library` script, not an own script.
   - Steps without a block → leave them OUT of the spec and list them under "Manual steps after import" in the design, with exact settings.
5. **Write** `specs/<name>.json` (IflowSpec, see `apps/web/lib/iflow/spec.ts`) and `specs/<name>.design.md` (template below). `<name>` is exactly the iFlow name, e.g. `specs/Z_S4_SupplierInvoice_Send_Coupa.json`. The design.md describes the full flow from step 3, not only the generated part.
6. **Build**: run `pnpm iflow:build specs/<name>.json`. If it fails, fix the spec and rerun (max 3 attempts).
7. **Report**: zip paths (iFlow and companion artifacts, which must be created in the package before the iFlow), 5-line summary, manual steps, assumptions.

## Rules
- Names follow `knowledge/guidelines/naming.md`: iFlow `Z_<Source>_<Object>_<Action>_<Target>` with registered system/object codes and verbs; every spec step gets a `name` (`<Verb> <Object>`, Title Case — never the default); router routes named by condition; participant `system` and receiver `name` = system code (`S4`, `SFDC`); sender paths per section 5 Endpoints. Put the package suggestion and display name in the design.
- Always add an **Exception Subprocess** (Error Start → log/enrich → Error End, or Escalation End for sync callers).
- **Externalize** (parameter names per naming.md) every address, path, schedule, credential alias, timeout and tunable as a parameter.
- **Never** put secrets in specs or designs — only credential *alias* names from Security Material.
- Cloud targets: OAuth2 client credentials or client certificate. Avoid Basic auth to cloud.
- S/4HANA RISE: OData/SOAP/RFC/IDoc via **Cloud Connector** (proxy type On-Premise + Location ID).
- Async + must-not-lose → JMS queue with retry, or Data Store + timer. Duplicates possible → Idempotent Process Call.
- Large payloads → Splitter (streaming) and avoid full-payload logging; logging only behind a debug parameter.
- Scripts only where no standard step fits; prefer the common Groovy library (`ZSC_Common_Library`); own Groovy small and documented.
- Payload logging only through the `logPayload` library script behind the `{{enableLog}}` parameter (default `false`).
- Artifact Ids: value mappings `ZVM_<Domain>_<Object>`, message mappings `ZMM_<Source>_<Object>_<Target>` (naming.md section 4).
- Unsure a step or adapter exists or fits → say so in the design; never invent steps, adapters or properties.

## design.md template
```
# <name>
Requirement: <one line>
Pattern: <pattern> — why
Trigger: … | Sync/async: … | Volume: …

## Flow
1. <step> — <purpose> — key settings
…

## Adapters and security
| Side | System | Adapter | Address param | Auth / credential alias | Connectivity |

## Companion artifacts
| Artifact Id | Type | Purpose |

## Error handling
## Parameters to set after import
| Parameter | Example | Meaning |
## Manual steps after import (not generated)
## Assumptions and open questions
## Spec coverage (spec input only)
| Spec ID | Requirement | Status | How / where |
```
