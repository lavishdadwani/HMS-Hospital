# HospitalOS — AI Engineering Instructions

## 1. Project

HospitalOS is a production-oriented, multi-tenant Hospital Management System (HMS).

The system is designed to support:

* Hospitals
* Clinics
* Diagnostic centers
* Hospital groups
* Multiple facilities under one organization

The application must be designed for extensibility, security, auditability, and maintainability.

---

## 2. Current Documentation Set

This is the actual, current file inventory — do not assume any other document exists until it appears here.

```text
AGENTS.md                          this file — AI engineering rules
PROJECT_CONTEXT.md                 product context, scope, and roadmap
USER_ROLES_AND_PERMISSIONS.md      full role catalog and permission matrix
docs/DOMAIN_MODEL.md               canonical domain model (all business domains)
docs/DATABASE_ERD.md               conceptual entity/relationship design
docs/API_CONTRACTS.md              REST API conventions and contracts
```

`SYSTEM_ARCHITECTURE.md` (deployment/infra architecture) does not exist yet. Do not reference it as if it does; write it when that layer is actually being designed.

---

# 3. Source of Truth

Before implementing a feature, inspect the relevant documentation.

Documentation hierarchy:

```text
AGENTS.md
    ↓
PROJECT_CONTEXT.md
    ↓
USER_ROLES_AND_PERMISSIONS.md
    ↓
docs/DOMAIN_MODEL.md
    ↓
docs/DATABASE_ERD.md
    ↓
docs/API_CONTRACTS.md
    ↓
System architecture (not yet written)
    ↓
Implementation
```

When implementation conflicts with documentation, do not silently choose one.

Identify the conflict and resolve it before making architectural changes.

---

# 4. Core Architecture Principle

HospitalOS is a domain-oriented application.

Business logic must be organized around domains rather than generic technical layers.

Preferred:

```text
modules/
    patients/
    appointments/
    encounters/
    laboratory/
    radiology/
    pharmacy/
    billing/
```

Avoid creating a giant shared service containing unrelated hospital functionality.

---

# 5. Domain Ownership

Every important business entity must have one clear owner. The authoritative list of domains and what each owns lives in `docs/DOMAIN_MODEL.md` (§29, Domain Ownership). Examples:

```text
Patient
    → Patient domain

Appointment
    → Appointment domain

Encounter
    → Encounter domain

Clinical Note
    → Clinical domain

Prescription
    → Prescription domain

Lab Result
    → Laboratory domain

Radiology Report
    → Radiology domain

Inventory Transaction
    → Inventory domain

Invoice
    → Billing domain

Payment
    → Billing domain

Insurance Claim
    → Insurance domain
```

Other domains may reference an entity but must not directly manipulate another domain's internal database tables.

---

# 6. Multi-Tenancy

HospitalOS is multi-tenant.

The primary tenant boundary is:

```text
Organization
```

A typical hierarchy is:

```text
Organization
    ↓
Facility
    ↓
Department
    ↓
Ward / Room / Bed
```

An organization may operate multiple facilities.

Examples:

```text
Hospital
Clinic
Diagnostic Center
Pharmacy
```

All tenant-scoped data must be protected against cross-organization access.

Never assume that frontend filtering provides sufficient tenant isolation.

Tenant authorization must be enforced server-side.

---

# 7. Organization vs Facility

Do not use `Hospital` as the universal top-level entity.

The model is:

```text
Organization
    ↓
Facility
```

A facility may represent:

```text
HOSPITAL
CLINIC
DIAGNOSTIC_CENTER
PHARMACY
OTHER
```

This allows a healthcare organization to operate multiple types of facilities.

---

# 8. Patient Domain

The Patient domain owns patient identity, demographic information, and consent.

Patient includes concepts such as:

```text
UHID
Name
Date of birth
Gender
Contact information
Addresses
Emergency contacts
Identifiers
Status
Consent records
```

Patient does NOT own:

```text
Appointments
Diagnoses
Clinical notes
Prescriptions
Lab results
Radiology reports
Invoices
Payments
Admissions
```

Those belong to their respective domains.

---

# 9. Patient Identity

Use two concepts:

```text
Internal ID
    → UUID

Hospital-facing identifier
    → UHID
```

Do not use the UHID as the database primary key.

UHID uniqueness should be scoped appropriately to the organization/facility model.

---

# 10. Medical Data

Do not place clinical information inside the Patient entity simply because it relates to the patient.

Use references:

```text
Patient
    ↓
Encounter
    ↓
Clinical Data
```

The patient is the identity anchor, not a container for the entire medical record.

---

# 11. Data Deletion

Do not destructively delete important hospital records.

Prefer:

```text
Archive
Merge
Deactivate
Void
Cancel
Reverse
Refund
Withdraw (for consent)
```

depending on the domain.

Historical records must remain traceable.

---

# 12. Patient Merge

Duplicate patient records may need to be merged.

A merge must:

* Preserve historical information
* Preserve audit history
* Record the source patient
* Record the destination/master patient
* Never silently delete clinical history

---

# 13. Consent and Patient Safety

Two categories of rule exist purely to protect the patient, not the business, and must be enforced server-side before an action proceeds — not only surfaced as a UI warning:

* **Consent** — an action requiring patient consent (a procedure, a data share, research inclusion) must check for a valid, unexpired, non-withdrawn consent record before proceeding.
* **Allergy / drug-interaction checking** — finalizing a prescription must check the patient's active allergy records and current medications before it is finalized. An override must be recorded with actor and reason.

See `docs/DOMAIN_MODEL.md` §6 (Consent), §9 (Allergy & Drug-Interaction Checking), and §7 (Provider Credentialing — the equivalent check on the prescriber's side).

---

# 14. Auditability

Important actions must be auditable.

Examples:

```text
Patient creation
Patient updates
Patient merge
Consent granted/withdrawn
Permission changes
Clinical record changes
Prescription overrides (allergy/interaction alerts)
Billing actions
Payment actions
Inventory adjustments
Credential status changes
```

Do not rely only on `created_at` and `updated_at`.

A dedicated audit mechanism will exist.

---

# 15. Events

Events represent facts that have already happened.

Good:

```text
PatientRegistered
AppointmentCreated
PaymentReceived
MedicineDispensed
```

Bad:

```text
RegisterPatient
CreateAppointment
ReceivePayment
DispenseMedicine
```

The second category represents commands.

---

# 16. Cross-Domain Communication

Prefer:

```text
API / domain service
```

for operations requiring an immediate response.

Prefer:

```text
Domain Event
```

for asynchronous side effects.

Example:

```text
PaymentReceived
    ↓
Notification
Analytics
Receipt
```

Do not make unrelated modules directly access each other's database tables.

---

# 17. Idempotency

Event consumers must be designed to handle duplicate event delivery safely.

An event such as:

```text
PaymentReceived
```

must not result in two payments, invoices, notifications, or other duplicate side effects simply because the event was delivered twice.

---

# 18. Transactions

Keep transactions within appropriate domain boundaries.

Do not create enormous transactions spanning unrelated modules unless explicitly justified.

Use events, retries, and idempotency where asynchronous workflows are more appropriate.

---

# 19. Security

Security is a backend responsibility.

Never rely solely on:

```text
Frontend route guards
Hidden UI buttons
Frontend role checks
```

The backend must independently validate:

```text
Authentication
Authorization
Tenant access
Resource ownership
Permission
Provider credential validity (for gated clinical actions)
```

---

# 20. Sensitive Information

Healthcare data may be sensitive.

Do not expose sensitive information unnecessarily.

Use:

```text
Least privilege
Access control
Audit logging
Encryption where appropriate
Masking where appropriate
```

Sensitive identifiers should not automatically be returned in full to every user.

---

# 21. Database Changes

Before changing the database:

1. Understand the domain.
2. Update the appropriate domain documentation (`docs/DOMAIN_MODEL.md`).
3. Define relationships and constraints.
4. Consider indexes.
5. Consider tenant isolation.
6. Consider migration safety.
7. Update migrations.
8. Update tests.

Do not randomly add columns to solve a frontend problem.

---

# 22. API Design

APIs must represent business operations, not simply database CRUD.

Prefer meaningful operations such as:

```text
Register Patient
Book Appointment
Check In Patient
Create Encounter
Dispense Medication
Verify Lab Result
Record Consent
Receive Payment
```

rather than exposing unrestricted database-style operations. See `docs/API_CONTRACTS.md` for the established conventions (versioning, envelopes, pagination, idempotency, optimistic concurrency).

---

# 23. Validation

Validation must exist at the backend boundary.

Frontend validation improves UX but is not a security boundary.

Business invariants must be enforced server-side.

---

# 24. Error Handling

Do not expose raw database errors to clients.

Use consistent application-level errors.

Errors should contain enough information for clients to respond appropriately without exposing internal implementation details.

---

# 25. No Premature Microservices

Start with a modular architecture.

Do not introduce microservices merely because the project is large.

A modular monolith is the default unless there is a concrete architectural reason to split a domain into a separate service.

---

# 26. No Premature Infrastructure

Do not introduce:

```text
Kubernetes
Kafka
Elasticsearch
Multiple databases
Complex service meshes
```

without a demonstrated requirement.

Start simple and design clear boundaries so the system can evolve.

---

# 27. Documentation Rule

When an architectural decision changes, update the relevant documentation.

Important architectural decisions should be recorded as ADRs.

Example:

```text
docs/architecture/ADR/
```

---

# 28. Implementation Rule

Do not implement an entire hospital system at once.

Use vertical slices.

Example:

```text
Patient Registration
    ↓
API
    ↓
Database
    ↓
Authorization
    ↓
Audit
    ↓
Frontend
    ↓
Tests
```

A feature should be functional end-to-end before moving to the next major workflow. The staged slice/phase plan lives in `PROJECT_CONTEXT.md` / `docs/API_CONTRACTS.md` — do not maintain a second, competing roadmap elsewhere.

---

# 29. Testing

Business rules require tests.

At minimum, important domains should have:

```text
Unit tests
Integration tests
API tests
Authorization tests
Tenant isolation tests
```

Critical workflows should also have end-to-end tests.

---

# 30. Code Quality

Prefer:

```text
Readable code
Small modules
Explicit business rules
Strong typing
Clear naming
Testable services
Predictable error handling
```

Avoid:

```text
God classes
God services
Circular dependencies
Hidden side effects
Magic constants
Duplicate business logic
```

---

# 31. Dependency Rule

Before introducing a new package:

1. Check whether the existing stack already solves the problem.
2. Evaluate maintenance and security.
3. Check whether the package is actively maintained.
4. Avoid dependencies that provide unnecessary complexity.

Do not add libraries merely for convenience.

---

# 32. AI Coding Agent Behavior

Before making substantial changes:

1. Read the relevant documentation.
2. Identify the owning domain.
3. Identify affected entities.
4. Identify affected APIs.
5. Identify security implications.
6. Identify migration implications.
7. Implement the smallest correct change.
8. Run relevant tests.
9. Update documentation if architecture changed.

Never silently redesign the architecture.

If a requested implementation conflicts with an architectural rule, explain the conflict before making a major architectural change.

---

# 33. Current Development Status

The project is currently in the architecture/design phase.

Completed conceptual work:

```text
✓ Domain-oriented architecture
✓ Core module boundaries (all domains — clinical, operational, financial, platform)
✓ Patient domain, including consent
✓ Provider domain, including credentialing
✓ Organization / Facility / Department / Ward / Room / Bed hierarchy
✓ Multi-tenant direction
✓ Full domain model (docs/DOMAIN_MODEL.md)
✓ Conceptual database ERD (docs/DATABASE_ERD.md)
✓ API conventions and contracts (docs/API_CONTRACTS.md)
✓ Role and permission matrix (USER_ROLES_AND_PERMISSIONS.md)
```

Currently designing:

```text
→ System architecture (deployment, infra, hosting)
→ Detailed database schema/migrations for the domains added in DOMAIN_MODEL.md v0.2
   (Consent, Allergy/Drug-Interaction, Provider Credentialing, Radiology, Nursing,
   Emergency, Surgery/OT, Blood Bank, Insurance/Claims, Reporting & Analytics)
```

Do not begin implementation of a module until its domain boundaries are reflected in both `docs/DOMAIN_MODEL.md` and `docs/DATABASE_ERD.md`.

---

# 34. Current Immediate Goal

The immediate goal is to extend the database ERD and API contracts to cover the domains most recently added to the domain model — prioritized by patient-safety and legal impact:

```text
1. Consent (patient domain)
2. Allergy / Drug-Interaction checking (clinical domain)
3. Provider Credentialing (provider domain)
```

then the remaining new domains (Radiology, Nursing, Emergency, Surgery/OT, Insurance/Claims, Reporting & Analytics), with Blood Bank deliberately last, pending clinical/regulatory validation.

After that:

```text
System architecture
    ↓
Implementation (vertical slices, per PROJECT_CONTEXT.md)
```

---

# 35. Guiding Principle

HospitalOS should be built as a system of well-defined healthcare business domains.

The goal is not to produce the largest number of features.

The goal is to produce a system that is:

```text
Correct
Secure
Auditable
Maintainable
Extensible
Performant
Multi-tenant
Clinically workflow-aware
```

When in doubt:

> Preserve domain boundaries and business correctness over implementation convenience.
