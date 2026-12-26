# FORKS-A (frontend-hexagonal_architecture-example) — state

Last update: 2026-12-26 (unit tests merged; PR #2 and #3 are open at CodelyTV)
Phase: F1 — Improvements merged in this fork; the upstream PRs wait for the maintainer

## Waiting on Miguel
- Nothing.

## Blocked
none

## Next step
- `ci/root-workflow` stays out of `main`: it adds a GitHub Actions workflow, which this fork does not take. Its PR (#3) is still open upstream
- After a PR is merged or closed upstream: delete its branch and update "Cambios en este fork"

## Blocks
| Block | Content | Status | Verify |
|---|---|---|---|
| B1 | Sync, diagnosis, 2 PR branches, docs and validation | done | `bash scripts/validate.sh` |
| B2 | Open the 2 PRs to CodelyTV | done (#2 and #3 opened 2026-11-21 with Miguel's OK; waiting for the maintainer) | `gh pr list -R CodelyTV/frontend-hexagonal_architecture-example --author Trysac` |
| B3 | Merge the improvements into this fork's `main` | done 2026-12-26 | functional-basic 14 tests, functional-currying 13, ESLint and tsc clean |
