# As-built — filled by Claude Code (D12)

One entry per built component, newest at the bottom. The architecture board reads this file during review.

## Entry template
```
## <id> — <name> · <date>
- Build file: docs/build/<id>.md
- Packages / files:
- How to run / test:
- Deviations from the build file (and open-items reference):
- Diagram (Mermaid/ASCII) if the structure differs from the design:
```

## Entries
## F1 — Repo & tooling (Phase 0) · 2026-11-27
- Build file: docs/bootstrap-tasks.md (Phase 0)
- Packages / files: no packages (`apps/`, `packages/` not created). Moved `_setup/claude/settings.json` → `.claude/settings.json`
  and `_setup/claude/skills/naming/SKILL.md` → `.claude/skills/naming/SKILL.md`; deleted `_setup/`. Added `pnpm-lock.yaml`.
- What was done / commands:
  - `git init -b main`; `git remote add origin https://github.com/suddhasattaguha/Integration-Suite-Assisted-Development-Studio.git`
  - `git check-ignore -v` / `git status --ignored`: `.env`, `btp-tenants.json`, `spec-inputs/*` (except README),
    `reference/tenant-exports/`, `reference/legacy-outputs/`, `node_modules/` are ignored.
  - `pnpm install` (pnpm 10.28.0, Node 26.13.0) → ok
  - `pnpm typecheck && pnpm test` → exit 0 ("No projects matched", no workspace packages yet)
  - First commit `chore: workspace foundation`; `git push -u origin main`
- How to run / test: `pnpm install`, then `pnpm typecheck && pnpm test`.
- Deviations:
  - `btp-tenants.example.json`: the real trial tenant hosts were replaced with `<subaccount>`/`<nn>` placeholders before the
    first commit, because the repo is public (approved by the user).
  - pnpm reported "Ignored build scripts: esbuild" (pnpm 10 default). No action taken; revisit if `tsx` fails at runtime.
- Diagram: n/a
