# Cloud Interim Overlay

Temporary. Loaded only in Claude Code cloud sessions by the `SessionStart` hook in
`.claude/settings.json` (it prints this file when `CLAUDE_CODE_REMOTE=true`). Local sessions never
see it. It adjusts how `AGENTS.md` procedures run in a cloud container; it does not change command
authority.

## Removal (when cloud work ends)

1. In one commit, delete this file, `.claude/settings.json` (or just its `SessionStart` hook), and
   the "Cloud interim overlay" line in `current-state.md`.
2. Optionally keep `scripts/check-repo.mjs`; otherwise delete it in the same commit.

## What Still Applies

- `AGENTS.md`, `command-profile.json`, and `ai/procedures/` remain authoritative. `execute now`,
  `publish close`, and `deploy now` keep their exact meaning and scope.
- The Windows paths in `command-profile.json` and the procedures do not exist in the container.
  Wherever a step needs them, use the alteration below instead of failing or improvising.

## Alterations

- **Cloud work record:** Git commit history on the cloud branch is the record of cloud work.
- **Repo checks:** run `node scripts/check-repo.mjs` in place of `scripts/check-repo.ps1`. It runs
  the same checks. Also run `git diff --check`. Keep the two scripts in step if checks change.
- **Unit tests:** run `node --test tests/` for any JS change.
- **UI checks:** for changes that touch markup, CSS or JS, run `tools/visual-check` (`npm ci` once,
  then `run-all.sh --baseline` before and `run-all.sh <appDir> out/baseline` after). For layout
  changes also run `run-all.sh --review <appDir>` for the fit report and review sheet.
- **Live build:** `scripts/publish-live.ps1` cannot run. When a batch needs `docs/live` updated,
  copy `index.html`, `css/*.css` (clearing old `docs/live/css/*.css` first), and `js/*.js` into
  `docs/live/`, update the live line in `docs/index.html` exactly as the script would, then run
  the Node check.
- **Repository root:** the cloud root is the container checkout, not the Windows path in
  `closeout.md` step 1. Confirm it with `git rev-parse --show-toplevel`.
- **Publish close:** run steps 1 to 3 of `closeout.md` (scope, checks, docs, commit and push). Push
  only to the session's assigned `claude/*` branch. Notion is not used, so nothing is deferred for it.
- **Deployment:** never push or merge to `main` from the cloud. Cloudflare Workers Builds runs on
  pushes to `main` and has auto-promoted (ADR-0018), so that requires `deploy now` and the owner's review.

## Cloud Batch History

Batches published from the cloud before 14 December 2026. Nothing is owed for them: Notion is not
used (AI Project Manager ADR-0028).

- 2026-10-18 `v0.20.8` cloud setup, bug fixes, CSS cleanup and stylesheet split (branch `claude/ecstatic-planck-n6rbuz`).
- 2026-10-18 `v0.20.9` dev tools in repo, unit tests, JS split (branch `claude/ecstatic-planck-n6rbuz`).
- 2026-10-18 `v0.20.10` focus-trend and saved-progress fixes, Make 10 dead-code removal, ADR-0018 deploy docs (branch `claude/hopeful-pasteur-vxziav`).
- 2026-10-20 `v0.20.11` new-user zero states (TASK-UI-001) and project-memory refresh (branch `claude/vigilant-ritchie-listcm`).
- 2026-10-27 `v0.20.12` screen-size tools: debug Screen size preview, fit checker, review sheet (TASK-UI-002 Batch 0; branch `claude/magical-tesla-xwpqeh`).
- 2026-10-27 `v0.20.13` fit-to-screen shell, Home, Countdown and Practice; ADR-0019 (TASK-UI-002 Batch 1; branch `claude/magical-tesla-xwpqeh`).
- 2026-10-28 docs-only: recorded that the PR #4 and PR #5 merges auto-deployed and `v0.20.13` is live; ADR-0018 fix still not in place (TASK-DEPLOY-001; branch `claude/v0-20-11-deployment-backlog-v9xjbt`).
- 2026-10-28 `v0.20.14` fit-to-screen Setup and Results; phone Setup swipe pages with Start on every page (TASK-UI-002 Batch 2; branch `claude/v0-20-11-deployment-backlog-v9xjbt`).
