History only: Notion is not used since 14 December 2026 (AI Project Manager ADR-0028).

# Notion Setup

Owner authorized setup and configuration on 2026-10-29 (`both execute now`).
Canonical shared procedure: [project onboarding](<../../AI Project Manager/ai/procedures/project-onboarding.md>).

- Product home: [Math Muscle Trainer](https://app.notion.com/p/4084d8f59dad81f092f7d43d5fca80aa).
- Repository ID: `math-muscle-trainer`; Work Queue / Ideas Queue Project: `Math Muscle Trainer`.
- Conversation Knowledge Projects tag and reconciliation-log Project: `Math Muscle Trainer`.
- Knowledge source: `collection://329960ac-ef1e-4768-822f-3632af5024d0`.
- Reconciliation log: `collection://1f975db8-b7c0-404b-823c-e86495e075f4`.
- Full suite: Plans & Work linked views, repository design references, Research & Feedback,
  Business & Operations, Commercial Strategy, Decisions and Goals.

## Reconciliation configuration

`.ai-efficiency.toml` selects procedure 1.0.0, local documentation and separate log
opt-ins. The profile and lazy pointers are prepared locally, **not committed**.
Standing command/log authority remains inactive until matching configuration is in
committed HEAD under separately authorized Git publication. Work Queue grants are unchanged.
The exact documentation allowlist is `docs/product/product-direction.md`, `docs/product/roadmap.md`, `docs/product/idea-bank.md`, `ai/open-threads.md`; provisional exploration goes to
`docs/product/idea-bank.md`, following the existing open-thread routing rule. No shared-tag scope is enrolled.

Only direct `Reconcile Notion` or `reconcile now` invokes reconciliation. No startup
checks, automatic capture, source-page rewrite, runtime implementation or queue update
is implied. Setup did not reconcile knowledge or write reconciliation-log receipts.

## Existing knowledge

Research navigation links the canonical product direction, roadmap and idea bank.
The exact Math Muscle Trainer-tagged shared knowledge query returned zero rows at
setup; targeted Notion searches found no separate historical project knowledge page.
Existing queue records remain in their shared databases. No research or decision
content was invented to fill empty trackers. Search coverage is not workspace-wide.
