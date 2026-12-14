# Publish Close Procedure

Load `../command-profile.json` and its `contract_ref` for command authority.
This procedure supplies project steps; publication/deployment limits are defined centrally.
Preserve unrelated work.

Use only when the owner says `publish close`. The batch's local implementation, checks, and matching documentation should already be complete under `execute-now.md`. `publish close` verifies and releases that batch; it does not start another one.

## 1. Confirm Scope And Repository

Confirm the repository root is `E:\Projects\Math Muscle Trainer`. Inspect `git status --short` and `git remote -v`. Preserve unrelated changes and do not touch sibling repositories.

- Notion: not used since 14 December 2026 (AI Project Manager ADR-0028). Do not read or write Notion, and do not run `work-closeout`, `notion-manifest`, `notion-ack` or `notion-sync`. Put next steps in `ai/tasks/next-actions.md` and decisions needed in `ai/open-threads.md`, update the Business HQ summary as below, and report "Notion: not used".

## 2. Verify And Prepare The Release

1. Run the best checks for the changed files. Run `scripts/check-repo.ps1` after any `docs/live` or snapshot publish, plus `git diff --check`. For changed JavaScript, run available syntax checks; report device and browser checks that were not run.
2. Verify documentation with `documentation-write.md`: finished work is removed from operational files, current claims agree, new routes are indexed, lasting decisions have ADRs, and user-visible changes are reflected in `README.md` and `CHANGELOG.md` as needed. Do not append a session summary.
3. For app changes that should become the next publishable build, use `scripts/publish-live.ps1`. Use `scripts/publish-snapshot.ps1` only for a requested or significant preserved milestone. A docs-only workflow batch does not need an app version bump or a `docs/live` copy.
4. Check `APP_VERSION`, changelog, and `docs/index.html` labels for any versioned app release. GitHub Pages is shut down, so do not claim GitHub Pages live verification. Going live on Cloudflare means promoting a version (dashboard Deployments or `npx wrangler versions deploy`) and needs `deploy now`. A push to `main` should only upload a version, but until ADR-0018's verification passes it counts as a deployment.
5. Business HQ summary: when closeout changes the project's position, next steps, blockers or open decisions, update the summary block at the top of `ai/current-state.md` (format: `E:/Projects/AI Project Manager/ai/procedures/project-summary.md`) and set `Summary date`. Then run `python "E:/Projects/Business HQ/scripts/refresh_portfolio.py"` and report its result. A failed refresh keeps the last good page; the output says why. Skipping the update is flagged on the project page as "summary out of date". The refresh only writes under `Portfolio/` in Business HQ and leaves that change uncommitted.

## 3. Commit And Push

Review the final diff, run the applicable checks again after publishing, and confirm the files to include. Verify the agreed branch, upstream and remote; stage only the approved batch, preserving unrelated staged files and ahead commits. Commit the approved batch and push only that scope. Report the commit, push result, and any live URL actually verified. A GitHub push alone does not establish that a site is live.

## 4. Final Report

State files and docs changed, checks and limits, commit and push status, live verification status, assumptions, and manual review needed.
