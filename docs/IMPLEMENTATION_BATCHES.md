# IMPLEMENTATION_BATCHES.md

Groups the 113 tasks in TASKS.md into batches an agent can be assigned in one
sitting. Each batch maps to one STORY. The **mode** tells you how to feed it
to the agent:

- **BATCH MODE** — tasks are independent/additive (low interaction risk).
  Hand the agent the whole story at once: "Complete STORY-X.Y."
- **SEQUENTIAL MODE** — tasks build on each other and encode real business
  logic (auth, RBAC, money-equivalent calculations, data integrity). Hand the
  agent ONE task at a time, review each before proceeding, even within the
  same story.

After finishing a batch, the agent updates CONTEXT.md, checks off TASKS.md,
and logs any deviation in DECISIONS.md — per AGENTS.md.

---

## EPIC 1 — Foundation & Infrastructure

| Batch | Story | Tasks | Mode |
|---|---|---|---|
| 1 | 1.1 Backend Project Scaffold | 1.1.1–1.1.5 | BATCH |
| 2 | 1.2 Flutter Project Scaffold | 1.2.1–1.2.5 | BATCH |
| 3 | 1.3 Supabase Project Setup | 1.3.1–1.3.3 | BATCH (1.3.1 is manual/you, not agent) |
| 4 | 1.4 Environment & Secrets | 1.4.1–1.4.2 | BATCH |

## EPIC 2 — Authentication & RBAC

| Batch | Story | Tasks | Mode |
|---|---|---|---|
| 5 | 2.1 DB Schema for Identity | 2.1.1–2.1.3 | SEQUENTIAL (RLS correctness matters) |
| 6 | 2.2 Backend Auth Middleware | 2.2.1–2.2.2 | SEQUENTIAL (security-critical, review each) |
| 7 | 2.3 Backend Auth Endpoints | 2.3.1–2.3.2 | SEQUENTIAL |
| 8 | 2.4 Flutter Auth Flow | 2.4.1–2.4.5 | SEQUENTIAL (2.4.4 token refresh is fiddly — isolate it) |

## EPIC 3 — Profiles & Roster Management

| Batch | Story | Tasks | Mode |
|---|---|---|---|
| 9 | 3.1 DB & RLS for Players | 3.1.1–3.1.2 | SEQUENTIAL (RLS) |
| 10 | 3.2 Backend Players API | 3.2.1–3.2.5 | SEQUENTIAL (3.2.2 jersey-uniqueness + field-restriction logic must be verified before endpoints are built on top of it) |
| 11 | 3.3 Flutter Roster & Profile UI | 3.3.1–3.3.5 | BATCH (mostly UI wiring once 3.2 API contract is solid) |

## EPIC 4 — Scheduling Core

| Batch | Story | Tasks | Mode |
|---|---|---|---|
| 12 | 4.1 DB for Scheduling | 4.1.1–4.1.4 | SEQUENTIAL (RLS + FK chain) |
| 13 | 4.2 Backend Events API | 4.2.1–4.2.2 | BATCH (self-contained CRUD) |
| 14 | 4.3 Backend Matches & Tournaments API | 4.3.1–4.3.3 | SEQUENTIAL (4.3.2's score→status auto-transition is a logic rule — verify before 4.3.3 builds alongside it) |
| 15 | 4.4 Flutter Calendar & Scheduling UI | 4.4.1–4.4.6 | BATCH (can split into two batches if it feels heavy: 4.4.1–4.4.3 then 4.4.4–4.4.6) |

## EPIC 5 — Statistics & Analytics

| Batch | Story | Tasks | Mode |
|---|---|---|---|
| 16 | 5.1 DB for Statistics | 5.1.1–5.1.2 | SEQUENTIAL (RLS) |
| 17 | 5.2 Stats Calculation Engine | 5.2.1–5.2.3 | SEQUENTIAL — highest-priority isolation in the whole project. These are pure functions other features trust blindly (season averages, trends, leaderboards). Review each one's test fixture output by hand. |
| 18 | 5.3 Backend Statistics API | 5.3.1–5.3.5 | SEQUENTIAL (built directly on 5.2 — verify wiring matches calculator output) |
| 19 | 5.4 Flutter Stats & Analytics UI | 5.4.1–5.4.4 | BATCH (UI consuming an already-verified API contract) |

## EPIC 6 — Notification System

| Batch | Story | Tasks | Mode |
|---|---|---|---|
| 20 | 6.1 DB for Notifications | 6.1.1–6.1.2 | BATCH |
| 21 | 6.2 Backend Notification Service | 6.2.1–6.2.5 | SEQUENTIAL (6.2.3's partial-failure/token-pruning logic is the risky part — isolate it) |
| 22 | 6.3 Flutter Notification Integration | 6.3.1–6.3.4 | BATCH |

## EPIC 7 — Advanced Features (parallelizable across sub-agents once EPIC 3/4 land)

| Batch | Story | Tasks | Mode |
|---|---|---|---|
| 23 | 7.1 Formation / Tactics Board | 7.1.1–7.1.5 | BATCH |
| 24 | 7.2 Attendance Tracking | 7.2.1–7.2.5 | BATCH |
| 25 | 7.3 Injury Tracking | 7.3.1–7.3.3 | SEQUENTIAL (7.3.2's cross-table transactional update + rollback is the one real risk here — verify in isolation) |
| 26 | 7.4 File Sharing | 7.4.1–7.4.3 | BATCH |

## EPIC 8 — Hardening, Testing & Deployment

| Batch | Story | Tasks | Mode |
|---|---|---|---|
| 27 | 8.1 Backend Test Coverage | 8.1.1–8.1.3 | BATCH |
| 28 | 8.2 Flutter Test Coverage | 8.2.1–8.2.2 | BATCH |
| 29 | 8.3 Performance & Security Review | 8.3.1–8.3.2 | SEQUENTIAL (security checklist — review line by line, don't rubber-stamp) |
| 30 | 8.4 Deployment Pipeline | 8.4.1–8.4.6 | SEQUENTIAL (production gate, rollback drill — these are exactly the tasks you don't want batched past without checking) |

---

## How to use this file each session

1. Open CONTEXT.md → find "Next Batch To Pick Up."
2. Find that batch here, check its Mode.
3. Prompt the agent:
   - BATCH mode: `"Read AGENTS.md, CONTEXT.md, then complete STORY-X.Y in full (TASK-X.Y.1 through X.Y.N). Stop when done, do not proceed further."`
   - SEQUENTIAL mode: `"Read AGENTS.md, CONTEXT.md, then complete only TASK-X.Y.Z. Stop and report when done."`
4. Review diff, run tests, commit.
5. Confirm agent updated CONTEXT.md / TASKS.md / DECISIONS.md (or do it yourself if it didn't).
6. Move to next task/batch — new session if context is getting long.
