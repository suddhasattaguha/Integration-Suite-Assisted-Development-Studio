# Spec templates (draft v0.3)

Input templates for spec-driven integration creation (backlog item 3). The Word spec is read by the **From spec** tab; the Excel files are not read yet.

**Principle:** specs describe *what* the integration must do and *why*: features, boundaries, pseudo flow, data, rules and service levels. They do **not** describe *how* it is built. Nobody specifies iFlow steps, adapters or scripts; the design agent derives the SAP Integration Suite design from the spec.

| File | Use | Scope |
|---|---|---|
| `Integration_Spec_Template.xlsx` | Functional + non-functional spec as tables | One **or many** interfaces (one row per interface on *Interfaces* → mass creation) |
| `Integration_Spec_Template.docx` | The same spec as a narrative Word document | One interface per document |
| `Mapping_Spec_Template.xlsx` | Field-level business mapping rules, code conversions, lookups | One or many mappings, linked by Interface ID / Mapping ID |
| `Naming_Guideline_BTP_IS.docx` | Naming guideline baseline (v0.1) for packages, artefacts, iFlow internals, runtime objects and security aliases | Adapt to your organisation; later moves into `knowledge/guidelines/` for the agent |

## Integration spec contents
| Sheet / section | Captures |
|---|---|
| Interfaces / 1 Business context | Purpose, business process, trigger event, systems, interaction style, volumes, criticality, optional integration group |
| Scope & Boundaries / 2 | In/out of scope, responsibilities of source, integration and target, assumptions, dependencies, constraints |
| Systems / 3 | What each system offers (API, IDoc, file, event…), hosting, supported authentication, owner team |
| Features / 4 | Functional requirements (FR-nn) with priority and acceptance criteria |
| Pseudo Flow / 5 | Numbered plain-language steps (actor → action → condition → outcome); main, alternative and exception paths |
| Data Objects / 6 | Business objects, keys, representations, samples, personal data flag |
| Business Rules / 7 | Filters, validations, enrichment, code conversion, duplicate handling (BR-nn) |
| Exceptions / 8 | Business behaviour on failure, who is informed, recovery expectation (EX-nn) |
| Non-Functional / 9 | Measurable NFRs: latency, volume, availability, delivery guarantee, ordering, idempotency, security, audit, monitoring, retention, compliance (NFR-nn) |
| Acceptance Tests / 10 | Business test scenarios covering FR/BR/NFR IDs |
| Open Points / 11 | Questions, decisions, risks |

## How the pieces link
```
Interfaces.Interface ID ──► every sheet
Interfaces.Mapping spec ref / Data Objects.Mapping spec ref ──► Mapping spec Mappings.Mapping ID
Pseudo Flow / Acceptance Tests ──► FR-, BR-, EX-, NFR- IDs
Field Mapping.Value map ref ──► Value Maps.Value map ID
```

**Integration group** (optional, Interfaces sheet / section 1): a business grouping of related interfaces. Interfaces in the same group are packaged together during mass creation; empty means one package per interface.

Grey italic rows are examples (S/4HANA sales orders → Salesforce). Yellow cells are input. Never enter secrets.

## Next
- Excel spec and mapping spec input; mass creation from the Interfaces sheet.
- JSON specs exported from another tool (later step).
