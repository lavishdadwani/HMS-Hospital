# Hospital Management System — Domain Model

**Status:** Living Domain Specification
**Version:** 0.2
**Last Updated:** 2026-08-12
**Related:** `PROJECT_CONTEXT.md`, `USER_ROLES_AND_PERMISSIONS.md`

This is the single canonical domain model for the platform. It supersedes and
absorbs the earlier `PROJECT_BLUEPRINT.md` / `MODULE_SPECIFICATION.md` draft —
every domain that draft named has a home here; nothing from it was dropped
except a redundant alternate roadmap (this project's roadmap lives in
`PROJECT_CONTEXT.md` / `API_CONTRACTS.md`) and a list of competitor products
(flagged separately, not architectural).

## 1. Purpose

This document defines what the healthcare platform means at the business/domain level. It is the bridge between product workflows, database design, backend modules, frontend workflows, APIs, and tests. It defines domain concepts and relationships; exact SQL and API contracts are documented separately.

## 2. Domain Map

```text
Platform
├── Identity & Access
├── Organization
├── Patient
├── Provider
├── Scheduling
├── Clinical
├── Laboratory
├── Radiology
├── Referral & Follow-up
├── Inpatient
├── Nursing
├── Emergency
├── Surgery / OT
├── Blood Bank
├── Pharmacy
├── Billing
├── Insurance / Claims
├── Inventory & Procurement
├── Notifications
├── Documents
├── Reporting & Analytics
└── Audit
```

Initial deployment remains a **modular monolith**.

## 3. Identity Model

```text
Person
├── Patient
├── Employee
└── Provider
    └── User
```

These are deliberately separate concepts.

### Person
Represents a human being. A person can simultaneously be a patient, employee, and provider.

### Patient
Represents a person's healthcare relationship with an organization.

Relationships:
- Patient → many identifiers
- Patient → many appointments
- Patient → many encounters
- Patient → many admissions
- Patient → many prescriptions
- Patient → many lab orders
- Patient → many referrals/follow-ups

### Employee
Represents employment with an organization. Employment lifecycle is historical; do not delete former employees.

### Provider
Represents someone capable of delivering healthcare services. A provider may be an employee, visiting consultant, or external practitioner.

### User
Represents an authenticated application account. A user is not automatically a patient, employee, or provider.

## 4. Organization Domain

```text
Organization
└── Facility
    ├── Department
    ├── Ward
    │   └── Room
    │       └── Bed
    └── Provider Assignments
```

### Organization
Primary tenant boundary. Tenant-owned records must never cross organization scope.

### Facility
Physical/operational healthcare location. An organization can have many facilities. A facility may represent a hospital, clinic, diagnostic center, pharmacy, or other operational site.

### Department
Operational/clinical department belonging to a facility.

### Ward / Room / Bed
Represent inpatient physical infrastructure. Bed status is independent from admission status.

Potential bed states:
`AVAILABLE`, `OCCUPIED`, `RESERVED`, `BLOCKED`, `CLEANING`, `OUT_OF_SERVICE`.

## 5. Access Control

```text
User
  ↓
Role
  ↓
Permission
  +
Scope
```

### Role
A collection of application capabilities. Examples: `PLATFORM_ADMIN`, `ORGANIZATION_ADMIN`, `FACILITY_ADMIN`, `DOCTOR`, `NURSE`, `RECEPTIONIST`, `LAB_TECHNICIAN`, `PHARMACIST`, `ACCOUNTANT`. The full role catalog and permission matrix live in `USER_ROLES_AND_PERMISSIONS.md`.

### Permission
Represents an action, e.g. `patients.read`, `appointments.create`, `lab_results.verify`, `lab_results.release`.

### Scope
Permissions may be scoped to `PLATFORM`, `ORGANIZATION`, `FACILITY`, or `DEPARTMENT`.

Role assignments must retain assignment/revocation history.

## 6. Patient Domain

### Patient Identifier
Separate entity for UHID, ABHA, insurance ID, external IDs, passport, etc. Do not add every possible identifier as a patient column.

UHID uniqueness is organization-scoped.

### Patient Merge
Duplicate patients are merged into a target patient while the source remains traceable. Record source, target, actor, timestamp, and reason. Do not physically delete the source as part of normal merging.

### Consent
Represents a patient's recorded permission for a specific use of their data or a specific action taken on their behalf.

```text
ConsentRecord
├── patient
├── consent_type
├── scope (e.g. treatment, data-sharing, research, tele-consultation, procedure)
├── status (GRANTED, REFUSED, WITHDRAWN, EXPIRED)
├── granted_by (patient, guardian, or authorized representative)
├── witnessed_by (optional)
├── document (optional — signed form)
├── granted_at
├── expires_at (optional)
└── withdrawn_at (optional)
```

Consent is a first-class record, not a boolean flag on Patient:

- A patient may hold multiple consent records simultaneously (e.g. treatment consent, data-sharing consent, research consent), each with its own lifecycle.
- Withdrawal must be recorded as a new state transition, never a deletion — care already delivered under a prior valid consent remains legitimate.
- Encounters, procedures, and certain data-sharing/integration actions should be able to reference the specific consent record that authorized them.
- A minor or an incapacitated patient's consent is granted by a recorded guardian/representative; the Patient domain must support this without conflating guardian identity with patient identity (a guardian is a Person, potentially unrelated to any Employee/Provider/User role).

Consent status is a precondition, not a side effect: workflows that require consent (e.g. a procedure, a research inclusion, an external data share) must check for a valid, unexpired, non-withdrawn `ConsentRecord` before proceeding — this belongs to the same "server-side enforcement" principle already required for tenant isolation and authorization.

## 7. Provider Domain

### Provider Specialty
Many-to-many relationship. A provider may have multiple specialties.

### Provider-Facility Assignment
A provider may work at multiple facilities and departments over time. Assignment includes facility, department, start/end dates, and status.

### Credentialing
Represents a provider's legal and professional authorization to practice, separate from their operational schedule/assignment.

```text
ProviderCredential
├── provider
├── credential_type (medical license, specialty board certification, DEA/controlled-substance registration, facility privileging, etc.)
├── issuing_authority
├── credential_number
├── issued_at
├── expires_at
├── status (ACTIVE, EXPIRED, SUSPENDED, REVOKED)
└── verified_at / verified_by
```

Rules:

- A provider with no active, unexpired credential of the required type must not be permitted to perform the corresponding action (e.g. write a prescription requires an active license; certain controlled substances require an active DEA-equivalent registration).
- Credential expiry must be checkable at the point of action, not only at onboarding — a license that expired last month must block new prescriptions even if the provider's account is otherwise active.
- Credential status changes (issued, renewed, suspended, revoked) are auditable events, following the same pattern as `PermissionChanged`.
- This is distinct from `ProviderFacilityAssignment` (where/when a provider works) and from `Role`/`Permission` (what the application lets them click) — credentialing is the real-world legal gate that the other two must respect.

## 8. Scheduling Domain

Core entities:

```text
Provider
ProviderFacilityAssignment
AppointmentType
ProviderAppointmentType
ProviderSchedule
ScheduleException
ProviderLeave
Holiday
Appointment
AppointmentHistory
CheckIn
QueueEntry
```

### Appointment Type
Bookable service such as new consultation, follow-up, teleconsultation, or procedure. Duration and optional buffer are properties of the service.

### Provider Appointment Type
Defines which services a provider offers. May later support provider-specific duration/pricing overrides.

### Provider Schedule
Recurring working rule, e.g. Monday 09:00–13:00. It is a rule, not a permanent list of slots.

### Schedule Exception
Overrides recurring availability for a date/period. Types may include `MODIFIED`, `BLOCKED`, and `ADDED`.

### Provider Leave
Represents a provider's unavailable period and has its own approval/lifecycle.

### Holiday
Organization/facility non-working date.

### Availability
Derived from:

```text
Provider
+ Facility
+ Schedule
+ Appointment Type
+ Schedule Exceptions
+ Leave
+ Holiday
+ Existing Appointments
```

### Appointment
Represents a planned patient booking.

```text
Appointment
├── Patient (required)
├── Provider (required)
├── Facility (required)
├── Department (optional)
├── Appointment Type (required)
├── Check-in (optional)
├── Queue Entry (optional)
└── Encounter (optional)
```

Potential statuses:
`SCHEDULED`, `CONFIRMED`, `CHECKED_IN`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`, `NO_SHOW`.

### Appointment History
Records creation, confirmation, rescheduling, cancellation, check-in, no-show, completion, and important changes. Rescheduling must preserve old/new time, actor, reason, and timestamp.

### Double-booking invariant
Conflicting time ranges for the same provider/resource must be rejected according to scheduling policy. Time overlap is determined by:

```text
existing.start < new.end
AND
existing.end > new.start
```

This must be protected server-side/database-side, not only in the frontend.

### Walk-in
A patient can enter a queue without an appointment.

### Emergency bypass
Emergency care can bypass normal appointment scheduling and create an emergency encounter directly. The full emergency workflow — triage, priority, treatment — is owned by the Emergency Domain (§15), not by Scheduling; Scheduling's only concern is that an emergency visit does not require a pre-existing appointment.

### Check-in
Represents arrival and may create a token number. Appointment check-in is distinct from clinical encounter.

### Queue Entry
Represents operational waiting/service state. Potential states: `WAITING`, `CALLED`, `IN_SERVICE`, `COMPLETED`, `SKIPPED`, `CANCELLED`. Priority may be `LOW`, `NORMAL`, `HIGH`, `URGENT`, `EMERGENCY` and must be controlled by workflow/permissions.

## 9. Clinical Domain

### Encounter
Represents actual clinical interaction: OPD, emergency, follow-up, inpatient, telemedicine, or procedure.

Critical rule:

```text
Appointment = planned interaction
Encounter  = actual care
```

An appointment may create zero or one encounter. An encounter may exist without an appointment, such as a walk-in or emergency case.

### Clinical Note
Documentation attached to an encounter: consultation, progress, procedure, discharge, etc.

### Clinical Note Version
Signed clinical content must not be silently overwritten. Preserve versions, author, timestamp, and amendment history.

### Vital Record
Structured measurements such as temperature, heart rate, blood pressure, respiratory rate, SpO2, weight, and height. Do not store an entire vital set as arbitrary text.

### Diagnosis
Controlled diagnosis reference associated with an encounter. Support coding systems such as ICD-10/ICD-11/SNOMED CT without coupling the internal model directly to an external standard.

### Procedure
Controlled clinical procedure associated with an encounter. Can later become a billing source.

### Medication
Clinical medication concept. Separate from pharmacy inventory/product/batch.

### Prescription
Clinician's prescription associated with an encounter and containing one or more prescription items. Potential states: `DRAFT`, `ACTIVE`, `DISCONTINUED`, `COMPLETED`, `CANCELLED`.

### Prescription Item
Medication, dose, unit, route, frequency, duration, quantity, and instructions.

### Allergy & Drug-Interaction Checking
This is a patient-safety control, not a documentation convenience.

```text
AllergyRecord
├── patient
├── allergen (drug, drug class, food, environmental)
├── reaction / severity
├── recorded_by
├── recorded_at
└── status (ACTIVE, RESOLVED, ENTERED_IN_ERROR)
```

Rules:

- An `AllergyRecord` is a first-class entity owned by the Clinical domain, not a free-text field on Patient — it must be structured enough to be checked programmatically, not just displayed.
- Creating or activating a `PrescriptionItem` must check the patient's active allergy records and flag/alert when the prescribed medication or its class matches a known allergen. This is a synchronous check at the point of prescribing, not a downstream report.
- Drug-drug interaction checking (a proposed medication against the patient's other active prescriptions) belongs here for the same reason: it must run before the prescription is finalized, and it must be based on a maintained interaction reference (an external terminology/interaction database), not hand-maintained rules scattered across the codebase.
- An override (clinician proceeds despite an alert) must be recorded — who overrode it, and why — following the same audit principle used elsewhere for high-risk actions.
- This does not mean building a clinical-grade drug-interaction engine from scratch on day one; it means the Prescription workflow must have a defined integration point for one from the start, so it isn't retrofitted after prescriptions are already in production.

## 10. Laboratory Domain

```text
Encounter
  ↓
Lab Order
  ↓
Lab Order Item
  ↓
Lab Result
  ↓
Lab Result Observation
```

### Lab Test
Controlled test catalog item such as CBC, HbA1c, TSH, etc.

### Lab Order
Provider request for one or more laboratory services.

### Lab Order Item
One requested test with its own workflow state.

### Lab Result
Result generated for a lab order item. Potential states: `PROCESSING`, `RESULT_ENTERED`, `VERIFIED`, `RELEASED`, `AMENDED`.

### Lab Result Observation
Individual measurable result, e.g. hemoglobin, WBC, platelets. May contain value, unit, reference range, and flag.

### Result Amendment
Verified/released results must not be silently replaced. Preserve old value, new value, actor, timestamp, and reason.

### Critical Result Alerting
A result flagged as clinically critical must generate an alert to the ordering provider and require acknowledgement. An unacknowledged critical result should escalate — this is the first concrete case the future Workflow Automation engine (§35) is meant to serve.

## 11. Radiology Domain

Radiology is a distinct domain from Laboratory: it owns imaging orders, studies, and reports, not general diagnostic test results.

```text
Encounter
  ↓
Radiology Order
  ↓
Study (scheduled → performed)
  ↓
Radiologist Report
  ↓
Finalization
```

### Radiology Order
Provider request for an imaging study (X-ray, CT, MRI, ultrasound, etc.), associated with an encounter.

### Study
The scheduled and then performed imaging session. A study has its own scheduling concern (modality/room/technician availability), distinct from Scheduling's provider-appointment model.

### Radiologist Report
The radiologist's finalized interpretation of a study. Like Clinical Notes and Lab Results, a released report must not be silently overwritten — amendments follow the same versioned-amendment pattern used elsewhere.

### Imaging Storage
Radiology must not store large image files directly in the relational database. Image data belongs in dedicated imaging storage (PACS or equivalent object storage); the domain model here owns only the order/study/report metadata and a reference to where the image lives. DICOM/PACS/RIS integration is addressed under Future Interoperability (§33) — this domain should be built so that a real PACS can be plugged in behind that reference without changing the Study/Report model.

## 12. Referral & Follow-up

### Referral
Structured request to another provider, department, facility, or external organization. Potential states: `PENDING`, `ACCEPTED`, `COMPLETED`, `CANCELLED`.

### Follow-up
Recommendation for future care. A follow-up may later create an appointment; the recommendation and appointment remain separate entities.

## 13. Inpatient Domain

### Admission
Represents an inpatient stay. A patient can have many admissions over time. Potential states: `PLANNED`, `ADMITTED`, `TRANSFERRED`, `DISCHARGED`, `CANCELLED`.

### Bed Assignment
Represents occupancy of a bed during an admission. Historical transfers must be preserved.

```text
Admission
  ↓
Bed A
  ↓
Bed B
  ↓
Bed C
```

### Discharge
Ends an admission and records time, actor, disposition, and discharge documentation. May produce a follow-up recommendation.

### Discharge Summary
A structured clinical document produced at discharge, distinct from the discharge event itself: diagnosis at discharge, procedures performed, medications on discharge, follow-up instructions, and condition at discharge. It is a `ClinicalNote` variant owned by the Clinical domain, referenced by the Admission, not owned by Inpatient — Inpatient owns the stay/bed lifecycle, Clinical owns the documentation content, matching the same separation already used for encounters elsewhere.

## 14. Nursing Domain

Nursing owns the ongoing bedside/ward-level care workflow that happens between clinical decisions, not the decisions themselves.

### Responsibility
```text
Patient assignment (nurse ↔ bed/patient, per shift)
Vitals recording
Medication administration (MAR — Medication Administration Record)
Nursing notes
Care plan execution
Task management
Shift handover
Intake / output tracking
```

### Medication Administration Record (MAR)
Records the actual administration of a prescribed medication — who administered it, when, and confirmation against the Prescription Item. This is the link between Prescription (what was ordered) and what actually happened at the bedside; it must not be conflated with Pharmacy Dispensing (which is about stock leaving the pharmacy, not about a dose reaching a patient).

### Nursing Task
A discrete unit of bedside work (vitals due, medication due, dressing change, patient repositioning) with an assignee, due time, and completion state. Tasks are how a nursing shift's workload is tracked and handed over.

### Shift Handover
A structured summary of a patient's status passed from one nursing shift to the next. Should reference open tasks, recent vitals trends, and care-plan status rather than being unstructured free text, so handover quality doesn't depend entirely on individual note-taking discipline.

### Future
Early-warning scoring (aggregating vitals trends into a deterioration risk score) and nursing task automation are natural extensions once the core MAR/task/handover model is in place — not required for an initial version.

## 15. Emergency Domain

Emergency owns the triage-and-priority workflow that happens before or instead of the normal appointment/queue path.

### Workflow
```text
Arrival
  ↓
Triage
  ↓
Priority Assignment
  ↓
Emergency Encounter
  ↓
Treatment
  ↓
Admission / Discharge / Transfer
```

### Triage
The clinical assessment that assigns a priority level on arrival. Potential levels: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW` — but the exact triage methodology (e.g. ESI, START, a locally-defined protocol) must be configurable and validated with clinical domain experts before being hard-coded; this model should not assume any one triage standard.

### Emergency Encounter
An `Encounter` (§9) created directly from an emergency arrival rather than from an appointment, carrying the assigned priority. This reuses the Encounter entity rather than introducing a parallel "emergency visit" concept — the only thing genuinely unique to Emergency is triage/priority and the arrival workflow that precedes the encounter.

### Disposition
An emergency encounter resolves into exactly one of: admission (handed to Inpatient §13), discharge, or transfer to another facility. This mirrors the disposition concept in Referral (§12) but is scoped to the emergency workflow's own urgency.

## 16. Surgery / OT Domain

Surgery/OT owns operating-theatre scheduling and perioperative documentation, distinct from general Scheduling because it coordinates a room, a team, and equipment simultaneously rather than a single provider's calendar.

### Workflow
```text
Surgery Request
  ↓
Approval
  ↓
OT Scheduling
  ↓
Pre-operative Assessment
  ↓
Procedure
  ↓
Post-operative Record
  ↓
Recovery
```

### Core Entities
```text
SurgeryRequest
OTBooking (theatre, date/time, expected duration)
SurgicalTeamAssignment (surgeon, anesthetist, assisting staff)
AnesthesiaRecord
ProcedureDocumentation
ConsumablesUsed
PostOperativeRecord
```

### OT Booking
Represents theatre-level scheduling: which OT, for how long, for which surgery request. Follows the same double-booking invariant as provider Appointments (§8) — an OT cannot host two overlapping bookings — but the resource being protected is a theatre, not a provider.

### Consent linkage
A surgical procedure requires its own `ConsentRecord` (§6, scope: procedure) — surgery is the clearest case where consent must be checked and referenced before the workflow proceeds past Approval.

### Consumables
Items used during a procedure should generate the same kind of stock movement as Pharmacy dispensing (§18) — Surgery/OT does not own inventory logic, it triggers it.

## 17. Blood Bank Domain

Blood Bank is named and scoped here but, like the original module specification noted, **requires dedicated clinical/regulatory domain validation before implementation** — blood-product safety rules are jurisdiction-specific and higher-stakes than most other domains in this system. Treat the entities below as a placeholder shape, not a finished model.

### Future Entities
```text
Donor
BloodCollection
BloodTestResult (screening for transfusion-transmissible infections)
BloodComponent (whole blood separated into RBC, plasma, platelets, etc.)
BloodUnit (with type, component, collection date, expiry)
CrossMatch
BloodIssue
BloodReturn
```

### Core Invariant (already known, to be refined with domain experts)
A `BloodUnit` must be cross-matched to a specific patient before issue, must be traceable from donor to recipient, and must never be issued past expiry. Do not begin implementation of this domain until these rules are confirmed with a clinical/regulatory reviewer.

## 18. Pharmacy Domain

Clinical prescribing and pharmacy inventory are separate:

```text
Provider → Prescription → Medication

Prescription → Drug Product → Batch → Inventory → Dispensing
```

### Drug Product
Commercially stocked product corresponding to a medication concept; may include brand, strength, dosage form, manufacturer, and pack size.

### Batch
Production batch with batch number, manufacture date, expiry date, and quantity.

### Inventory
Stock at a facility/pharmacy. Must support traceable stock changes.

### Stock Movement
Record movements such as `PURCHASE`, `RECEIPT`, `DISPENSE`, `RETURN`, `ADJUSTMENT`, `TRANSFER`, `DAMAGE`, `EXPIRY`.

### Dispensing
Fulfills a prescription and generates appropriate stock movements. Dispensed quantity must be recorded independently from prescribed quantity. Dispensing is distinct from the Nursing domain's Medication Administration Record (§14) — dispensing is stock leaving the pharmacy; administration is the dose reaching the patient.

## 19. Billing Domain

Billing is independent of clinical record storage.

Billable sources may include consultations, procedures, lab, radiology, pharmacy, admissions, OT, rooms, and other services.

### Invoice
Financial charge document. Potential states: `DRAFT`, `ISSUED`, `PARTIALLY_PAID`, `PAID`, `CANCELLED`, `REFUNDED`.

### Invoice Item
Individual charge. Historical pricing must be preserved; old invoices must not be recalculated using today's price list.

### Payment
Money received against an invoice. Methods may include cash, card, UPI, bank transfer, insurance, and others.

### Refund
Money returned against an existing payment. A refund is a new auditable financial action; never delete/alter the original payment to represent a refund.

### Insurance
An invoice may be payer-funded rather than (or in addition to) self-pay. The full claims workflow is owned by the Insurance / Claims domain (§20); Billing's only responsibility is to know that an invoice has a payer reference and a resulting patient-responsibility balance once the claim is adjudicated.

## 20. Insurance / Claims Domain

Insurance is substantial enough, and different enough in shape (external-party adjudication, not internal state), to be its own domain rather than a footnote under Billing.

### Workflow
```text
Insurance Details Captured
  ↓
Eligibility Check
  ↓
Preauthorization
  ↓
Treatment
  ↓
Claim Creation
  ↓
Submission
  ↓
Adjudication
  ↓
Remittance
  ↓
Reconciliation
```

### Core Concepts (kept intentionally extensible, not fully modeled yet)
```text
Payer
Policy
Coverage
PreAuthorization
Claim
ClaimItem
ClaimStatus / Denial
Remittance
```

The initial model must remain extensible without prematurely implementing full claims adjudication logic — TPA-specific document formats and denial-management workflows are a later, focused effort, not a day-one requirement. What matters now is that Billing (§19) has a stable reference point (`payer_type`, `payer_reference`) to attach to an Invoice so this domain can be filled in later without a schema migration on Billing itself.

### Future Features
Claim tracking, denial management with reason codes, claim aging reports, TPA communication, and automated document generation are all deferred but should be designed against this workflow shape when the time comes.

## 21. Inventory & Procurement Domain

Inventory (stock tracking) and Procurement (acquiring stock) are two ends of the same supply chain and are modeled together.

### Inventory Types
```text
Medicines
Medical supplies
Consumables
Equipment parts
General supplies
```

### Core Entities
```text
Supplier
PurchaseOrder
PurchaseOrderItem
GoodsReceipt
Inventory
StockMovement
```

### Procurement Workflow
```text
Purchase Request
  ↓
Approval
  ↓
Purchase Order
  ↓
Supplier
  ↓
Goods Receipt
  ↓
Inventory
  ↓
Stock Movement
```

### Stock Movement Types
`PURCHASE`, `RECEIPT`, `DISPENSE`, `RETURN`, `ADJUSTMENT`, `TRANSFER`, `DAMAGE`, `EXPIRY`, `WRITE_OFF`.

### Core Principle
Never lose inventory history. Current stock is a derived sum; the system retains every movement so the derivation can always be audited.

## 22. Notifications

Notifications are cross-cutting infrastructure, not owners of business events.

Channels:
`IN_APP`, `EMAIL`, `SMS`, `WHATSAPP`, `PUSH`.

Possible triggers: appointment confirmation/reminder/cancellation, lab result release, critical lab alert, prescription readiness, payment receipt, follow-up reminder.

## 23. Documents

Documents may attach to patients, encounters, lab results, radiology reports, admissions, invoices, insurance claims, consent records, etc.

Store metadata in the database and large binary content in secure object/file storage. Access must be authorization-aware.

## 24. Reporting & Analytics Domain

Reporting and Analytics are related but distinct questions:

```text
Reporting → "What happened?"
Analytics → "Why did it happen?" and "What is likely to happen?"
```

### Reporting
Predefined operational reports drawn from other domains' data, without owning that data. Initial report catalog:

```text
OPD volume
Appointment volume and no-show rate
Revenue and payments
Lab turnaround time
Pharmacy sales
Inventory levels
Provider productivity
Patient waiting time
Bed occupancy
```

### Analytics
Builds on Reporting to surface trend and predictive insight, typically surfaced through an operational dashboard ("command center"). Examples of the kind of insight this domain should eventually produce:

```text
OPD waiting time increased 23% week-over-week.
Pharmacy stock-out risk: 12 medicines below reorder threshold.
Expected bed occupancy tomorrow: 94%.
Department with highest cancellation rate: Cardiology.
```

Reporting and Analytics both read across domain boundaries but must not become a place where business logic is duplicated — they consume the same events and records other domains already own, they do not reinterpret business rules independently.

## 25. Audit

Audit is platform infrastructure.

```text
AuditLog
├── organization
├── actor
├── action
├── entity_type
├── entity_id
├── timestamp
└── metadata
```

For important changes, preserve before/after state where appropriate.

The audit question is:

```text
WHO did WHAT, WHEN, WHERE, and WHY?
```

## 26. Major Cardinalities

```text
Organization 1 ─── N Facility
Facility 1 ─── N Department
Facility 1 ─── N Ward
Ward 1 ─── N Room
Room 1 ─── N Bed

Person 1 ─── 0..1 Patient
Person 1 ─── 0..1 Employee
Person 1 ─── 0..1 Provider

Organization 1 ─── N Patient
Organization 1 ─── N Employee
Organization 1 ─── N Provider

Provider N ─── N Facility
Provider N ─── N Specialty
Provider 1 ─── N ProviderCredential

Patient 1 ─── N ConsentRecord
Patient 1 ─── N AllergyRecord

Patient 1 ─── N Appointment
Provider 1 ─── N Appointment
Patient 1 ─── N Encounter
Appointment 0..1 ─── 1 Encounter

Encounter 1 ─── N ClinicalNote
Encounter 1 ─── N VitalRecord
Encounter 1 ─── N Diagnosis
Encounter 1 ─── N Procedure
Encounter 1 ─── N Prescription
Prescription 1 ─── N PrescriptionItem
Encounter 1 ─── N LabOrder
LabOrder 1 ─── N LabOrderItem
LabOrderItem 1 ─── 0..N LabResult
LabResult 1 ─── N LabResultObservation
Encounter 1 ─── N RadiologyOrder
RadiologyOrder 1 ─── N Study
Study 1 ─── 0..1 RadiologistReport

Patient 1 ─── N Admission
Admission 1 ─── N BedAssignment
Admission 0..1 ─── 1 DischargeSummary

Patient 1 ─── N SurgeryRequest
SurgeryRequest 0..1 ─── 1 OTBooking

Patient 1 ─── N Invoice
Invoice 1 ─── N InvoiceItem
Invoice 1 ─── N Payment
Invoice 0..1 ─── 1 Claim
```

## 27. Core Invariants

### Identity
- User is not automatically a Patient.
- Patient is not automatically a User.
- Provider is not automatically an Employee.
- Person may have multiple relationships.

### Tenant isolation
- Tenant-owned resources cannot cross organization boundaries.
- Server derives organization scope from authenticated context; never trust a client-supplied tenant ID.

### Patient
- UHID uniqueness is organization-scoped.
- Merged patients remain traceable.
- A withdrawn consent is a new state, not a deletion of the prior record.

### Provider
- A provider without an active, unexpired credential of the required type cannot perform the gated action, regardless of role/permission.

### Scheduling
- Provider/resource conflicts must be prevented according to scheduling policy.
- Availability considers schedule, exceptions, leave, holidays, and existing appointments.
- Appointment and encounter are separate concepts.
- The same conflict-prevention invariant applies to OT bookings against a theatre, not only providers against a calendar.

### Clinical
- Signed clinical information is not silently overwritten.
- Amendments preserve history.
- A prescription must be checked against active allergies and current medications before being finalized; overrides are recorded with actor and reason.

### Laboratory / Radiology
- Verified/released lab results and finalized radiology reports require controlled amendment.
- Large imaging binaries are never stored in the relational database.

### Inpatient
- Bed status and admission status are different.
- A bed cannot have conflicting active occupancy.

### Financial
- Historical invoice prices are immutable.
- Payments are not deleted to represent refunds.

## 28. Lifecycle Principles

Use explicit lifecycle states where business history matters instead of treating `deleted_at` as a universal state machine.

Examples:

```text
Appointment:
SCHEDULED → CONFIRMED → CHECKED_IN → COMPLETED
SCHEDULED → CANCELLED
SCHEDULED → NO_SHOW

Prescription:
DRAFT → ACTIVE → COMPLETED
ACTIVE → DISCONTINUED

Lab Result:
PROCESSING → RESULT_ENTERED → VERIFIED → RELEASED

Admission:
PLANNED → ADMITTED → DISCHARGED

ConsentRecord:
GRANTED → WITHDRAWN
GRANTED → EXPIRED

ProviderCredential:
ACTIVE → EXPIRED
ACTIVE → SUSPENDED → ACTIVE
ACTIVE → REVOKED

Claim:
SUBMITTED → ADJUDICATED → REMITTED
SUBMITTED → DENIED
```

## 29. Domain Ownership

Each module owns its business rules and entities.

```text
Identity        → Users, roles, permissions
Organization    → Organizations, facilities, departments
Scheduling      → Appointments, schedules, availability
Clinical        → Encounters, notes, diagnoses, procedures, allergies
Laboratory      → Tests, orders, results
Radiology       → Imaging orders, studies, reports
Inpatient       → Admissions, bed assignments, discharge summaries
Nursing         → Bedside tasks, MAR, handovers
Emergency       → Triage, priority, emergency encounters
Surgery / OT    → OT bookings, surgical team, perioperative records
Blood Bank      → Donor/unit/cross-match records (pending validation)
Pharmacy        → Products, batches, dispensing, stock
Billing         → Invoices, payments, refunds
Insurance       → Payers, claims, adjudication
Inventory       → Suppliers, procurement, stock movements
Reporting       → Cross-domain read-only reports and analytics
Audit           → Audit records
```

Another domain may reference an entity, but should not directly mutate another module's internal state without an explicit application-level contract.

## 30. Cross-Domain Workflows

### Scheduled consultation

```text
Patient
  ↓
Appointment
  ↓
Check-in
  ↓
Queue
  ↓
Encounter
  ↓
Clinical Care
```

### Walk-in

```text
Patient
  ↓
Registration
  ↓
Queue
  ↓
Encounter
```

### Emergency

```text
Patient
  ↓
Emergency Arrival
  ↓
Triage
  ↓
Emergency Encounter
  ↓
Treatment
  ↓
Admission / Discharge / Transfer
```

### Laboratory

```text
Encounter
  ↓
Lab Order
  ↓
Laboratory Processing
  ↓
Result
  ↓
Verification
  ↓
Release
```

### Radiology

```text
Encounter
  ↓
Radiology Order
  ↓
Study
  ↓
Radiologist Report
  ↓
Finalization
```

### Pharmacy

```text
Encounter
  ↓
Prescription (allergy/interaction check)
  ↓
Pharmacy
  ↓
Dispensing
  ↓
Stock Movement
```

### Inpatient

```text
Patient
  ↓
Admission
  ↓
Bed Assignment
  ↓
Transfer(s)
  ↓
Discharge
  ↓
Discharge Summary
```

### Surgery / OT

```text
Surgery Request
  ↓
Approval + Consent
  ↓
OT Booking
  ↓
Pre-op
  ↓
Procedure
  ↓
Post-op Record
  ↓
Recovery
```

### Billing

```text
Clinical / Operational Service
  ↓
Invoice
  ↓
Payment or Claim
  ↓
Optional Refund
```

## 31. Transaction Boundaries

Keep transactions around atomic business operations:

- register patient + identifiers
- book appointment
- admit patient + allocate bed
- create prescription + items
- create lab order + items
- create invoice + items
- record payment + financial updates

Do not introduce distributed transactions across future services prematurely.

## 32. Anti-Patterns

Do not create generic entities merely to avoid domain modeling:

```text
GenericRecord
UniversalEntity
HealthcareData
Transaction
Metadata
```

Do not replace relational domain entities with arbitrary JSON such as:

```text
patient_data
appointment_data
clinical_data
```

JSON is acceptable when the data is genuinely flexible, not as an escape hatch from proper modeling.

Do not make every domain entity directly dependent on external interoperability standards.

## 33. Future Interoperability

The architecture should remain capable of integrating with external systems without those systems dictating the internal domain model. Categories to plan for:

```text
FHIR
HL7 (ADT/ORM/ORU/SIU messaging)
DICOM / PACS / RIS (imaging)
ABDM / ABHA (India health-ID ecosystem)
LIS (external lab analyzers/systems)
Payment gateways
Insurance / TPA systems
SMS / WhatsApp / Email providers
Accounting systems
```

Prefer an adapter pattern:

```text
Integration Interface
       │
       ├── Provider A
       ├── Provider B
       └── Provider C
```

Business logic should depend on the internal domain model and a stable integration interface — never directly on a specific vendor's API shape. Internal domain models should remain separate from external integration representations.

## 34. Future AI

AI interactions must follow:

```text
User
  ↓
Authorized Application
  ↓
Controlled Data Retrieval
  ↓
AI Service
  ↓
Suggestion / Summary
  ↓
Human Review
  ↓
Optional Human Action
```

AI must not bypass authorization or silently modify authoritative clinical records, autonomously diagnose or prescribe, or approve financial transactions.

## 35. Future Workflow Automation

Certain domain rules are naturally expressed as trigger → condition → action, and are worth a shared engine rather than reimplementing the pattern per-domain:

```text
Trigger
  ↓
Condition
  ↓
Action
```

Example (already implied by the Laboratory domain's critical-result alerting, §10):

```text
Lab Result Created
  ↓
Result = Critical
  ↓
Notify Provider
  ↓
Create Alert
  ↓
Escalate if unacknowledged
```

This should remain a future, opt-in capability — do not build a general rules engine before at least one concrete trigger→action case (critical lab alerting is the natural first one) is implemented directly in its owning domain.

## 36. AI Coding-Agent Rules

Before adding an entity, answer:

1. What real-world concept does it represent?
2. Which domain owns it?
3. What is its lifecycle?
4. Who can create it?
5. Who can modify it?
6. What is its tenant scope?
7. What entities does it relate to?
8. What history must be retained?
9. What constraints are required?
10. Which workflow/API depends on it?

If these cannot be answered, stop and clarify the model before coding.

## 37. Next Artifact

The next document is:

```text
DATABASE_ERD.md
```

It will translate this domain model into tables, keys, constraints, indexes, tenant boundaries, timestamps, status enums, audit fields, and concurrency rules — including the new Consent, Allergy, Credentialing, Radiology, Nursing, Emergency, Surgery/OT, and Insurance entities introduced in this revision.

After that:

```text
API_CONTRACTS.md
```

Then implementation begins with the backend/database foundation.

## 38. Final Domain Principle

The system models real hospital workflows rather than a collection of CRUD tables:

```text
PERSON
  ↓
PATIENT / PROVIDER / EMPLOYEE
  ↓
ORGANIZATION / FACILITY / DEPARTMENT
  ↓
SCHEDULE
  ↓
APPOINTMENT
  ↓
CHECK-IN / QUEUE
  ↓
ENCOUNTER
  ↓
CLINICAL CARE
  ├── NOTES
  ├── VITALS
  ├── DIAGNOSIS / ALLERGY CHECK
  ├── PROCEDURES
  ├── PRESCRIPTION
  └── LAB / RADIOLOGY ORDERS → RESULTS

PATIENT → ADMISSION → NURSING → BED → TRANSFER → DISCHARGE

EMERGENCY ARRIVAL → TRIAGE → EMERGENCY ENCOUNTER

SURGERY REQUEST → OT BOOKING → PROCEDURE → POST-OP

SERVICES → BILLING → INSURANCE CLAIM (optional) → PAYMENT

PRESCRIPTION → PHARMACY → INVENTORY → DISPENSING
```

The database and APIs must preserve these domain boundaries.
