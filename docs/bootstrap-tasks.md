# Bootstrap tasks — for Claude Code

Status: **rewritten 2026-11-27 (D4, T23)**. The earlier phases 1–4 are **superseded** and removed.
After Phase 0, all work comes from approved build files in `docs/build/` (see `docs/build/README.md`).
Rules: `CLAUDE.md`. Report gaps in `docs/open-items.md` instead of inventing design.

## Phase 0 — Repo hygiene (the only bootstrap phase)
- [ ] Move `_setup/claude/*` into `.claude/` as described in `_setup/README.md`, then delete `_setup/`
- [ ] `git init -b main`; `git remote add origin https://github.com/suddhasattaguha/Integration-Suite-Assisted-Development-Studio.git`
- [ ] Before the first commit, check with `git status --ignored` that `.env`, `btp-tenants.json`, `spec-inputs/*` (except README),
      `reference/tenant-exports/` and `reference/legacy-outputs/` are **ignored**. The GitHub repo is **public** (T26). If anything
      sensitive would be committed, stop and report.
- [ ] First commit of the foundation as delivered (`chore: workspace foundation`); `git push -u origin main`
- [ ] `pnpm install` works with the root `package.json`
- [ ] `pnpm typecheck && pnpm test` runs (no packages yet → passes trivially)
- [ ] Create `docs/solution/as-built.md` entry "Phase 0" (what was done, commands)
- [ ] Do **not** create `apps/` or `packages/`. Do **not** port any legacy code.

⛔ STOP — report to the user. Next step is `docs/build/F2.md`, only when the user says so.
