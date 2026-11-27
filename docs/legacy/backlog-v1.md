# Feature backlog

Ideas collected with the user. Not planned or built until explicitly requested.

## 1. Structured (declarative) input — alongside the plain-text scenario
- New input mode besides the free-text scenario: a structured requirements template (an E2E interface spec document)
- Attach existing artefacts as input: mappings, XSDs (and similar) — used as-is instead of invented
- Bulk creation: a table (e.g. 50 rows = 50 functional integration requirements) → 50 iFlows in one run
- Open: template format (Excel / Word / YAML / JSON?); which artefact types; how bulk results are reviewed and imported

## 2. New builder blocks: Local Integration Process, Router routes, Mail adapter
- Reference export: `Context/Z_HTTP_Message_Forward_Mail(1)/`
- Export contains: Local Integration Process + Process Call, Router (2 routes), Error End (closes a known gap), Exception Subprocess, Content Modifiers, Groovy, HTTPS sender, HTTP receiver
- Router is already supported (from earlier exports) — confirm what "routes" adds (e.g. routes inside a local process?)
- Gap: the export has NO Mail receiver adapter (receiver channel is HTTP; "Mail" only appears in names) — need an export with a configured Mail adapter

## 3. Next step (2026-11-11): spec-driven creation + guideline/pattern skills
Refines item 1 into three spec capabilities, and adds skills.
- **Interface specs** as input — a functional/technical spec drives the iFlow design instead of free text
- **Mapping specs** as input — field-level source→target rules (with transformations) drive Message Mapping / Groovy generation
- **Mass creation from spec** — one spec (or spec table) with many interfaces → many iFlows in one run
- **New skills providing guidelines and patterns** — reusable skills (Claude Code + runtime) that apply integration guidelines and design patterns, beyond today's single `iflow` skill
- Today's base: `.claude/skills/iflow`, `knowledge/guidelines/` (naming, review-checklist), `knowledge/patterns/` (README only)
- Decided (2026-11-11):
  - Spec format: Excel or Word LLD that defines the low-level design step by step. JSON specs exported from another tool come in a later step.
  - Mapping spec: Excel. Draft templates added in `templates/specs/` — to be reviewed and filled by the user.
- Decided (2026-11-12): specs are **functional + non-functional and tool-agnostic**. They capture features, scope/boundaries, pseudo flow, data, business rules, exceptions and NFRs. They never prescribe iFlow steps/adapters. The agent must derive the CI design from the spec (so the reader becomes a *design* step, not a 1:1 translation). Templates v0.2: `Integration_Spec_Template.xlsx/.docx`, `Mapping_Spec_Template.xlsx`.
- Build concept (2026-11-12): spec input works like today's free-text scenario, but **richer and structured**. The same design agent/flow runs, with the spec sections as explicit guidance:
  - Pseudo flow → flow skeleton (steps, branches, alternative/exception paths)
  - Business rules → filters, routing, conversions, duplicate handling
  - Exceptions + error NFRs → exception subprocess, alerting, retry/resend behaviour
  - NFRs (delivery guarantee, ordering, latency, volume) → pattern choice (sync/async, persistence, splitting)
  - Audit/logging/monitoring NFRs → business keys, custom headers, log level, no payload logging
  - Boundaries → what the iFlow must do vs. leave to source/target
  - Data objects + mapping spec → mappings and value maps
  - Agent reports which spec items it covered, assumed or could not cover (traceability by FR/BR/EX/NFR ID)
- Decided (2026-11-12):
  - Free-text scenario stays as its own input mode next to spec input (to confirm: not merged into a "light spec").
  - The spec coverage report (covered / assumed / not covered, by FR/BR/EX/NFR ID) is part of the review verdict the human approves.
- Decided (2026-11-13):
  - Mass creation packaging: one package per interface by default; optional grouping via the "Integration group" column on the Interfaces sheet (templates v0.3).
  - Mass creation review: approve or reject per iFlow from one batch view (status + coverage report per row); bulk-approve allowed for iFlows with no "not covered" items.
  - First skills: error handling (← Exceptions), retry/idempotency (← delivery/idempotency NFRs), logging/monitoring (← audit NFRs). Content-based routing and pub-sub later.
  - Grounding: SAP published integration patterns, with company guidelines layered on top where they exist.
  - Skills are thin wrappers that load `knowledge/patterns/` files (single source of truth, shared with the runtime).
- Built v1 (2026-11-13): **From spec** tab (Word only).
  - Upload .docx → read check (interface, integration group, sections filled/empty, FR/BR/EX/NFR IDs, warnings) → saved as `spec-inputs/<Interface ID>.md` (git-ignored).
  - "Design and build iFlow" runs `/iflow` in spec-input mode (skill section "Spec input"), then the builder; companions as today.
  - Spec coverage tab: design.md "Spec coverage" table checked against the spec IDs; missing IDs flagged.
  - Code: `apps/web/lib/spec-input/`, `app/api/spec/`, `app/spec-panel.tsx`.
  - Next: Excel spec + mapping spec input, mass creation from the Interfaces sheet, approve/reject step, coverage in the review verdict.

## 4. Guideline and pattern skills (started 2026-11-13)
- Naming: `templates/specs/Naming_Guideline_BTP_IS.docx` (v0.1 baseline, user edits it) → agent version `knowledge/guidelines/naming.md` (same NR-nn rules) → `/naming` skill (thin wrapper: propose/check names); `/iflow` now always reads naming.md.
- Open (builder still differs from naming.md): exception subprocess name fixed as "Exception Subprocess"; channel names = adapter defaults (not `IN_IDOC_S4`); steps without `name` default to "<Block> <n>"; script collection `ZSC_Common_Library` does not follow `ZSC_<Domain>_<Purpose>` (CMN).
- Next skills (decided): error handling, retry/idempotency, logging/monitoring — as `knowledge/patterns/*.md` + thin skills.
