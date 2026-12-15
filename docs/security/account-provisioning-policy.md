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
