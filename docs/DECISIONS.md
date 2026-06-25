# DECISIONS — Architecture Decision Log

Append-only. Add a new dated entry whenever a choice is made that isn't
already pinned down in TDD.md, or whenever the team deviates from TDD.md.
Do not edit or delete past entries — if a decision is later reversed, add a
new entry that supersedes it and note which entry it replaces.

Format per entry:

```
## YYYY-MM-DD — <Short Topic>

Decision:
<what was decided>

Reason:
<why>

Supersedes: <entry name, if applicable, else "N/A">
```

---

## 2026-06-25 — Initial stack lock-in

Decision:
Stack as specified in TDD.md Section 0/1 — Flutter/Riverpod/go_router/Dio
frontend, Node.js/Express/TypeScript backend, Supabase (Postgres/Auth/Storage),
FCM for push, fl_chart for charts.

Reason:
Already fully specified and justified in TDD.md; no deviation at project start.

Supersedes: N/A
