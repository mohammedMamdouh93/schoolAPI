# School Management Web API — Implementation Plan

Target: ASP.NET Core 11 Web API (`net11.0`, the developer's SDK), SQL Server, EF Core, ASP.NET Identity + JWT, SignalR.
Status: in progress — Phase 1 (foundation). Repo: github.com/mohammedMamdouh93/schoolAPI (public).

## 1. Scope

**In scope** (the eight areas requested):

- Subjects
- Rooms
- Teachers
- Students
- Attendance
- Homework (with student submissions and grading)
- Q&A ("ask qua": student asks, teacher answers, per class-subject)
- Class chat (realtime via SignalR, history via REST)

**Supporting pieces needed to make the above coherent** (small, but skipping them causes a rewrite later):

- Academic year + term (attendance and homework only make sense inside a term)
- Classes (a group of students, e.g. "Grade 10 - A")
- Class-subject assignment (which teacher teaches which subject to which class, in which term)
- Timetable slots (which room, which day/time) — needed for room and teacher conflict checks
- Auth: users, roles, refresh tokens

**Explicitly out of scope for v1** (say the word if any of these matter):

- Fees / payments, exams and report cards, parents portal, notifications (email/SMS/push), file storage service (attachments are stored as URLs), multi-school tenancy, audit log, localization of API messages.

## 2. The core design decision

Everything teaching-related hangs off one entity: **`ClassSubject`** — the link between a class, a subject, a teacher and a term.

```
SchoolClass ──┬── Student (enrollment)
              └── ClassSubject ──┬── TimetableSlot ── Room
                                 ├── AttendanceSession ── AttendanceRecord ── Student
                                 ├── Homework ── HomeworkSubmission ── Student
                                 ├── Question ── Answer
                                 └── (chat is per SchoolClass, not per ClassSubject)
```

Why this matters: attendance, homework and Q&A all need "who teaches what, to whom". If each of those tables stores `TeacherId`, `SubjectId`, `ClassId` directly, they drift apart and you get a student marked present for a subject their class never took. One hub keeps it consistent and makes authorization simple: *can this user touch this ClassSubject?*

Chat is deliberately per class, not per class-subject — a "class chat" is the class group. Subject channels can be added later by making the channel key `(ClassId, SubjectId?)`.

## 3. Domain model

Identity user is separate from school profile. `ApplicationUser` holds login/role; `Teacher` and `Student` hold school data, linked 1:1. This avoids polluting `AspNetUsers` with school fields and lets a user exist before being enrolled.

| Entity | Key fields | Notes |
|---|---|---|
| `ApplicationUser : IdentityUser<Guid>` | FullName, IsActive | Roles via Identity roles: Admin, Teacher, Student |
| `RefreshToken` | UserId, Token, ExpiresAt, RevokedAt | JWT refresh flow |
| `Teacher` | UserId, EmployeeNo, FullName, Phone, Specialization, HireDate | unique `EmployeeNo` |
| `Student` | UserId, StudentCode, FullName, DateOfBirth, ClassId | unique `StudentCode`; `ClassId` = current class |
| `AcademicYear` | Name ("2026/2027"), StartDate, EndDate, IsCurrent | one current at a time |
| `Term` | AcademicYearId, Name, StartDate, EndDate | |
| `SchoolClass` | Name, GradeLevel, AcademicYearId, HomeroomTeacherId | named `SchoolClass` because `Class` is a C# keyword |
| `Subject` | Code, Name, Description, WeeklyLessons | unique `Code` |
| `Room` | Code, Name, Building, Floor, Capacity, RoomType | `RoomType`: Classroom / Lab / Gym / Hall |
| `ClassSubject` | ClassId, SubjectId, TeacherId, TermId | unique `(ClassId, SubjectId, TermId)` |
| `TimetableSlot` | ClassSubjectId, RoomId, DayOfWeek, StartTime, EndTime | conflict checks on room, teacher and class |
| `AttendanceSession` | ClassSubjectId, Date (DateOnly), TakenByUserId, Status | unique `(ClassSubjectId, Date)`; Status Open/Submitted |
| `AttendanceRecord` | SessionId, StudentId, Status, Note | unique `(SessionId, StudentId)`; Status Present/Absent/Late/Excused |
| `Homework` | ClassSubjectId, Title, Description, DueAt (DateTimeOffset), MaxScore, AttachmentUrl | |
| `HomeworkSubmission` | HomeworkId, StudentId, Content, AttachmentUrl, SubmittedAt, Score, Feedback, Status | unique `(HomeworkId, StudentId)`; Status Submitted/Graded/Late |
| `Question` | ClassSubjectId, AskedByUserId, Title, Body, IsResolved, CreatedAt | |
| `Answer` | QuestionId, AuthorUserId, Body, IsAccepted, CreatedAt | |
| `ChatMessage` | ClassId, SenderUserId, Content, AttachmentUrl, CreatedAt, IsDeleted | index on `(ClassId, CreatedAt)` for history paging |

Conventions: `Guid` PKs, UTC `DateTimeOffset` for timestamps, `DateOnly` for calendar dates (attendance), `TimeOnly` for timetable times, hard deletes with `DeleteBehavior.Restrict` on referenced parents, soft delete only for chat messages.

## 4. Solution structure

Pragmatic layered, not full Clean Architecture ceremony:

```
SchoolApi.slnx
├── Domain           entities, enums, no dependencies
├── Application      DTOs, FluentValidation validators, service interfaces + implementations
├── Infrastructure   SchoolDbContext, Identity config, entity configurations, migrations, seeding
├── API              controllers, SignalR hub, middleware, Program.cs, Swagger
└── Tests            xUnit unit tests + WebApplicationFactory integration tests

Project names are short (no solution prefix) — the developer's choice; namespaces follow the folder names.
```

Deliberate omissions:

- **No generic repository layer.** EF Core's `DbContext` is already a repository and unit of work; a wrapper only adds indirection. Services take `SchoolDbContext` (or a thin `IAppDbContext` for testability).
- **No MediatR** for v1. Straight services called by controllers are easier to read and trace. Easy to add later if the team wants it.
- **No AutoMapper.** Hand-written `ToDto()` / `FromDto()` mapping extensions; the model is small and explicit mapping catches mistakes at compile time.

## 5. Auth and authorization

- ASP.NET Identity with `IdentityUser<Guid>` / `IdentityRole<Guid>`, EF Core stores, password policy, lockout on repeated failures.
- JWT access token (short-lived, ~30 min) + refresh token (rotating, stored in DB). Claims: user id, roles, plus `classId` for students and `teacherId` for teachers so clients can render without extra calls.
- Login by email or by school code (student code / employee no) — schools rarely have student emails.
- **Role checks alone are not enough.** A teacher must only edit homework for their own `ClassSubject`; a student must only read their own class. Implement:
  - Policies: `RequireAdmin`, `RequireTeacher`, `RequireStudent`.
  - Resource checks in the application services (`EnsureTeacherOwnsClassSubjectAsync`, `EnsureStudentInClassAsync`), returning 403 via a domain exception.
  - `ICurrentUser` abstraction over `HttpContext.User` so services stay testable.
- Admin creates teacher/student accounts (no open self-registration). Seeder creates the first admin on startup in Development.
- SignalR hub authenticates with the same JWT (`access_token` query string for WebSocket transport), and `JoinClass` validates class membership server-side before adding the connection to the group.

## 6. Endpoints (v1 surface)

`{cs}` = class-subject id, `{c}` = class id. All list endpoints support `page`, `pageSize`, sorting and a `search` term.

| Area | Endpoints |
|---|---|
| Auth | `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout`, `GET /api/auth/me`, `POST /api/auth/change-password` |
| Users (Admin) | `POST /api/admin/teachers`, `POST /api/admin/students`, `PATCH /api/admin/users/{id}/activate` |
| Teachers | `GET/POST/PUT/DELETE /api/teachers`, `GET /api/teachers/{id}/schedule` |
| Students | `GET/POST/PUT/DELETE /api/students`, `GET /api/students/{id}/attendance-summary`, `GET /api/students/{id}/homeworks` |
| Classes | `GET/POST/PUT/DELETE /api/classes`, `POST /api/classes/{c}/students` (enroll), `DELETE /api/classes/{c}/students/{studentId}` |
| Subjects | `GET/POST/PUT/DELETE /api/subjects` |
| Rooms | `GET/POST/PUT/DELETE /api/rooms`, `GET /api/rooms/{id}/availability?date=` |
| Academic | `GET/POST /api/academic-years`, `GET/POST /api/terms` |
| Class subjects | `GET/POST/PUT/DELETE /api/class-subjects`, `GET /api/class-subjects/{cs}` |
| Timetable | `GET/POST/DELETE /api/timetable`, `GET /api/classes/{c}/timetable`, `GET /api/rooms/{id}/timetable` |
| Attendance | `POST /api/class-subjects/{cs}/attendance-sessions`, `PUT /api/attendance-sessions/{id}/records` (bulk upsert), `POST /api/attendance-sessions/{id}/submit`, `GET /api/attendance-sessions/{id}`, `GET /api/class-subjects/{cs}/attendance?from=&to=` |
| Homework | `POST /api/class-subjects/{cs}/homeworks`, `GET /api/classes/{c}/homeworks`, `GET/PUT/DELETE /api/homeworks/{id}`, `POST /api/homeworks/{id}/submissions`, `PUT /api/homeworks/{id}/submissions/{studentId}/grade`, `GET /api/homeworks/{id}/submissions` |
| Q&A | `POST /api/class-subjects/{cs}/questions`, `GET /api/class-subjects/{cs}/questions`, `GET /api/questions/{id}`, `POST /api/questions/{id}/answers`, `PATCH /api/questions/{id}/resolve` |
| Chat | `GET /api/classes/{c}/messages?before=&limit=` (cursor paging), `POST /api/classes/{c}/messages`, `DELETE /api/messages/{id}`, hub `/hubs/chat` → `JoinClass(classId)`, `SendMessage(classId, content)`, `Typing(classId)` |

Cross-cutting API behaviour: DTOs only (never entities), `ProblemDetails` errors via a global exception handler, FluentValidation on request DTOs, `400` validation shape, `404`/`403`/`409` semantics, Swagger/OpenAPI with Bearer auth, request logging, CORS configured for the Angular origin.

## 7. Build phases

Each phase ends with something that builds, runs and is tested — no big-bang integration.

1. **Foundation** — solution scaffold, `SchoolDbContext`, Identity + JWT + roles, global error handling, Swagger, admin seeder, health endpoint. Verify: login as seeded admin returns a token; Swagger authorizes.
2. **Academic structure** — academic years, terms, classes, subjects, rooms, teachers, students, enrollment, class-subject assignment, timetable with conflict rules. Verify: cannot double-book a room, teacher or class.
3. **Attendance** — sessions + bulk records + summary. Verify: one record per student per session; resubmitting updates instead of duplicating.
4. **Homework** — assignments, submissions, grading. Verify: a student cannot submit twice; a teacher cannot grade another teacher's class-subject.
5. **Q&A** — questions, answers, resolve. Verify: only class members can read; only the asker or a class teacher can resolve.
6. **Chat** — SignalR hub + REST history. Verify: non-members cannot join a class group; history paging is stable and ordered.
7. **Hardening** — integration tests across the main flows, pagination and filtering review, logging, `appsettings` per environment, Dockerfile + `docker-compose` for SQL Server, README with run instructions.

Rough effort, one developer who knows .NET: phases 1–2 are the bulk of the schema work; 3–6 are each a contained slice.

## 8. Key risks and trade-offs

- **SQL Server locally.** Development happens on Windows, so SQL Server LocalDB is available and is the simplest option; Docker (`mcr.microsoft.com/mssql/server:2022-latest`) or Azure SQL work too. Keep the connection string in user-secrets, never in `appsettings*.json` — the repo is public.
- **Bulk attendance performance.** A class of 30–40 students is small; a single transaction with upserts is fine. If a school does whole-day attendance for 1,000+ students in one request, add a TVP or a staging table — not needed now.
- **Timetable conflicts are business logic, not DB constraints.** Overlap checks live in the application service inside a transaction; unique indexes only stop exact duplicates.
- **SignalR scale-out.** Single-server in-process hub is fine for one school. If you ever run multiple instances, add the Redis backplane — no code change in the hub itself.
- **Attachment storage.** v1 stores URLs only. Real uploads need a blob/local storage decision; keep it out until the frontend needs it.
- **Layered vs. minimal.** Controllers + services fits a team and grows; Minimal APIs would be leaner but harder to keep consistent across eight feature areas.

## 9. Verification / acceptance bar

- `dotnet build` clean with no warnings treated as errors on the solution.
- `dotnet ef migrations` produce a migration that applies cleanly to an empty SQL Server database; seeding gives a working admin account.
- `dotnet test` green: unit tests for domain rules (timetable conflicts, attendance uniqueness, submission rules, authorization guards) plus integration tests through `WebApplicationFactory` for the main flows of each phase.
- Swagger UI lists every endpoint above and a documented happy path can be walked end to end: admin creates class/subject/room/teacher/student → assigns class-subject → teacher takes attendance → posts homework → student submits → teacher grades → Q&A exchange → chat message delivered live to a second connected client.
- A `.http` file (or Postman collection) in the repo reproducing that walkthrough.

Note on sandbox verification: this environment can build and run unit tests, but has no SQL Server instance, so anything needing a live database will be verified on your machine unless we point tests at a container.

## 10. Next step

Approve this plan (or tell me what to change), then I scaffold phase 1 — solution, DbContext, Identity + JWT, Swagger, seeder — and verify it builds before moving to phase 2.
