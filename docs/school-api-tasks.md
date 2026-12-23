# School API — Phase & Task Breakdown (you implement, I review)

Companion to `school-api-plan.md`. That doc says *what* we build; this one says *how each phase works* and splits it into tasks you implement yourself, one at a time, with me reviewing each before you move on.

## How we work

0. **Project names are short, by choice:** `Domain`, `Application`, `Infrastructure`, `API`, `Tests` (no solution prefix). Namespaces follow the folders.
1. **One task at a time.** Each task is sized for one sitting. Don't start the next until the current one passes review.
2. **Branch per task.** `feat/p1-t3-identity-dbcontext` → push → tell me "P1-T3 done". I'll read the diff from GitHub (I have read access to your repos) and reply with:
   - **Blocking** — must fix before moving on (bugs, security holes, broken conventions)
   - **Suggestions** — worth doing, your call
   - **Passed** — move to the next task
   Pasting code in chat also works if you'd rather not push.
3. **One migration per task that changes the schema.** Never edit a migration that has already been applied; add a new one.
4. **Every task ends green.** `dotnet build` clean, and if the task has logic, at least one test. "It compiles" is not done.
5. **Ask before you're stuck for 30+ minutes.** Explain the error and what you tried; I'd rather unblock you than watch you grind.
6. **Order matters.** The first CRUD task (P2-T3) is deliberately the simplest one — it establishes the pattern every later feature copies. Do it carefully.

Size legend: **S** ≈ 30–60 min · **M** ≈ 1–3 h · **L** ≈ half day.

## Mental bridges from Angular

| .NET concept | Angular equivalent |
|---|---|
| `Program.cs` service registration | `app.config.ts` providers / injector setup |
| Middleware pipeline | `HttpInterceptor` chain, but for the server |
| Controller action | A route handler that happens to live on the server |
| DTO | The `interface` you declare for a request/response body |
| EF Core change tracking | Nothing in Angular — the `DbContext` remembers what you loaded so it can write changes back |
| `async/await` + `CancellationToken` | Same `async/await`, plus a token that aborts the work when the client disconnects |
| Options pattern (`IOptions<JwtOptions>`) | `environment.ts` config, but injected and typed |

## Repository setup (done)

- Repo: `github.com/mohammedMamdouh93/schoolAPI` (public). Solution `SchoolApi.slnx`, projects `Domain`, `Application`, `Infrastructure`, `API`, `Tests`.
- `.gitignore` from the standard `VisualStudio` template is committed; `bin/` and `obj/` are untracked. Never commit connection strings with passwords — use `dotnet user-secrets` (the repo is public).
- SQL Server locally: LocalDB (the development machine is Windows). Docker `mcr.microsoft.com/mssql/server:2022-latest` is the alternative.
- Still to do: a `README.md` with what it is, how to run, how to apply migrations — keep it updated as phases land.

---

# Phase 1 — Foundation

**How this phase works:** nothing here is school-specific. You're building the spine every later feature depends on: a solution with clear project boundaries, a database connection that actually works, and authentication. The phase proves itself with one test — you can log in as the seeded admin, get a token, and call a protected endpoint. Once that works, every later endpoint is just "same pattern, new entity."

What you'll learn: project references and dependency direction, EF Core + Identity wiring, JWT issuing/validating, policies, global error handling, Swagger.

**What I check in this phase:** dependency direction (Domain depends on nothing), no secrets in git, token validation is configured correctly (issuer/audience/lifetime/signing key), async all the way down, errors return `ProblemDetails` and never leak stack traces.

### P1-T1 — Solution scaffold (S)
- **Goal:** four projects + test project, wired in the right direction.
- **Build:** `SchoolApi.slnx` with `Domain`, `Application`, `Infrastructure`, `API`, `Tests`. References: Application → Domain; Infrastructure → Application + Domain; API → Application + Infrastructure; Tests → API. Folder layout per the plan.
- **Done when:** `dotnet build` succeeds from the solution root; `dotnet run` on the Api serves something (even a placeholder endpoint).
- **Watch out:** Domain must not reference EF Core or Identity packages beyond `Microsoft.Extensions.Identity.Stores` for the user base class — keep it dependency-light.

### P1-T2 — Pipeline basics: Swagger, health, CORS (S)
- **Goal:** a runnable API you can poke from a browser.
- **Build:** controllers enabled, Swagger/OpenAPI with a Bearer security definition, `/health` endpoint, CORS policy for your Angular origin, `appsettings.Development.json`.
- **Done when:** Swagger UI loads, `/health` returns 200, and you can click "Authorize" in Swagger.
- **Watch out:** don't enable CORS with `AllowAnyOrigin` + credentials — that's invalid and insecure; name the origin.

### P1-T3 — Identity + DbContext + first migration (M)
- **Goal:** a real database with Identity tables.
- **Build:** `ApplicationUser : IdentityUser<Guid>` (+ `FullName`, `IsActive`), `ApplicationRole : IdentityRole<Guid>`, `RefreshToken`, `SchoolDbContext : IdentityDbContext<ApplicationUser, ApplicationRole, Guid>`. Connection string via user-secrets. `dotnet ef migrations add InitialIdentity` → `database update`.
- **Done when:** the migration applies to a clean SQL Server database and the `AspNet*` tables exist.
- **Watch out:** `IdentityDbContext` has a generic arity — `IdentityDbContext<TUser, TRole, TKey>`; getting it wrong produces confusing errors. Put the DbContext in Infrastructure, not Api.

### P1-T4 — JWT login + refresh (M)
- **Goal:** `POST /api/auth/login` returns an access token + refresh token.
- **Build:** `JwtOptions` (Issuer, Audience, Key, AccessTokenMinutes), a token service, `AuthController` with login / refresh / logout / me, `AddAuthentication().AddJwtBearer()` with validation parameters, refresh-token rotation stored in the DB.
- **Done when:** valid login returns tokens; `/api/auth/me` returns 401 without a token and 200 with one; refresh issues a new pair and invalidates the old refresh token.
- **Watch out:** signing key must be ≥ 256 bits and must not be committed; validate `Issuer`, `Audience`, `Lifetime` and signing key explicitly. Don't store refresh tokens in plain text if you can hash them.

### P1-T5 — Roles, policies, current user (M)
- **Goal:** authorization scaffolding you can reuse for every endpoint.
- **Build:** roles Admin/Teacher/Student seeded on startup (Development), policies `RequireAdmin`/`RequireTeacher`/`RequireStudent`, `ICurrentUser` abstraction over `HttpContext.User` (UserId, Role, ClassId, TeacherId), a dev-only seeder that creates the first admin.
- **Done when:** an admin-only endpoint returns 403 for a student token and 200 for an admin token; `ICurrentUser` is injectable in a service and unit-testable.
- **Watch out:** `[Authorize(Roles = "Admin")]` and `[Authorize(Policy = "RequireAdmin")]` are not the same thing — pick policies and stay consistent. Seeding must be idempotent (running twice must not crash).

### P1-T6 — Errors, validation, conventions (M)
- **Goal:** every future endpoint inherits the same error and validation shape.
- **Build:** global exception handler → `ProblemDetails`; `ValidationException` and `ForbiddenException`/`NotFoundException` mapped to 400/403/404; FluentValidation registered and wired into the pipeline; `ApiController` behaviour for automatic 400s.
- **Done when:** a bad request body returns a consistent validation payload; an unhandled exception returns ProblemDetails with no stack trace; a `NotFound` from a service becomes 404, not 500.
- **Watch out:** don't double-validate (both DataAnnotations and FluentValidation on the same DTO). Keep the exception → status mapping in one place.

**Phase 1 gate:** login works end to end in Swagger, roles enforced, errors consistent. Then a short review of the whole phase before Phase 2.

---

# Phase 2 — Academic structure

**How this phase works:** this is where the school domain appears — years, terms, classes, subjects, rooms, teachers, students, and the links between them. The trick is that most of the work is *relationships and constraints*, not endpoints. You build entities + EF configuration first, then prove the model with a seed, then write CRUD. P2-T3 (subjects + rooms) is your pattern-setting task: DTO in, validator, service, controller, paged list. Every later feature is that shape again.

What you'll learn: EF Core fluent configuration (indexes, unique constraints, delete behaviour), migrations with real relationships, DTO mapping, paging/filtering, resource-based authorization.

**What I check in this phase:** no entity leaks through the API, `AsNoTracking()` on reads, no N+1 queries, unique constraints actually exist in the database (not just in C#), cascade behaviour is deliberate, list endpoints are paged.

### P2-T1 — Core entities + enums (M)
- **Goal:** the academic model in code, no database yet.
- **Build:** `AcademicYear`, `Term`, `SchoolClass`, `Subject`, `Room`, `Teacher`, `Student`, enums (`RoomType`), and a shared `Entity` base (`Id` as Guid). Navigation properties both ways where it matters.
- **Done when:** it compiles and the relationships read clearly in code.
- **Watch out:** name it `SchoolClass` — `Class` is a C# keyword and you'll fight the compiler. Don't put EF attributes on entities if you're using fluent config; pick one style.

### P2-T2 — EF configuration + migration + seed (M)
- **Goal:** the model exists in SQL Server with real constraints.
- **Build:** `IEntityTypeConfiguration<T>` classes per entity: unique indexes (Subject.Code, Room.Code, Student.StudentCode, Teacher.EmployeeNo), `DeleteBehavior.Restrict` on referenced parents, `DateOnly`/`TimeOnly` columns. Migration. A dev seeder with realistic data: 1 year, 2 terms, 2 classes, 5 subjects, 6 rooms, 4 teachers, 20 students.
- **Done when:** `database update` works from empty; seeding twice doesn't duplicate; you can query a class with its students and subjects.
- **Watch out:** `DateOnly`/`TimeOnly` map fine on SQL Server with EF Core 8+; don't hand-roll converters. Restrict deletes, or you'll get surprise cascade wipes.

### P2-T3 — Subjects + Rooms CRUD (the pattern task) (M)
- **Goal:** the reference implementation of a feature slice.
- **Build:** `SubjectDto`/`CreateSubjectRequest`/`UpdateSubjectRequest`, FluentValidation rules, `ISubjectService` + implementation, `SubjectsController` (GET paged with `search`, GET by id, POST, PUT, DELETE), same for Rooms. Mapping extensions.
- **Done when:** full CRUD works in Swagger; duplicate code returns 409; list is paged and searchable; deleting a referenced subject returns a clean error, not a 500.
- **Watch out:** return DTOs, never entities. Use `AsNoTracking()` for reads and project to DTO in the query (`Select`) rather than loading entities and mapping in memory.

### P2-T4 — Academic years, terms, classes (M)
- **Goal:** the calendar and the class groups.
- **Build:** CRUD for the three, plus the rule that only one year is `IsCurrent`. `GET /api/classes/{id}` includes homeroom teacher and student count.
- **Done when:** setting a year current un-sets the previous one, atomically.
- **Watch out:** "exactly one current year" is a business rule — enforce it in the service inside a transaction, not with a unique index.

### P2-T5 — Teachers + Students with user accounts (L)
- **Goal:** school profiles linked to logins.
- **Build:** admin creates a teacher/student → creates the Identity user, assigns the role, creates the profile, all in one transaction. CRUD + paged lists. `Student.ClassId` points at their class.
- **Done when:** creating a student yields a user who can log in; a failed profile insert rolls back the user; unique codes return 409.
- **Watch out:** wrapping two stores (Identity + your tables) in one transaction — use the same `DbContext`/connection so `BeginTransaction` covers both. Don't return password hashes or security stamps in DTOs.

### P2-T6 — Enrollment (S)
- **Goal:** students belong to classes.
- **Build:** `POST /api/classes/{id}/students` (bulk add), `DELETE /api/classes/{id}/students/{studentId}`, `GET /api/classes/{id}/students` paged.
- **Done when:** adding an already-enrolled student is a no-op or 409, your choice — document it; removing works; the roster is paged.
- **Watch out:** define what "student moves class" means now (PATCH on the student) rather than discovering it later.

### P2-T7 — Class-subject assignment (M)
- **Goal:** the hub entity from the plan.
- **Build:** `ClassSubject` (Class + Subject + Teacher + Term), unique `(ClassId, SubjectId, TermId)`, CRUD, `GET /api/class-subjects/{id}` with the full picture, list filtered by class/teacher/term.
- **Done when:** you can't assign the same subject twice to a class in a term; listing a teacher's subjects works.
- **Watch out:** this is the entity every later phase authorizes against — get the shape right now.

### P2-T8 — Timetable + conflict detection (L)
- **Goal:** rooms, teachers and classes can't be double-booked.
- **Build:** `TimetableSlot` (ClassSubject + Room + DayOfWeek + StartTime + EndTime), CRUD, and overlap validation: a new slot must not overlap an existing slot for the same **room**, the same **teacher**, or the same **class**. Endpoints for class timetable and room timetable.
- **Done when:** all three conflicts are rejected with a 409 that says *which* resource conflicts; a slot ending exactly when another starts is allowed (use `<`, not `<=`).
- **Watch out:** teacher conflict is indirect — the teacher comes via `ClassSubject`, so your overlap query needs a join. Validate inside a transaction to avoid two concurrent inserts both passing.

**Phase 2 gate:** the whole academic structure is in the database, CRUD works, constraints and conflicts are enforced. Review the full phase before Phase 3.

---

# Phase 3 — Attendance

**How this phase works:** first feature that hangs off `ClassSubject`. Attendance is modelled as a *session* (one class-subject, one date) with one record per student. That structure is what makes re-taking attendance safe: you update the session's records instead of appending duplicates. The interesting work is the bulk upsert and the authorization rule that only the assigned teacher may record it.

**What I check:** unique `(SessionId, StudentId)` in the DB, bulk write in one transaction, only the assigned teacher (or admin) can write, roster comes from enrollment (not a client-supplied list), no lazy-loading N+1 on the roster.

### P3-T1 — Attendance entities + migration (S)
- **Build:** `AttendanceSession`, `AttendanceRecord`, `AttendanceStatus` enum (Present/Absent/Late/Excused), `SessionStatus` (Open/Submitted), unique indexes, migration.
- **Done when:** migration applies; unique constraints exist.
- **Watch out:** `DateOnly` for the session date — it makes "one session per day" a clean unique index.

### P3-T2 — Create + read a session (M)
- **Build:** `POST /api/class-subjects/{cs}/attendance-sessions` creates the session and pre-populates the roster from the class's enrolled students (all Present by default or unset — your call, document it); `GET /api/attendance-sessions/{id}` returns session + records.
- **Done when:** creating a second session for the same date returns 409; the roster matches enrollment.
- **Watch out:** don't trust a client-supplied student list — derive it server-side.

### P3-T3 — Bulk upsert records + submit (M)
- **Build:** `PUT /api/attendance-sessions/{id}/records` takes a list of `{studentId, status, note}` and upserts in one transaction; `POST .../submit` locks the session; an admin/teacher can reopen.
- **Done when:** submitting the same payload twice produces the same result, not duplicates; a student not in the class is rejected; writes after submit return 409 unless reopened.
- **Watch out:** upsert by loading existing records into a dictionary and updating, or by delete+insert — both fine; "insert and ignore errors" is not.

### P3-T4 — Summaries and reports (M)
- **Build:** `GET /api/students/{id}/attendance-summary?termId=` (present/absent/late/excused counts + percentage), `GET /api/class-subjects/{cs}/attendance?from=&to=` (sessions with records, paged).
- **Done when:** a student can only see their own summary; a teacher sees their class-subjects; percentages are computed in SQL, not by loading every record.
- **Watch out:** `AsNoTracking` + `GroupBy` projections; watch for client evaluation errors — they'll tell you to fix the query.

**Phase 3 gate:** a teacher takes attendance for a real class-subject and a student can see their own summary.

---

# Phase 4 — Homework

**How this phase works:** two halves — the assignment (teacher) and the submission (student) — joined by grading. The rules that matter are state transitions: who can submit, when, once, and what happens after grading. This is the phase where sloppy authorization shows up most, so the service layer carries the checks.

**What I check:** one submission per student per homework (DB constraint + service), late detection, teacher can only touch their own class-subject's homework, students can't see other students' submissions, status transitions are explicit.

### P4-T1 — Homework entities + migration (S)
- **Build:** `Homework`, `HomeworkSubmission`, `SubmissionStatus` enum, unique `(HomeworkId, StudentId)`, migration.

### P4-T2 — Teacher homework CRUD (M)
- **Build:** create under a class-subject, list per class (paged), get/update/delete. Due date must be in the future on create; attachments as URL strings.
- **Done when:** a teacher can't create homework under another teacher's class-subject (403); deleting homework with submissions is handled deliberately (restrict or cascade — pick and document).

### P4-T3 — Student submission (M)
- **Build:** `POST /api/homeworks/{id}/submissions` with content + attachment URL; resubmission updates until graded; late flag computed from `DueAt` vs `SubmittedAt`.
- **Done when:** a student not in that class gets 403; a second submit before grading updates; after grading it's rejected.
- **Watch out:** `DateTimeOffset` in UTC everywhere; "late" is a comparison of instants, not local dates.

### P4-T4 — Grading + feedback (M)
- **Build:** `PUT /api/homeworks/{id}/submissions/{studentId}/grade` with score (0..MaxScore, validated) and feedback; status → Graded. `GET /api/homeworks/{id}/submissions` paged for the teacher.
- **Done when:** score outside range is rejected; a student sees their grade and feedback but not the class's other submissions.

### P4-T5 — Student homework list (S)
- **Build:** `GET /api/students/{id}/homeworks` — assigned homework with the student's submission status (NotSubmitted/Submitted/Late/Graded), filterable by term and status.
- **Done when:** the list is one query (no per-item lookup), paged, and correctly shows "not submitted".

**Phase 4 gate:** assign → submit → grade works end to end with the right people blocked at each step.

---

# Phase 5 — Q&A

**How this phase works:** the smallest feature, and a good place to prove you can add a slice quickly now that the pattern exists. Questions belong to a class-subject; answers come from teachers or classmates; the asker or a class teacher resolves the thread. Treat it as a small forum, not a chat.

**What I check:** class-scoped visibility (nobody outside the class reads a thread), resolve permissions, paging on the list, and that it reuses your existing service/validation conventions rather than inventing new ones.

### P5-T1 — Entities + migration (S)
- **Build:** `Question`, `Answer`, `IsResolved`/`IsAccepted` flags, indexes on `(ClassSubjectId, CreatedAt)`, migration.

### P5-T2 — Ask + list + thread (M)
- **Build:** `POST /api/class-subjects/{cs}/questions`, paged list with `unresolvedOnly` filter, `GET /api/questions/{id}` with answers in order.
- **Done when:** a student in another class gets 403 on both list and thread.

### P5-T3 — Answers + resolve (M)
- **Build:** `POST /api/questions/{id}/answers` (any class member), `PATCH /api/questions/{id}/resolve` (asker or a teacher of that class-subject), accept-answer flag.
- **Done when:** a non-member can't answer; only the asker or the assigned teacher can resolve; answers are returned oldest-first.

### P5-T4 — Tests for the rules (S)
- **Build:** unit tests for the authorization and resolve rules; one integration test walking ask → answer → resolve.
- **Done when:** `dotnet test` green.

**Phase 5 gate:** a full Q&A exchange works and outsiders are blocked.

---

# Phase 6 — Class chat

**How this phase works:** two channels over one data store. REST serves history (paged by cursor, newest first) and is the source of truth; SignalR pushes live messages to everyone in the class group. Messages are persisted when sent, so a client that reconnects just re-fetches history. The parts people get wrong: authenticating the hub, and checking class membership before joining a group.

**What I check:** hub requires a valid token, `JoinClass` verifies membership server-side (never trust the client's classId), group naming is predictable, history paging is stable, message content is validated and length-capped, soft delete doesn't break history.

### P6-T1 — ChatMessage + migration (S)
- **Build:** entity with `ClassId`, `SenderUserId`, content, attachment URL, `CreatedAt`, `IsDeleted`; index on `(ClassId, CreatedAt)`.

### P6-T2 — REST history + send + delete (M)
- **Build:** `GET /api/classes/{c}/messages?before={timestamp}&limit=` cursor paging; `POST` to send; `DELETE /api/messages/{id}` (sender or admin, soft delete).
- **Done when:** paging returns stable, non-duplicated pages; a non-member gets 403; deleted messages show as removed but keep the thread order.

### P6-T3 — SignalR hub with JWT + membership (M)
- **Build:** `ChatHub : Hub` at `/hubs/chat`; configure `AddJwtBearer` to read `access_token` from the query string for `/hubs` paths; `JoinClass(classId)` validates membership via `ICurrentUser` then `Groups.AddToGroupAsync($"class:{classId}")`.
- **Done when:** an anonymous connection is rejected; a student from another class can't join; joining twice is harmless.
- **Watch out:** browsers can't set headers on a WebSocket handshake — the query-string token is required, and it must be scoped to hub paths only.

### P6-T4 — Send + broadcast, typing indicator (M)
- **Build:** `SendMessage(classId, content)` validates, persists, broadcasts `ReceiveMessage` to the group; `Typing(classId)` broadcasts without persisting. Rate-limit or cap message length.
- **Done when:** two connected clients see the message instantly and history shows it after a reload; typing doesn't appear in history.

### P6-T5 — Verify with two clients (S)
- **Build:** a small test client — a console app using `Microsoft.AspNetCore.SignalR.Client`, or your Angular app — plus notes in the README on how to run it.
- **Done when:** you can demonstrate two clients exchanging messages, with a screenshot or test in the repo.

**Phase 6 gate:** live chat works between two authenticated class members, history is correct, outsiders are blocked.

---

# Phase 7 — Hardening

**How this phase works:** no new features. You go back over everything with a reviewer's eye: tests that exercise the API through its real pipeline, performance traps, configuration per environment, and a way for someone else to run it. This is what turns "it works on my machine" into something you can show at work.

**What I check:** test coverage of the authorization rules (the risky part), no secrets in the repo, sensible `appsettings` layering, Dockerfile works, README is accurate.

### P7-T1 — Integration tests (L)
- **Build:** `WebApplicationFactory<Program>` host; a test auth handler so tests can act as admin/teacher/student; one happy-path test per feature plus negative tests for the key 403s.
- **Done when:** `dotnet test` runs the whole suite green against a test database (Testcontainers with SQL Server, or a dedicated test DB — your choice, document it).

### P7-T2 — Performance and query review (M)
- **Build:** walk every list endpoint: confirm paging, `AsNoTracking`, projection to DTO in the query, no N+1 from navigation properties. Add indexes where a query scans.
- **Done when:** you can show the generated SQL for the heaviest list endpoints and there's no per-row query.

### P7-T3 — Logging, configuration, secrets (S)
- **Build:** structured logging (Serilog or built-in), request logging, `appsettings.Production.json` without secrets, user-secrets in dev, environment-variable overrides for deployment.

### P7-T4 — Docker + README (M)
- **Build:** `Dockerfile` for the Api, `docker-compose.yml` with SQL Server + Api, README with setup, migrations, seeding, and a walkthrough.

### P7-T5 — Final API review (S)
- **Build:** a pass over the whole surface: consistent route naming, status codes, error shapes, DTO naming, and a `.http` file or Postman collection reproducing the end-to-end walkthrough from the plan.
- **Done when:** a fresh clone + `docker compose up` gets you to a working, seeded API.

---

## Where to start

**P1-T1 — solution scaffold.** Create the repo, scaffold the five projects, confirm `dotnet build` is clean, push, and tell me. I'll review and hand you P1-T2.
