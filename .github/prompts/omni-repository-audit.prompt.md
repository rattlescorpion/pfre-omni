# Omni 360° — Initial Repository Audit and Stabilization

## Role
Act as the repository's principal engineer and independent QA/security reviewer. Follow `.github/copilot-instructions.md`, `AGENTS.md`, and the relevant specialist agent instructions.

## Objective
Perform a comprehensive, evidence-based audit of `rattlescorpion/pfre-omni` and prepare the safest high-value next implementation steps. The aim is to stabilize the existing PFRECRM successor platform and make it ready for incremental Omni 360° development—not to rewrite it.

## Phase 1 — Establish repository and environment facts
1. Inspect the current branch, working tree, recent commits, repository structure, and existing open issues/PRs.
2. Read README, AGENTS, Copilot instructions, composer/package manifests, environment example (never reveal secrets), routes, migrations, models, middleware, policies, services, tests, and CI workflows.
3. Identify the actual PHP/Laravel/frontend/database/cache/auth stack from code and deployment configuration. Explicitly reconcile documentation differences (including MySQL versus PostgreSQL/Neon) without changing infrastructure.
4. Identify existing modules and distinguish implemented, partial, stubbed, duplicated, and undocumented functionality.

## Phase 2 — Audit critical risk areas
Review:
- Authentication, session handling, password reset, MFA, and authorization.
- Tenant/organization isolation across controllers, models, policies, jobs, exports, APIs, and file storage.
- Contacts/Companies/Projects/Properties relationships and data ownership.
- Database migrations, foreign keys, indexes, soft deletes, audit trails, and data integrity.
- API validation, mass assignment, rate limiting, error handling, and response consistency.
- File upload/download security and document access.
- Secrets/configuration handling and dependency health.
- Frontend navigation, responsive behavior, accessibility, and build configuration.
- Queue/scheduler behavior, logging, backup assumptions, and deployment workflow safety.

## Phase 3 — Execute safe checks
Run the checks supported by the available environment:
- composer test
- composer run-script analyse
- composer lint
- npm run build
- targeted tests for any confirmed defect

Do not install or upgrade packages, connect to production, expose secrets, or run destructive commands merely to complete the audit. If checks cannot run, record the exact missing dependency/service/permission.

## Phase 4 — Fix only verified, low-risk defects
You may fix focused, reversible defects on a feature branch. Add regression tests and rerun relevant checks. Do not perform destructive database changes, broad refactors, production changes, or deployment workflow modifications. Do not change database engines or tenant architecture as part of this audit.

## Phase 5 — Deliver audit report and backlog
Create a concise report with:
1. Executive summary and repository/branch/commit audited.
2. Actual technology stack and documentation discrepancies.
3. Findings classified Critical / High / Medium / Low, each with file path and evidence.
4. Safe fixes implemented, with tests and results.
5. Risks requiring owner approval.
6. Prioritized implementation backlog with dependencies and acceptance criteria.
7. Recommended next module milestone, considering Contacts 360°, Companies 360°, Projects 360°, and Properties 360°.
8. Explicit statement of anything not inspected or not verified.

## Definition of done
The audit is complete only when findings are evidence-based, safe fixes have regression coverage where practical, checks have truthful results, and a prioritized backlog is ready. Do not claim full application security, production readiness, or successful deployment based solely on static inspection.
