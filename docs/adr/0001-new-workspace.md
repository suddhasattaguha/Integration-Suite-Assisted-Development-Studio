# ADR 0001 — New workspace for the delivery workbench

- Status: Accepted (D2) · Date: 2026-11-27
- Supersedes nothing; old app ADR is kept at `docs/legacy/adr-0001-v1.md`.

## Context
The old app (`integration-agent-studio`) is shaped around one pipeline: UI → `claude -p /iflow` → spec.json → builder → zip → upload.
Orchestrator and MCP layer are dormant; docs describe the dormant path. The target is a full delivery workbench with staged
work items, human gates, guardrails as configuration and a skills/evals control center.

## Options
| | A Evolve in place | B Blank greenfield | **C New skeleton + port assets** |
|---|---|---|---|
| Working path kept | yes | no | yes (old app frozen until parity) |
| Clean domain model | no | yes | yes |
| Proven builder reused | yes | rebuild | yes, as a tool |
| Dormant code / doc drift | high | none | none |

## Decision
Option C. The value of the old repo is its content assets (knowledge, skills, templates, builder, tenant exports), not its app shell.

## Consequences
- Asset map in `docs/legacy/asset-map.md`; builder is ported as a package behind the build stage.
- Old repo stays read-only; retired after the new app reaches parity with the old live path.
