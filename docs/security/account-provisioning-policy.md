# Omni 360° Account Provisioning Policy

**Status:** Accepted product decision  
**Decision date:** 2026-12-15  
**Scope:** All Omni 360° organizations and user accounts

## Decision

New accounts must be created by an authorized administrator. Public self-service registration is not permitted.

## Required behavior

1. Disable public account registration endpoints and UI entry points. Do not leave an unauthenticated registration route active.
2. Provide account creation only to authenticated administrators with the appropriate organization-scoped user-management permission.
3. Every created account must be assigned to an organization/tenant and receive explicitly assigned roles and permissions. Never trust organization IDs, roles, permissions, or account status supplied by an untrusted client.
4. Use a secure onboarding flow. Prefer a time-limited, single-use invitation or password-setup link; do not send plaintext or administrator-selected passwords.
5. Store only password hashes using Laravel's supported hashing facilities. Apply password reset token expiry, one-time use, throttling, and invalidation after use.
6. Suspended, disabled, or deleted accounts must be denied authentication and authorization. Revoke active personal access tokens/sessions when access is withdrawn.
7. Record auditable events for account creation, invitation, role/permission changes, suspension, reactivation, and revocation. Avoid logging passwords, invitation secrets, tokens, or sensitive personal data.
8. Protect account-management endpoints with authentication, organization scoping, authorization policies, validation, rate limits where appropriate, and regression tests.
9. The first administrator/bootstrap process must be explicit, controlled, and documented. Do not create a hard-coded default administrator or expose a public bootstrap endpoint.

## Security and migration constraints

- Existing users and PFRECRM data must be preserved; this decision does not authorize bulk account changes, password resets, or disabling existing accounts.
- Do not assume a single global administrator role is sufficient for a multi-tenant system. Enforce organization boundaries and least privilege.
- Do not implement account provisioning until the repository's actual user, organization, role, permission, invitation, and token schemas have been reconciled.
- Keep authentication responses generic enough to avoid account enumeration.
- Do not add paid identity services or dependencies without approval.

## Acceptance criteria

- Unauthenticated requests cannot register or create accounts.
- An authorized administrator can create an account only within an organization they administer.
- An administrator lacking the required permission cannot create accounts or elevate privileges.
- A new user can establish their own password through a valid, expiring, single-use onboarding flow.
- Expired/reused invitations fail safely.
- Suspended users cannot obtain new sessions/tokens; revocation invalidates existing access as designed.
- Tests cover authorization boundaries, tenant isolation, invitation lifecycle, validation, and audit events.
- No production data, existing account, or credential is modified as part of implementing this policy without separate approval.

## Implementation dependency

Before implementation, inspect and reconcile the current Laravel User model, organization/tenant relationship, Spatie/custom role and permission implementation, Sanctum token lifecycle, and existing migrations. Resolve the known mixed permission implementation before relying on it for administrator authorization.

## Repository audit blockers discovered before implementation

The current `main` branch contains pre-existing authentication/provisioning inconsistencies that must be resolved before enabling administrator account creation:

- `routes/api.php` exposes a public `POST /api/v1/register` route. The route references an `AuthApiController` that is absent from the inspected API controller tree. Remove/disable the public registration route as part of a tested route-contract change; do not create a placeholder controller.
- The same missing controller is also referenced by login/logout routes, so route registration currently fails before an authentication flow can be considered operational.
- `UserPolicy` assumes `tenant_id` exists on users, but the inspected original users-table migration does not define it and the `User` model's fillable list does not include it. The policy's tenant comparisons are therefore not backed by the inspected schema. Confirm the intended tenant model and all later migrations/live migration state before changing schema.
- `User` imports Spatie `HasRoles` but also declares its own `roles()`, `permissions()`, and `hasRole()` methods. These conflict with Spatie's role/permission contract; the custom pivots (`user_roles`, `user_permissions`) also differ from Spatie's conventional tables. Select one authoritative implementation and reconcile it deliberately.
- Role names are inconsistent across the inspected policy and seeders (including different casing and naming conventions). The authorization vocabulary must be normalized through a reviewed data migration, not by assuming current names.
- Three inspected seeders contain hard-coded account credential literals or create default user accounts: `database/seeders/DatabaseSeeder.php`, `database/seeders/AdminSeeder.php`, and `database/seeders/UserSeeder.php`. Do not execute these seeders against production. Replace credential literals with an explicit, environment-gated, one-time bootstrap process that requires secrets supplied outside source control; do not disclose or reuse any repository-embedded credentials. If any embedded credentials may have been used in a real environment, rotate them immediately through the approved account recovery process.
- The seeders use different administrator identities, role models, and role naming conventions. The initial administrator bootstrap must be reconciled with the actual PFRE owner account and existing production users before any account changes.

These findings are static source observations only. No database, deployed environment, existing account, or credential was accessed or changed.
