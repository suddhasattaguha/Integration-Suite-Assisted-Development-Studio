# Integration Suite Assisted Development Studio

Delivery workbench for SAP BTP Integration Suite: spec → design → mapping → assembly → review → release, with a human
decision at every gate, controlled input and guardrails defined as configuration.

Successor of `integration-agent-studio` (iFlow generator). Why a new workspace: `docs/adr/0001-new-workspace.md`.

| Start here | |
|---|---|
| Vision | `docs/vision.md` |
| Decisions and open questions | `docs/decisions.md` |
| Solution document (live spec, diagrams, as-built) | `docs/solution/` |
| Bootstrap (Phase 0 only) | `docs/bootstrap-tasks.md` |
| Build files per component | `docs/build/README.md` |
| What came from the old app | `docs/legacy/asset-map.md` |

Setup: Node ≥ 22, pnpm 10. Copy `.env.example` to `.env` and `btp-tenants.example.json` to `btp-tenants.json` (both git-ignored).
