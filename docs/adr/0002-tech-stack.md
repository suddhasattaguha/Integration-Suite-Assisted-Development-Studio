# ADR 0002 — Tech stack carried over

- Status: Accepted as default · Date: 2026-11-27

## Decision
Keep the old app's stack so the builder ports without rewrite:
- pnpm TypeScript monorepo, Node ≥ 22, TypeScript 5.9, vitest, zod for shared schemas
- Next.js for the UI
- LLM calls: start with the path that works today (Claude Code headless `claude -p` with skills). Claude Agent SDK
  orchestration and the MCP iPaaS layer are **parked** until A1/A2 are decided.
- Persistence in single-user phase: local files under `data/` (JSON/NDJSON) behind a repository interface, so a database
  can replace it later without changing the domain.

## Consequences
- The storage interface is part of the domain package from day 1.
- Revisit when A7 (hosting) is decided.
