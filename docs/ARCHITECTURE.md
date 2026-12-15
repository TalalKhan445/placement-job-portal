# Job & Application Tracker Portal — Technical Design Document (TDD / RFC)

**Task:** PK-FS-W1-02 | **Sprint:** Week 1 | **Author:** Talal Khan  
**Status:** Proposed design for mentor review (not yet implemented)  
**Repository:** https://github.com/TalalKhan445/placement-job-portal

## 1. Objective and scope

Build a portal where candidates discover opportunities and track applications, employers publish opportunities and manage applicants, and administrators oversee access and moderation. The project uses Laravel 13, PHP 8.3, Vue 3, Inertia.js, Tailwind CSS, and MySQL 8.4. The Week 1 bootstrap is complete; this RFC describes the planned implementation.

**Scope assumption:** The mission requires 12 business modules but does not enumerate their official names. The following 12-module mapping is a proposed breakdown of the Job Portal requirements, subject to mentor confirmation. Mandatory items are the proposed minimum release scope; stretch items are optional and must not delay the core release.

## 2. Requirement analysis and user stories

| ID | Business module | Mandatory user stories | Stretch user stories |
|---|---|---|---|
| M01 | Authentication and account access | As a Candidate or Employer, I can register, sign in and reset my password. As an Admin, I can manage account access. | As a user, I can enable multi-factor authentication. |
| M02 | Candidate profiles | As a Candidate, I can create and update my own profile, location and professional summary. As an Employer, I can view profiles of candidates who apply to my company's jobs. | As a Candidate, I can upload a sample CV and control discoverability. |
| M03 | Employer and company management | As an Employer, I can create and manage my own company profile. As an Admin, I can moderate companies. | As an Employer, I can invite additional recruiters with scoped permissions. |
| M04 | Opportunity management | As an Employer, I can create, publish, edit and close opportunities belonging to my company. As an Admin, I can hide inappropriate postings. | As an Employer, I can duplicate an existing posting as a draft. |
| M05 | Skills and matching | As a Candidate, I can select my skills. As an Employer, I can specify required job skills. As an Admin, I can maintain the skills catalog. | As a Candidate, I can see a skill-match score. |
| M06 | Opportunity search and filtering | As a Candidate, I can search published opportunities and filter by location, job type and skills. As an Employer, I can filter applicants to my jobs by skill or location. | As a Candidate, I can save search preferences. |
| M07 | Job application submission | As a Candidate, I can apply once to an open opportunity and view my submitted applications. As an Employer, I can view applications to my own opportunities. | As a Candidate, I can attach a private sample CV to an application. |
| M08 | Application status tracking | As an Employer, I can review, shortlist, interview, accept or reject applicants to my jobs. As a Candidate, I can view my status timeline and withdraw an eligible application. | As an Employer, I can schedule interviews through a calendar integration. |
| M09 | Notifications | As a Candidate, I receive in-app status updates. As an Employer, I receive in-app alerts for new applications. | As a user, I can opt into sandbox email notifications. |
| M10 | Dashboards and reporting | As a Candidate, I can see my application counts and recent activity. As an Employer, I can see my company's opportunities and applicant counts. As an Admin, I can see aggregate portal counts. | As an authorized user, I can export scoped reports. |
| M11 | Administration and role permissions | As an Admin, I can suspend accounts, moderate postings and manage approved roles through protected routes. As a Candidate or Employer, I cannot access another user's private records. | As an Admin, I can configure finer-grained permissions. |
| M12 | Activity and audit logging | As an Admin, I can review restricted audit events for important changes. As a Candidate or Employer, I can see permitted activity within my own application workflows. | As an Admin, I can export redacted audit reports. |

## 3. Database design (MySQL, third normal form)

### 3.1 Design conventions

- Use InnoDB, `utf8mb4`, unsigned BIGINT identifiers, and UTC timestamps; all foreign keys use matching data types. Laravel database migrations are the source of truth.
- PK = primary key; FK = foreign key; UQ = unique constraint; IDX = non-unique index; NN = NOT NULL. Columns are NN unless explicitly nullable. All timestamps below are DATETIME or Laravel-compatible timestamps.
- Each user has one role in the initial release (`candidate`, `employer`, `admin`). One employer can own multiple companies, each with one owner. Multiple recruiters per company is a stretch feature requiring a membership table and policy changes.
- Use restricted deletes for business records with application history; prefer account suspension, opportunity closure and company deactivation. Pivot records can cascade on deletion of their parents when permitted. Do not cascade-delete audit history.
- Existing Laravel infrastructure tables for sessions, password reset tokens, cache, jobs and failed jobs remain separate from business data. No real personal data or credentials will be seeded.

### 3.2 Entity relationship diagram (Mermaid)

```mermaid
erDiagram
    USERS ||--o| CANDIDATE_PROFILES : has
    USERS ||--o{ COMPANIES : owns
    COMPANIES ||--o{ OPPORTUNITIES : publishes
    OPPORTUNITIES ||--o{ OPPORTUNITY_SKILL : requires
    SKILLS ||--o{ OPPORTUNITY_SKILL : categorizes
    CANDIDATE_PROFILES ||--o{ CANDIDATE_SKILL : lists
    SKILLS ||--o{ CANDIDATE_SKILL : categorizes
    CANDIDATE_PROFILES ||--o{ APPLICATIONS : submits
    OPPORTUNITIES ||--o{ APPLICATIONS : receives
    APPLICATIONS ||--|{ APPLICATION_STATUS_HISTORIES : records
    USERS ||--o{ APPLICATION_STATUS_HISTORIES : changes
    USERS ||--o{ NOTIFICATIONS : receives
    USERS o|--o{ ACTIVITY_LOGS : performs
```

The schema below supplies the keys, attributes and constraints for every entity in the diagram. If the workspace does not render Mermaid, the relationship diagram remains readable as Markdown source together with the table definitions.

### 3.3 Tables, primary keys and foreign keys

| Table | Columns and keys | Unique constraints and indexes |
|---|---|---|
| `users` | `id` PK; `name` VARCHAR(255); `email` VARCHAR(255); `password` VARCHAR(255) hash; `role` ENUM(candidate, employer, admin); `status` ENUM(active, suspended); `email_verified_at` nullable; `remember_token` nullable; `created_at`, `updated_at` | UQ(email); IDX(role, status, id) |
| `candidate_profiles` | `id` PK; `user_id` FK → users.id; `headline` VARCHAR(150) nullable; `bio` TEXT nullable; `location` VARCHAR(120) nullable; `created_at`, `updated_at` | UQ(user_id); IDX(location, id) |
| `companies` | `id` PK; `owner_user_id` FK → users.id; `name` VARCHAR(150); `slug` VARCHAR(180); `description` TEXT nullable; `location` VARCHAR(120) nullable; `status` ENUM(active, suspended); `created_at`, `updated_at` | UQ(slug); IDX(owner_user_id, status, id) |
| `opportunities` | `id` PK; `company_id` FK → companies.id; `title` VARCHAR(180); `description` TEXT; `location` VARCHAR(120); `job_type` ENUM(full_time, part_time, internship, contract); `status` ENUM(draft, published, closed, hidden); `published_at` nullable; `closes_at` nullable; `created_at`, `updated_at` | IDX(status, published_at, id); IDX(status, location, job_type, published_at, id); IDX(status, job_type, published_at, id); IDX(company_id, status, id); IDX(status, closes_at) |
| `skills` | `id` PK; `name` VARCHAR(100); `slug` VARCHAR(120); `created_at`, `updated_at` | UQ(slug); normalize names and slugs before inserting |
| `opportunity_skill` | `opportunity_id` FK → opportunities.id; `skill_id` FK → skills.id; composite PK(opportunity_id, skill_id) | PK prevents duplicate links; IDX(skill_id, opportunity_id) |
| `candidate_skill` | `candidate_profile_id` FK → candidate_profiles.id; `skill_id` FK → skills.id; composite PK(candidate_profile_id, skill_id) | PK prevents duplicate links; IDX(skill_id, candidate_profile_id) |
| `applications` | `id` PK; `candidate_profile_id` FK → candidate_profiles.id; `opportunity_id` FK → opportunities.id; `cover_letter` TEXT nullable; `created_at`, `updated_at` | **UQ(candidate_profile_id, opportunity_id)**; IDX(candidate_profile_id, created_at, id); IDX(opportunity_id, created_at, id) |
| `application_status_histories` | `id` PK; `application_id` FK → applications.id; `changed_by_user_id` FK → users.id; `status` ENUM(submitted, reviewing, shortlisted, interview, accepted, rejected, withdrawn); `created_at` | IDX(application_id, id); IDX(changed_by_user_id, created_at); latest status determined by greatest history ID within an application |
| `notifications` | `id` UUID PK; `user_id` FK → users.id; `type` VARCHAR(150); `data` JSON; `read_at` nullable; `created_at`, `updated_at` | IDX(user_id, read_at, created_at, id); IDX(user_id, created_at, id) |
| `activity_logs` | `id` PK; `actor_user_id` nullable FK → users.id; `event` VARCHAR(100); `subject_type` VARCHAR(100) nullable; `subject_id` nullable unsigned BIGINT; `metadata` JSON nullable; `created_at` | IDX(actor_user_id, created_at, id); IDX(event, created_at); IDX(subject_type, subject_id, created_at) |

`notifications.user_id` is a deliberate user-only design. A custom notification model/channel adapter must write and read this FK instead of assuming Laravel's default polymorphic database-notification columns. Audit subjects are optional polymorphic references, not database FKs; log entries may outlive a subject. Audit payloads are allow-listed and redacted. JSON fields hold event metadata or display payloads, not authoritative candidate, company or opportunity attributes.

### 3.4 Normalization (3NF)

- **1NF:** Use atomic fields; skills are separate rows instead of comma-separated lists.
- **2NF:** Each skill association depends on its entire composite key. Candidate details do not belong in candidate-skill or opportunity-skill records.
- **3NF:** Candidate details stay in profiles; company details stay in companies; skill names stay in skills. Applications reference candidates and jobs by IDs, rather than copying names or emails. Current application status is derived from the latest immutable history record, avoiding duplicated authoritative status values. Notification/audit metadata is a limited event snapshot, not a source of relational business truth.

### 3.5 Duplicate application prevention and validation

The mandatory database constraint is:

```php
$table->unique(['candidate_profile_id', 'opportunity_id'], 'applications_candidate_opportunity_unique');
```

Every candidate has at most one profile due to UQ(user_id). The application service checks an active candidate, a published opportunity, and a non-expired deadline. In a database transaction it locks the opportunity row, inserts the application and initial `submitted` history record, and dispatches notifications only after commit. Opportunity closing uses the same locking discipline. Concurrent duplicate attempts are rejected by the unique constraint even if both requests pass pre-validation. Catch the relevant duplicate-key exception and return an understandable validation error (HTTP 409 for the API). Never silently overwrite an existing application. Withdrawal does not permit a second application in the initial release.

Status transitions are server-controlled: submitted → reviewing/shortlisted/rejected; reviewing → shortlisted/rejected; shortlisted → interview/accepted/rejected; interview → accepted/rejected. A candidate may withdraw a nonterminal application. Terminal statuses are accepted, rejected and withdrawn. Lock the application row during a transition, validate its latest status, append a history record and queue notification after commit. Do not allow status updates from unauthorized roles or stale requests.

## 4. Indexing and performance strategy

| Query | Proposed index / approach |
|---|---|
| Search candidates by skill | `candidate_skill(skill_id, candidate_profile_id)` supports reverse skill lookup; join profiles and scope employer results to applications belonging to that employer. |
| Search candidate location | `candidate_profiles(location, id)` supports exact location filtering; `users(role, status, id)` supports role/status filters. |
| Employer candidate list | `opportunities(company_id, status, id)` then `applications(opportunity_id, created_at, id)`; enforce ownership in the SQL query before pagination. |
| Browse published jobs | `opportunities(status, published_at, id)` supports sorted published listings. Exclude expired jobs and suspended companies. |
| Filter by location and job type | `opportunities(status, location, job_type, published_at, id)` for equality predicates followed by date ordering; use the separate job-type index when location is omitted. |
| Filter jobs by skill | `opportunity_skill(skill_id, opportunity_id)` supports skill-first lookups. |
| Candidate application history | `applications(candidate_profile_id, created_at, id)` supports recent-first lists. |
| Current application status | `application_status_histories(application_id, id)` supports latest-row lookup; employer status filtering joins the latest record per application. |
| Unread notifications | `notifications(user_id, read_at, created_at, id)` supports user-scoped unread queries. |

Use stable ordering by timestamp plus ID and paginate (20 results by default, max 100 for API lists). Use eager loading to avoid N+1 queries. B-tree indexes are not a solution for arbitrary `%keyword%` searches; evaluate a MySQL FULLTEXT index on opportunity title/description or candidate headline/bio if needed, always within authorized scope. Use `EXPLAIN ANALYZE` on synthetic data before adding further indexes; composite index usefulness depends on actual filters and leftmost prefixes. Initial local benchmark target: p95 under 500 ms for paginated lists on the agreed synthetic dataset, measured and documented in Week 5 (target, not a measured result).

## 5. RBAC (role-based access control)

| Permission | Candidate | Employer | Admin |
|---|---|---|---|
| Edit personal account | Own | Own | Own |
| Manage candidate profile and skills | Own only | No | Moderation only |
| View candidate profiles | Own only | Applicants to owned jobs only | Authorized support/moderation |
| Manage companies | No | Owned companies only | Moderate all |
| View published opportunities | Yes | Yes | Yes |
| Create/edit/publish/close opportunities | No | Owned companies only | Moderate/hide, not impersonate |
| Submit or withdraw applications | Own, valid state only | No | No |
| View applications and status history | Own only | Owned opportunities only | Authorized support/moderation |
| Change hiring status | No (except own withdrawal) | Owned opportunities, valid transitions | No routine hiring decisions |
| Manage global skill catalog | No | No | Yes |
| Read and mark notifications | Own only | Own only | Own only |
| View dashboard | Own data | Own company data | Authorized aggregates |
| Suspend users / manage approved roles | No | No | Yes |
| View restricted audit logs | No | No | Yes |

Enforce authentication and active-account middleware, route authorization and Laravel Policies (`CandidateProfilePolicy`, `CompanyPolicy`, `OpportunityPolicy`, `ApplicationPolicy`). Scope list queries and authorize individual records; hiding frontend buttons is not authorization. Public registration must not accept an admin role or trust role fields from the client. Seed a synthetic admin only in approved local/testing environments. Log privilege changes and moderation actions. Return 403 for forbidden actions or 404 when resource disclosure would be inappropriate.

## 6. System architecture

Use a modular Laravel monolith: Inertia.js + Vue 3 for the browser interface and versioned REST API endpoints for future integration, sharing the same domain services and policies.

```mermaid
flowchart TD
    B[Browser: Vue 3 and Tailwind] --> W[Laravel web routes / Inertia]
    A[API client] --> R[REST routes /api/v1]
    W --> M[Authentication and active-account middleware]
    R --> M
    M --> C[Controller and FormRequest validation]
    C --> P[Laravel Policies]
    P --> S[Domain Service classes]
    S --> E[Eloquent models and MySQL]
    S --> Q[After-commit queued jobs]
    Q --> N[Notifications and retry handling]
    C --> I[Inertia page props or API JSON response]
    I --> B
```

### 6.1 Web and API request flows

- Browser: Vue 3 pages submit forms to Laravel web routes using Inertia; session authentication, CSRF protection, FormRequests and Policies guard the operation. Controllers delegate to services. Read actions return Inertia responses with minimal authorized props; mutations redirect with validation errors or flash messages. Vue 3 page components render the result.
- API: `/api/v1` routes return JSON resources and use Sanctum authentication, rate limiting, validation and the same policies/services. First-party browser UI continues to use Inertia/session auth; API tokens are for authorized external clients. Return 201 on creation, 422 on invalid input, 401/403 for auth failures, 404 for missing or deliberately concealed resources, and 409 for duplicate/state conflicts.
- Services: `OpportunityService`, `ApplicationService`, `CandidateProfileService`, `NotificationService` and `ModerationService` own domain operations and transaction boundaries. Controllers remain thin. Eloquent relationships and migrations define persistence.
- Queued jobs: use a local database-backed queue and `php artisan queue:work`. Dispatch after transaction commit, use bounded retries/backoff and idempotency keys for notification delivery, record failures and support controlled retry. Notification failures must not roll back an already committed application. External emails are disabled or captured by Mailpit in synthetic environments.

### 6.2 Proposed route and Vue page map

| Feature | Inertia web route | REST API route | Vue page / access |
|---|---|---|---|
| Browse opportunities | GET `/opportunities` | GET `/api/v1/opportunities` | `Opportunities/Index.vue` — published records |
| Opportunity details | GET `/opportunities/{opportunity}` | GET `/api/v1/opportunities/{opportunity}` | `Opportunities/Show.vue` — published/authorized |
| Manage candidate profile | GET/PATCH `/candidate/profile` | GET/PATCH `/api/v1/candidate/profile` | `Candidate/Profile.vue` — candidate owner |
| Manage company | GET/POST `/employer/companies`; PATCH `/{company}` under same prefix | GET/POST `/api/v1/employer/companies`; PATCH `/{company}` under same prefix | `Employer/Companies.vue` — employer owner |
| Manage opportunities | GET/POST `/employer/opportunities`; PATCH `/{opportunity}` under same prefix | GET/POST `/api/v1/employer/opportunities`; PATCH `/{opportunity}` under same prefix | `Employer/Opportunities.vue` — employer owner |
| Apply | POST `/opportunities/{opportunity}/applications` | POST `/api/v1/opportunities/{opportunity}/applications` | Opportunity details — candidate |
| Application list | GET `/applications` | GET `/api/v1/applications` | `Candidate/Applications.vue` or `Employer/Applications.vue` — scoped |
| Update application status | PATCH `/applications/{application}/status` | PATCH `/api/v1/applications/{application}/status` | Employer/candidate workflow — policy and transition checks |
| Notifications | GET `/notifications`; PATCH `/notifications/{notification}/read` | GET `/api/v1/notifications`; PATCH `/api/v1/notifications/{notification}/read` | `Notifications/Index.vue` — owner |
| Administration | GET `/admin/users`; PATCH `/admin/users/{user}/status` | GET `/api/v1/admin/users`; PATCH `/api/v1/admin/users/{user}/status` | `Admin/Users.vue` — admin |

### 6.3 Security and failure handling

Validate all inputs on the server, use Eloquent/parameter binding, hash passwords, limit mass assignment, escape untrusted display content, and apply CSRF protection to web mutations. Use private storage and authorized downloads if CV uploads are added; validate type and size. Rate-limit login and application endpoints. Keep `.env`, `vendor/`, `node_modules/`, real credentials and personal datasets out of Git. Keep `APP_DEBUG=false` in production. Return generic errors to clients and never log passwords, tokens or sensitive profile content. Use policies and tests for direct URL access, cross-company access, suspended users, expired jobs, duplicate submissions and invalid transitions.

## 7. Six-week technical implementation plan

| Week | Mandatory deliverables | Risks and mitigation |
|---|---|---|
| 1 — Project setup and database planning | Local stack, Git workflow, bootstrap PR, TDD/RFC, ERD and permission matrix | Version mismatch or undocumented assumptions: lock dependencies, document setup and seek mentor scope review. |
| 2 — Database queries and backend | Migrations, Eloquent relationships, factories/seeders, opportunity/application services, validation and indexed queries | Duplicate submissions and migration failure: DB constraints, transactions, test on disposable databases. |
| 3 — Frontend dashboard | Candidate and employer pages, forms, search, filtering, application timeline and pagination | N+1 queries or UI state issues: eager loading, paginated props, loading/error states. |
| 4 — Role permissions and security | Policies, middleware, admin moderation, REST API authorization, notifications and audit logs | Cross-account access and privilege escalation: deny by default, ownership tests, server-side role assignment. |
| 5 — Automated testing | Feature/unit tests, CI checks, synthetic dataset benchmark, concurrency and failure tests | Flaky tests and queue failures: isolated test DB, deterministic seed data, retry/idempotency tests, document measured p95. |
| 6 — Final release | Fix defects, verify fresh clone, complete documentation, release checklist, demonstration and mentor handover | Deployment/configuration errors: test release on staging, verify secrets and queue worker, back up DB and document rollback. |

Stretch work (matching score, saved searches, CV uploads, multi-recruiter roles, email and exports) is considered only after the mandatory flows and tests pass.

### 7.1 Synthetic dataset plan

Create Laravel factories and a deterministic demo seeder with fake-only names and emails using `example.com`. Seed a small baseline of 100 candidates, 10 employer accounts, 10 companies, 1 local-only admin, 50 opportunities, 30 skills and 200 distinct applications with valid histories. Include published, closed, expired and draft jobs, suspended accounts and varied skill/location filters. For performance testing, use a separate larger dataset (1,000 candidates, 100 companies, 500 opportunities and 5,000 distinct applications). Do not scrape real profiles, import production databases or use real CVs. Generate synthetic application histories and notification events. Use a separate test database and guard demo seeders against production execution. Document sample login setup without storing real passwords; generate local-only demo credentials as needed. Never run destructive migration commands against a shared or production database.

## 8. Acceptance criteria and test plan

| Acceptance criterion | Verification planned |
|---|---|
| No duplicate applications | Assert composite unique constraint exists; submit duplicate and concurrent requests; exactly one application and its initial history persist. |
| Candidate search and job filtering indexes | Verify indexes in MySQL; run EXPLAIN ANALYZE for skill/location and published-job filters; document results on synthetic data. |
| Clear role permissions | Feature tests for every protected role, cross-company access, candidate accessing another candidate's application, suspended users and admin role escalation. |
| Application state consistency | Test allowed/invalid transitions, concurrent status updates, withdrawal and applying to expired jobs. |
| Reproducible setup | Fresh clone, composer install, npm install, sample environment, migrations, demo seed and npm run build. |
| Queue and data isolation | Test after-commit dispatch, retries without duplicate notifications, private data excluded from Git and fake-only dataset. |

## 9. Open design decisions

Confirm the official 12-module list and priorities with the mentor if provided separately. Confirm whether employer organizations require multiple recruiters, whether CVs are mandatory and whether public candidate discovery is permitted. The baseline deliberately restricts employer access to applicants to their own jobs. Revisit status-filter indexing and the notification adapter after implementation measurements. No unimplemented feature or performance target is claimed as completed in this RFC.
