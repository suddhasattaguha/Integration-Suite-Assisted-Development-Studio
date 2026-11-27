# Spec — Rule-atom schema

- Status: Proposed (A15) · Open: A15a severity scale, A15b `naming.md` migration · Source: vision-mindmap T4

## Principle
Author only what cannot be derived. Consumers (which skills use an atom), pass rate and last eval run are computed by the
control center, never typed into the file.

## Frontmatter (R = required, O = optional)
| Group | Fields | Used by |
|---|---|---|
| Identity | `id` R (`POL-07`, edge case `POL-07-E1`), `title` R, `kind` R (`policy` · `rule` · `edge-case`), `parent` R if edge-case | Index, lineage |
| Ownership (D1) | `owner` R, `role` O, `approvedBy` O, `approvedAt` O | Control center |
| Lifecycle | `version` R (semver), `status` R (`draft` · `candidate` · `active` · `deprecated`), `effective` R (date), `reviewBy` O, `supersedes` O | Promotion gates (A11) |
| Applicability | `scope` R (tags: domain, artefact, adapter, pattern), `excludes` O | Router (L1) |
| Enforcement | `severity` R (`must` · `should` · `may` — pending A15a), `check` R (`code` · `llm-judge` · `golden` · `manual`), `checker` O (code ref), `waivable` R (bool, A16) | Validator, eval runner |
| Traceability | `source` R (org policy / standard ref), `evals` R (≥ 1 eval id), `related` O | Lineage, coverage |

## Body sections (fixed order)
1. Statement — one normative sentence (MUST / SHOULD / MAY)
2. Rationale
3. Applies when / Does not apply
4. Compliant example
5. Non-compliant example
6. Edge cases (links to `-En` atoms)
7. How it is checked

## Schema lint (first deterministic eval)
- Frontmatter validates against the zod schema; IDs unique; file name = `<id>.md`
- Every `active` atom has ≥ 1 eval id that exists in `evals/`
- Every `edge-case` has an existing `parent`; `excludes` tags exist in the tag registry
