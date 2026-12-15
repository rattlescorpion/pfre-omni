# Omni 360° Repository Audit — Static Baseline (15 December 2026)

## Scope and limitations
Repository: `rattlescorpion/pfre-omni`, default branch `main`. This is a static GitHub source inspection, not a local execution or penetration test. No Laravel runtime, database, queue, external integration, production environment, or deployed instance was accessed. PHPUnit, PHPStan, Pint, Vite build, and `php artisan route:list` were not executed. Findings distinguish source-tree evidence from runtime conclusions.

## Executive summary
The repository contains a Laravel 10 / PHP 8.4 application with Blade/Tailwind/Alpine/Vite dependencies. MySQL is the documented and configured default database, while PostgreSQL is also configured. The highest-priority static finding is a mismatch between route declarations and controller files: multiple API routes import classes whose expected files/directories are absent from the inspected tree. Some web routes also reference absent controller classes. These are likely to cause route registration or request failures and require runtime confirmation.

The deployment workflow is named `Deploy`, but its final step explicitly states deployment is not configured. It runs only on pushes to `main` and does not provide pull-request CI. README architecture and scale claims also appear inconsistent with the inspected source tree.

## Findings

### High — API routes reference controller classes absent from the inspected source tree
Evidence:
- `routes/api.php` imports `Api\\Auth\\AuthApiController`, `Api\\Crm\\LeadApiController`, `Api\\Inventory\\PropertyApiController`, `Api\\Finance\\InvoiceApiController`, `Api\\Finance\\JournalApiController`, `Api\\Hrms\\PayrollApiController`, and `Api\\Hrms\\AttendanceApiController`.
- The inspected `app/Http/Controllers/Api` listing contains only `BaseApiController.php` and `Crm/`.
- The inspected `app/Http/Controllers/Api/Crm` listing contains only `ERegistrationApiController.php`.
- The expected `Api/Auth`, `Api/Inventory`, `Api/Finance`, and `Api/Hrms` directories were absent from the GitHub contents listing.

Impact: route actions reference classes that do not appear at their PSR-4 paths. Route caching/listing or requests may fail.
Remediation: run `php artisan route:list` in safe local/CI; implement intended controllers with authorization, validation and tests, or remove/disable unfinished routes. Do not add empty placeholders.

### High — Web routes reference controller classes absent from the inspected tree
Evidence:
- `routes/web.php` imports `App\\Http\\Controllers\\Finance\\FinanceController` and `App\\Http\\Controllers\\DocumentController`.
- The inspected controller root has no `Finance/` directory and no `DocumentController.php`.
- Other imported paths including LeadController, ProjectController, PropertyController, Hrms/EmployeeController, Crm/TaskController, and Directory/DirectoryEntityController were present.

Impact: finance/document routes may reference missing classes. Confirm route registration and focused tests.
Remediation: establish whether features were renamed, removed, or are pending; correct routes or implement the intended behavior.

### High — Workflow is not a deployment workflow and does not run on pull requests
Evidence:
- `.github/workflows/deploy.yml` is named `Deploy` and triggers only on pushes to `main`.
- It installs Composer/npm dependencies, builds assets and runs `php artisan test`.
- The final step prints: `Deployment is not configured in this workflow.`
- It does not run `composer run-script analyse` or `composer lint`.
- README badge points to a workflow named `CI`, while the inspected workflow is named `Deploy`.

Impact: documentation may imply CI/deployment capabilities that are not configured; PRs may not receive automated validation.
Remediation: add a dedicated PR CI workflow for dependency install, route registration, tests, Pint, PHPStan and frontend build. Keep deployment separate and configure it only after confirming target, secrets and approvals.

### Medium — README architecture and scale claims are not supported by inspected source
Evidence:
- README describes 306 module controllers and 1,700+ REST endpoints.
- The inspected controller tree is comparatively small.
- The inspected `routes/api.php` contains a limited set of explicit declarations and resource routes, not evidence of 1,700+ endpoints.
- Extensive module/integration claims were not verified.

Impact: project documentation may overstate implemented functionality.
Remediation: inventory actual routes, controllers, models, migrations, jobs and UI pages; label implemented, partial, planned and conceptual functionality separately.

### Medium — Example environment uses development defaults and assumes MySQL/Redis
Evidence:
- `.env.example` sets `APP_ENV=local`, `APP_DEBUG=true`, `DB_CONNECTION=mysql`, and Redis for cache/session/queue.
- `config/database.php` defaults to MySQL but also includes PostgreSQL.
- README advertises MySQL 8 and Redis 7.

Impact: copying example values directly into production would be unsafe; Redis may be a required runtime dependency unless overridden.
Remediation: document local-only defaults and ensure production explicitly sets secure values, secrets and supported drivers. Confirm actual database per environment before migrations.

### Medium — Visible test suite is narrow relative to documented platform scope
Evidence: inspected `tests/Feature` contains ExampleTest, ProjectInventoryTest, PropertyInventoryTest, and PropertyOwnershipServiceTest; `tests/Unit` contains ExampleTest.
Impact: visible tests do not demonstrate coverage for API authentication, tenant isolation, finance, HRMS, document access or integration workflows.
Remediation: prioritize route-registration, authentication, authorization, cross-tenant denial, directory CRUD, project/property relationships, soft-delete, file authorization and finance tests.

### Medium — API rate limiter is configured in two providers
Evidence: `AppServiceProvider::configureRateLimiting()` defines `api`, `auth`, and `critical`; `RouteServiceProvider::boot()` separately defines `api` with the same apparent 60/minute rule.
Impact: duplicate configuration creates ambiguity; this is not proof of a runtime vulnerability.
Remediation: choose one canonical owner for named limiters and add tests for auth and critical-operation throttles.

## Repository facts established
- Composer requires PHP `^8.4` and Laravel `^10.50.2`.
- Composer scripts include `test`, `test-parallel`, `lint` (Pint), and `analyse` (PHPStan).
- Frontend package scripts include `dev` and `build`.
- `routes/api.php` uses versioned API routes and Sanctum for protected route groups.
- `routes/web.php` groups application pages behind `auth` and `verified`.
- Database configuration supports MySQL, PostgreSQL, SQLite and SQL Server; default is MySQL.
- Migration listing includes core Laravel, real-estate and directory-related migrations.
- No live database was inspected; migration files do not establish which migrations have run.

## Prioritized next work
1. **P0 — Restore route integrity:** resolve missing API/web controller references and verify `php artisan route:list`.
2. **P0 — Establish PR CI:** run Composer install, route smoke test, PHPUnit/Pest, Pint, PHPStan and `npm run build` on pull requests.
3. **P1 — Security review:** trace tenant/organization ownership through middleware, policies, models, controllers, jobs, exports and file storage; add cross-tenant denial tests.
4. **P1 — Data integrity:** review Projects, Properties, Directory Entities, Ownerships and identity-document migrations/models; validate reversible migrations.
5. **P1 — Authentication:** verify login, registration, password reset, email verification, session invalidation, Sanctum token lifecycle and authorization.
6. **P2 — Documentation accuracy:** reconcile README claims with verified routes/modules.
7. **P2 — Product roadmap:** stabilize Contacts/Companies 360° first, then Projects 360° and Properties 360°.

## Not completed / requires a provisioned runtime
- `composer test`, `composer run-script analyse`, `composer lint`, `npm run build`, and `php artisan route:list` were not executed.
- No runtime bug was reproduced or fixed in this static audit.
- No database connection, migration status, production data, tenant isolation, deployment, or live security posture was verified.
- No production deployment or destructive operation was performed.

## Definition of next audit completion
Provision a disposable local/CI environment, execute the checks above, reproduce missing-controller route failures, implement focused fixes with regression tests, and open a separate reviewed PR. Keep production and user data untouched.


## CI runtime validation addendum (15 December 2026)

The initial static-only scope above has since been extended by GitHub Actions on the dedicated PR CI branch. These results are from an isolated GitHub-hosted runner using PHP 8.4, SQLite in-memory, and Node.js 24; they are not production checks.

Latest reviewed run: [49597782023](https://github.com/rattlescorpion/pfre-omni/actions/runs/49597782023).

| Check | Result |
|---|---|
| Composer dependency installation | Passed |
| `php artisan route:list --except-vendor` | Failed |
| `npm ci` and `npm run build` | Passed |
| PHPUnit/Pest suite | Passed (12 tests) |
| Pint changed-file check | Passed |
| Larastan/PHPStan | Failed (132 findings) |

### Confirmed route-registration failure

The route-list command fails with:

```text
Class "App\\Http\\Controllers\\Api\\Auth\\AuthApiController" does not exist
```

The route source also imports absent API controllers for CRM leads, inventory properties, finance invoices/journal entries, and HRMS payroll/attendance. The web route file imports absent FinanceController and DocumentController. These remain unresolved; no empty stubs or silent route removals have been added.

### Confirmed static-analysis baseline

The CI workflow now loads Larastan through `phpstan.neon` and explicitly analyses `app` and `tests`. It reports 132 findings, including missing Eloquent model classes, missing repository/service dependencies, undefined model/resource properties, and an always-falsy `$issues` check in EnvironmentValidator. Some missing model classes correspond to existing migrations (for example tasks, permissions, notifications, leave requests and property media); other model/service references do not yet have a clear schema/domain implementation. These require schema-aware repair, not suppressions or placeholder classes.

### CI workflow status

The dedicated PR workflow has been created in [PR #6](https://github.com/rattlescorpion/pfre-omni/pull/6), still draft/open. Frontend build and all 12 tests pass, but route registration and static analysis remain failing. npm reports 13 dependency audit advisories (3 moderate, 10 high); a separate review is tracked in [Issue #8](https://github.com/rattlescorpion/pfre-omni/issues/8).

### Updated completion state

- Runtime route integrity: **not complete**.
- Automated tests: **passing in CI**.
- Frontend production build: **passing in CI**.
- Changed-file formatting: **passing in CI**.
- Static analysis: **not complete; 132 findings**.
- Dependency security review: **not complete**.
- Production database, credentials, deployment, and live tenant isolation: **not tested or changed**.


## Schema and model contract verification addendum (15 December 2026)

A second source-level pass inspected the current `main` branch directly. The following findings are confirmed by the checked-in files, not inferred from PHPStan output alone.

| Area | Model/service expectation | Checked-in schema or tree evidence | Required resolution |
|---|---|---|---|
| Employees | `Employee` fillable/casts/relationships expect `emp_no`, `first_name`, `last_name`, `joining_date`, `confirmation_date`, `employment_type`, department and related HRMS attributes. | `2026_04_14_000005_create_employees_table.php` instead creates `employee_id`, `basic_salary`, `date_of_joining`, `employment_status`, `pan_number`, and `ifsc_code`; it does not define the model's expected name/date fields. | Agree on the canonical employee contract and inspect all consumers/data before adding a forward-only migration or revising the model. Do not rewrite an applied migration. |
| Property media | `Property::primaryMedia()` filters `property_media.is_primary` and references `PropertyMedia::class`. | `2026_04_14_000013_create_property_media_table.php` defines `is_featured`, described as the thumbnail flag. No `app/Models/PropertyMedia.php` exists in the inspected `main` tree. | Define media semantics (primary vs featured), implement the missing model against the actual table, and add relationship tests. Do not assume the two flags are interchangeable without confirming UI/business behavior. |
| CRM tasks | `TaskService` imports `App\\Repositories\\Crm\\TaskRepository` and calls `getUpcoming()`. | The recursive `main` tree contains no `app/Repositories` directory. | Inspect the tasks migration, Task model, controllers and all service callers; then implement a real repository or refactor the service to the established query/service pattern with tests. |
| Permissions | `User` uses Spatie `HasRoles` and also declares custom `roles()`, `permissions()`, `hasRole()`, and `hasPermission()` methods. | The repository includes a custom `permissions` migration and custom `user_roles`/user-permission relationship conventions, while Composer also installs `spatie/laravel-permission`. | Choose and document one authoritative permission model, inspect all migrations/config/seeds/callers, and plan a compatibility migration if needed. Avoid overriding package behavior without explicit intent. |

### Scope and safety

- These findings are from source files on `main`; no live database schema, applied migration history, production records, or deployed runtime was queried.
- The existing `PropertyInventoryTest` exercises a separate legacy property schema (`project_id`, `unit_number`, `carpet_area`, `base_price`) and does not cover the `PropertyMedia` relationship or prove the newer `Property` model contract.
- No model, migration, repository, controller, or production data was changed as part of this verification.
- These are now explicit prerequisites for resolving the 132 PHPStan findings. Do not add placeholder classes, blanket ignores, or edits to historical migrations merely to make CI green.
