# AGENTS.md — Project Instructions

This file is the standing constitution for every AI coding session on this
repository (Codex, Claude Code, or any other agent). Read this in full before
touching any code.

## Before doing anything

Always read, in this order:
1. `docs/CONTEXT.md` — current project state
2. `docs/IMPLEMENTATION_BATCHES.md` — find the batch/task you've been asked to do
3. `docs/TASKS.md` — full spec for that batch/task (acceptance criteria, testing)
4. `docs/TDD.md` — architecture reference for the relevant section
5. `docs/DECISIONS.md` — check nothing here contradicts what you're about to do

## Rules

- Follow the architecture in TDD.md exactly. Never change architecture,
  libraries, folder structure, or data model without flagging it to the user
  first and logging it in `docs/DECISIONS.md`.
- Complete ONLY the requested batch or task. Do not proceed to the next
  batch/task even if it seems like a natural continuation. Stop and report
  back what you completed.
- Every task you complete must satisfy its Acceptance Criteria and Testing
  requirements exactly as written in `docs/TASKS.md`. Write the tests.
- Keep `backend/` and `mobile/` fully separate — no cross-imports.
- No SQL inside controllers. No business logic inside repositories.
  (Routes → Controller → Service → Repository, per TDD Section 7.)
- Never commit real secrets. `.env` files stay out of git; only
  `.env.example` with placeholders is committed.
- Never invent endpoints, fields, or tables not specified in TDD.md. If the
  spec is ambiguous or missing something you need, stop and ask rather than
  guessing.

## After finishing a batch/task — do all three before ending the session

1. Update `docs/CONTEXT.md` to reflect the new current state (overwrite, don't append).
2. Check off the completed task(s) in `docs/TASKS.md` and `docs/IMPLEMENTATION_BATCHES.md`.
3. If you made any architectural or library choice not already in TDD.md,
   log it in `docs/DECISIONS.md` with the date and reason.

## Output expectations

- Commit-ready code only. No placeholder TODOs left in committed code unless
  explicitly tracked as a follow-up task.
- Surface any deviation, blocker, or assumption clearly in your final report
  to the user — don't bury it in code comments only.
