# Contributing

## Commits — Conventional Commits
`<type>(<scope>): <summary>` — types: `feat` `fix` `docs` `chore` `refactor` `test` `ci` `knowledge` `policy` `eval`
Scopes: `web` `domain` `iflow-builder` `spec-input` `btp-client` `governance` `skills` `evals` `docs`

## Rules
- `pnpm typecheck && pnpm test` pass before every commit.
- Changes to `knowledge/`, `.claude/` or `docs/specs/` are design changes: agreed on the architecture board first (D3).
- New guardrail = rule atom + eval. New agent behaviour = eval case.
- A skill change and its eval change go in separate commits/PRs (A12).
- Claude may prepare commits; a human pushes and merges.
