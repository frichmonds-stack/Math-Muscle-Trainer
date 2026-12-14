# Current State

<!-- project-summary:start -->
Goal: A strength-themed arithmetic practice web app (static HTML, CSS and JavaScript) with workouts, lessons and progress tracking.
Position: App version v0.20.14 is merged to main (Setup and Results now fit the screen). Responsive layout work (TASK-UI-002) has Batches 2-4 still to plan or run. Lesson direction and progress communication are the main open product questions.
Next steps:
- Continue the responsive layout task: the remaining batches in [active-task.md](active-task.md), including Progress and Learn on phones.
- Draft the lesson experience brief and define the learning interaction loop ([next actions](tasks/next-actions.md)).
- Manual tablet checks of the practice keypad, portrait layout and light-mode contrast.
Blockers:
- Merges to main may still deploy automatically until the Cloudflare deploy-command fix is verified (TASK-DEPLOY-001).
Decisions needed:
- Addition lesson progression and when lesson text moves to structured data ([open threads](open-threads.md)).
- Negative-number support and how mastery is explained ([open threads](open-threads.md)).
- Home dashboard ambition ([open threads](open-threads.md)).
Last real progress: 2026-10-28
Summary date: 2026-12-14
<!-- project-summary:end -->

## Notion

Notion is not used (AI Project Manager ADR-0028). [Notion setup](notion-setup.md) is history.

Last updated: 2026-10-28


## Version And Publication

- Local root app version is `v0.20.14` (TASK-UI-002 Batch 2, implemented on branch `claude/v0-20-11-deployment-backlog-v9xjbt`, awaiting `publish close`).
- The rolling live build `docs/live` holds the `v0.20.14` copy, and `docs/index.html` marks it as `v0.20.14 fit-to-screen Setup and Results`; neither is committed or deployed yet.
- `v0.20.13` is live on Cloudflare as deployment `877dbd21` (PR #5 merge `15084fe`, 2026-10-28); it reached production automatically from the merge, not by owner promotion.
- The latest preserved numbered snapshot is `docs/v17` for `v0.20.0`.
- `wrangler.jsonc` provides an optional assets-only Cloudflare Workers deployment of `docs/live/` as `math-muscle-trainer`; no Worker script or package infrastructure is present.

## Architecture

- The app is a static `index.html` + `css/*.css` + `js/app-*.js` browser app with no bundler or package manager. Progress and Learn code is split by area into `js/app-progress-*.js` and `js/app-techniques-*.js`; `index.html` script order is load order.
- Layout (ADR-0019): the shell fills the window at every size and the root font size scales up on screens larger than 1194x834. Views in `FIT_SCREEN_VIEWS` (`js/app-techniques-screen.js`: home, setup, countdown, practice, results) fit the window without page scrolling at every size, via a labelled layer at the end of `css/14-responsive.css`; Learn and Progress still scroll on narrow and portrait layouts until their batch. On phones (`(max-width: 600px), (max-height: 500px)`) Home and Setup are three swipe pages each (`js/app-page-swiper.js`; a page counts only once it has visible items). Touch screens of every size use the Practice keypad and 44px Results arrows.
- Source-of-truth runtime files live at the repo root; `docs/live` is the rolling publishable copy and `docs/v*` holds preserved archives.
- Browser-local storage uses `math-muscle-trainer-*` keys with legacy fallback reads for older saved progress and preferences.
- Product-specific UI remains internal; design/system docs now define a future hybrid component architecture without selecting or installing an external library.
- GitHub Pages is disabled (no Pages site since 2026-10-16). `docs/live` remains the rolling build copied by the publish script. Cloudflare Workers Builds on `main` is intended to upload an inactive version only (`npx wrangler versions upload`), with the owner promoting a version from the Cloudflare dashboard (ADR-0018). The build/deploy commands live only in the dashboard, not the repo.

- Dev-only screenshot, screen-fit, review-sheet and click-through tooling lives in `tools/visual-check/` (ADR-0016) and covers seven screen sizes from small phone to desktop; the app stays dependency-free.
- `tests/` holds 217 Node tests that load the real `js/` files into a sandbox with a fake DOM (`node --test tests/`).

## Implemented Capabilities

- Home is the startup surface and acts as the learner's daily training dashboard.
- Workout setup and practice support addition, subtraction, multiplication, and division.
- Learn includes multiplication `x1` through `x12`, addition lesson flows, and subtraction/division placeholders.
- Progress includes workout records, streaks, fact tracking, operation mastery, and related evidence views.
- New users with no saved workouts or answered facts see zero-state cards on Home, Workout Log, Operation Mastery, Workout Tracker and Records instead of grids of zeros (`hasTrainingHistory()` in `app-core.js`, `renderZeroStates()` toggling `.is-zero-state` on `[data-zero-state]` sections; `[data-zero-hide]` marks what to hide). Untrained operations show `-` instead of `0%` in Mastery, and Next Focus no longer praises facts that were never answered.
- Debug mode is opt-in via Home arm-mark double-click or `?debug=1` / `#debug`, then the classroom password `N0v4r3`. Its Screen size section previews the app at seven device sizes, with optional touch emulation (ADR-0009).

## Active Workstream

- Cloud interim overlay (temporary): cloud Claude sessions load `ai/cloud-interim.md` through the `SessionStart` hook in `.claude/settings.json`; `scripts/check-repo.mjs` is the Node port of `check-repo.ps1`. Remove per the overlay's removal steps when cloud work ends.
- Cloudflare is the only live channel, and merges to `main` still auto-deploy: `v0.20.8` (PR #2), `v0.20.11` (PR #4, `4465b4ee`, 2026-10-23) and `v0.20.13` (PR #5, `877dbd21`, 2026-10-28) all went live from the merge (the dashboard Deployments list shows source Build). The owner's Deploy-command fix (ADR-0018) is still not in place; until it is set and verified, treat any push or merge to `main` as a deployment that needs `deploy now`.
- AI workflow documentation uses routed context and command procedures. `Normal Close` is retired; `execute now` owns local implementation and matching docs, and `Publish Close` owns release checks, Git delivery, and closeout. Notion is not used (AI Project Manager ADR-0028).
- Responsive layout (`TASK-UI-002`, `ai/active-task.md`): replacing the fixed 1194x834 iPad-landscape canvas with a layout that fills any screen without scrolling, plus swipeable pages on phones (ADR-0019). Batch 0 (tools, `v0.20.12`) and Batch 1 (shell, Home, Countdown, Practice, `v0.20.13`) were merged to `main` via PR #5 and are live; Batch 2 (Setup and Results, `v0.20.14`) is implemented locally and awaits `publish close`; Progress and Learn still scroll on phones and iPad portrait.
- Highest product implementation priorities remain lesson-system direction, lesson content expansion, and clearer progress/evidence communication.

## Known Risks Or Defects

- Division difficulty band is taken from the dividend (12 / 2 counts as "hard"); a known limitation the owner kept, affecting only stored telemetry `difficultyBand`.
- The publish and check PowerShell scripts were rewritten in the cloud to discover `css/*.css` and `js/*.js` by pattern but have not been run; run `scripts/check-repo.ps1` and `scripts/publish-live.ps1` once locally.
- Learn, Progress, and Options still need fuller dedicated visual reference coverage.
- Several long-term product decisions remain open around lesson progression, onboarding, mastery communication, negative-number handling, and future account/subscription/privacy work.
- Touch/iPad QA remains important for Practice keypad fit, portrait behavior, and light-mode contrast.

## Latest Verified Checks

- 2026-10-28 (cloud): TASK-UI-002 Batch 2 (`v0.20.14`, uncommitted): `node scripts/check-repo.mjs` and `git diff --check` pass, 217/217 unit tests, smoke 45/45 on root and `docs/live`. Fit report: every Setup and Results screen fits at all seven sizes in both data states (before: Setup configured failed on phones and iPad portrait, every Results slide failed on touch sizes); 162/262 screen checks fit overall (before 112/250), no other screen changed. Screenshot compare against the pre-change baseline: 486/690 identical; at iPad landscape only the three Results slides changed (44px arrows move the content down 22px) and the Options dialog version text; laptop and desktop changed only in that version text.
- 2026-10-20 (cloud): TASK-UI-001 zero states: 216/216 unit tests, smoke 45/45, all 130 populated-data screenshots identical to a pre-change baseline (only empty-data screens changed, reviewed in dark, light and phone views), `git diff --check` passes.
- 2026-10-18 (cloud): `v0.20.10` BUG-004/BUG-005 fixes, dead Make 10 screen removal and ADR-0018 docs: 211/211 unit tests, smoke 45/45 on root and `docs/live`, 252/252 screenshots identical to a fresh pre-change baseline, `node scripts/check-repo.mjs` and `git diff --check` pass.
- 2026-10-18 (cloud): JS split of progress and techniques code: 211/211 unit tests, smoke 45/45 on root and `docs/live`, 252/252 identical screenshots, top-level declarations unchanged apart from two removed never-called helpers.
- 2026-10-18 (cloud): CSS cleanup (8,152 to 7,082 lines) and 14-file split gave 252/252 pixel-identical screenshots; `node scripts/check-repo.mjs` passes.
- 2026-10-18 (cloud): headless Chromium smoke run passes 45/45 checks with no console errors after fixing the Progress arrow double-binding, the invalid answer pattern, and phone-width overflow.
- 2026-10-18 (cloud): `node scripts/check-repo.mjs` passed on the current repo and failed as expected on a deliberately broken copy (duplicate id, missing script, undefined call, live drift).
- The AI workflow documentation update passed `scripts/check-repo.ps1` and `git diff --check` locally on 2026-09-25.
- The last app publish ran `scripts/check-repo.ps1` and `git diff --check` successfully on 2026-09-23.
- 2026-10-16: the Cloudflare workers.dev site served `APP_VERSION = "v0.20.7"`; GitHub reported no Pages site and the github.io address returned 404.

## Immediate Handoff

- Read `AGENTS.md`, inspect `git status --short`, and use `ai/INDEX.md` to select the relevant route. Read only the state or spec implicated by the task.
