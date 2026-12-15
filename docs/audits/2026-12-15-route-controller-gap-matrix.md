# Route-to-controller gap matrix

Date: 15 December 2026  
Repository: `rattlescorpion/pfre-omni`  
Source of truth inspected: `routes/api.php`, `routes/web.php`, and `app/Http/Controllers` on `main`.

This matrix records the route contracts currently declared in source and whether their controller class exists. It is an implementation aid, not approval to remove or weaken a route.

## API routes

| Route group | Declared operations | Controller | Source-tree status |
|---|---|---|---|
| `/api/v1` authentication | POST `/login`, POST `/register`, POST `/logout` | `Api/Auth/AuthApiController` | **Missing** |
| Public property search | GET `/properties/search`, GET `/properties/{uuid}` | `Api/Inventory/PropertyApiController` | **Missing** |
| CRM leads | API resource CRUD | `Api/Crm/LeadApiController` | **Missing** |
| CRM eRegistrations | POST store, GET index/show | `Api/Crm/ERegistrationApiController` | Present |
| Inventory properties | API resource CRUD + POST block | `Api/Inventory/PropertyApiController` | **Missing** |
| Finance | GET invoices, POST journal entries | `Api/Finance/InvoiceApiController`, `JournalApiController` | **Both missing** |
| HRMS | GET payroll, POST attendance clock-in | `Api/Hrms/PayrollApiController`, `AttendanceApiController` | **Both missing** |

All routes except login/register/public property search are nested under Sanctum authentication, but implementation still needs explicit authorization policies, tenant/organization scoping, validation, rate limits and audit behavior.

## Web routes

| Route group | Declared operations | Controller | Source-tree status |
|---|---|---|---|
| Dashboard/settings/profile | GET dashboard/settings/profile | `DashboardController` | Present |
| Directory 360° | index/create/store/show; relationship, branch, ownership and address create/delete | `Directory/DirectoryEntityController` | Present |
| CRM leads | Resource CRUD plus assign/export | `LeadController` | Present |
| CRM tasks | Resource CRUD | `Crm/TaskController` | Present |
| CRM eRegistrations | Resource CRUD | `Crm/ERegistrationController` | Present |
| Inventory index/status | GET index, POST status update | `Inventory/InventoryController` | Present |
| Projects | index/create/store/show/edit/update | `ProjectController` | Present |
| Properties | index/create/store/show/edit/update/destroy | `PropertyController` | Present |
| Finance | invoice index/create, GST calculation, stamp-duty calculation, reports | `Finance/FinanceController` | **Missing** |
| HRMS employees | Resource CRUD | `Hrms/EmployeeController` | Present |
| Documents | templates, generate, archive | `DocumentController` | **Missing** |

## Runtime blocker

CI run [49597782023](https://github.com/rattlescorpion/pfre-omni/actions/runs/49597782023) confirms:

```text
Class "App\\Http\\Controllers\\Api\\Auth\\AuthApiController" does not exist
```

Laravel route listing stops at this first missing controller. The additional missing classes above were established by source-tree inspection; they may not all have been reached by runtime execution.

## Implementation order

1. **Authentication contract:** decide supported login/register flows, credential validation, throttling, Sanctum token issuance/revocation, email verification and session behavior.
2. **Property API:** map public search/show to existing Property model and visibility rules; keep internal fields and PII out of public serialization.
3. **CRM API:** reuse existing Lead and eRegistration domain services, Form Requests, policies and resource serializers; add tenant scoping and tests.
4. **Finance API/web:** do not invent invoice/journal logic; map to actual ledger, invoice and tax domain services and enforce accounting permissions.
5. **HRMS API:** map payroll and clock-in to validated employee/attendance/payroll domain workflows; never trust a user-supplied employee ID without authorization.
6. **Document generation:** verify storage authorization, template allowlists, file ownership, audit logs and download controls.

## Guardrails

- Do not create empty controller stubs or return fabricated success payloads.
- Do not remove or silently disable route groups without explicit product-owner approval.
- Do not expose PAN/Aadhaar, bank details, payroll, internal notes or cross-tenant records in public API resources.
- Every implementation must include feature tests for unauthenticated denial, unauthorized denial, tenant isolation, validation failures and successful permitted behavior.
- Keep schema migrations and production data untouched until separately reviewed and approved.
