# Architecture

```
 Users (developer · architect · delivery manager)
        │
        ▼
 apps/web  (Next.js UI, persona tabs)  ──NDJSON stream──┐
        │ POST /api/workflow                             │
        ▼                                                │
 apps/orchestrator  (Claude Agent SDK)                   │
   ├─ CLAUDE.md + .claude/skills  (knowledge & skills)   │
   ├─ subagents: requirements-analyst → integration-architect
   │             → iflow-modeler → integration-reviewer → (human approval) → deploy
   │             delivery-reporter (manager view)
   └─ MCP client ──stdio──► packages/mcp-ipaas
                              ├─ adapter: mock
                              ├─ adapter: btp-is  ──OAuth2──► SAP BTP Integration Suite /api/v1
                              └─ adapter: <next iPaaS>
```

## Principles
1. **One brain, two front-ends** — the same `CLAUDE.md`, skills, agents and MCP server serve Claude Code
   (VS Code / desktop app) and the studio runtime.
2. **Vendor-neutral MCP** — tools are `ipaas_*`; products plug in as adapters.
3. **Human-in-the-loop for side effects** — write tools are off by default (`IPAAS_ALLOW_WRITE`),
   and require an approved review verdict.
4. **Knowledge as code** — guidelines and patterns live in `knowledge/`, reviewed via PRs.
5. **Evals before features** — every new agent behaviour gets an eval case.

## Hosting (target)
- Dev: local (VS Code / Claude desktop app) with `mock` provider.
- Test: AWS (container for web + orchestrator; MCP server as sidecar/stdio), BTP IS trial/test tenant.
- Secrets: AWS Secrets Manager / BTP destination service — never in the repo.
