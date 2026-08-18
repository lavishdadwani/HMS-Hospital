# Hospital Management System — API Contracts

**Document Status:** Living API Specification  
**Version:** 0.1  
**Last Updated:** 2026-08-12  
**Related Documents:** `PROJECT_CONTEXT.md`, `DOMAIN_MODEL.md`, `DATABASE_ERD.md`

---

# 1. Purpose

This document defines the HTTP API contract for the Hospital Management System.

The API is the boundary between:

```text
Web / Mobile / Admin UI
        ↓
HTTP API
        ↓
Application / Domain Services
        ↓
PostgreSQL
```

The API contract exists so that:

- frontend and backend can be developed independently
- AI coding agents have explicit implementation rules
- API behavior remains consistent across modules
- breaking changes are controlled
- authorization is enforced consistently
- errors are predictable
- future integrations can rely on stable contracts

---

# 2. Initial API Architecture

Initial backend style:

```text
REST API
+
JSON
+
HTTP
+
Versioned endpoints
```

Do not introduce GraphQL, gRPC, or microservices for the initial implementation.

The system should remain modular internally even though it starts as a modular monolith.

---

# 3. Base URL

Development:

```text
/api/v1
```

Example:

```text
GET /api/v1/patients
```

Production will eventually be exposed through a domain-specific API host.

Do not hardcode production domains into application code.

---

# 4. API Versioning

All public API endpoints must include a major version:

```text
/api/v1/...
```

A breaking contract change requires:

```text
/api/v2/...
```

Non-breaking additions should normally remain within the current version.

Examples of generally non-breaking changes:

```text
Adding an optional response field
Adding an optional request field
Adding a new endpoint
Adding a new filter
```

Potential breaking changes:

```text
Removing a field
Changing field type
Changing meaning of a field
Changing required/optional behavior
Changing authentication requirements
```

---

# 5. Content Type

Requests and responses use:

```http
Content-Type: application/json
```

unless an endpoint explicitly requires another content type.

File uploads will use:

```http
multipart/form-data
```

when required.

---

# 6. Authentication

The initial API uses token-based authentication.

Preferred architecture:

```text
Access Token
+
Refresh Token
```

The exact token mechanism can be finalized during implementation.

The backend must never trust:

```text
user_id
organization_id
facility_id
role
permissions
```

provided directly by the client as proof of identity or authorization.

These values must be derived from authenticated server-side context.

---

# 7. Authentication Context

After authentication, request context should conceptually contain:

```text
userId
organizationId
facilityId (optional)
roles
permissions
```

Example:

```ts
AuthContext {
  userId: UUID
  organizationId: UUID | null
  facilityId: UUID | null
  permissions: string[]
}
```

The actual implementation may use a richer internal object.

---

# 8. Tenant Context

For organization-scoped requests:

```text
organizationId
```

comes from authenticated context.

Do not accept:

```http
POST /patients

{
  "organizationId": "..."
}
```

as the authoritative tenant identifier.

If an administrative platform operation needs to select an organization, that must be an explicitly authorized operation.

---

# 9. Authorization

Authorization happens server-side.

Authentication answers:

> Who are you?

Authorization answers:

> What are you allowed to do?

Permission examples:

```text
patients.read
patients.create
patients.update

appointments.read
appointments.create
appointments.update
appointments.cancel
appointments.check_in

encounters.read
encounters.create
encounters.update

prescriptions.read
prescriptions.create

lab_orders.read
lab_orders.create
lab_results.read
lab_results.verify
lab_results.release

billing.read
billing.create
billing.refund

users.manage
roles.manage
audit_logs.read
```

---

# 10. Permission Naming Convention

Use:

```text
resource.action
```

Examples:

```text
patients.read
patients.create
patients.update
patients.merge

appointments.read
appointments.create
appointments.reschedule
appointments.cancel
appointments.check_in
```

Avoid vague permissions such as:

```text
admin
manage_everything
doctor_access
```

Permissions should represent capabilities.

---

# 11. Role-Based Access Control

Roles group permissions.

Example:

```text
RECEPTIONIST
    patients.read
    patients.create
    appointments.read
    appointments.create
    appointments.reschedule
    appointments.check_in

DOCTOR
    patients.read
    appointments.read
    encounters.read
    encounters.create
    encounters.update
    prescriptions.create
    lab_orders.create
    lab_results.read

LAB_TECHNICIAN
    lab_orders.read
    lab_results.create
    lab_results.update
    lab_results.verify

PHARMACIST
    prescriptions.read
    dispensations.create
    inventory.read
```

Actual production permissions must be reviewed against hospital workflows.

---

# 12. Scope-Based Authorization

A user may have permission at:

```text
organization
facility
department
```

Example:

```text
Doctor A
    organization = Hospital Group
    facility = Raipur Branch
    department = Cardiology
```

The authorization layer must evaluate both:

```text
permission
+
scope
```

Having:

```text
appointments.read
```

does not automatically mean the user can read appointments from every facility.

---

# 13. Standard Success Response

For a single resource:

```json
{
  "data": {
    "id": "uuid",
    "name": "Example"
  }
}
```

For a collection:

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Example"
    }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 100,
      "totalPages": 5
    }
  }
}
```

The API should remain consistent across modules.

---

# 14. Error Response

Standard error shape:

```json
{
  "error": {
    "code": "PATIENT_NOT_FOUND",
    "message": "Patient was not found.",
    "details": null,
    "requestId": "req_123"
  }
}
```

Validation example:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "One or more fields are invalid.",
    "details": {
      "phone": [
        "Invalid phone number."
      ]
    },
    "requestId": "req_123"
  }
}
```

Do not expose stack traces in production.

---

# 15. Error Codes

Error codes should be stable machine-readable identifiers.

Examples:

```text
UNAUTHORIZED
FORBIDDEN
VALIDATION_ERROR
RESOURCE_NOT_FOUND
RESOURCE_CONFLICT
DUPLICATE_RESOURCE

PATIENT_NOT_FOUND
PATIENT_ALREADY_EXISTS

APPOINTMENT_NOT_FOUND
APPOINTMENT_SLOT_UNAVAILABLE
APPOINTMENT_ALREADY_CANCELLED

BED_NOT_AVAILABLE

PRESCRIPTION_NOT_FOUND

LAB_ORDER_NOT_FOUND
LAB_RESULT_ALREADY_VERIFIED

INVOICE_NOT_FOUND
PAYMENT_FAILED
REFUND_NOT_ALLOWED
```

HTTP status codes communicate transport semantics.

Application error codes communicate domain semantics.

---

# 16. HTTP Status Codes

Use standard HTTP semantics.

```text
200 OK
201 Created
202 Accepted
204 No Content

400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
409 Conflict
422 Unprocessable Entity
429 Too Many Requests

500 Internal Server Error
503 Service Unavailable
```

Do not return `200` for every business failure.

---

# 17. Resource Naming

Use plural nouns.

Preferred:

```text
/patients
/providers
/appointments
/encounters
/prescriptions
/lab-orders
/invoices
```

Avoid:

```text
/getPatients
/createPatient
/bookAppointment
```

HTTP methods express the operation.

---

# 18. HTTP Methods

Use:

```text
GET
POST
PATCH
DELETE
```

Examples:

```text
GET    /patients
POST   /patients
GET    /patients/:id
PATCH  /patients/:id
```

Use action endpoints when the operation is a domain command that does not map cleanly to ordinary CRUD.

Examples:

```text
POST /appointments/:id/check-in
POST /appointments/:id/cancel
POST /lab-results/:id/verify
POST /lab-results/:id/release
POST /patients/:id/merge
```

---

# 19. PATCH vs PUT

Prefer:

```text
PATCH
```

for partial updates.

Example:

```http
PATCH /api/v1/patients/:id
```

```json
{
  "phone": "+91XXXXXXXXXX"
}
```

Do not require the client to send the complete patient object for a simple field update.

---

# 20. Pagination

Collection endpoints must support pagination when the result can become large.

Initial query convention:

```text
?page=1&pageSize=20
```

Example:

```text
GET /api/v1/patients?page=1&pageSize=20
```

Defaults:

```text
page = 1
pageSize = 20
```

Maximum:

```text
pageSize = 100
```

The backend must enforce the maximum.

---

# 21. Future Cursor Pagination

For high-volume endpoints, cursor pagination may later be introduced.

Candidates:

```text
audit logs
notifications
large clinical histories
inventory movements
```

Do not prematurely implement cursor pagination everywhere.

---

# 22. Sorting

Use:

```text
?sortBy=createdAt&sortOrder=desc
```

Only allow whitelisted sortable fields.

Never directly interpolate arbitrary client-provided column names into SQL.

Bad:

```text
ORDER BY ${req.query.sortBy}
```

Instead:

```text
allowedSortFields = {
    createdAt: "created_at",
    name: "name"
}
```

---

# 23. Filtering

Use query parameters.

Example:

```text
GET /patients?status=ACTIVE
```

Multiple filters:

```text
GET /appointments?
    providerId=...
    &facilityId=...
    &status=CONFIRMED
    &dateFrom=2026-08-01
    &dateTo=2026-08-31
```

Do not create separate endpoints for every filter combination.

---

# 24. Search

Search endpoints should use explicit query parameters.

Example:

```text
GET /patients?search=Lavish
```

The backend determines which fields are searchable.

Potential patient search fields:

```text
UHID
name
phone
email
patient identifier
```

Sensitive fields should not automatically become searchable.

---

# 25. Date and Time

API timestamps use ISO 8601.

Example:

```text
2026-08-12T09:30:00Z
```

Store timestamps as UTC.

For date-only concepts:

```text
2026-08-12
```

Examples:

```text
dateOfBirth
holidayDate
appointmentRecommendedDate
```

Do not convert date-only values into timestamps.

---

# 26. Timezone

Organization/facility timezone is configuration.

The backend should normalize persisted timestamps to UTC.

Scheduling calculations must use the relevant facility/organization timezone.

Example:

```text
Hospital timezone:
Asia/Kolkata

Doctor schedule:
09:00–17:00 local time
```

Do not treat hospital schedules as UTC clock values.

---

# 27. Request IDs

Every API request should have a request ID.

If supplied by a trusted gateway/client:

```http
X-Request-ID: req_123
```

Otherwise the backend generates one.

The request ID should be:

- returned in the response
- included in logs
- included in errors
- associated with relevant audit events

---

# 28. Idempotency

Critical create operations should support idempotency.

Examples:

```text
payments
appointments
patient registration
dispensing
external integrations
```

Client may send:

```http
Idempotency-Key: <unique-key>
```

The backend stores the result for the appropriate period and returns the same logical result for repeated requests.

This prevents duplicate operations caused by:

```text
network retry
browser retry
mobile retry
gateway retry
```

---

# 29. Optimistic Concurrency

Some resources should support version-based concurrency.

Example:

```json
{
  "version": 4,
  "notes": "Updated clinical note"
}
```

If the stored version is now:

```text
5
```

the update fails with:

```text
409 CONFLICT
```

This prevents silent overwrites.

Important candidates:

```text
clinical notes
lab results
patient demographics
appointments
inventory records
billing records
```

---

# 30. Auditability

Sensitive operations must generate audit events.

Examples:

```text
patient created
patient merged
clinical note signed
clinical note amended
lab result verified
lab result released
prescription created
appointment cancelled
invoice modified
refund issued
user role changed
```

Audit logging should happen server-side.

The client must never be able to claim:

```text
performedBy = doctor123
```

without authenticated authorization context.

---

# 31. Patient APIs

## Create Patient

```http
POST /api/v1/patients
```

Request:

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "dateOfBirth": "1995-03-20",
  "gender": "MALE",
  "phone": "+91XXXXXXXXXX",
  "email": "john@example.com"
}
```

Response:

```http
201 Created
```

```json
{
  "data": {
    "id": "uuid",
    "uhid": "ABC-000123",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

UHID is generated by the backend.

---

# 32. Search Patients

```http
GET /api/v1/patients?search=john&page=1&pageSize=20
```

Potential filters:

```text
status
gender
dateOfBirth
createdFrom
createdTo
```

Do not expose unrestricted database search.

---

# 33. Get Patient

```http
GET /api/v1/patients/:patientId
```

Returns patient demographic data.

It should not automatically return the entire medical history.

Clinical history should have dedicated endpoints.

---

# 34. Update Patient

```http
PATCH /api/v1/patients/:patientId
```

Example:

```json
{
  "phone": "+91XXXXXXXXXX",
  "email": "new@example.com"
}
```

Sensitive changes should generate audit events.

---

# 35. Patient Clinical Summary

```http
GET /api/v1/patients/:patientId/clinical-summary
```

Potential response sections:

```text
active diagnoses
current medications
recent encounters
recent lab results
allergies
upcoming appointments
```

The exact payload should be optimized for clinical workflows rather than dumping every underlying table.

---

# 36. Appointment APIs

## Create Appointment

```http
POST /api/v1/appointments
```

Request:

```json
{
  "patientId": "uuid",
  "providerId": "uuid",
  "facilityId": "uuid",
  "departmentId": "uuid",
  "appointmentTypeId": "uuid",
  "scheduledStart": "2026-08-15T09:30:00+05:30"
}
```

Backend must:

```text
validate patient
validate provider
validate facility
validate provider/facility relationship
validate appointment type
validate schedule
validate leave
validate exceptions
validate holiday
validate conflicts
create appointment transactionally
```

---

# 37. Appointment Availability

```http
GET /api/v1/appointments/availability
```

Example:

```text
?providerId=...
&facilityId=...
&appointmentTypeId=...
&date=2026-08-15
```

Response:

```json
{
  "data": {
    "date": "2026-08-15",
    "timezone": "Asia/Kolkata",
    "slots": [
      {
        "start": "2026-08-15T09:00:00+05:30",
        "end": "2026-08-15T09:30:00+05:30",
        "available": true
      }
    ]
  }
}
```

Availability is informational.

The final appointment creation must still be protected by database-level concurrency controls.

---

# 38. Reschedule Appointment

```http
POST /api/v1/appointments/:appointmentId/reschedule
```

Request:

```json
{
  "scheduledStart": "2026-08-15T11:00:00+05:30",
  "reason": "Patient requested a different time"
}
```

The operation must:

```text
validate new slot
+
update appointment
+
record appointment history
+
write audit event
```

all within the appropriate transaction.

---

# 39. Cancel Appointment

```http
POST /api/v1/appointments/:appointmentId/cancel
```

Request:

```json
{
  "reason": "Patient requested cancellation"
}
```

Do not delete the appointment.

Set:

```text
status = CANCELLED
```

and record history/audit information.

---

# 40. Check In

```http
POST /api/v1/appointments/:appointmentId/check-in
```

Response:

```json
{
  "data": {
    "appointmentId": "uuid",
    "checkedInAt": "2026-08-15T09:12:00Z",
    "queueEntryId": "uuid",
    "tokenNumber": "CARD-023"
  }
}
```

The operation must be idempotent or safely reject duplicate check-ins.

---

# 41. Queue APIs

```text
GET  /api/v1/queues
GET  /api/v1/queues/:queueId/entries
POST /api/v1/queue-entries/:id/call
POST /api/v1/queue-entries/:id/start
POST /api/v1/queue-entries/:id/complete
```

Queue transitions must be validated server-side.

Example:

```text
WAITING
   ↓
CALLED
   ↓
IN_SERVICE
   ↓
COMPLETED
```

Invalid transitions must fail.

---

# 42. Encounter APIs

## Create Encounter

```http
POST /api/v1/encounters
```

Request:

```json
{
  "patientId": "uuid",
  "providerId": "uuid",
  "facilityId": "uuid",
  "departmentId": "uuid",
  "appointmentId": "uuid",
  "encounterType": "OPD"
}
```

---

# 43. Clinical Notes

Create:

```http
POST /api/v1/encounters/:encounterId/notes
```

Update draft:

```http
PATCH /api/v1/clinical-notes/:noteId
```

Sign:

```http
POST /api/v1/clinical-notes/:noteId/sign
```

Amend:

```http
POST /api/v1/clinical-notes/:noteId/amend
```

Signed clinical notes should not be silently overwritten.

---

# 44. Vital Signs

```http
POST /api/v1/encounters/:encounterId/vitals
```

Example:

```json
{
  "temperature": {
    "value": 37.2,
    "unit": "C"
  },
  "heartRate": {
    "value": 78,
    "unit": "bpm"
  },
  "respiratoryRate": {
    "value": 16,
    "unit": "breaths/min"
  },
  "oxygenSaturation": {
    "value": 98,
    "unit": "%"
  }
}
```

The API should validate reasonable numeric ranges but should not attempt to diagnose the patient.

---

# 45. Diagnosis APIs

Add:

```http
POST /api/v1/encounters/:encounterId/diagnoses
```

Example:

```json
{
  "diagnosisId": "uuid",
  "diagnosisType": "PRIMARY"
}
```

---

# 46. Prescription APIs

Create:

```http
POST /api/v1/encounters/:encounterId/prescriptions
```

Example:

```json
{
  "items": [
    {
      "medicationId": "uuid",
      "dose": "500",
      "doseUnit": "mg",
      "route": "ORAL",
      "frequency": "TWICE_DAILY",
      "durationValue": 5,
      "durationUnit": "DAY",
      "instructions": "After food"
    }
  ]
}
```

Prescription history must be preserved.

---

# 47. Laboratory APIs

Create lab order:

```http
POST /api/v1/encounters/:encounterId/lab-orders
```

Request:

```json
{
  "items": [
    {
      "labTestId": "uuid"
    }
  ]
}
```

---

# 48. Enter Lab Results

```http
POST /api/v1/lab-orders/:labOrderId/results
```

Results must reference the correct order item.

---

# 49. Verify Lab Result

```http
POST /api/v1/lab-results/:labResultId/verify
```

Verification should record:

```text
verifiedBy
verifiedAt
```

The backend derives the verifier from authenticated context.

---

# 50. Release Lab Result

```http
POST /api/v1/lab-results/:labResultId/release
```

The system should enforce workflow rules such as:

```text
result exists
result is complete
result has been verified
user has release permission
```

---

# 51. Admission APIs

Create admission:

```http
POST /api/v1/admissions
```

Request:

```json
{
  "patientId": "uuid",
  "facilityId": "uuid",
  "admittingProviderId": "uuid"
}
```

Bed assignment:

```http
POST /api/v1/admissions/:admissionId/bed-assignments
```

The assignment must be protected against concurrent allocation of the same bed.

---

# 52. Discharge

```http
POST /api/v1/admissions/:admissionId/discharge
```

Request may eventually include:

```json
{
  "dischargeSummary": "...",
  "dischargeReason": "..."
}
```

Discharge should trigger appropriate bed release logic.

Do not rely on the frontend to release the bed separately.

---

# 53. Billing APIs

Create invoice:

```http
POST /api/v1/invoices
```

Get invoice:

```http
GET /api/v1/invoices/:invoiceId
```

Record payment:

```http
POST /api/v1/invoices/:invoiceId/payments
```

Refund:

```http
POST /api/v1/payments/:paymentId/refund
```

Financial operations require:

```text
authorization
+
transaction safety
+
idempotency
+
audit logging
```

---

# 54. Documents

Upload:

```http
POST /api/v1/documents
```

The initial implementation should preferably use:

```text
pre-signed object storage upload
```

rather than sending large files through the API server.

Metadata is persisted in PostgreSQL.

---

# 55. File Access

Do not expose permanent public URLs for medical documents.

Preferred:

```text
Authenticated request
        ↓
Authorization check
        ↓
Short-lived signed URL
        ↓
Object storage
```

---

# 56. API Security Rules

Never:

```text
trust organizationId from request body
trust userId from request body
trust role from request body
trust permissions from request body
return password hashes
return access tokens in normal API payloads
log passwords
log authentication secrets
log unnecessary clinical payloads
```

---

# 57. Input Validation

Validation occurs at the API boundary.

Validate:

```text
required fields
types
formats
lengths
ranges
enum values
UUID format
date/time format
```

Then domain services validate business rules.

Example:

API validation:

```text
scheduledStart is valid datetime
```

Domain validation:

```text
provider is available
```

---

# 58. Business Rule Separation

Do not put business rules exclusively inside controllers.

Bad:

```text
Controller
    500 lines of scheduling logic
```

Preferred:

```text
Controller
    ↓
Application Service
    ↓
Domain Service
    ↓
Repository
```

Controllers should coordinate HTTP concerns.

---

# 59. Recommended Backend Structure

Initial backend:

```text
src/
├── config/
├── common/
│   ├── errors/
│   ├── middleware/
│   ├── validation/
│   ├── auth/
│   └── logging/
│
├── modules/
│   ├── organizations/
│   ├── patients/
│   ├── providers/
│   ├── scheduling/
│   ├── encounters/
│   ├── prescriptions/
│   ├── laboratory/
│   ├── admissions/
│   ├── pharmacy/
│   └── billing/
│
├── database/
│   ├── migrations/
│   └── seeds/
│
└── server.ts
```

Do not create one giant:

```text
controllers/
services/
models/
```

directory containing the entire application.

Keep domain modules together.

---

# 60. Repository Rule

Controllers must not query PostgreSQL directly.

Preferred:

```text
Controller
    ↓
Application Service
    ↓
Repository
    ↓
Database
```

Repositories own persistence concerns.

Services own business workflows.

---

# 61. Transactions

A transaction belongs around the complete business operation.

Example appointment creation:

```text
BEGIN

validate references
check scheduling constraints
create appointment
create history
create audit event

COMMIT
```

If any critical step fails:

```text
ROLLBACK
```

---

# 62. Transaction Boundaries

Do not open one transaction for an entire HTTP request by default.

Transactions should correspond to atomic business operations.

This keeps:

- lock duration short
- database contention lower
- behavior easier to reason about

---

# 63. Appointment Booking Race Condition

The availability endpoint is not a reservation.

Two users can request:

```text
09:30
```

at the same time.

Both may see:

```text
available = true
```

Only the database-protected create operation decides the winner.

The losing request receives:

```http
409 Conflict
```

with:

```text
APPOINTMENT_SLOT_UNAVAILABLE
```

This is a critical architectural rule.

---

# 64. Inventory Race Condition

Never implement:

```text
SELECT quantity
UPDATE quantity = quantity - requested
```

without concurrency protection.

Preferred conceptual operation:

```sql
UPDATE inventory_balances
SET quantity = quantity - $requested
WHERE id = $id
  AND quantity - reserved_quantity >= $requested;
```

Then verify affected row count.

If:

```text
affectedRows = 0
```

the operation cannot safely proceed.

---

# 65. API Rate Limiting

Rate limiting should eventually apply to:

```text
login
password reset
OTP
search
public endpoints
file upload
high-cost reports
```

Do not apply identical limits to every endpoint.

---

# 66. Observability

Every request should be traceable through:

```text
requestId
userId
organizationId
endpoint
HTTP method
status code
duration
```

Do not log:

```text
password
access token
refresh token
unnecessary medical content
payment secrets
```

---

# 67. Health Endpoints

Internal health:

```http
GET /health
```

Readiness:

```http
GET /health/ready
```

Liveness:

```http
GET /health/live
```

Readiness should verify critical dependencies such as the database where appropriate.

---

# 68. API Documentation

Use OpenAPI for machine-readable API documentation.

Eventually generate:

```text
openapi.yaml
```

from the API contract/implementation.

Swagger UI or equivalent can be exposed in development/staging.

Production access should be protected.

---

# 69. API Testing Strategy

Every module should have:

## Unit tests

For:

```text
domain rules
services
validators
```

## Integration tests

For:

```text
database
repositories
transactions
authorization
```

## API tests

For:

```text
HTTP status
request validation
response shape
authorization
tenant isolation
```

## Concurrency tests

Especially:

```text
appointment booking
bed assignment
inventory decrement
payments
identifier generation
```

---

# 70. Tenant Isolation Tests

This is mandatory.

Example:

```text
Organization A patient:
PATIENT-A

Organization B user:
USER-B
```

Attempt:

```text
GET /patients/PATIENT-A
```

as Organization B.

Expected:

```text
404
```

or another deliberately chosen non-disclosing response.

Do not reveal that another tenant's resource exists.

---

# 71. Authorization Tests

Test:

```text
authenticated + authorized
authenticated + unauthorized
unauthenticated
wrong facility
wrong department
wrong organization
```

Do not test only happy paths.

---

# 72. API Contract Rules for AI Coding Agents

Any AI model working on this repository must:

1. Read `PROJECT_CONTEXT.md`.
2. Read `DOMAIN_MODEL.md`.
3. Read `DATABASE_ERD.md`.
4. Read this `API_CONTRACTS.md`.
5. Never invent a new entity when an existing domain entity applies.
6. Never bypass authorization.
7. Never trust tenant IDs from the client.
8. Never directly query the database from controllers.
9. Never delete clinical history casually.
10. Never weaken database constraints to make tests pass.
11. Never expose secrets.
12. Never change API contracts silently.
13. Update documentation when architectural behavior changes.
14. Add tests for new business rules.
15. Treat concurrency as a first-class concern.

---

# 73. API Change Process

When changing an API:

```text
1. Identify whether change is breaking
2. Update API contract
3. Update implementation
4. Update tests
5. Update OpenAPI
6. Update frontend consumers
7. Document migration if necessary
```

Do not silently break consumers.

---

# 74. First API Implementation Scope

Do not implement every endpoint immediately.

First implementation slice:

```text
Authentication
    ↓
Organizations
    ↓
Users / Roles / Permissions
    ↓
Patients
    ↓
Providers
    ↓
Appointment Types
    ↓
Provider Schedules
    ↓
Appointments
    ↓
Check-in / Queue
    ↓
Encounters
```

Then:

```text
Prescriptions
Laboratory
Admissions
Pharmacy
Billing
```

---

# 75. First Vertical Slice

The first end-to-end workflow should be:

```text
User logs in
    ↓
Receives authenticated context
    ↓
Searches patient
    ↓
Creates patient if necessary
    ↓
Selects provider
    ↓
Checks availability
    ↓
Books appointment
    ↓
Patient arrives
    ↓
Receptionist checks in
    ↓
Queue token generated
    ↓
Doctor opens encounter
    ↓
Doctor records vitals
    ↓
Doctor records diagnosis
    ↓
Doctor creates prescription
    ↓
Encounter completed
```

This workflow proves that the foundational architecture actually works.

---

# 76. API Definition of Done

An endpoint is not complete when the controller works.

It is complete when:

- request schema exists
- response schema exists
- authorization is defined
- tenant scope is enforced
- validation exists
- business rules exist
- database transaction is correct
- errors are standardized
- audit requirements are handled
- tests exist
- OpenAPI documentation exists

---

# 77. Final Architecture Rule

The API should remain boring and predictable.

```text
HTTP
 ↓
Validation
 ↓
Authentication
 ↓
Authorization
 ↓
Application Service
 ↓
Domain Rules
 ↓
Transaction
 ↓
Repository
 ↓
PostgreSQL
```

Avoid putting business logic in:

```text
React components
Angular components
controllers
SQL strings scattered throughout the codebase
```

---

# 78. What Comes Next

After this document, architecture design is considered sufficiently defined for the first implementation phase.

Next create the actual project:

```text
hospital-management-system/
│
├── PROJECT_CONTEXT.md
├── docs/
│   ├── DOMAIN_MODEL.md
│   ├── DATABASE_ERD.md
│   └── API_CONTRACTS.md
│
├── backend/
├── frontend/
└── README.md
```

Then implement the backend foundation:

```text
1. Initialize repository
2. Initialize backend
3. Configure TypeScript
4. Configure environment management
5. Configure PostgreSQL
6. Configure migrations
7. Configure logging
8. Configure error handling
9. Configure validation
10. Configure authentication foundation
11. Configure authorization foundation
12. Create first migration
13. Write first tests
```

Only after the foundation passes tests should the first business module be implemented.
