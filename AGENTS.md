# Agents

Canonical rules: **GOVERNANCE.md** — read it first.
Current state: **CURSOR.md** — read it on every session start.

## Build / Test (inline for Codex compatibility)

```bash
# Backend
cd backend && bash run_tests.sh

# Frontend
cd frontend && npm test
npx playwright test

# Desktop bundle
bash build_desktop.sh
```

## Everything Else

See GOVERNANCE.md for branch discipline, commit format, forbidden actions,
directory map, and docs retirement policy.

## Loop lower half (owner-authorized 2026-12-10)

This repo can hand coding tasks to the loop-lower-half runner (`.agents/loop-drive.json`;
runner clone at `D:\repos\zibaldone-run`). Task packs live in `tasks/`.

- The owner authorized, for this repo: the conversation-side model may commit, push
  branches, open PRs and enable auto-merge for task packs and records without asking each
  time; implementation PRs titled `loopctl: <task>` are opened and auto-merged by the runner.
- Everything still goes through a PR and the four required CI checks on `main`
  (`product-readiness`, `backend`, `frontend`, `e2e`). No direct push to `main`, no force push.
- `loopctl:` PRs use a merge commit; their titles are not Conventional Commits by design.
