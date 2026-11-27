---
name: naming
description: Apply or check the SAP BTP Integration Suite naming guideline (packages, iFlows, mappings, channels, steps, parameters, queues, aliases). Use for "/naming <name or object>", to propose names for a new interface, or to review names in a spec, design.md or package.
---

# Integration naming

Read `knowledge/guidelines/naming.md` in full. It is the only source of naming rules; do not use other conventions from memory.

## Propose names
Given an interface (spec, design or a sentence), return a table `Object | Name | Rule` for every object it needs:
package, iFlow Id and display name, description, companion artefacts, participants, channels, sender path, parameters,
queues/data stores, credential aliases. Use only registered codes (Appendices A–C); if a code is missing, propose one
and mark it **new — add to the guideline**.

## Check names
For each given name return `Name | OK / Violation | Rule ID (NR-nn or section) | Suggested name`. Check prefix, characters,
segment count and order, PascalCase, length ≤ 60, environment names, version suffixes and registered codes.

Keep answers short: the table, then at most three lines of notes. Never change files unless asked.
