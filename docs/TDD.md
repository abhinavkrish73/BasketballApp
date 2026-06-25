College Basketball Team Management App — Implementation-Ready Technical Design Document
Table of Contents

0. Document Purpose
This document converts the PRD into a build-ready specification for AI coding agents (Speckit / Antigravity / Claude Code style agents). It assumes:
•Frontend: Flutter (Dart)
•Backend: Node.js + Express
•Database: PostgreSQL via Supabase
•Auth: Supabase Auth (JWT)
•Push: Firebase Cloud Messaging (FCM)
•Hosting: Backend on a container platform (Render/Fly.io/Railway), DB/Auth on Supabase, Mobile via Flutter build pipelines
Every phase below has Goals, Deliverables, Dependencies, and Estimated AI Development Effort (in agent-hours, assuming a competent coding agent with human review checkpoints, not wall-clock days).

1. System Architecture
1.1 High-Level Component Diagram (textual)
Client (Flutter App: iOS/Android) -> calls REST API (HTTPS, JSON) -> Node.js/Express Backend -> Backend validates Supabase JWT on every request via middleware -> Backend reads/writes PostgreSQL via Supabase (using pg or Supabase service-role client) -> Backend triggers Supabase Storage for file/image uploads (profile photos, training docs/videos) -> Backend triggers FCM Admin SDK for push notifications -> Supabase Realtime (optional, Phase 5+) pushes live score/notification updates to Flutter via websockets
Flutter App also talks DIRECTLY to: -> Supabase Auth (sign up/sign in/token refresh) — reduces backend load for auth flows -> Supabase Storage (signed URL upload for profile photos) — backend issues signed URL, app uploads directly
1.2 Why this split
•Supabase Auth handles password hashing, JWT issuance/refresh, email verification — do not reimplement.
•Express backend owns all BUSINESS LOGIC and AUTHORIZATION (RBAC), not just CRUD passthrough. This keeps the system audit-able and lets you add validation/analytics logic agents can extend safely.
•Postgres RLS (Row Level Security) is configured as a SECOND layer of defense in case the backend is bypassed (e.g., direct Supabase client calls from Flutter for storage), not the primary authorization mechanism.
1.3 Core Architectural Layers (Backend)
1.Routes layer — Express routers, one file per resource.
2.Controller layer — request/response shaping, input validation (zod/joi).
3.Service layer — business logic (e.g., “compute season averages”, “assign jersey number uniqueness check”).
4.Data access layer (repositories) — all SQL/Supabase queries isolated here.
5.Middleware layer — authenticate (verify JWT), authorize(role) (RBAC), errorHandler, requestLogger.
6.Integration layer — FCM client wrapper, Supabase Storage client wrapper.
1.4 Core Architectural Layers (Flutter)
1.Presentation — screens + widgets, organized by feature.
2.State management — Riverpod (recommended for AI-agent codegen predictability) or Bloc.
3.Domain — models, use-cases (pure Dart, no Flutter imports).
4.Data — repositories implementing domain interfaces, API client, local cache (Hive/SharedPreferences for session).
5.Core — theming, routing (go_router), error handling, constants, network client (Dio with interceptors for JWT attach + refresh).

2. Development Roadmap (Phases Overview)
Phase	Name	Core Outcome
0	Foundation & Infra	Supabase project, repo scaffolds, CI/CD skeleton
1	Auth & RBAC	Signup/login, role-based routing, JWT middleware
2	Profiles & Roster	Player profile CRUD, coach roster management
3	Scheduling Core	Calendar, practices, matches, tournaments
4	Statistics & Analytics	Match stats entry, season averages, team analytics, leaderboards
5	Notifications	FCM integration, notification center
6	Advanced Features	Tactics board, attendance, injury tracking, file sharing
7	Hardening & Release	Testing, performance, deployment, store submission
Each phase is detailed in Section 3 with Goals/Deliverables/Dependencies/Effort.

3. Sprint Plan (2-week sprints mapped to phases)
AI-agent effort is expressed in agent-hours: continuous agent working time assuming clear specs and one reviewer checkpoint per deliverable. A “sprint” here is a planning container, not a time-boxed human sprint — agents can compress phases if run in parallel across independent modules.
Phase 0 — Foundation & Infrastructure (Sprint 1)
Goals - Stand up Supabase project (Auth + Postgres + Storage). - Scaffold backend repo (Express, TypeScript recommended) and Flutter repo. - Configure environment variable management (.env + secrets in CI). - Set up CI/CD skeleton (lint, test, build).
Deliverables - backend/ repo scaffold (see Section 7). - mobile/ repo scaffold (see Section 8). - Supabase project with empty schema, Auth enabled (email/password). - .env.example files for both repos. - GitHub Actions workflows: backend-ci.yml, mobile-ci.yml. - Postman/Thunder Client collection skeleton or OpenAPI stub.
Dependencies: None (first phase).
Estimated AI Development Effort: 6–10 agent-hours.

Phase 1 — Authentication & RBAC (Sprint 2)
Goals - Implement signup/login/logout/token refresh using Supabase Auth. - Implement role assignment (Player/Coach) at signup. - Implement backend JWT verification middleware and RBAC guard middleware. - Implement Flutter auth screens + secure token storage + auto-redirect by role.
Deliverables - DB: profiles table extending auth.users with role enum. - Backend: authenticate middleware (verifies Supabase JWT via JWKS or Supabase admin verify), authorize(...roles) middleware. - Backend: /api/v1/auth/me, /api/v1/auth/role endpoints (Supabase handles raw login/signup, backend handles profile bootstrap). - Flutter: Login screen, Signup screen (role picker), splash/auto-login, Dio JWT interceptor, go_router role-based redirect guards. - RLS policies on profiles table.
Dependencies: Phase 0 complete.
Estimated AI Development Effort: 10–14 agent-hours.

Phase 2 — Profiles & Roster Management (Sprint 3)
Goals - Full player profile data model + CRUD. - Coach roster management (view/edit/remove players). - Profile photo upload via Supabase Storage signed URLs.
Deliverables - DB: players table (see Section 6). - Backend: /api/v1/players CRUD endpoints, jersey-number uniqueness validation per team, /api/v1/players/:id/photo signed-upload-url endpoint. - Flutter: Player profile screen (self-edit for players), Coach roster list/detail/edit screens, image picker + upload flow. - RLS: players can read/update only their own row; coaches can read/update all players on their team.
Dependencies: Phase 1 (auth/roles).
Estimated AI Development Effort: 12–16 agent-hours.

Phase 3 — Scheduling Core: Calendar, Practices, Matches, Tournaments (Sprint 4–5)
Goals - Unified calendar/event model covering practices, matches, tournaments, meetings. - Coach create/edit/delete events; players read-only view filtered to their team. - Match creation with opponent/date/location/type; tournament creation with nested schedule.
Deliverables - DB: events table (polymorphic via event_type), tournaments table, tournament_matches join, matches table. - Backend: /api/v1/events, /api/v1/matches, /api/v1/tournaments CRUD + filtering by date range/team. - Flutter: Calendar screen (table_calendar or syncfusion_flutter_calendar), event detail screens, coach create/edit forms, match creation form, tournament management screens. - RLS: team-scoped read access; coach-only write access.
Dependencies: Phase 2 (players/teams must exist to scope events).
Estimated AI Development Effort: 20–26 agent-hours.

Phase 4 — Statistics & Analytics (Sprint 6–7)
Goals - Per-match player statistics entry (points, assists, rebounds, steals, blocks, turnovers, FG%, 3P%, FT%). - Season averages computation, performance trend charts, team analytics (avg PPG, shooting efficiency), leaderboards.
Deliverables - DB: match_stats table (one row per player per match), materialized/derived views or backend-computed aggregates for season averages and team analytics. - Backend: /api/v1/matches/:id/stats (bulk upsert for coach post-match entry), /api/v1/players/:id/stats/season, /api/v1/teams/:id/analytics, /api/v1/leaderboards. - Flutter: Coach post-match stat entry form (per-player grid), player stats dashboard with fl_chart line/bar charts for trends, team analytics dashboard, leaderboard screen. - Service layer: pure functions for FG%/3P%/FT% calc, season average aggregation, trend slope calculation.
Dependencies: Phase 3 (matches must exist before stats can attach to them).
Estimated AI Development Effort: 22–28 agent-hours.

Phase 5 — Notification System (Sprint 8)
Goals - Coach-triggered push notifications (schedule updates, announcements). - Notification history/center in-app.
Deliverables - DB: device_tokens table, notifications table (audit log). - Backend: FCM Admin SDK wrapper service, /api/v1/notifications (coach send + list), token registration endpoint /api/v1/devices/register. - Flutter: FCM integration (firebase_messaging package), foreground/background handler, notification center screen, badge/unread state. - Background job (or synchronous-on-write) trigger: new event/match created -> auto-notify team roster (configurable).
Dependencies: Phase 3 (events to notify about), Phase 1 (device-user association).
Estimated AI Development Effort: 12–16 agent-hours.

Phase 6 — Advanced Features (Sprint 9–10)
Goals - Formation/tactics board (visual court diagram editor). - Attendance tracking with trend analysis. - Injury status + recovery timeline tracking. - File sharing (training plans, docs, videos).
Deliverables - DB: formations (JSON-based court layout), attendance table, injuries table, team_files table. - Backend: /api/v1/formations CRUD, /api/v1/events/:id/attendance (player check-in, coach view), /api/v1/players/:id/injuries, /api/v1/files (Supabase Storage signed URLs for upload/download). - Flutter: Custom canvas-based formation editor (CustomPainter + draggable player tokens), attendance check-in widget + coach attendance analytics view, injury timeline UI, file browser/upload/download screen.
Dependencies: Phase 2 (players), Phase 3 (events for attendance).
Estimated AI Development Effort: 24–30 agent-hours.

Phase 7 — Hardening, Testing & Deployment (Sprint 11–12)
Goals - Full test coverage pass, performance pass, security review, deployment pipelines, store submission prep.
Deliverables - See Section 14 (Testing Strategy) and Section 15 (Deployment Strategy) executed in full. - Production Supabase project (separate from dev/staging), backend deployed to container host with autoscaling/health checks, Flutter release builds (Android AAB, iOS IPA) with signing configured. - Monitoring: Sentry (or similar) wired into backend + Flutter.
Dependencies: All prior phases functionally complete.
Estimated AI Development Effort: 16–22 agent-hours.

Total estimated AI development effort across all phases: ~122–162 agent-hours.

4. Feature Dependency Graph
Phase 0 (Infra)
   └──> Phase 1 (Auth & RBAC)
          └──> Phase 2 (Profiles & Roster)
                 ├──> Phase 3 (Calendar / Practices / Matches / Tournaments)
                 │       ├──> Phase 4 (Statistics & Analytics)   [needs Matches]
                 │       ├──> Phase 5 (Notifications)            [needs Events]
                 │       └──> Phase 6a (Attendance)               [needs Events]
                 ├──> Phase 6b (Injury Tracking)                  [needs Players]
                 ├──> Phase 6c (Formation/Tactics Board)          [needs Players + Teams]
                 └──> Phase 6d (File Sharing)                     [needs Teams]
   Phase 4 + 5 + 6 ──> Phase 7 (Hardening & Deployment)
Critical path: Infra → Auth → Profiles/Roster → Calendar/Matches → Statistics → Hardening. Notifications, Attendance, Injury Tracking, Formation Board, and File Sharing can be built in parallel by separate agents once Phase 2/3 land, since they depend only on Players/Teams/Events, not on each other.

5. Database Schema (PostgreSQL / Supabase)
All tables use uuid primary keys (gen_random_uuid()), created_at/updated_at timestamps (timestamptz default now()), and reference auth.users(id) for identity linkage where applicable.
5.1 Core Identity & Team Tables
-- Enum types
create type user_role as enum ('player', 'coach');
create type player_position as enum ('PG', 'SG', 'SF', 'PF', 'C');
create type injury_status as enum ('healthy', 'minor', 'major', 'recovering');
create type event_type as enum ('practice', 'match', 'tournament', 'meeting');
create type match_type as enum ('league', 'friendly', 'tournament', 'scrimmage');

create table teams (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  coach_id uuid references auth.users(id) not null,
  created_at timestamptz default now()
);

create table profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  full_name text not null,
  role user_role not null,
  team_id uuid references teams(id),
  avatar_url text,
  phone text,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table players (
  id uuid primary key references profiles(id) on delete cascade,
  team_id uuid references teams(id) not null,
  jersey_number int not null,
  position player_position not null,
  height_cm numeric(5,1),
  weight_kg numeric(5,1),
  academic_year text,
  injury_status injury_status default 'healthy',
  unique (team_id, jersey_number)
);
5.2 Scheduling Tables
create table events (
  id uuid primary key default gen_random_uuid(),
  team_id uuid references teams(id) not null,
  event_type event_type not null,
  title text not null,
  description text,
  location text,
  focus_area text,             -- used for practices
  starts_at timestamptz not null,
  ends_at timestamptz,
  created_by uuid references auth.users(id) not null,
  created_at timestamptz default now()
);

create table tournaments (
  id uuid primary key default gen_random_uuid(),
  team_id uuid references teams(id) not null,
  name text not null,
  start_date date not null,
  end_date date,
  location text,
  created_at timestamptz default now()
);

create table matches (
  id uuid primary key default gen_random_uuid(),
  team_id uuid references teams(id) not null,
  event_id uuid references events(id),
  tournament_id uuid references tournaments(id),
  opponent_name text not null,
  match_type match_type not null,
  match_date timestamptz not null,
  location text,
  team_score int,
  opponent_score int,
  status text default 'scheduled',  -- scheduled | completed | cancelled
  created_at timestamptz default now()
);
5.3 Statistics Tables
create table match_stats (
  id uuid primary key default gen_random_uuid(),
  match_id uuid references matches(id) on delete cascade not null,
  player_id uuid references players(id) on delete cascade not null,
  points int default 0,
  assists int default 0,
  rebounds int default 0,
  steals int default 0,
  blocks int default 0,
  turnovers int default 0,
  fg_made int default 0,
  fg_attempted int default 0,
  three_made int default 0,
  three_attempted int default 0,
  ft_made int default 0,
  ft_attempted int default 0,
  unique (match_id, player_id)
);
5.4 Notifications
create table device_tokens (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id) not null,
  fcm_token text not null unique,
  platform text,
  created_at timestamptz default now()
);

create table notifications (
  id uuid primary key default gen_random_uuid(),
  team_id uuid references teams(id) not null,
  sender_id uuid references auth.users(id) not null,
  title text not null,
  body text not null,
  data jsonb,
  created_at timestamptz default now()
);
5.5 Advanced Feature Tables
create table formations (
  id uuid primary key default gen_random_uuid(),
  team_id uuid references teams(id) not null,
  name text not null,
  layout jsonb not null,   -- array of {player_id, x, y, role_label}
  created_by uuid references auth.users(id),
  created_at timestamptz default now()
);

create table attendance (
  id uuid primary key default gen_random_uuid(),
  event_id uuid references events(id) on delete cascade not null,
  player_id uuid references players(id) on delete cascade not null,
  status text not null default 'present',  -- present | absent | late | excused
  marked_at timestamptz default now(),
  unique (event_id, player_id)
);

create table injuries (
  id uuid primary key default gen_random_uuid(),
  player_id uuid references players(id) on delete cascade not null,
  description text not null,
  status injury_status not null default 'minor',
  reported_at date not null default current_date,
  expected_recovery_date date,
  recovered_at date,
  created_by uuid references auth.users(id)
);

create table team_files (
  id uuid primary key default gen_random_uuid(),
  team_id uuid references teams(id) not null,
  uploaded_by uuid references auth.users(id) not null,
  file_name text not null,
  file_path text not null,   -- Supabase storage path
  file_type text,            -- document | video | image
  created_at timestamptz default now()
);
5.6 Indexes (minimum set)
create index idx_players_team on players(team_id);
create index idx_events_team_starts on events(team_id, starts_at);
create index idx_matches_team_date on matches(team_id, match_date);
create index idx_match_stats_player on match_stats(player_id);
create index idx_notifications_team on notifications(team_id, created_at);
create index idx_attendance_event on attendance(event_id);

6. API Specification (REST, JSON, /api/v1 base path)
All endpoints require Authorization: Bearer <supabase_jwt> unless noted. Standard response envelope: { "data": ..., "error": null } or { "data": null, "error": { "code": ..., "message": ... } }.
Method	Path	Role	Description
GET	/auth/me	any	Fetch current profile + role
POST	/auth/bootstrap	any	Create profile row post Supabase signup (role, team)
GET	/players	coach	List team roster
GET	/players/:id	self/coach	Player detail
PATCH	/players/:id	self(limited)/coach	Update player fields
DELETE	/players/:id	coach	Remove player from roster
POST	/players/:id/photo-url	self/coach	Get signed upload URL for avatar
GET	/events	player/coach	List events (date range, type filter)
POST	/events	coach	Create event (practice/meeting)
PATCH	/events/:id	coach	Update event
DELETE	/events/:id	coach	Delete event
GET	/matches	player/coach	List matches
POST	/matches	coach	Create match
PATCH	/matches/:id	coach	Update match (score, status)
POST	/matches/:id/stats	coach	Bulk upsert per-player match stats
GET	/matches/:id/stats	player/coach	Get stats for a match
GET	/players/:id/stats/season	self/coach	Season averages + trend series
GET	/teams/:id/analytics	coach	Team-level analytics
GET	/leaderboards	player/coach	Top performers by category
GET	/tournaments	player/coach	List tournaments
POST	/tournaments	coach	Create tournament
PATCH	/tournaments/:id	coach	Update tournament
POST	/devices/register	any	Register FCM token
POST	/notifications	coach	Send notification to team
GET	/notifications	any	List own notification history
GET	/formations	coach	List saved formations
POST	/formations	coach	Create/save formation
PATCH	/formations/:id	coach	Update formation
POST	/events/:id/attendance	player	Self check-in
GET	/events/:id/attendance	coach	View attendance for event
GET	/players/:id/attendance/summary	self/coach	Attendance trend
GET	/players/:id/injuries	self/coach	Injury history
POST	/players/:id/injuries	coach	Log new injury
PATCH	/injuries/:id	coach	Update injury/recovery
GET	/files	player/coach	List team files
POST	/files/upload-url	coach	Get signed upload URL
GET	/files/:id/download-url	player/coach	Get signed download URL
DELETE	/files/:id	coach	Delete file
Validation: every POST/PATCH body validated with zod schemas defined alongside each route module; invalid payloads return 400 with field-level error map.
Pagination: list endpoints accept ?page=&limit= (default limit=20, max 100), respond with { data: [...], meta: { page, limit, total } }.

7. Backend Folder Structure (Node.js + Express, TypeScript)
backend/
├── src/
│   ├── config/
│   │   ├── env.ts
│   │   ├── supabase.ts          # service-role + anon clients
│   │   └── firebase.ts          # FCM admin init
│   ├── middleware/
│   │   ├── authenticate.ts
│   │   ├── authorize.ts
│   │   ├── validate.ts          # zod wrapper
│   │   └── errorHandler.ts
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.routes.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   └── auth.schema.ts
│   │   ├── players/
│   │   │   ├── players.routes.ts
│   │   │   ├── players.controller.ts
│   │   │   ├── players.service.ts
│   │   │   ├── players.repository.ts
│   │   │   └── players.schema.ts
│   │   ├── events/        (same pattern)
│   │   ├── matches/       (same pattern)
│   │   ├── stats/         (same pattern)
│   │   ├── tournaments/   (same pattern)
│   │   ├── notifications/ (same pattern)
│   │   ├── formations/    (same pattern)
│   │   ├── attendance/    (same pattern)
│   │   ├── injuries/      (same pattern)
│   │   └── files/         (same pattern)
│   ├── shared/
│   │   ├── types/
│   │   ├── utils/
│   │   │   └── statsCalculator.ts   # FG%/3P%/FT%, averages, trends
│   │   └── constants/
│   ├── app.ts               # express app assembly
│   └── server.ts            # entrypoint
├── tests/
│   ├── unit/
│   └── integration/
├── .env.example
├── package.json
├── tsconfig.json
└── Dockerfile
Rule for agents: every module follows routes -> controller -> service -> repository. No SQL inside controllers. No business logic inside repositories.

8. Flutter Folder Structure
mobile/
├── lib/
│   ├── core/
│   │   ├── network/
│   │   │   ├── dio_client.dart
│   │   │   └── api_endpoints.dart
│   │   ├── router/
│   │   │   └── app_router.dart       # go_router + role guards
│   │   ├── theme/
│   │   ├── errors/
│   │   └── constants/
│   ├── features/
│   │   ├── auth/
│   │   │   ├── data/ (repository_impl, models)
│   │   │   ├── domain/ (entities, repository interface, use_cases)
│   │   │   └── presentation/ (screens, widgets, providers)
│   │   ├── roster/        (same pattern)
│   │   ├── calendar/      (same pattern)
│   │   ├── matches/       (same pattern)
│   │   ├── stats/         (same pattern)
│   │   ├── notifications/ (same pattern)
│   │   ├── formations/    (same pattern)
│   │   ├── attendance/    (same pattern)
│   │   ├── injuries/      (same pattern)
│   │   └── files/         (same pattern)
│   ├── shared_widgets/
│   └── main.dart
├── test/
│   ├── unit/
│   └── widget/
├── pubspec.yaml
└── analysis_options.yaml
State management: Riverpod providers per feature (xProvider, xNotifier), kept inside presentation/providers/. Rule for agents: domain layer must never import package:flutter or package:dio — keeps business logic testable and portable.

9. Supabase Schema & Configuration
•Auth: Email/password provider enabled. Email confirmation optional for MVP (can enable later without code changes).
•Storage buckets:
–avatars (public-read, authenticated-write, path pattern avatars/{user_id}/{filename})
–team-files (private, signed-URL access only, path pattern team-files/{team_id}/{filename})
•Database: all tables from Section 5 created via Supabase SQL editor or migration files (supabase/migrations/*.sql) — use Supabase CLI (supabase migration new, supabase db push) so schema is version-controlled.
•Realtime (optional, Phase 5+): enable on notifications and matches tables for live score/notification updates.
•Edge Functions: not required for MVP; all logic lives in the Express backend to keep one source of truth for business rules.

10. Authentication Design
1.Flutter app calls supabase.auth.signUp() / signInWithPassword() directly using the Supabase Flutter SDK.
2.On first successful signup, Flutter calls backend POST /auth/bootstrap with { full_name, role, team_id_or_new_team_name } — backend creates the profiles row (and teams row if coach is creating a new team) using the service-role Supabase client (bypasses RLS safely, server-side only).
3.Every subsequent API call: Flutter attaches Authorization: Bearer <access_token> (from Supabase session) via a Dio interceptor.
4.Backend authenticate middleware verifies the JWT against Supabase’s JWKS endpoint (or supabase.auth.getUser(token)), attaches req.user = { id, role } (role fetched from profiles table, cached briefly).
5.Token refresh handled entirely client-side by the Supabase Flutter SDK (auto-refresh); Dio interceptor retries once on 401 after triggering a refresh.
6.Service-role key never ships to the client — lives only in backend environment variables.

11. RBAC Design
•Two roles: player, coach. Stored in profiles.role, immutable after bootstrap (changing roles is an admin-only future feature, out of scope for MVP).
•Backend authorize('coach') / authorize('player', 'coach') middleware checks req.user.role set by authenticate.
•Resource-level rules (enforced in service layer, not just route-level):
–Players can only read/update their own players row and their own match_stats/attendance/injuries (read-only for stats/injuries).
–Coaches can read/write all resources scoped to team_id === req.user.team_id.
•Postgres RLS mirrors these rules as defense-in-depth:
alter table players enable row level security;

create policy players_self_read on players
  for select using (id = auth.uid() or
    team_id = (select team_id from profiles where id = auth.uid()));

create policy players_coach_write on players
  for update using (
    team_id = (select team_id from profiles where id = auth.uid())
    and (select role from profiles where id = auth.uid()) = 'coach'
  );
Apply the same pattern (team-scoped read, coach-only write) to events, matches, match_stats, tournaments, formations, attendance, injuries, team_files, notifications.

12. Notification Architecture
1.On login/app start, Flutter registers/refreshes its FCM token via POST /devices/register.
2.Coach sends a notification (manual: “Practice moved to 6pm”; or automatic: triggered server-side when an event/match is created or updated).
3.Backend notifications.service.ts:
–Inserts an audit row into notifications.
–Fetches all device_tokens for team_id members.
–Calls Firebase Admin SDK sendEachForMulticast() with title/body/data payload.
–Prunes invalid/expired tokens returned in the FCM response.
4.Flutter firebase_messaging handles foreground (in-app banner via local state), background (system tray), and terminated (data payload triggers deep link on tap into the relevant Event/Match screen).
5.Notification center screen reads GET /notifications (paginated) for history.
Auto-trigger hooks (Phase 5 extension): event creation, match score update, injury status change — each calls the same notifications.service.ts function internally, no duplicate logic.

13. Analytics Architecture
•Per-player season stats: backend service statsCalculator.ts aggregates match_stats rows for a player across all completed matches in the season window: sums points/assists/rebounds/etc., computes shooting percentages (fg_made/fg_attempted), computes trend (simple moving average over last N games) for chart rendering.
•Team analytics: aggregates across all players’ match_stats per match to get team PPG, team shooting efficiency, win/loss record from matches.status/scores.
•Leaderboards: ORDER BY aggregated stat columns per category (points, assists, rebounds, steals, blocks), LIMIT 10, computed via a single parameterized SQL query reused across categories.
•Caching consideration (Phase 7+): if roster sizes/match counts grow, move heavy aggregations to a nightly materialized view refresh; not needed for MVP team sizes (~15–20 players).
•Flutter rendering: fl_chart LineChart for trends, BarChart for comparisons, plain ListView ranked tiles for leaderboards.

14. Testing Strategy
Backend
•Unit tests (Jest/Vitest): all service/ and shared/utils/ functions (especially statsCalculator.ts) — pure functions, 100% branch coverage target.
•Integration tests: spin up a test Supabase/Postgres schema (or local Postgres via Docker), test full route → DB round trips per module, including RLS-bypass-via-service-role correctness and RBAC rejection cases (403s).
•Contract tests: validate every endpoint response against its documented schema (can codegen from zod schemas).
Flutter
•Unit tests: domain use-cases and statsCalculator-equivalent client-side formatting logic.
•Widget tests: each screen renders correctly in loading/success/error/empty states (use mocked repositories via Riverpod overrides).
•Integration tests (integration_test package): critical user flows — signup→bootstrap→dashboard, coach creates match→enters stats→player sees updated season average, coach sends notification→player receives it (can be mocked at the FCM boundary in CI).
Cross-cutting
•Manual QA checklist per phase before merging to main: RBAC boundary checks (player cannot hit coach-only endpoints), RLS verification via direct Supabase client calls bypassing backend.
•CI gates: lint + unit tests required on every PR; integration tests run on merge to main.

15. Deployment Strategy
Environments
•dev — local Supabase (via Supabase CLI supabase start) + local Express + Flutter dev build.
•staging — dedicated Supabase project (free/small tier), backend deployed to a staging service on Render/Fly.io/Railway, Flutter internal test track (Android) / TestFlight (iOS).
•production — separate Supabase project, backend deployed with autoscaling + health checks, Flutter production store builds.
Backend CI/CD
•GitHub Actions: on PR → lint + unit tests; on merge to main → build Docker image, run integration tests against ephemeral Postgres, deploy to staging automatically; deploy to production via manual approval gate.
•Dockerfile (multi-stage: build TypeScript → slim runtime image), health check endpoint GET /health.
Database
•Schema changes ONLY via versioned supabase/migrations/*.sql files applied through supabase db push — never manual dashboard edits in staging/production.
Mobile CI/CD
•GitHub Actions: on PR → flutter analyze + flutter test; on tagged release → build signed Android AAB and iOS IPA (Fastlane recommended for signing/upload automation), upload to Play Console internal track / App Store Connect TestFlight.
Secrets Management
•Backend: Supabase service-role key, FCM service account JSON, JWT verification config — stored as encrypted CI secrets and runtime environment variables, never committed.
•Flutter: only the Supabase anon key and project URL are embedded client-side (safe by design under RLS).
Monitoring & Observability
•Backend: structured logging (pino/winston) + Sentry for error tracking + uptime check on /health.
•Flutter: Sentry Flutter SDK for crash reporting; Firebase Analytics optional for usage metrics.
Rollback Plan
•Backend: keep last 3 Docker image tags deployable via one-click redeploy on the hosting platform.
•Database: every migration paired with a tested down-migration before merge.

16. Build Order Summary for Agents
1.Phase 0 → 1 → 2 strictly sequential (infra → identity → roster).
2.Phase 3 next (scheduling is the dependency root for stats, notifications, attendance).
3.Phases 4, 5, and the four sub-tracks of Phase 6 (attendance, injuries, formations, files) can be assigned to parallel agents once Phase 3 lands — they don’t depend on each other.
4.Phase 7 is the final integration/hardening pass and should not start until all feature branches are merged.
This document, combined with the PRD, is sufficient for AI coding agents to implement the system feature-by-feature without further architectural decisions.