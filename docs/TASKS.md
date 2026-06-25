# TASKS.md — College Basketball Team Management App
## Implementation Backlog (Epics → Stories → Tasks)

> Source: Technical Design Document (TDD) + PRD.
> Convention: every TASK is independently executable by an AI coding agent, scoped to ≤500 lines of implementation, with explicit dependencies, acceptance criteria, and testing requirements.
> ID scheme: `EPIC-N`, `STORY-N.M`, `TASK-N.M.K`.

---

## EPIC-1: Foundation & Infrastructure

### STORY-1.1 Backend Project Scaffold

**TASK-1.1.1 Initialize Express + TypeScript project**
- Description: Create `backend/` repo with `npm init`, install Express, TypeScript, ts-node-dev, configure `tsconfig.json` (strict mode), `package.json` scripts (`dev`, `build`, `start`, `test`, `lint`).
- Dependencies: None
- Acceptance Criteria:
  - `npm run dev` starts server on configured port without errors.
  - `npm run build` produces `dist/` with no TS errors.
  - Strict mode enabled in `tsconfig.json`.
- Testing: Smoke test — `GET /health` returns `200 { status: "ok" }`.

**TASK-1.1.2 Configure ESLint + Prettier**
- Description: Add `.eslintrc.cjs` (TypeScript + recommended rules), `.prettierrc`, lint-staged/husky pre-commit hook.
- Dependencies: TASK-1.1.1
- Acceptance Criteria: `npm run lint` passes on scaffold with zero errors; pre-commit hook blocks lint failures.
- Testing: Run lint on a deliberately malformed file in a temp branch to confirm failure is caught (manual CI check, no automated test required).

**TASK-1.1.3 Create folder structure per Section 7**
- Description: Create `src/config`, `src/middleware`, `src/modules`, `src/shared/{types,utils,constants}`, `src/app.ts`, `src/server.ts`, `tests/{unit,integration}`.
- Dependencies: TASK-1.1.1
- Acceptance Criteria: Folder tree matches TDD Section 7 exactly; `app.ts` exports configured Express app; `server.ts` imports and starts it.
- Testing: Unit test asserting `app` export is an Express instance (`typeof app.listen === 'function'`).

**TASK-1.1.4 Implement global error handler + request logger middleware**
- Description: `src/middleware/errorHandler.ts` (catches thrown errors, returns standard envelope `{ data: null, error: { code, message } }`), `src/middleware/requestLogger.ts` (pino or morgan).
- Dependencies: TASK-1.1.3
- Acceptance Criteria: Thrown error in any route returns JSON error envelope with correct HTTP status; all requests logged with method/path/status/duration.
- Testing: Integration test hitting a route that throws, asserting response shape and status code.

**TASK-1.1.5 Dockerfile + docker-compose for local dev**
- Description: Multi-stage Dockerfile (build → slim runtime), `docker-compose.yml` with backend + local Postgres for integration tests.
- Dependencies: TASK-1.1.1
- Acceptance Criteria: `docker build` succeeds; `docker-compose up` starts backend reachable on mapped port.
- Testing: Manual verification — container `GET /health` returns 200.

### STORY-1.2 Flutter Project Scaffold

**TASK-1.2.1 Initialize Flutter project + folder structure**
- Description: `flutter create mobile`, restructure into `lib/{core,features,shared_widgets}` per TDD Section 8. Add `go_router`, `riverpod`, `dio`, `hive`/`shared_preferences` to `pubspec.yaml`.
- Dependencies: None
- Acceptance Criteria: `flutter analyze` passes with zero issues; app boots to a placeholder home screen.
- Testing: Widget test verifying placeholder screen renders.

**TASK-1.2.2 Configure Dio client + API endpoints constants**
- Description: `lib/core/network/dio_client.dart` (base URL from env, JSON headers, timeout config), `lib/core/network/api_endpoints.dart` (all endpoint path constants from Section 6 API spec).
- Dependencies: TASK-1.2.1
- Acceptance Criteria: `dioClient.get('/health')` against local backend returns 200 in a manual run.
- Testing: Unit test mocking Dio adapter, asserting base URL/header configuration.

**TASK-1.2.3 Configure go_router skeleton with placeholder routes**
- Description: `lib/core/router/app_router.dart` defining routes for `/login`, `/signup`, `/home` (placeholder screens), exposed via Riverpod provider.
- Dependencies: TASK-1.2.1
- Acceptance Criteria: Navigating between placeholder routes works without errors.
- Testing: Widget test asserting navigation from `/login` to `/home` route.

**TASK-1.2.4 Theme + design tokens setup**
- Description: `lib/core/theme/app_theme.dart` defining `ThemeData` (colors, typography) per a simple basketball-brand palette.
- Dependencies: TASK-1.2.1
- Acceptance Criteria: App renders with custom theme applied (verified visually).
- Testing: Widget test asserting `Theme.of(context).primaryColor` matches defined constant.

**TASK-1.2.5 CI workflow for Flutter (`mobile-ci.yml`)**
- Description: GitHub Actions workflow running `flutter analyze` + `flutter test` on PR.
- Dependencies: TASK-1.2.1
- Acceptance Criteria: Workflow passes on scaffold; fails if a lint/test error is introduced.
- Testing: N/A (CI config; verified by triggering a deliberately failing PR in review).

### STORY-1.3 Supabase Project Setup

**TASK-1.3.1 Create Supabase project (dev) + enable email/password Auth**
- Description: Provision Supabase project, enable email/password provider, record project URL + anon key + service-role key.
- Dependencies: None
- Acceptance Criteria: Test signup via Supabase dashboard succeeds; credentials stored in `.env.example` (placeholders only, no real secrets committed).
- Testing: Manual verification via Supabase Auth dashboard.

**TASK-1.3.2 Initialize Supabase CLI + migrations folder**
- Description: `supabase init`, create `supabase/migrations/` directory, link to dev project.
- Dependencies: TASK-1.3.1
- Acceptance Criteria: `supabase db push` runs cleanly against an empty migration set.
- Testing: N/A (tooling setup).

**TASK-1.3.3 Create Storage buckets `avatars` and `team-files`**
- Description: Create buckets per Section 9 (public-read/auth-write for `avatars`; private/signed-URL for `team-files`).
- Dependencies: TASK-1.3.1
- Acceptance Criteria: Buckets visible in dashboard with correct access policy; manual signed-URL upload test succeeds for `team-files`.
- Testing: Manual upload/download test via Supabase client script.

### STORY-1.4 Environment & Secrets Management

**TASK-1.4.1 Create `.env.example` files for backend and mobile**
- Description: Document all required env vars (`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_ANON_KEY`, `FCM_SERVICE_ACCOUNT_JSON`, `PORT`, etc.) with placeholder values.
- Dependencies: TASK-1.1.1, TASK-1.2.1, TASK-1.3.1
- Acceptance Criteria: No real secrets present; `.env` added to `.gitignore`; README documents each variable.
- Testing: N/A (config file).

**TASK-1.4.2 Configure CI secrets injection**
- Description: Add GitHub Actions encrypted secrets for staging deploy credentials; reference in workflow YAML.
- Dependencies: TASK-1.1.5, TASK-1.2.5
- Acceptance Criteria: CI run successfully injects secrets without exposing values in logs.
- Testing: Manual log inspection confirming no secret leakage.

---

## EPIC-2: Authentication & RBAC

### STORY-2.1 Database Schema for Identity

**TASK-2.1.1 Migration: create `user_role` enum and `teams` table**
- Description: SQL migration creating `user_role` enum (`player`,`coach`) and `teams` table per Section 5.1.
- Dependencies: TASK-1.3.2
- Acceptance Criteria: `supabase db push` applies cleanly; table visible with correct columns/types.
- Testing: Integration test inserting a team row and asserting it persists.

**TASK-2.1.2 Migration: create `profiles` table**
- Description: SQL migration for `profiles` table referencing `auth.users(id)`, with `role`, `team_id`, `avatar_url`, `phone`.
- Dependencies: TASK-2.1.1
- Acceptance Criteria: Foreign key to `auth.users` enforced; table created without error.
- Testing: Integration test inserting a profile linked to a test auth user.

**TASK-2.1.3 Enable RLS + policies on `profiles` and `teams`**
- Description: Implement RLS policies per Section 11 pattern (self-read/write on `profiles`, team-scoped read).
- Dependencies: TASK-2.1.2
- Acceptance Criteria: Direct Supabase client call as User A cannot read/update User B's profile; coach can read all profiles on own team.
- Testing: Integration test using two test JWTs asserting access boundaries (expect 403/empty result for unauthorized).

### STORY-2.2 Backend Auth Middleware

**TASK-2.2.1 Implement `authenticate` middleware**
- Description: `src/middleware/authenticate.ts` — verifies Supabase JWT (via `supabase.auth.getUser(token)` or JWKS), attaches `req.user = { id, role }` (role fetched from `profiles`).
- Dependencies: TASK-1.1.4, TASK-2.1.2
- Acceptance Criteria: Valid token → `req.user` populated, request proceeds; missing/invalid token → `401` with error envelope.
- Testing: Unit test with mocked Supabase client for valid/invalid/expired token cases.

**TASK-2.2.2 Implement `authorize(...roles)` middleware**
- Description: `src/middleware/authorize.ts` — factory function returning middleware that checks `req.user.role` against allowed roles list.
- Dependencies: TASK-2.2.1
- Acceptance Criteria: Allowed role → proceeds; disallowed role → `403` with error envelope.
- Testing: Unit test for allowed/disallowed/missing-user cases.

### STORY-2.3 Backend Auth Endpoints

**TASK-2.3.1 Implement `POST /auth/bootstrap`**
- Description: `auth.routes.ts`/`auth.controller.ts`/`auth.service.ts` — creates `profiles` row (and `teams` row if coach creating new team) using service-role client; validates input with zod (`auth.schema.ts`).
- Dependencies: TASK-2.2.1, TASK-2.1.3
- Acceptance Criteria: New coach signup creates team + profile; new player signup with existing `team_id` creates profile only; duplicate bootstrap call is idempotent or returns clear `409`.
- Testing: Integration tests for coach-creates-team path, player-joins-team path, duplicate-call path.

**TASK-2.3.2 Implement `GET /auth/me`**
- Description: Returns current authenticated user's profile + role + team info.
- Dependencies: TASK-2.2.1
- Acceptance Criteria: Returns correct profile for valid token; `401` for missing token.
- Testing: Integration test asserting response shape matches profile schema.

### STORY-2.4 Flutter Auth Flow

**TASK-2.4.1 Implement Signup screen with role picker**
- Description: `features/auth/presentation/signup_screen.dart` — form (name, email, password, role toggle, team selection/creation for coach).
- Dependencies: TASK-1.2.3, TASK-1.2.4
- Acceptance Criteria: Form validates required fields; submitting calls Supabase `signUp()` then backend `/auth/bootstrap`.
- Testing: Widget test for form validation states; integration test (mocked repository) for successful signup flow.

**TASK-2.4.2 Implement Login screen**
- Description: `features/auth/presentation/login_screen.dart` — email/password form, calls Supabase `signInWithPassword()`.
- Dependencies: TASK-1.2.3, TASK-1.2.4
- Acceptance Criteria: Successful login navigates to role-appropriate home; invalid credentials show inline error.
- Testing: Widget test for error state rendering; mocked-repository test for success path.

**TASK-2.4.3 Implement session persistence + auto-login splash**
- Description: `features/auth/presentation/splash_screen.dart` — checks Supabase session on app start, redirects accordingly.
- Dependencies: TASK-2.4.2
- Acceptance Criteria: App restart with valid session skips login; expired/missing session routes to login.
- Testing: Widget test with mocked session provider for both states.

**TASK-2.4.4 Implement Dio JWT interceptor with auto-refresh retry**
- Description: Interceptor attaches `Authorization` header from current Supabase session; on `401`, triggers refresh and retries once.
- Dependencies: TASK-1.2.2, TASK-2.4.3
- Acceptance Criteria: Expired-token request is retried successfully after refresh; double-401 surfaces error to caller.
- Testing: Unit test mocking Dio adapter for refresh-and-retry and refresh-failure scenarios.

**TASK-2.4.5 Implement role-based router guards**
- Description: `go_router` redirect logic restricting coach-only routes from player accounts and vice versa.
- Dependencies: TASK-1.2.3, TASK-2.4.3
- Acceptance Criteria: Player navigating to a coach-only route is redirected; coach reaches coach routes normally.
- Testing: Widget test asserting redirect behavior for both roles.

---

## EPIC-3: Profiles & Roster Management

### STORY-3.1 Database & RLS for Players

**TASK-3.1.1 Migration: create `player_position`/`injury_status` enums and `players` table**
- Description: SQL migration per Section 5.1, including unique `(team_id, jersey_number)` constraint.
- Dependencies: TASK-2.1.1
- Acceptance Criteria: Table created; duplicate jersey number within same team rejected at DB level.
- Testing: Integration test inserting duplicate jersey number, expecting constraint violation.

**TASK-3.1.2 Enable RLS policies on `players`**
- Description: Implement self-read/update + coach team-scoped read/write per Section 11 example.
- Dependencies: TASK-3.1.1
- Acceptance Criteria: Player can read/update own row only; coach can read/update all rows on own team; cross-team access denied.
- Testing: Integration test with three test users (player A, player B same team, coach) asserting access matrix.

### STORY-3.2 Backend Players API

**TASK-3.2.1 Implement `players.repository.ts` (data access layer)**
- Description: CRUD query functions: `findByTeam`, `findById`, `create`, `update`, `delete`, isolated from controllers.
- Dependencies: TASK-3.1.2
- Acceptance Criteria: Each function returns typed results; no SQL elsewhere in module.
- Testing: Unit tests against test DB for each function (happy path + not-found case).

**TASK-3.2.2 Implement `players.service.ts` with jersey-number validation**
- Description: Business logic layer — validates jersey number uniqueness within team before create/update, enforces role-based field restrictions (players can't edit jersey/position/injury_status).
- Dependencies: TASK-3.2.1
- Acceptance Criteria: Duplicate jersey number rejected with clear error before hitting DB constraint; player-initiated edit of restricted fields rejected.
- Testing: Unit tests for uniqueness check and field-restriction logic (mocked repository).

**TASK-3.2.3 Implement `GET /players` and `GET /players/:id`**
- Description: Routes/controllers wired to service; `GET /players` is coach-only (team roster), `GET /players/:id` allowed for self or coach.
- Dependencies: TASK-2.2.2, TASK-3.2.2
- Acceptance Criteria: Coach sees full roster; player accessing own ID succeeds, accessing other player's ID returns `403`.
- Testing: Integration tests for all three access cases.

**TASK-3.2.4 Implement `PATCH /players/:id` and `DELETE /players/:id`**
- Description: Update (self-limited / coach-full) and delete (coach-only) endpoints with zod validation schema.
- Dependencies: TASK-3.2.3
- Acceptance Criteria: Coach can update any field and delete; player update restricted to allowed fields (e.g., contact info) returns `403` on restricted-field attempts; delete by player returns `403`.
- Testing: Integration tests covering allowed/disallowed update fields and delete permission boundary.

**TASK-3.2.5 Implement `POST /players/:id/photo-url` (signed upload URL)**
- Description: Generates Supabase Storage signed upload URL scoped to `avatars/{user_id}/...`.
- Dependencies: TASK-1.3.3, TASK-3.2.3
- Acceptance Criteria: Self or coach can request URL; URL is time-limited and scoped correctly; other players cannot request URL for someone else's avatar path.
- Testing: Integration test asserting URL path matches requesting user's ID and unauthorized path request is denied.

### STORY-3.3 Flutter Roster & Profile UI

**TASK-3.3.1 Implement Player domain entity + repository interface**
- Description: `features/roster/domain/entities/player.dart`, `repository/player_repository.dart` (abstract interface).
- Dependencies: TASK-1.2.1
- Acceptance Criteria: Entity matches backend schema fields with null-safety; interface defines all CRUD method signatures.
- Testing: Unit test for entity equality/serialization (`fromJson`/`toJson`).

**TASK-3.3.2 Implement Player repository implementation (API-backed)**
- Description: `features/roster/data/player_repository_impl.dart` using Dio client + endpoints from TASK-1.2.2.
- Dependencies: TASK-3.3.1, TASK-2.4.4
- Acceptance Criteria: All interface methods implemented and mapped to correct HTTP calls.
- Testing: Unit test mocking Dio responses for each method (success + error cases).

**TASK-3.3.3 Implement self profile screen (player)**
- Description: `features/roster/presentation/player_profile_screen.dart` — view + edit allowed fields, avatar upload flow.
- Dependencies: TASK-3.3.2
- Acceptance Criteria: Player sees own data; editing restricted fields is disabled in UI; avatar picker uploads via signed URL flow.
- Testing: Widget test for read-only field rendering and successful edit submission (mocked repository).

**TASK-3.3.4 Implement coach roster list screen**
- Description: `features/roster/presentation/roster_list_screen.dart` — paginated list of team players with search/filter by position.
- Dependencies: TASK-3.3.2
- Acceptance Criteria: List renders all players; filter by position narrows results; tapping a player navigates to detail screen.
- Testing: Widget test for list rendering and filter interaction (mocked repository data).

**TASK-3.3.5 Implement coach player detail/edit screen**
- Description: `features/roster/presentation/player_detail_screen.dart` — full edit form + remove-player action with confirmation dialog.
- Dependencies: TASK-3.3.4
- Acceptance Criteria: All fields editable; remove action shows confirmation before calling delete; successful delete returns to list.
- Testing: Widget test for confirmation dialog flow and form submission (mocked repository).

---

## EPIC-4: Scheduling Core (Calendar, Practices, Matches, Tournaments)

### STORY-4.1 Database for Scheduling

**TASK-4.1.1 Migration: create `event_type`/`match_type` enums and `events` table**
- Description: Per Section 5.2.
- Dependencies: TASK-3.1.1
- Acceptance Criteria: Table created with correct FK to `teams` and `auth.users`.
- Testing: Integration test inserting one event of each `event_type`.

**TASK-4.1.2 Migration: create `tournaments` table**
- Description: Per Section 5.2.
- Dependencies: TASK-4.1.1
- Acceptance Criteria: Table created; date fields enforce `start_date <= end_date` via check constraint or service-layer validation (document choice).
- Testing: Integration test inserting valid and invalid date ranges.

**TASK-4.1.3 Migration: create `matches` table**
- Description: Per Section 5.2, with optional FK to `events` and `tournaments`.
- Dependencies: TASK-4.1.2
- Acceptance Criteria: Table created; `status` defaults to `scheduled`.
- Testing: Integration test inserting standalone match and tournament-linked match.

**TASK-4.1.4 Enable RLS on `events`, `tournaments`, `matches`**
- Description: Team-scoped read, coach-only write per Section 11 pattern.
- Dependencies: TASK-4.1.3
- Acceptance Criteria: Player can read but not write; coach can read/write within own team; cross-team denied for both.
- Testing: Integration tests covering read/write matrix for all three tables.

### STORY-4.2 Backend Events API

**TASK-4.2.1 Implement `events.repository.ts`**
- Description: CRUD + date-range/type filter query functions.
- Dependencies: TASK-4.1.4
- Acceptance Criteria: Filter functions return correctly bounded results for date ranges spanning month boundaries.
- Testing: Unit tests with seeded test data for filter edge cases (range boundaries inclusive/exclusive — document choice).

**TASK-4.2.2 Implement `events.service.ts` and `GET/POST/PATCH/DELETE /events`**
- Description: Full CRUD route set, coach-only write, zod validation for required fields per `event_type`.
- Dependencies: TASK-4.2.1, TASK-2.2.2
- Acceptance Criteria: Creating a `practice` requires `focus_area`; creating other types does not; player write attempts return `403`.
- Testing: Integration tests for each event type's validation rules and RBAC boundary.

### STORY-4.3 Backend Matches & Tournaments API

**TASK-4.3.1 Implement `matches.repository.ts` and `tournaments.repository.ts`**
- Description: CRUD + filter-by-team/date functions for both resources.
- Dependencies: TASK-4.1.4
- Acceptance Criteria: Repository functions typed and tested against seeded data.
- Testing: Unit tests per function.

**TASK-4.3.2 Implement `matches.service.ts` and `GET/POST/PATCH /matches`**
- Description: Coach-only create/update; score/status update logic (e.g., setting scores transitions `status` to `completed`).
- Dependencies: TASK-4.3.1, TASK-2.2.2
- Acceptance Criteria: Setting both scores auto-transitions status to `completed`; player write attempts `403`.
- Testing: Integration test for status-transition logic and RBAC boundary.

**TASK-4.3.3 Implement `tournaments.service.ts` and `GET/POST/PATCH /tournaments`**
- Description: Coach-only create/update; supports nested match listing via `tournament_id` filter on `/matches`.
- Dependencies: TASK-4.3.1, TASK-2.2.2
- Acceptance Criteria: Tournament CRUD works; associated matches retrievable via existing `/matches?tournament_id=`.
- Testing: Integration test creating tournament + linked matches, verifying filtered retrieval.

### STORY-4.4 Flutter Calendar & Scheduling UI

**TASK-4.4.1 Implement Event/Match/Tournament domain entities + repositories**
- Description: Entities and API-backed repository implementations for all three resources.
- Dependencies: TASK-3.3.2 (pattern reuse)
- Acceptance Criteria: Entities match backend schema; repositories implement full CRUD interface.
- Testing: Unit tests for serialization and mocked-Dio repository methods.

**TASK-4.4.2 Implement Calendar screen (month/week view)**
- Description: `features/calendar/presentation/calendar_screen.dart` using `table_calendar`, fetching events for visible date range.
- Dependencies: TASK-4.4.1
- Acceptance Criteria: Switching months triggers new fetch for that range; events render as markers on correct dates.
- Testing: Widget test asserting marker rendering for mocked event data across a month view.

**TASK-4.4.3 Implement Event detail screen**
- Description: Read-only detail view (player) with coach-only edit/delete actions surfaced conditionally by role.
- Dependencies: TASK-4.4.2
- Acceptance Criteria: Player sees no edit/delete controls; coach sees both and they function correctly.
- Testing: Widget test for role-conditional rendering of action buttons.

**TASK-4.4.4 Implement Coach event creation form (practice/meeting)**
- Description: Form with type-conditional fields (focus_area shown only for practice).
- Dependencies: TASK-4.4.1
- Acceptance Criteria: Form validates required fields per type before submission; successful submit returns to calendar with new event visible.
- Testing: Widget test for conditional field visibility and validation errors.

**TASK-4.4.5 Implement Match creation/edit form**
- Description: Form for opponent name, date, location, match type; edit mode supports score entry triggering status transition.
- Dependencies: TASK-4.4.1
- Acceptance Criteria: Creating a match without scores leaves status `scheduled`; entering both scores and saving sets status `completed` in UI state.
- Testing: Widget test for form validation and status-transition reflection.

**TASK-4.4.6 Implement Tournament management screen**
- Description: List/create/edit tournaments, view nested matches per tournament.
- Dependencies: TASK-4.4.1, TASK-4.4.5
- Acceptance Criteria: Creating a tournament and adding matches to it shows them grouped under that tournament in the UI.
- Testing: Widget test for list-and-nested-detail rendering (mocked data).

---

## EPIC-5: Statistics & Analytics

### STORY-5.1 Database for Statistics

**TASK-5.1.1 Migration: create `match_stats` table**
- Description: Per Section 5.3, with unique `(match_id, player_id)` constraint and indexes per Section 5.6.
- Dependencies: TASK-4.1.3, TASK-3.1.1
- Acceptance Criteria: Table created; duplicate stat row for same player/match rejected.
- Testing: Integration test inserting duplicate row, expecting constraint violation.

**TASK-5.1.2 Enable RLS on `match_stats`**
- Description: Player read-only on own rows; coach read/write on team rows.
- Dependencies: TASK-5.1.1
- Acceptance Criteria: Player write attempt via direct client denied; coach write succeeds.
- Testing: Integration test for read/write matrix.

### STORY-5.2 Backend Statistics Calculation Engine

**TASK-5.2.1 Implement `statsCalculator.ts` — shooting percentage functions**
- Description: Pure functions `fgPercentage`, `threePtPercentage`, `ftPercentage` (handle zero-attempt division-by-zero safely, return `0` or `null` per documented convention).
- Dependencies: TASK-1.1.3
- Acceptance Criteria: Functions return correct percentages for normal input and safe defined value (not `NaN`/`Infinity`) for zero attempts.
- Testing: Unit tests covering normal cases, zero-attempts edge case, and rounding precision.

**TASK-5.2.2 Implement `statsCalculator.ts` — season aggregation function**
- Description: `aggregateSeasonStats(matchStatsRows[])` summing all counting stats and computing averages + percentages across a season.
- Dependencies: TASK-5.2.1
- Acceptance Criteria: Given N match rows, returns correct sums, per-game averages, and aggregate shooting percentages.
- Testing: Unit test with a fixed multi-match fixture asserting exact expected output values.

**TASK-5.2.3 Implement `statsCalculator.ts` — trend series function**
- Description: `computeTrendSeries(matchStatsRows[], windowSize)` returning a moving-average series for charting.
- Dependencies: TASK-5.2.2
- Acceptance Criteria: Output array length and values match expected moving-average computation for a known fixture.
- Testing: Unit test with fixture validating moving-average values at each point including window-boundary behavior.

### STORY-5.3 Backend Statistics API

**TASK-5.3.1 Implement `stats.repository.ts`**
- Description: Bulk upsert function for per-match stats, fetch-by-match, fetch-all-by-player functions.
- Dependencies: TASK-5.1.2
- Acceptance Criteria: Bulk upsert correctly inserts new rows and updates existing ones in a single call.
- Testing: Unit test for insert-then-update-via-upsert behavior.

**TASK-5.3.2 Implement `POST /matches/:id/stats` (bulk upsert) and `GET /matches/:id/stats`**
- Description: Coach-only bulk entry endpoint accepting array of per-player stat objects; zod validation per row.
- Dependencies: TASK-5.3.1, TASK-5.2.1
- Acceptance Criteria: Submitting stats for all roster players in one call succeeds; malformed row (e.g., negative points) rejected with field-level error; player attempting POST gets `403`.
- Testing: Integration test for full bulk submission, partial-invalid-row rejection, and RBAC boundary.

**TASK-5.3.3 Implement `GET /players/:id/stats/season`**
- Description: Returns season aggregate + trend series using TASK-5.2.2/5.2.3 functions; self or coach access.
- Dependencies: TASK-5.3.1, TASK-5.2.3
- Acceptance Criteria: Response includes totals, per-game averages, shooting percentages, and trend array; unauthorized player (not self, not coach) gets `403`.
- Testing: Integration test against seeded multi-match data verifying numeric correctness and access boundary.

**TASK-5.3.4 Implement `GET /teams/:id/analytics`**
- Description: Coach-only team-level aggregation (PPG, shooting efficiency, win/loss record from `matches.status`/scores).
- Dependencies: TASK-5.3.1, TASK-5.2.2
- Acceptance Criteria: Correct PPG and W/L record for a seeded set of completed matches; non-coach access `403`.
- Testing: Integration test with fixture matches asserting exact aggregate values.

**TASK-5.3.5 Implement `GET /leaderboards`**
- Description: Parameterized query returning top 10 per category (points, assists, rebounds, steals, blocks) for the requesting user's team.
- Dependencies: TASK-5.3.1
- Acceptance Criteria: Each category returns correctly ranked top 10 (or fewer if roster smaller); query reused across categories via single parameterized function.
- Testing: Integration test with seeded stats verifying correct ranking order per category.

### STORY-5.4 Flutter Statistics & Analytics UI

**TASK-5.4.1 Implement Coach post-match stat entry screen**
- Description: Per-player input grid (points/assists/rebounds/steals/blocks/turnovers/FG/3P/FT) with bulk submit.
- Dependencies: TASK-4.4.5, TASK-5.3.2 (API contract)
- Acceptance Criteria: Grid pre-populates roster rows; validation prevents negative values; submit calls bulk-upsert endpoint once.
- Testing: Widget test for grid rendering, validation errors, and single-submit-call assertion (mocked repository).

**TASK-5.4.2 Implement Player season stats dashboard with `fl_chart` trend**
- Description: Displays season totals/averages and a `LineChart` trend using TASK-5.2.3-shaped data from API.
- Dependencies: TASK-5.3.3 (API contract)
- Acceptance Criteria: Chart renders correct number of data points matching API response; totals display matches API values.
- Testing: Widget test with mocked API response asserting chart data point count and displayed totals.

**TASK-5.4.3 Implement Team analytics dashboard**
- Description: Coach-only screen showing PPG, shooting efficiency, W/L record using `BarChart`/summary cards.
- Dependencies: TASK-5.3.4 (API contract)
- Acceptance Criteria: Values displayed match mocked API response exactly; screen inaccessible (or shows restricted state) for player role.
- Testing: Widget test for correct rendering and role-gating.

**TASK-5.4.4 Implement Leaderboard screen**
- Description: Tabbed/segmented view per category, ranked list tiles.
- Dependencies: TASK-5.3.5 (API contract)
- Acceptance Criteria: Switching category tab fetches/display correct ranked list; ties handled gracefully (stable order).
- Testing: Widget test asserting list order matches mocked API response per category tab.

---

## EPIC-6: Notification System

### STORY-6.1 Database for Notifications

**TASK-6.1.1 Migration: create `device_tokens` table**
- Description: Per Section 5.4, unique constraint on `fcm_token`.
- Dependencies: TASK-2.1.2
- Acceptance Criteria: Table created; re-registering same token for same user upserts rather than duplicates.
- Testing: Integration test for upsert behavior on duplicate token.

**TASK-6.1.2 Migration: create `notifications` table + RLS**
- Description: Per Section 5.4; team-scoped read for all members, coach-only write.
- Dependencies: TASK-6.1.1
- Acceptance Criteria: Table created with RLS matching pattern; player can read but not insert directly.
- Testing: Integration test for read/write matrix.

### STORY-6.2 Backend Notification Service

**TASK-6.2.1 Implement Firebase Admin SDK config wrapper**
- Description: `src/config/firebase.ts` initializing Admin SDK from service account JSON env var.
- Dependencies: TASK-1.4.1
- Acceptance Criteria: SDK initializes without error given valid (test) credentials; clear error thrown if env var missing.
- Testing: Unit test asserting initialization error path when env var absent (mocked).

**TASK-6.2.2 Implement `POST /devices/register`**
- Description: Upserts `device_tokens` row for authenticated user.
- Dependencies: TASK-6.1.1, TASK-2.2.1
- Acceptance Criteria: Repeated registration of same token doesn't create duplicate rows; different token for same user creates new row.
- Testing: Integration test for register-then-re-register flow.

**TASK-6.2.3 Implement `notifications.service.ts` — send-to-team function**
- Description: Inserts audit row, fetches team device tokens, calls `sendEachForMulticast()`, prunes invalid tokens from response.
- Dependencies: TASK-6.2.1, TASK-6.1.2, TASK-6.2.2
- Acceptance Criteria: Given mocked FCM response with some invalid tokens, those rows are deleted from `device_tokens`; audit row always inserted regardless of FCM partial failure.
- Testing: Unit test with mocked Firebase Admin client covering full-success, partial-failure, and total-failure responses.

**TASK-6.2.4 Implement `POST /notifications` (coach send) and `GET /notifications` (history)**
- Description: Coach-only send endpoint wired to TASK-6.2.3; list endpoint paginated, scoped to user's team.
- Dependencies: TASK-6.2.3
- Acceptance Criteria: Player attempting `POST` gets `403`; `GET` returns paginated history correctly scoped to team.
- Testing: Integration test for send-then-list round trip and RBAC boundary.

**TASK-6.2.5 Wire auto-notify hooks on event/match creation**
- Description: Call `notifications.service.ts` send function internally when an event is created (per TDD Section 12 auto-trigger note), behind a feature flag/config toggle.
- Dependencies: TASK-6.2.3, TASK-4.2.2
- Acceptance Criteria: Creating an event with auto-notify enabled results in exactly one notification audit row and one multicast send call; toggle off skips it.
- Testing: Integration test asserting notification side-effect count for both toggle states.

### STORY-6.3 Flutter Notification Integration

**TASK-6.3.1 Integrate `firebase_messaging` + token registration on login**
- Description: Request notification permission, fetch FCM token, call `/devices/register` after successful auth.
- Dependencies: TASK-6.2.2, TASK-2.4.3
- Acceptance Criteria: Token registered exactly once per login session; token refresh events re-register.
- Testing: Widget/unit test mocking `firebase_messaging` token stream and asserting one register call per emitted token.

**TASK-6.3.2 Implement foreground/background/terminated message handlers**
- Description: Foreground in-app banner via state, background system tray (default OS behavior), terminated tap deep-links into relevant Event/Match screen via `data` payload.
- Dependencies: TASK-6.3.1, TASK-4.4.3
- Acceptance Criteria: Foreground message updates an in-app banner widget; tapping a notification with `event_id` payload navigates to that event's detail screen.
- Testing: Widget test simulating a foreground message and asserting banner appears; unit test asserting deep-link route resolution from payload.

**TASK-6.3.3 Implement Notification center screen**
- Description: Paginated list reading `GET /notifications`, unread-state tracking (local).
- Dependencies: TASK-6.2.4 (API contract)
- Acceptance Criteria: List paginates correctly on scroll; tapping a notification marks it read locally.
- Testing: Widget test for pagination trigger and read-state toggle (mocked repository).

**TASK-6.3.4 Implement Coach "send notification" composer screen**
- Description: Simple form (title, body) calling `POST /notifications`.
- Dependencies: TASK-6.2.4 (API contract)
- Acceptance Criteria: Submission validates non-empty fields; success shows confirmation and clears form.
- Testing: Widget test for validation and successful-submit state.

---

## EPIC-7: Advanced Features

### STORY-7.1 Formation / Tactics Board

**TASK-7.1.1 Migration: create `formations` table + RLS**
- Description: Per Section 5.5; coach-only write, team-scoped read.
- Dependencies: TASK-3.1.1
- Acceptance Criteria: Table created with `jsonb layout` column; RLS matches pattern.
- Testing: Integration test for read/write matrix and JSON round-trip integrity.

**TASK-7.1.2 Implement `formations.repository/service.ts` and CRUD routes**
- Description: `GET/POST/PATCH /formations`, coach-only write.
- Dependencies: TASK-7.1.1, TASK-2.2.2
- Acceptance Criteria: Saved layout JSON round-trips exactly; player write attempt `403`.
- Testing: Integration test for create/fetch/update round trip and RBAC boundary.

**TASK-7.1.3 Implement Flutter CustomPainter court canvas**
- Description: `features/formations/presentation/widgets/court_painter.dart` — draws basketball court outline.
- Dependencies: TASK-1.2.4
- Acceptance Criteria: Court renders proportionally correct half/full-court markings at any canvas size.
- Testing: Widget test asserting `CustomPaint` widget builds without error at multiple constraint sizes (golden test optional).

**TASK-7.1.4 Implement draggable player token widgets on court canvas**
- Description: Draggable circular tokens labeled with jersey number, position state managed via Riverpod, persists `{player_id, x, y, role_label}` array.
- Dependencies: TASK-7.1.3
- Acceptance Criteria: Dragging a token updates its stored coordinates; positions persist across screen rebuild within session.
- Testing: Widget test simulating a drag gesture and asserting updated coordinate state.

**TASK-7.1.5 Implement formation save/load screen**
- Description: Name + save current layout via TASK-7.1.2 API; load existing formation list and restore layout onto canvas.
- Dependencies: TASK-7.1.4, TASK-7.1.2 (API contract)
- Acceptance Criteria: Saving then reloading a formation restores identical token positions.
- Testing: Widget test for save-then-load round trip (mocked repository).

### STORY-7.2 Attendance Tracking

**TASK-7.2.1 Migration: create `attendance` table + RLS**
- Description: Per Section 5.5; unique `(event_id, player_id)`; player can insert/update own row, coach can read/write all team rows.
- Dependencies: TASK-4.1.1, TASK-3.1.1
- Acceptance Criteria: Table created; duplicate check-in for same event/player upserts rather than errors (document chosen behavior).
- Testing: Integration test for duplicate check-in handling and RLS matrix.

**TASK-7.2.2 Implement `POST /events/:id/attendance` (self check-in) and `GET /events/:id/attendance` (coach view)**
- Description: Player marks own attendance status; coach views full event attendance list.
- Dependencies: TASK-7.2.1, TASK-2.2.2
- Acceptance Criteria: Player can only check in for self; coach sees all players' statuses for the event including non-responses as `absent` default or `pending` (document choice).
- Testing: Integration test for self-check-in boundary and coach full-view correctness.

**TASK-7.2.3 Implement `GET /players/:id/attendance/summary`**
- Description: Aggregates attendance rate/trend over a date range for self or coach view.
- Dependencies: TASK-7.2.2
- Acceptance Criteria: Returns correct present/absent/late counts and percentage for seeded fixture data.
- Testing: Integration test against fixture asserting exact aggregate numbers.

**TASK-7.2.4 Implement Flutter attendance check-in widget (player)**
- Description: On Event detail screen, a status selector (present/late/excused) calling TASK-7.2.2 endpoint.
- Dependencies: TASK-4.4.3, TASK-7.2.2 (API contract)
- Acceptance Criteria: Selecting a status submits immediately and reflects confirmed state in UI.
- Testing: Widget test for selection-to-submission flow (mocked repository).

**TASK-7.2.5 Implement Flutter coach attendance analytics view**
- Description: Per-event roster attendance table + per-player trend summary screen.
- Dependencies: TASK-7.2.3 (API contract), TASK-3.3.4
- Acceptance Criteria: Table renders all roster members with correct status; trend screen shows correct percentages from mocked API.
- Testing: Widget test for table and trend rendering against fixture data.

### STORY-7.3 Injury Tracking

**TASK-7.3.1 Migration: create `injuries` table + RLS**
- Description: Per Section 5.5; player read-only own rows, coach read/write team rows.
- Dependencies: TASK-3.1.1
- Acceptance Criteria: Table created; RLS matrix matches spec.
- Testing: Integration test for read/write matrix.

**TASK-7.3.2 Implement `GET/POST /players/:id/injuries` and `PATCH /injuries/:id`**
- Description: Coach logs/updates injuries; also updates corresponding `players.injury_status` field consistently (transactional update).
- Dependencies: TASK-7.3.1, TASK-3.2.1
- Acceptance Criteria: Logging a new "major" injury updates `players.injury_status` to `major` in the same transaction; partial failure rolls back both.
- Testing: Integration test asserting atomic update across both tables, including forced-failure rollback test.

**TASK-7.3.3 Implement Flutter injury timeline UI (player + coach views)**
- Description: Read-only timeline for player; coach log/edit form with recovery date tracking.
- Dependencies: TASK-7.3.2 (API contract)
- Acceptance Criteria: Player sees chronological read-only list; coach can add/edit entries and see status reflected on roster.
- Testing: Widget test for timeline rendering and coach edit form submission (mocked repository).

### STORY-7.4 File Sharing

**TASK-7.4.1 Migration: create `team_files` table + RLS**
- Description: Per Section 5.5; team-scoped read, coach-only write/delete.
- Dependencies: TASK-3.1.1
- Acceptance Criteria: Table created with RLS matrix matching spec.
- Testing: Integration test for read/write/delete matrix.

**TASK-7.4.2 Implement `POST /files/upload-url`, `GET /files`, `GET /files/:id/download-url`, `DELETE /files/:id`**
- Description: Coach-only upload-URL issuance and delete; team-scoped list/download for all roles.
- Dependencies: TASK-7.4.1, TASK-1.3.3
- Acceptance Criteria: Upload URL scoped to correct storage path; download URL time-limited; player attempting upload/delete gets `403`.
- Testing: Integration test for full upload-list-download-delete lifecycle and RBAC boundary.

**TASK-7.4.3 Implement Flutter file browser/upload/download screen**
- Description: List team files by type (document/video/image) with icons; coach upload button; tap-to-download/open.
- Dependencies: TASK-7.4.2 (API contract)
- Acceptance Criteria: Coach can upload a file and see it appear in the list; player can view/download but has no upload/delete controls.
- Testing: Widget test for role-conditional controls and list rendering (mocked repository).

---

## EPIC-8: Hardening, Testing & Deployment

### STORY-8.1 Backend Test Coverage Completion

**TASK-8.1.1 Achieve unit test coverage for all `shared/utils` functions**
- Description: Audit and fill gaps so `statsCalculator.ts` and any other pure utils reach 100% branch coverage.
- Dependencies: All EPIC-5 tasks
- Acceptance Criteria: Coverage report shows 100% branches for `shared/utils/`.
- Testing: Coverage report generated via `npm run test -- --coverage`, checked into CI artifact.

**TASK-8.1.2 Integration test suite for RBAC rejection cases across all modules**
- Description: Systematic pass ensuring every coach-only endpoint has a corresponding player-rejection test (`403`) and vice versa where applicable.
- Dependencies: All EPIC-2 through EPIC-7 backend tasks
- Acceptance Criteria: Checklist of all protected endpoints each has at least one negative-access test; checklist committed as `tests/rbac-coverage-checklist.md`.
- Testing: CI run confirms all listed tests pass.

**TASK-8.1.3 RLS direct-bypass verification suite**
- Description: Script using anon/authenticated Supabase clients directly (bypassing Express) to confirm RLS policies hold for every table.
- Dependencies: All migration tasks across EPIC-2 through EPIC-7
- Acceptance Criteria: Script run produces a pass/fail report per table; all tables pass.
- Testing: `tests/integration/rls-verification.spec.ts` executed in CI against test DB.

### STORY-8.2 Flutter Test Coverage Completion

**TASK-8.2.1 Widget test audit — loading/success/error/empty states per screen**
- Description: Ensure every screen built in EPIC-2 through EPIC-7 has tests for all four states.
- Dependencies: All Flutter feature tasks
- Acceptance Criteria: Checklist `test/widget-coverage-checklist.md` shows all screens covered for all four states.
- Testing: `flutter test` run confirms all listed tests pass.

**TASK-8.2.2 Critical-flow integration tests**
- Description: Implement `integration_test` flows: signup→bootstrap→dashboard; coach creates match→enters stats→player sees updated season average; coach sends notification→player receives it (FCM mocked at boundary).
- Dependencies: TASK-8.2.1, relevant feature tasks
- Acceptance Criteria: All three flows pass end-to-end in CI against a test backend/Supabase instance.
- Testing: CI job `flutter test integration_test/` green.

### STORY-8.3 Performance & Security Review

**TASK-8.3.1 Backend load/performance pass on heavy endpoints**
- Description: Profile `GET /teams/:id/analytics`, `GET /leaderboards`, `GET /players/:id/stats/season` under realistic data volume (~20 players, ~30 matches/season); add indexes/query adjustments if needed.
- Dependencies: All EPIC-5 backend tasks
- Acceptance Criteria: All three endpoints respond under 300ms at target data volume in local benchmark.
- Testing: Benchmark script output committed as `tests/perf/benchmark-report.md`.

**TASK-8.3.2 Security review checklist execution**
- Description: Verify service-role key never reaches client bundle, all signed URLs are time-limited, all zod schemas reject unexpected fields (`strict()`), dependency vulnerability scan (`npm audit`, `flutter pub outdated`).
- Dependencies: All prior EPICs
- Acceptance Criteria: Checklist `docs/security-review.md` fully checked off; zero high/critical vulnerabilities unresolved.
- Testing: `npm audit --audit-level=high` passes; manual code grep confirms no service-role key in `mobile/`.

### STORY-8.4 Deployment Pipeline

**TASK-8.4.1 Configure staging Supabase project + migration sync**
- Description: Provision staging project, apply all migrations via `supabase db push`, verify Storage buckets/policies mirrored from dev.
- Dependencies: All migration tasks
- Acceptance Criteria: Staging schema diff against dev is empty.
- Testing: `supabase db diff` between dev and staging shows no pending changes.

**TASK-8.4.2 Backend CI/CD: build → integration test → deploy to staging**
- Description: Extend `backend-ci.yml` with Docker build, ephemeral Postgres integration test run, auto-deploy to staging host on merge to `main`.
- Dependencies: TASK-1.1.5, TASK-8.1.2
- Acceptance Criteria: Merge to `main` triggers full pipeline ending in a live staging deployment passing `GET /health`.
- Testing: Pipeline run log confirms each stage green; staging health check confirmed post-deploy.

**TASK-8.4.3 Backend production deployment with manual approval gate**
- Description: Add production deploy job requiring manual approval, pointing at production Supabase project + secrets.
- Dependencies: TASK-8.4.2
- Acceptance Criteria: Production deploy only proceeds after explicit approval step; successful deploy confirmed via health check.
- Testing: Manual dry-run of approval gate in a non-production-impacting test.

**TASK-8.4.4 Mobile CI/CD: analyze/test → signed release build → store track upload**
- Description: Extend `mobile-ci.yml` with Fastlane-driven signed Android AAB / iOS IPA build on tagged release, upload to Play Console internal track / TestFlight.
- Dependencies: TASK-1.2.5, TASK-8.2.2
- Acceptance Criteria: Tagging a release version triggers a signed build that successfully uploads to both store tracks.
- Testing: Pipeline run log confirms signing and upload steps succeed.

**TASK-8.4.5 Monitoring setup: Sentry (backend + Flutter) and uptime check**
- Description: Wire Sentry SDKs into both codebases; configure uptime monitor hitting `GET /health` on staging and production.
- Dependencies: TASK-8.4.3, TASK-8.4.4
- Acceptance Criteria: A deliberately thrown test error in each app appears in Sentry dashboard; uptime monitor shows green status.
- Testing: Manual verification of test error capture in Sentry for both backend and Flutter.

**TASK-8.4.6 Rollback drill**
- Description: Execute and document one full rollback drill: redeploy previous Docker image tag on backend, confirm a paired down-migration applies cleanly on a scratch DB.
- Dependencies: TASK-8.4.3
- Acceptance Criteria: Rollback drill documented in `docs/rollback-drill.md` with timestamps and confirmation of restored health-check status.
- Testing: Manual drill execution, health check green post-rollback.

---

## Dependency Summary (Epic Level)

```
EPIC-1 (Foundation)
  └──> EPIC-2 (Auth & RBAC)
         └──> EPIC-3 (Profiles & Roster)
                ├──> EPIC-4 (Scheduling Core)
                │       ├──> EPIC-5 (Statistics & Analytics)
                │       ├──> EPIC-6 (Notifications)
                │       └──> EPIC-7 / STORY-7.2 (Attendance)
                ├──> EPIC-7 / STORY-7.1 (Formations)
                ├──> EPIC-7 / STORY-7.3 (Injury Tracking)
                └──> EPIC-7 / STORY-7.4 (File Sharing)
  EPIC-5 + EPIC-6 + EPIC-7 ──> EPIC-8 (Hardening & Deployment)
```

**Parallelization note:** Once EPIC-4 (Scheduling Core) is merged, EPIC-5, EPIC-6, and the four sub-stories of EPIC-7 can be assigned to independent agents simultaneously — they share no inter-dependencies with each other, only upstream dependencies on EPIC-3/EPIC-4.

**Total task count:** 8 Epics · 27 Stories · 113 Tasks.
