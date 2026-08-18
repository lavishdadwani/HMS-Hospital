# Hospital Management System — Project Context & Engineering Blueprint

**Document Status:** Living Architecture Document  
**Version:** 0.1  
**Purpose:** Source of truth for human developers and AI coding agents  
**Last Updated:** 2026-08-12

---

# 1. Project Overview

We are building a modern, modular, multi-tenant **Hospital Management System (HMS)**.

The system is intended to support hospitals, clinics, diagnostic centers, and healthcare organizations through one extensible platform.

This is not intended to be a simple CRUD application.

The system must be designed as a serious healthcare software platform with:

- clear domain boundaries
- multi-tenant data isolation
- role-based access control
- auditability
- clinical record integrity
- extensibility
- transactional consistency
- strong API boundaries
- maintainable frontend/backend architecture
- security and privacy by design

The initial implementation should be pragmatic and MVP-friendly, but the underlying domain model must not create technical debt that prevents future expansion.

---

# 2. Product Vision

The long-term product should provide a unified operational platform covering:

1. Organization management
2. Facility management
3. Department management
4. Staff and provider management
5. Identity and access management
6. Patient registration
7. Patient identifiers
8. Appointment and scheduling
9. OPD workflows
10. Encounter management
11. Clinical documentation
12. Vitals
13. Diagnosis
14. Prescription
15. Laboratory
16. Pharmacy
17. Inpatient / admission management
18. Bed management
19. Billing
20. Payments
21. Insurance
22. Inventory
23. Procurement
24. Reporting and analytics
25. Notifications
26. Audit and compliance
27. Patient portal
28. Provider portal
29. Integrations

Not all modules will be implemented immediately.

We will build them incrementally while preserving clean domain boundaries.

---

# 3. Product Differentiation

The product should eventually stand out through:

- excellent user experience
- fast workflows
- configurable hospital operations
- strong interoperability
- granular permissions
- multi-facility support
- real-time operational dashboards
- good auditability
- extensible architecture
- automation
- intelligent search
- useful analytics
- AI-assisted workflows where appropriate
- mobile-friendly interfaces
- API-first architecture

AI must not be allowed to make autonomous clinical decisions.

AI features should assist users, summarize information, detect operational patterns, or automate administrative work while keeping humans responsible for clinical decisions.

---

# 4. Core Architectural Principles

These principles are non-negotiable unless an Architecture Decision Record explicitly changes them.

## 4.1 Domain-first design

Model real healthcare concepts explicitly.

Avoid giant generic tables such as:

    records
    entities
    data
    clinical_events

unless there is a specific architectural reason.

Prefer explicit domain entities:

    Patient
    Encounter
    Appointment
    Prescription
    LabOrder
    LabResult
    Admission
    Invoice

---

## 4.2 Person != Patient != Employee != Provider != User

These concepts must remain separate.

### Person

Represents the human being.

### Patient

Represents that person's healthcare relationship with an organization.

### Employee

Represents an employment relationship with an organization.

### Provider

Represents a person who can provide healthcare services.

### User

Represents an authenticated software account.

A person may have multiple relationships.

Example:

    Person
      ├── Patient
      ├── Employee
      └── Provider
             └── User

Do not collapse these concepts into one users table.

---

# 5. Multi-Tenancy

The platform is designed as a multi-tenant system.

The main hierarchy is:

    Organization
       |
       +-- Facilities
       |      |
       |      +-- Departments
       |      +-- Wards
       |      +-- Rooms
       |      +-- Beds
       |
       +-- Patients
       +-- Employees
       +-- Providers
       +-- Users

An organization is the primary tenant boundary.

Every tenant-owned entity should carry an `organization_id` where appropriate.

---

# 6. Tenant Isolation Rule

A user must never be able to access another organization's data simply by changing an ID in a URL or request body.

Bad:

    GET /patients/P123

    Patient.findById(P123)

Correct conceptual behavior:

    current_user.organization_id
             +
    requested resource ID

The repository/service layer must enforce tenant scope.

The database should also contain appropriate constraints and indexes to support safe tenant-scoped queries.

Never trust the client to provide a valid organization ID.

The server derives the organization context from authenticated identity and authorized scope.

---

# 7. Organization Model

Core organization entity:

    organizations
    --------------------------
    id
    name
    legal_name
    code
    status
    timezone
    locale
    created_at
    updated_at

Potential statuses:

    ACTIVE
    SUSPENDED
    INACTIVE

Do not add fields merely because they might be useful later.

---

# 8. Facility Model

An organization may operate multiple facilities.

Example:

    ABC Healthcare
       |
       +-- ABC Hospital Raipur
       +-- ABC Clinic Raipur
       +-- ABC Diagnostic Center

Conceptual table:

    facilities
    --------------------------
    id
    organization_id
    name
    code
    facility_type
    status
    address
    created_at
    updated_at

A facility belongs to exactly one organization.

---

# 9. Department Model

Departments belong to facilities.

Examples:

    Cardiology
    Neurology
    Emergency
    Radiology
    Pathology
    Pharmacy
    Billing

Conceptual relationship:

    Organization
        |
        Facility
            |
            Department

A department should not contain provider-specific business logic.

---

# 10. Ward / Room / Bed

Physical care infrastructure:

    Facility
       |
       +-- Ward
             |
             +-- Room
                   |
                   +-- Bed

Examples:

    Ward: ICU
    Room: ICU-101
    Bed: ICU-101-A

Bed status may eventually include:

    AVAILABLE
    OCCUPIED
    RESERVED
    BLOCKED
    CLEANING
    OUT_OF_SERVICE

Do not mix bed status with patient admission status.

---

# 11. Identity Model

The identity foundation is:

    PERSON
       |
       +-- PATIENT
       |
       +-- EMPLOYEE
       |
       +-- PROVIDER
       |
       +-- USER

## Person

Conceptual fields:

    id
    first_name
    middle_name
    last_name
    date_of_birth
    gender
    phone
    email
    status
    created_at
    updated_at

Contact information may later move into a dedicated contact model if requirements demand it.

Do not prematurely over-normalize the model.

---

# 12. Patient Model

Patient represents a person's healthcare relationship with an organization.

Conceptual:

    patients
    --------------------------
    id
    person_id
    organization_id
    uhid
    status
    registered_at
    created_at
    updated_at

Important constraint:

    UNIQUE(organization_id, uhid)

UHID is organization-scoped rather than globally unique.

Example:

    ABC Healthcare -> ABC-000123
    XYZ Healthcare -> XYZ-000123

can both exist.

---

# 13. Patient Identifiers

Do not put every possible identifier directly on patients.

Avoid:

    patients.abha_id
    patients.passport_number
    patients.insurance_id
    patients.external_id
    ...

Instead use:

    patient_identifiers
    --------------------------
    id
    patient_id
    identifier_type
    identifier_value
    issuing_authority
    is_primary
    created_at

The exact uniqueness rules should depend on identifier type and organizational scope.

Potential identifiers:

    UHID
    ABHA
    INSURANCE
    PASSPORT
    EXTERNAL_HOSPITAL_ID
    OTHER

Sensitive identifiers must receive appropriate security and access controls.

---

# 14. Patient Merge

Patients should not be physically deleted merely because duplicate records are discovered.

Example:

    Patient P100
        |
        +-- merged into --> Patient P001

Use a merge history concept:

    patient_merge_history
    --------------------------
    id
    source_patient_id
    target_patient_id
    merged_at
    merged_by
    reason

Merged records remain traceable.

---

# 15. Employee Model

Employee represents employment with an organization.

Conceptual:

    employees
    --------------------------
    id
    person_id
    organization_id
    employee_code
    joining_date
    employment_type
    status
    created_at
    updated_at

Example employment types:

    FULL_TIME
    PART_TIME
    CONTRACT
    CONSULTANT
    OTHER

Employee status should support historical lifecycle.

Example:

    ACTIVE
    ON_LEAVE
    TERMINATED
    INACTIVE

Do not delete historical employees.

---

# 16. Provider Model

Provider represents someone who can provide healthcare services.

Potential provider types:

    DOCTOR
    NURSE
    TECHNICIAN
    THERAPIST
    PSYCHOLOGIST
    OTHER

Conceptual:

    providers
    --------------------------
    id
    person_id
    organization_id
    provider_type
    license_number
    status
    created_at
    updated_at

A provider may or may not be an employee.

Example:

    Visiting Consultant
        Person
          |
        Provider
          |
        no Employee record required

A provider may also have a User account.

---

# 17. Provider Specialties

Provider and specialty are separate concepts.

A provider may have multiple specialties.

Example:

    Provider
       |
       +-- Cardiology
       +-- Interventional Cardiology

Use a many-to-many relationship where appropriate.

Do not store a comma-separated specialty string.

---

# 18. Provider-Facility Assignment

Providers may work at multiple facilities.

Do not put a single `facility_id` directly on providers.

Use an assignment relationship.

Conceptual:

    provider_facilities
    --------------------------
    provider_id
    facility_id
    department_id
    status
    start_date
    end_date

This supports:

    Dr. Amit
       |
       +-- Hospital A / Cardiology
       +-- Clinic B / Cardiology

---

# 19. User Model

User represents an authenticated software account.

Conceptual:

    users
    --------------------------
    id
    person_id
    organization_id
    username
    email
    password_hash
    status
    last_login_at
    created_at
    updated_at

Never store plaintext passwords.

Not every person needs a user account.

Not every employee needs a user account.

Some system/integration accounts may not map directly to a normal employee.

---

# 20. Authentication vs Authorization

These must remain separate.

## Authentication

Answers:

    Who are you?

Examples:

    password
    MFA
    OTP
    SSO
    session
    token

## Authorization

Answers:

    What are you allowed to do?

Examples:

    roles
    permissions
    organization scope
    facility scope
    department scope

Never use authentication concepts as authorization rules.

---

# 21. Role-Based Access Control

The first authorization model is RBAC.

Core structure:

    User
      |
    UserRole
      |
    Role
      |
    RolePermission
      |
    Permission

Example roles:

    PLATFORM_ADMIN
    ORGANIZATION_ADMIN
    FACILITY_ADMIN
    DOCTOR
    NURSE
    RECEPTIONIST
    LAB_TECHNICIAN
    PHARMACIST
    ACCOUNTANT

Roles should represent application access, not necessarily professional identity.

---

# 22. Permissions

Permissions should represent actions.

Examples:

    patients.read
    patients.create
    patients.update

    appointments.read
    appointments.create
    appointments.update
    appointments.cancel

    encounters.read
    encounters.create
    encounters.update

    prescriptions.create

    lab_orders.read
    lab_orders.create

    lab_results.read
    lab_results.create
    lab_results.verify
    lab_results.release

    billing.read
    billing.create

Do not hardcode authorization everywhere like:

    if role == "doctor"

Prefer permission checks.

---

# 23. Authorization Scope

RBAC alone is not sufficient.

A doctor with:

    patients.read

should not automatically see every patient in every hospital.

Initial scope model:

    PLATFORM
    ORGANIZATION
    FACILITY
    DEPARTMENT

Example:

    Platform Admin
        scope = PLATFORM

    Hospital Admin
        scope = ORGANIZATION

    Facility Manager
        scope = FACILITY

    Department Head
        scope = DEPARTMENT

Start with RBAC + scope.

Do not build a giant ABAC policy engine prematurely.

---

# 24. Role Assignment History

Role changes must be auditable.

Conceptual:

    user_role_assignments
    --------------------------
    id
    user_id
    role_id
    scope
    organization_id
    facility_id
    department_id
    assigned_at
    revoked_at
    assigned_by

Example:

    January -> Receptionist
    June    -> Hospital Admin

Do not rewrite historical assignments.

---

# 25. Clinical Domain

The primary clinical container is:

    Encounter

An encounter represents a specific interaction between a patient and healthcare services.

Examples:

    OPD
    Emergency
    Follow-up
    Inpatient
    Telemedicine
    Procedure

---

# 26. Encounter Model

Conceptual:

    encounters
    --------------------------
    id
    organization_id
    patient_id
    provider_id
    facility_id
    department_id
    appointment_id
    encounter_type
    status
    started_at
    ended_at
    created_at
    updated_at

`appointment_id` is optional because walk-ins and emergencies may not have appointments.

---

# 27. Encounter Status

Potential states:

    SCHEDULED
    IN_PROGRESS
    COMPLETED
    CANCELLED
    VOIDED

Appointment status and encounter status are separate concepts.

Do not reuse one status enum for both.

---

# 28. Clinical Notes

Clinical documentation must be independently modeled.

Conceptual:

    clinical_notes
    --------------------------
    id
    encounter_id
    author_provider_id
    note_type
    status
    created_at
    updated_at

Content should be versioned rather than silently overwritten after signing.

Possible note types:

    CONSULTATION
    PROGRESS
    DISCHARGE
    PROCEDURE
    OTHER

Possible states:

    DRAFT
    SIGNED
    AMENDED
    VOIDED

---

# 29. Clinical Note Versioning

Use a version model:

    clinical_note_versions
    --------------------------
    id
    clinical_note_id
    version_number
    content
    created_by
    created_at

Signed clinical content should not be treated like an ordinary editable blog post.

Amendments must preserve history.

---

# 30. Vitals

Vitals are structured observations.

Examples:

    temperature
    heart_rate
    blood_pressure
    respiratory_rate
    SpO2
    weight
    height
    BMI

Conceptual:

    vital_records
    --------------------------
    id
    encounter_id
    patient_id
    recorded_by
    recorded_at

Then:

    vital_observations
    --------------------------
    id
    vital_record_id
    type
    value
    unit

Blood pressure may require structured systolic/diastolic values rather than a single string.

Avoid storing:

    "BP 120/80, pulse 72, temp 98.4"

as one text field.

---

# 31. Diagnosis

An encounter can have multiple diagnoses.

Example:

    Encounter
       |
       +-- Hypertension
       +-- Type 2 Diabetes
       +-- Chest Pain

Use a diagnosis catalog and encounter relationship.

Conceptual catalog:

    diagnoses
    --------------------------
    id
    code
    name
    description
    coding_system
    status

Potential coding systems:

    ICD-10
    ICD-11
    SNOMED CT

The initial release may support a smaller controlled catalog but should not prevent future coding systems.

Relationship:

    encounter_diagnoses
    --------------------------
    id
    encounter_id
    diagnosis_id
    diagnosis_type
    clinical_status
    recorded_by
    created_at

Potential diagnosis types:

    PRIMARY
    SECONDARY

---

# 32. Procedures

Procedures should have a catalog.

    procedures
    --------------------------
    id
    code
    name
    description
    status

Encounter relationship:

    encounter_procedures
    --------------------------
    id
    encounter_id
    procedure_id
    performed_by
    performed_at
    status

This will later connect naturally to billing.

---

# 33. Prescription

Prescription belongs to a clinical context.

Structure:

    Encounter
       |
       +-- Prescription
               |
               +-- Prescription Item
               +-- Prescription Item
               +-- ...

Conceptual:

    prescriptions
    --------------------------
    id
    patient_id
    encounter_id
    prescriber_id
    status
    issued_at

Items:

    prescription_items
    --------------------------
    id
    prescription_id
    medication_id
    dose
    dose_unit
    route
    frequency
    duration
    duration_unit
    instructions
    quantity

A prescription must support multiple medicines.

---

# 34. Medication Catalog

Clinical prescribing should reference a medication concept rather than storing arbitrary medication strings everywhere.

Initial conceptual model:

    medications
    --------------------------
    id
    generic_name
    brand_name
    strength
    dosage_form
    status

Pharmacy will later introduce products, batches, inventory, expiry, suppliers, etc.

Clinical prescribing and pharmacy inventory are separate concerns.

---

# 35. Prescription Lifecycle

Potential states:

    DRAFT
    ACTIVE
    DISCONTINUED
    COMPLETED
    CANCELLED

When medication is discontinued, preserve:

    who discontinued it
    when
    reason

Do not silently overwrite clinical history.

---

# 36. Laboratory

Clinical lab workflow:

    Lab Order
       |
       +-- Test
       |
       +-- Test
       |
       +-- Test
             |
             ▼
          Result
             |
             +-- Observation
             +-- Observation
             +-- Observation

---

# 37. Lab Order

Conceptual:

    lab_orders
    --------------------------
    id
    patient_id
    encounter_id
    ordering_provider_id
    facility_id
    status
    ordered_at

Items:

    lab_order_items
    --------------------------
    id
    lab_order_id
    test_id
    status

---

# 38. Lab Test Catalog

Conceptual:

    lab_tests
    --------------------------
    id
    code
    name
    description
    specimen_type
    status

Examples:

    CBC
    HbA1c
    TSH
    Lipid Profile
    LFT

---

# 39. Lab Results

A test may produce multiple observations.

Conceptual:

    lab_results
    --------------------------
    id
    lab_order_item_id
    status
    performed_at
    verified_at
    verified_by

Observations:

    lab_result_observations
    --------------------------
    id
    lab_result_id
    analyte
    value
    unit
    reference_range
    flag

Example:

    CBC
       |
       +-- Hemoglobin
       +-- WBC
       +-- RBC
       +-- Platelets
       +-- MCV

---

# 40. Lab Result Workflow

Possible workflow:

    ORDERED
       ↓
    COLLECTED
       ↓
    PROCESSING
       ↓
    RESULT_ENTERED
       ↓
    VERIFIED
       ↓
    RELEASED

Actual workflows should eventually be configurable.

Permissions should distinguish:

    lab_results.create
    lab_results.update
    lab_results.verify
    lab_results.release

---

# 41. Lab Result Amendment

Verified results must not be silently overwritten.

If a result is corrected:

    Result Version 1
         ↓
      Amendment
         ↓
    Result Version 2

The system should preserve:

    previous value
    new value
    who changed it
    when
    reason

---

# 42. Referral

Referrals should be structured.

Conceptual:

    referrals
    --------------------------
    id
    patient_id
    source_encounter_id
    from_provider_id
    to_provider_id
    to_department_id
    reason
    status
    created_at

Potential statuses:

    PENDING
    ACCEPTED
    COMPLETED
    CANCELLED

---

# 43. Follow-up

Follow-up recommendations should be structured.

Conceptual:

    follow_ups
    --------------------------
    id
    encounter_id
    patient_id
    provider_id
    recommended_date
    instructions

A follow-up may later generate an appointment.

Relationship:

    Encounter
       |
       +-- Follow-up Recommendation
               |
               +-- Appointment

---

# 44. Appointment Domain

Appointment and scheduling will be the next major domain to implement.

Target workflow:

    Provider
       ↓
    Availability
       ↓
    Schedule
       ↓
    Appointment Slot
       ↓
    Appointment
       ↓
    Check-in
       ↓
    Encounter

Hard cases that must be handled:

- double booking
- doctor availability
- provider leave
- holidays
- recurring schedules
- walk-ins
- rescheduling
- cancellation
- no-shows
- multiple facilities
- appointment duration
- queue management

Do not treat scheduling as a simple `appointments` CRUD table.

---

# 45. Appointment vs Encounter

These are different.

Appointment:

    "The patient is scheduled to meet the provider."

Encounter:

    "The patient actually received clinical care."

Examples:

### Scheduled visit

    Appointment
       ↓
    Check-in
       ↓
    Encounter

### Walk-in

    Patient
       ↓
    Encounter

### Emergency

    Patient
       ↓
    Emergency Encounter

An appointment can exist without an encounter.

An encounter can exist without an appointment.

---

# 46. Admission Domain

Patient admission is separate from encounter.

Relationship:

    Patient
       |
       +-- Admission
               |
               +-- Bed
               +-- Ward
               +-- Room

A patient may have multiple admissions over their lifetime.

Admission status must not be confused with bed status.

---

# 47. Billing Domain

Billing is a separate domain.

Potential billable sources:

    Encounter
    Procedure
    Lab
    Pharmacy
    Admission
    Room
    Other services

Do not make billing dependent on a single clinical table.

Possible future entities:

    Invoice
    InvoiceItem
    Payment
    Refund
    InsuranceClaim
    PriceList
    Tax

Financial records require strong auditability and transactional consistency.

---

# 48. Pharmacy Domain

Pharmacy is separate from clinical prescribing.

Clinical:

    Doctor
       ↓
    Prescription
       ↓
    Medication

Pharmacy:

    Prescription
       ↓
    Product
       ↓
    Batch
       ↓
    Inventory
       ↓
    Dispensing

Potential future entities:

    DrugProduct
    Batch
    StockItem
    Supplier
    PurchaseOrder
    DispenseTransaction

Do not mix pharmacy stock logic into prescription entities.

---

# 49. Inventory and Procurement

Future structure:

    Supplier
       ↓
    Purchase Order
       ↓
    Goods Receipt
       ↓
    Inventory
       ↓
    Stock Movement

Inventory should use a transaction/movement model where appropriate.

Avoid directly changing stock numbers without recording the underlying movement.

---

# 50. Audit Logging

Healthcare operations require traceability.

Conceptual:

    audit_logs
    --------------------------
    id
    organization_id
    actor_user_id
    action
    entity_type
    entity_id
    timestamp
    metadata

Examples:

    Patient updated
    Clinical note signed
    Lab result verified
    Prescription discontinued
    Role changed
    Patient merged

Audit logging should be platform infrastructure, not duplicated independently in every module.

---

# 51. Audit Principle

For important clinical and administrative actions, we need to know:

    WHO
    WHAT
    WHEN
    WHERE
    WHY

Where appropriate:

    before state
    after state

must also be preserved.

Never rely solely on application logs for business audit history.

---

# 52. Soft Delete Principle

Do not blindly add `deleted_at` to every table.

Important clinical records should generally use lifecycle states and/or immutable history.

Examples:

    Patient -> INACTIVE / MERGED
    Note -> VOIDED / AMENDED
    Prescription -> DISCONTINUED
    Lab Result -> AMENDED

Physical deletion should be exceptional and governed by explicit retention requirements.

---

# 53. Database Principles

Use the database to enforce business invariants where possible.

Examples:

    NOT NULL
    UNIQUE
    FOREIGN KEY
    CHECK constraints
    indexes

Examples:

    UNIQUE(organization_id, uhid)

    UNIQUE(organization_id, employee_code)

Do not rely entirely on frontend or service-level validation.

---

# 54. Transactions

Use database transactions for operations that must be atomic.

Examples:

    patient registration + identifier creation

    appointment booking

    admission + bed allocation

    prescription creation + related items

    invoice creation + invoice items

    payment + financial ledger updates

Do not create half-completed business operations.

---

# 55. Concurrency

Healthcare software has real concurrency problems.

Examples:

    Two receptionists booking the same appointment slot.

    Two staff members assigning the same bed.

    Two users editing the same clinical resource.

The backend and database must protect against race conditions.

Do not assume frontend validation is sufficient.

---

# 56. API Design

The backend should expose domain-oriented APIs.

Examples:

    /api/v1/patients
    /api/v1/appointments
    /api/v1/encounters
    /api/v1/prescriptions
    /api/v1/lab-orders
    /api/v1/lab-results
    /api/v1/providers
    /api/v1/facilities

Avoid endpoints that expose database internals unnecessarily.

---

# 57. API Versioning

Use:

    /api/v1/...

Breaking changes should result in a version strategy rather than silently changing an existing contract.

API contracts should eventually be documented with OpenAPI.

---

# 58. Backend Architecture

Recommended conceptual structure:

    backend/
      src/
        modules/
          auth/
          organizations/
          facilities/
          patients/
          employees/
          providers/
          appointments/
          encounters/
          clinical-notes/
          diagnoses/
          prescriptions/
          laboratory/
          admissions/
          pharmacy/
          billing/
          inventory/
          audit/
        shared/
          database/
          errors/
          logging/
          authorization/
          validation/
          events/
          utilities/

Exact framework choices can be finalized separately.

The domain/module boundaries matter more than the framework.

---

# 59. Service Layer

Business logic should not live entirely in controllers.

Preferred conceptual flow:

    HTTP Controller
          ↓
    Request Validation
          ↓
    Authorization
          ↓
    Application Service
          ↓
    Domain Logic
          ↓
    Repository / Database
          ↓
    Response

Controllers should remain thin.

---

# 60. Repository Layer

Repositories should encapsulate persistence concerns where that improves maintainability.

A repository should not blindly expose generic:

    findAll()
    findById()

without tenant and authorization considerations.

Prefer domain-aware operations.

Example conceptually:

    findPatientForOrganization(patientId, organizationId)

rather than:

    findPatient(patientId)

---

# 61. Validation

Use validation at multiple boundaries:

1. HTTP request validation
2. application/business validation
3. database constraints

Frontend validation improves UX.

Backend validation provides security/correctness.

Database constraints protect invariants.

Never trust frontend validation.

---

# 62. Error Handling

Use consistent API errors.

Example conceptual format:

    {
      "error": {
        "code": "PATIENT_NOT_FOUND",
        "message": "Patient was not found",
        "requestId": "..."
      }
    }

Do not expose database errors or stack traces to clients.

Internal logs may contain detailed diagnostic information.

---

# 63. Logging

Use structured logs.

Every request should ideally have a request/correlation ID.

Example:

    request_id
    user_id
    organization_id
    action
    duration
    status

Do not log sensitive clinical data unnecessarily.

Never log plaintext passwords, tokens, secrets, or highly sensitive identifiers casually.

---

# 64. Security

Security must be designed from the beginning.

Minimum expectations:

- password hashing
- secure session/token handling
- authorization checks
- tenant isolation
- input validation
- output validation where appropriate
- rate limiting
- CSRF protection where applicable
- secure headers
- secret management
- encryption in transit
- encryption at rest where appropriate
- audit logging
- least privilege
- dependency security
- secure file handling
- secure backups

Exact compliance requirements depend on deployment geography and customer requirements.

Do not claim regulatory compliance merely because these controls exist.

---

# 65. Healthcare Privacy

The system will handle sensitive healthcare information.

Therefore:

- minimize data exposure
- apply least privilege
- restrict clinical data access
- audit sensitive operations
- avoid unnecessary logging of clinical content
- secure exports
- secure backups
- implement retention policies
- implement access reviews

Specific legal/regulatory requirements must be evaluated separately for each target market.

---

# 66. File and Document Management

Future clinical documents may include:

    prescriptions
    lab reports
    scans
    discharge summaries
    insurance documents
    identity documents

Do not store large files directly in normal relational rows unless there is a deliberate reason.

Prefer object/file storage with metadata in the database.

Conceptual:

    documents
    --------------------------
    id
    organization_id
    entity_type
    entity_id
    storage_key
    file_name
    mime_type
    size
    uploaded_by
    created_at

Access must be authorized.

---

# 67. Search

The platform will need powerful search.

Initial search may use PostgreSQL capabilities.

Later we may introduce a dedicated search engine if justified.

Search must respect tenant and user authorization boundaries.

Never return search results merely because a record matches text.

---

# 68. Notifications

Future notification domain:

    Notification
       |
       +-- Email
       +-- SMS
       +-- Push
       +-- In-app

Potential events:

    appointment confirmed
    appointment cancelled
    appointment reminder
    lab result released
    prescription ready
    payment received

Notifications should eventually use asynchronous processing where appropriate.

---

# 69. Events / Async Processing

Some operations should not block the primary HTTP request.

Potential async tasks:

    send SMS
    send email
    generate report
    process document
    create notification
    analytics ingestion

Use an event/queue architecture when actual requirements justify it.

Do not introduce Kafka or other infrastructure simply because it sounds scalable.

Start simple.

---

# 70. Caching

Caching may be introduced for:

    configuration
    reference data
    frequently accessed catalogs
    permissions

Do not cache patient/clinical data casually.

Correctness is more important than premature performance optimization.

---

# 71. AI Features

AI may eventually assist with:

- clinical note summarization
- patient timeline summarization
- administrative assistance
- appointment optimization
- coding assistance
- report summarization
- operational analytics
- anomaly detection
- document extraction

AI must not silently modify clinical records.

AI-generated content should be distinguishable from human-authored clinical content.

Clinical decisions remain with authorized healthcare professionals.

---

# 72. Frontend Principles

The frontend should be organized around workflows rather than database tables.

Bad navigation:

    Patient Table
    Encounter Table
    Prescription Table

Better:

    Reception
      → Register Patient
      → Book Appointment
      → Check-in

    Doctor
      → Today's Queue
      → Patient
      → Encounter
      → Clinical Notes
      → Diagnosis
      → Prescription
      → Orders

    Lab
      → Orders
      → Sample Collection
      → Results
      → Verification

    Billing
      → Pending Bills
      → Payments
      → Claims

The UI should reflect how staff actually work.

---

# 73. UX Principle

Hospital software must optimize for:

    speed
    clarity
    low cognitive load
    keyboard efficiency
    error prevention
    accessibility
    responsive design

A beautiful UI that slows down a receptionist or clinician is a failure.

---

# 74. Current Domain Map

Current validated foundation:

    Organization
       |
       +-- Facility
       |     |
       |     +-- Department
       |     +-- Ward
       |           |
       |           +-- Room
       |                 |
       |                 +-- Bed
       |
       +-- Patient
       |     |
       |     +-- Patient Identifiers
       |     +-- Appointments
       |     +-- Encounters
       |     |     |
       |     |     +-- Clinical Notes
       |     |     +-- Vitals
       |     |     +-- Diagnoses
       |     |     +-- Procedures
       |     |     +-- Prescriptions
       |     |     +-- Lab Orders
       |     |           |
       |     |           +-- Lab Results
       |     |     +-- Referrals
       |     |     +-- Follow-ups
       |     |
       |     +-- Admissions
       |
       +-- Employees
       +-- Providers
       +-- Users
             |
             +-- Roles
                   |
                   +-- Permissions

Identity:

    Person
      ├── Patient
      ├── Employee
      └── Provider
             |
             └── User

---

# 75. Current Development Status

Completed at architecture level:

- organization model
- facility model
- department concept
- ward/room/bed concepts
- person model
- patient model
- patient identifiers
- patient merge concept
- employee model
- provider model
- provider/facility relationship
- user model
- RBAC
- permission model
- authorization scope
- encounter model
- clinical notes
- note versioning concept
- vitals
- diagnosis
- procedures
- prescriptions
- medications
- laboratory orders
- laboratory results
- result verification/amendment concepts
- referrals
- follow-up concepts
- audit logging concept
- multi-tenancy principles
- security principles

Next major domain to design:

    Appointment & Scheduling

Then:

    Admission & Bed Management

Then:

    Pharmacy

Then:

    Billing & Payments

Then:

    Inventory / Procurement

Then:

    Reporting / Analytics

Then:

    Notifications / Integrations / Patient Portal

---

# 76. Implementation Order

Recommended order:

## Phase 1 — Foundation

    Repository setup
    Environment configuration
    Database
    migrations
    configuration management
    logging
    error handling
    validation
    authentication
    authorization
    tenant context
    audit infrastructure

## Phase 2 — Organization

    organizations
    facilities
    departments
    wards
    rooms
    beds

## Phase 3 — Identity

    persons
    patients
    employees
    providers
    users
    roles
    permissions

## Phase 4 — Patient Registration

    patient identifiers
    registration workflow
    patient search
    duplicate detection
    patient merge

## Phase 5 — Scheduling

    provider availability
    schedules
    leaves
    appointment slots
    appointments
    rescheduling
    cancellations
    check-in
    queue

## Phase 6 — Clinical

    encounters
    notes
    vitals
    diagnoses
    procedures
    prescriptions
    lab orders
    lab results
    referrals
    follow-ups

## Phase 7 — Inpatient

    admissions
    bed allocation
    transfers
    discharge

## Phase 8 — Pharmacy

    medication catalog
    drug products
    inventory
    dispensing
    batches
    expiry

## Phase 9 — Billing

    price lists
    invoice
    invoice items
    payments
    refunds
    insurance
    claims

## Phase 10 — Operations

    inventory
    procurement
    suppliers
    purchase orders

## Phase 11 — Platform

    notifications
    analytics
    reporting
    integrations
    patient portal
    provider portal
    AI assistance

---

# 77. What the AI Coding Agent Must Do

Before implementing a feature, the AI coding agent should:

1. Read this file.
2. Understand existing architecture.
3. Inspect the existing repository.
4. Identify related modules.
5. Avoid duplicating domain concepts.
6. Follow existing conventions.
7. Explain architectural impact before large changes.
8. Keep changes scoped.
9. Add tests.
10. Update documentation when architecture changes.

Do not blindly generate a large amount of code from a single prompt.

---

# 78. What the AI Coding Agent Must NOT Do

Do not:

- invent fields without explaining why
- create duplicate models
- bypass authorization
- trust client-provided organization IDs
- store plaintext passwords
- silently overwrite clinical history
- physically delete important clinical records
- put business logic entirely in controllers
- create giant generic tables
- use JSON for structured domain data without justification
- introduce microservices prematurely
- introduce Kafka/event buses prematurely
- over-engineer generic frameworks
- modify unrelated modules
- claim compliance without evidence
- expose sensitive information in logs
- make autonomous clinical decisions

---

# 79. Coding Philosophy

Prefer:

    simple
    explicit
    testable
    modular
    transactional
    observable
    secure

over:

    clever
    generic
    abstract
    prematurely distributed

The architecture should be capable of scaling, but we should not pay the complexity cost of scale before it is needed.

---

# 80. Microservices Decision

Do NOT start with microservices.

Initial architecture should be a modular monolith.

Conceptually:

    One Backend Application
        |
        +-- Auth Module
        +-- Organization Module
        +-- Patient Module
        +-- Appointment Module
        +-- Clinical Module
        +-- Lab Module
        +-- Pharmacy Module
        +-- Billing Module
        +-- Audit Module

Modules communicate through explicit application/domain boundaries.

If a module later needs independent deployment, scaling, or ownership, it can be extracted.

This is preferable to distributed complexity from day one.

---

# 81. Database Philosophy

Use a relational database for core transactional healthcare data.

PostgreSQL is the preferred initial choice.

Why:

- strong transactions
- constraints
- foreign keys
- indexing
- JSONB where genuinely useful
- mature ecosystem
- excellent reliability
- good support for complex queries

MongoDB should not be the default store for the core transactional healthcare model.

Document storage can be introduced for specific use cases where it provides a clear advantage.

---

# 82. ID Strategy

Use UUIDs for internal identifiers unless a specific domain requires another strategy.

Human-facing identifiers such as:

    UHID
    employee code
    appointment number
    invoice number

should be separate from internal primary keys.

Do not expose business identifiers as database primary keys unless deliberately designed that way.

---

# 83. Timestamps

Use timezone-aware timestamps for event records.

Important timestamps include:

    created_at
    updated_at
    started_at
    ended_at
    signed_at
    verified_at
    cancelled_at

Healthcare events need accurate temporal ordering.

Store UTC internally where appropriate and convert to organization/facility timezone for presentation.

---

# 84. Reference Data

Reference catalogs such as:

    specialties
    diagnoses
    medications
    lab tests
    procedures

should not be duplicated as arbitrary strings throughout transactional tables.

Use IDs and controlled catalogs.

Where organizations need customization, support organization-level configuration rather than forking the schema.

---

# 85. Configuration

Hospital-specific behavior should eventually be configurable.

Examples:

    appointment duration
    working hours
    billing rules
    numbering formats
    departments
    roles
    notification preferences

Do not hardcode customer-specific behavior into business logic.

However, avoid creating a giant generic configuration table before concrete configuration requirements are known.

---

# 86. Testing Strategy

Every module should have:

### Unit tests

For pure business logic.

### Integration tests

For database/service interactions.

### API tests

For endpoint contracts and authorization.

### Security tests

For:

    tenant isolation
    unauthorized access
    role restrictions
    IDOR/BOLA scenarios

### Workflow tests

For complete business flows.

Example:

    Register patient
       ↓
    Book appointment
       ↓
    Check in
       ↓
    Create encounter
       ↓
    Create prescription
       ↓
    Create lab order
       ↓
    Verify result
       ↓
    Generate bill

---

# 87. Critical Security Test

Always test:

    User A from Organization A

attempting:

    GET /patients/<Organization B patient ID>

Expected:

    DENIED / NOT FOUND according to the API security policy.

This test should exist in automated integration/security testing.

---

# 88. Definition of Done

A feature is not complete merely because the UI works.

A feature is complete when:

- domain model is correct
- database schema is correct
- migration exists
- API exists
- authorization exists
- tenant isolation exists
- validation exists
- error handling exists
- tests exist
- audit requirements are considered
- documentation is updated
- frontend workflow works
- edge cases are handled

---

# 89. Architecture Decision Records

Major architectural decisions should be documented.

Examples:

    ADR-001-multi-tenancy.md
    ADR-002-modular-monolith.md
    ADR-003-postgresql.md
    ADR-004-person-identity-model.md
    ADR-005-rbac-and-scope.md
    ADR-006-clinical-record-versioning.md

When a decision changes, do not silently rewrite history.

Add a new ADR or supersede the old one.

---

# 90. Current Important Decisions

### Decision 1

Use a modular monolith initially.

### Decision 2

Use PostgreSQL for core transactional data.

### Decision 3

Use organization-level multi-tenancy.

### Decision 4

Separate Person, Patient, Employee, Provider, and User.

### Decision 5

Use RBAC plus organizational/facility/department scope.

### Decision 6

Clinical records must preserve history.

### Decision 7

Do not build microservices prematurely.

### Decision 8

Do not create giant generic JSON/domain tables.

### Decision 9

Appointments and encounters are separate.

### Decision 10

Clinical prescribing and pharmacy inventory are separate domains.

---

# 91. First Implementation Milestone

Before building business features, establish:

    Project structure
        ↓
    PostgreSQL
        ↓
    Migration system
        ↓
    Configuration
        ↓
    Logging
        ↓
    Error handling
        ↓
    Validation
        ↓
    Authentication
        ↓
    Authorization
        ↓
    Tenant context
        ↓
    Audit infrastructure
        ↓
    Organization module

Only after this foundation is stable should we begin patient workflows.

---

# 92. AI Agent Working Protocol

When given a development task, the AI agent should respond internally/structurally with:

## Understand

What business problem are we solving?

## Existing Architecture

Which module/domain owns this behavior?

## Data Model

What entities and relationships are affected?

## Authorization

Who can perform this action?

## Tenant Scope

Which organization/facility/department boundaries apply?

## Transactions

Which operations must be atomic?

## Audit

What actions need historical tracking?

## Edge Cases

What can go wrong?

## Implementation

What files/modules need changing?

## Tests

What tests prove correctness?

## Documentation

Does this change the architecture?

Only then implement.

---

# 93. Golden Rule

When uncertain:

> Prefer explicit domain modeling, strong boundaries, database integrity, and auditable workflows over shortcuts that make the first demo faster.

The goal is not to build the most code.

The goal is to build a system that can safely grow.

---

# 94. Immediate Next Step

Do not start coding appointment logic yet.

Next, design and validate:

# APPOINTMENT & SCHEDULING DOMAIN

Required concepts:

    Provider
    Provider Facility Assignment
    Working Schedule
    Schedule Exceptions
    Leave
    Availability
    Appointment Slot
    Appointment
    Appointment Status
    Check-in
    Queue
    Reschedule
    Cancellation
    No-show

After that, produce:

    DOMAIN_MODEL.md
    DATABASE_ERD.md
    API_CONTRACTS.md

Then begin implementation.

---

# 95. Final Architecture Mindset

This project should be treated as:

    Healthcare Platform
        |
        +-- Identity
        +-- Organization
        +-- Clinical
        +-- Scheduling
        +-- Inpatient
        +-- Laboratory
        +-- Pharmacy
        +-- Billing
        +-- Inventory
        +-- Analytics
        +-- Integrations
        +-- Security
        +-- Audit

not:

    Patients CRUD
    Doctors CRUD
    Appointments CRUD
    Billing CRUD

The distinction is fundamental.

We are designing a domain-driven healthcare platform with a modular monolith as the initial deployment architecture.

This document is the current source of truth.

When implementation conflicts with this document, stop and evaluate the architectural decision rather than silently introducing a second design.
