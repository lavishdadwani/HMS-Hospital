# Hospital Management System — Database ERD & PostgreSQL Blueprint

**Document Status:** Living Database Specification  
**Version:** 0.1  
**Last Updated:** 2026-08-12  
**Related Documents:** `PROJECT_CONTEXT.md`, `DOMAIN_MODEL.md`

---

# 1. Purpose

This document translates the domain model into a concrete relational database design.

The initial database will use:

**PostgreSQL**

The design prioritizes:

- tenant isolation
- referential integrity
- transactional consistency
- auditability
- clinical history preservation
- scheduling concurrency safety
- query performance
- future extensibility

This is the blueprint from which database migrations should eventually be created.

---

# 2. Database Principles

## 2.1 Relational First

Core healthcare data is relational.

Use:

- primary keys
- foreign keys
- unique constraints
- check constraints
- indexes
- transactions

Do not use JSON as a replacement for relational modeling.

JSON/JSONB is allowed for genuinely flexible metadata where appropriate.

---

# 3. ID Strategy

Use PostgreSQL UUIDs for internal primary keys.

Preferred:

```sql
id UUID PRIMARY KEY
```

Use PostgreSQL UUID generation supported by the selected PostgreSQL version.

Internal IDs are not the same as human-facing identifiers.

Examples:

```text
Internal ID:
550e8400-e29b-41d4-a716-446655440000

UHID:
ABC-000123

Employee Code:
EMP-00421

Invoice Number:
INV-2026-000182
```

---

# 4. Standard Timestamp Strategy

Most tables should use:

```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT now()
updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
```

For historical events, use:

```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT now()
```

Do not use application-local timestamps for persistence.

Store event timestamps in UTC.

Convert to organization/facility timezone at presentation boundaries.

---

# 5. Standard Audit Columns

Where applicable:

```text
created_at
updated_at
created_by
updated_by
```

Do not automatically add every possible audit column to every table.

For domain-specific events, use explicit fields such as:

```text
signed_by
signed_at

verified_by
verified_at

cancelled_by
cancelled_at
```

---

# 6. Tenant Strategy

The organization is the primary tenant.

Most business tables should have:

```text
organization_id UUID NOT NULL
```

even if the organization can technically be inferred through another relationship.

Why?

Because explicit tenant scope:

- simplifies safe queries
- improves indexing
- reduces accidental cross-tenant access
- makes security reviews easier

However, avoid redundant tenant IDs where they create inconsistency risk unless the value is deliberately maintained and constrained.

---

# 7. Tenant Isolation Rule

Every repository/service query for tenant-owned data must be scoped by the authenticated organization.

Bad:

```sql
SELECT *
FROM patients
WHERE id = $1;
```

Preferred conceptual query:

```sql
SELECT *
FROM patients
WHERE id = $1
  AND organization_id = $2;
```

The server derives `$2` from authenticated context.

The client must not be trusted to define tenant scope.

---

# 8. Organization Tables

## 8.1 organizations

```text
organizations
────────────────────────────────
id                  UUID PK
name                VARCHAR
legal_name          VARCHAR NULL
code                VARCHAR
status              VARCHAR
timezone            VARCHAR
locale              VARCHAR NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraints:

```text
UNIQUE(code)
```

Potential status:

```text
ACTIVE
SUSPENDED
INACTIVE
```

---

# 9. facilities

```text
facilities
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
name                VARCHAR
code                VARCHAR
facility_type       VARCHAR
status              VARCHAR
address_line_1      VARCHAR
address_line_2      VARCHAR NULL
city                VARCHAR
state               VARCHAR
postal_code         VARCHAR
country             VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraints:

```text
FK organization_id → organizations.id

UNIQUE(organization_id, code)
```

Indexes:

```text
(organization_id)
(organization_id, status)
```

---

# 10. departments

```text
departments
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
facility_id         UUID FK
name                VARCHAR
code                VARCHAR
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraints:

```text
FK organization_id → organizations.id
FK facility_id → facilities.id

UNIQUE(facility_id, code)
```

Important:

The backend must ensure the facility belongs to the same organization.

A normal foreign key alone does not enforce that cross-column tenant relationship.

---

# 11. wards

```text
wards
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
facility_id         UUID FK
name                VARCHAR
code                VARCHAR
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraints:

```text
UNIQUE(facility_id, code)
```

---

# 12. rooms

```text
rooms
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
facility_id         UUID FK
ward_id             UUID FK
name                VARCHAR
code                VARCHAR
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraints:

```text
UNIQUE(ward_id, code)
```

---

# 13. beds

```text
beds
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
facility_id         UUID FK
ward_id             UUID FK
room_id             UUID FK
code                VARCHAR
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Potential status:

```text
AVAILABLE
OCCUPIED
RESERVED
BLOCKED
CLEANING
OUT_OF_SERVICE
```

Constraints:

```text
UNIQUE(room_id, code)
```

---

# 14. Identity Tables

## 14.1 persons

```text
persons
────────────────────────────────
id                  UUID PK
first_name          VARCHAR
middle_name         VARCHAR NULL
last_name           VARCHAR NULL
date_of_birth       DATE NULL
gender              VARCHAR NULL
phone               VARCHAR NULL
email               VARCHAR NULL
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Do not make phone/email globally unique.

One person may have shared or changed contact information.

Potential status:

```text
ACTIVE
INACTIVE
```

---

# 15. patients

```text
patients
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
person_id           UUID FK
uhid                VARCHAR
status              VARCHAR
registered_at       TIMESTAMPTZ
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraints:

```text
UNIQUE(organization_id, uhid)

UNIQUE(organization_id, person_id)
```

The second constraint means a person has at most one patient record per organization.

---

# 16. patient_identifiers

```text
patient_identifiers
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
patient_id          UUID FK
identifier_type     VARCHAR
identifier_value    VARCHAR
issuing_authority   VARCHAR NULL
is_primary          BOOLEAN
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Indexes:

```text
(organization_id, identifier_type, identifier_value)
(patient_id)
```

Uniqueness should be designed per identifier type/authority.

Do not blindly use:

```text
UNIQUE(identifier_value)
```

because different identifier systems can legitimately reuse formats.

---

# 17. patient_merge_history

```text
patient_merge_history
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
source_patient_id   UUID FK
target_patient_id   UUID FK
reason              TEXT
merged_by           UUID FK → users.id
merged_at           TIMESTAMPTZ
```

Important:

```text
source_patient_id != target_patient_id
```

A merged patient must remain traceable.

---

# 18. employees

```text
employees
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
person_id           UUID FK
employee_code       VARCHAR
joining_date        DATE NULL
employment_type     VARCHAR
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraints:

```text
UNIQUE(organization_id, employee_code)
UNIQUE(organization_id, person_id)
```

---

# 19. providers

```text
providers
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
person_id           UUID FK
provider_type       VARCHAR
license_number      VARCHAR NULL
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

A provider does not have to be an employee.

Potential provider types:

```text
DOCTOR
NURSE
TECHNICIAN
THERAPIST
PSYCHOLOGIST
OTHER
```

---

# 20. specialties

```text
specialties
────────────────────────────────
id                  UUID PK
name                VARCHAR
code                VARCHAR NULL
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 21. provider_specialties

```text
provider_specialties
────────────────────────────────
provider_id         UUID FK
specialty_id        UUID FK
created_at          TIMESTAMPTZ
```

Primary key:

```text
(provider_id, specialty_id)
```

---

# 22. provider_facilities

```text
provider_facilities
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
provider_id         UUID FK
facility_id         UUID FK
department_id       UUID NULL
status              VARCHAR
start_date          DATE
end_date            DATE NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

This relationship is critical for scheduling.

Indexes:

```text
(provider_id, facility_id)
(facility_id, department_id)
```

---

# 23. Users & Authorization

## 23.1 users

```text
users
────────────────────────────────
id                  UUID PK
organization_id     UUID NULL
person_id           UUID NULL
email               VARCHAR
username            VARCHAR NULL
password_hash       TEXT NULL
status              VARCHAR
last_login_at       TIMESTAMPTZ NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Important:

Platform-level users may not belong to one organization.

Therefore:

```text
organization_id NULL
```

may be allowed for platform administrators.

Unique email/username rules must be deliberately designed around account scope.

---

# 24. roles

```text
roles
────────────────────────────────
id                  UUID PK
organization_id     UUID NULL
name                VARCHAR
code                VARCHAR
description         TEXT NULL
is_system_role      BOOLEAN
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

System roles may be global.

Organization-defined roles are tenant-specific.

---

# 25. permissions

```text
permissions
────────────────────────────────
id                  UUID PK
code                VARCHAR
description         TEXT
created_at          TIMESTAMPTZ
```

Example:

```text
patients.read
patients.create
patients.update
appointments.read
appointments.create
appointments.update
appointments.cancel
encounters.read
encounters.create
lab_results.verify
lab_results.release
```

Permission codes should be unique.

---

# 26. role_permissions

```text
role_permissions
────────────────────────────────
role_id             UUID FK
permission_id       UUID FK
```

Primary key:

```text
(role_id, permission_id)
```

---

# 27. user_role_assignments

```text
user_role_assignments
────────────────────────────────
id                  UUID PK
user_id             UUID FK
role_id             UUID FK
scope_type          VARCHAR
organization_id     UUID NULL
facility_id         UUID NULL
department_id       UUID NULL
assigned_by         UUID FK
assigned_at         TIMESTAMPTZ
revoked_at          TIMESTAMPTZ NULL
```

Potential scope:

```text
PLATFORM
ORGANIZATION
FACILITY
DEPARTMENT
```

Only the relevant scope ID should be populated.

Example:

```text
scope_type = FACILITY
facility_id = ...
organization_id = ...
department_id = NULL
```

---

# 28. Scheduling Tables

## 28.1 appointment_types

```text
appointment_types
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
name                VARCHAR
code                VARCHAR
duration_minutes    INTEGER
buffer_minutes      INTEGER
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraints:

```text
duration_minutes > 0
buffer_minutes >= 0
UNIQUE(organization_id, code)
```

---

# 29. provider_appointment_types

```text
provider_appointment_types
────────────────────────────────
provider_id             UUID FK
appointment_type_id     UUID FK
duration_minutes        INTEGER NULL
buffer_minutes          INTEGER NULL
status                  VARCHAR
created_at              TIMESTAMPTZ
updated_at              TIMESTAMPTZ
```

Primary key:

```text
(provider_id, appointment_type_id)
```

Optional overrides allow:

```text
Organization default = 30 minutes
Dr. A override = 45 minutes
```

---

# 30. provider_schedules

```text
provider_schedules
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
provider_id         UUID FK
facility_id         UUID FK
department_id       UUID NULL
day_of_week         SMALLINT
start_time          TIME
end_time            TIME
status              VARCHAR
effective_from      DATE
effective_until     DATE NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraints:

```text
day_of_week BETWEEN 0 AND 6
start_time < end_time
```

Use an agreed convention:

```text
0 = Sunday
1 = Monday
...
6 = Saturday
```

---

# 31. schedule_exceptions

```text
schedule_exceptions
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
provider_id         UUID FK
facility_id         UUID FK
department_id       UUID NULL
exception_date      DATE
start_time          TIME NULL
end_time            TIME NULL
exception_type      VARCHAR
reason              TEXT NULL
created_by          UUID FK
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Potential types:

```text
MODIFIED
BLOCKED
ADDED
```

---

# 32. provider_leaves

```text
provider_leaves
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
provider_id         UUID FK
facility_id         UUID NULL
start_at            TIMESTAMPTZ
end_at              TIMESTAMPTZ
leave_type          VARCHAR
reason              TEXT NULL
status              VARCHAR
approved_by         UUID NULL
approved_at         TIMESTAMPTZ NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraint:

```text
start_at < end_at
```

---

# 33. holidays

```text
holidays
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
facility_id         UUID NULL
holiday_date        DATE
name                VARCHAR
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

A NULL facility means organization-wide.

---

# 34. appointments

This is one of the most important tables.

```text
appointments
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
patient_id          UUID FK
provider_id         UUID FK
facility_id         UUID FK
department_id       UUID NULL
appointment_type_id UUID FK
scheduled_start     TIMESTAMPTZ
scheduled_end       TIMESTAMPTZ
status              VARCHAR
reason              TEXT NULL
notes               TEXT NULL
created_by          UUID FK
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraint:

```text
scheduled_start < scheduled_end
```

---

# 35. Appointment Conflict Prevention

Application code alone is insufficient.

Use PostgreSQL concurrency protection.

Preferred strategy:

```text
GiST index
+
EXCLUDE constraint
```

Conceptually:

```sql
EXCLUDE USING gist (
    provider_id WITH =,
    tstzrange(scheduled_start, scheduled_end, '[)') WITH &&
)
WHERE (
    status IN (
        'SCHEDULED',
        'CONFIRMED',
        'CHECKED_IN',
        'IN_PROGRESS'
    )
);
```

The exact migration syntax must account for PostgreSQL extensions/types and should be tested before production.

The purpose is:

> A provider cannot have overlapping active appointments.

If hospital policy later allows controlled double-booking, this rule must be deliberately redesigned.

---

# 36. Appointment History

```text
appointment_history
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
appointment_id      UUID FK
action              VARCHAR
old_start           TIMESTAMPTZ NULL
old_end             TIMESTAMPTZ NULL
new_start           TIMESTAMPTZ NULL
new_end             TIMESTAMPTZ NULL
reason              TEXT NULL
changed_by          UUID FK
created_at          TIMESTAMPTZ
```

This is not a replacement for the global audit log.

Appointment history is domain history.

Audit log is platform-level traceability.

---

# 37. Check-ins

```text
appointment_check_ins
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
appointment_id      UUID FK
checked_in_by       UUID FK
checked_in_at       TIMESTAMPTZ
token_number        VARCHAR NULL
created_at          TIMESTAMPTZ
```

An appointment should normally have at most one active check-in.

---

# 38. Queue Entries

```text
queue_entries
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
facility_id         UUID FK
department_id       UUID FK
provider_id         UUID NULL
appointment_id      UUID NULL
encounter_id        UUID NULL
token_number        VARCHAR
priority             VARCHAR
status               VARCHAR
joined_at            TIMESTAMPTZ
called_at            TIMESTAMPTZ NULL
service_started_at   TIMESTAMPTZ NULL
completed_at         TIMESTAMPTZ NULL
created_at           TIMESTAMPTZ
updated_at           TIMESTAMPTZ
```

A queue entry may originate from:

```text
Appointment
Walk-in
Emergency
```

Therefore appointment_id can be NULL.

---

# 39. Clinical Tables

## 39.1 encounters

```text
encounters
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
patient_id          UUID FK
provider_id         UUID NULL
facility_id         UUID FK
department_id       UUID NULL
appointment_id      UUID NULL
encounter_type      VARCHAR
status              VARCHAR
started_at          TIMESTAMPTZ
ended_at            TIMESTAMPTZ NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Potential encounter types:

```text
OPD
EMERGENCY
FOLLOW_UP
INPATIENT
TELEMEDICINE
PROCEDURE
OTHER
```

---

# 40. clinical_notes

```text
clinical_notes
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
encounter_id        UUID FK
author_provider_id  UUID FK
note_type           VARCHAR
status              VARCHAR
current_version     INTEGER
signed_at           TIMESTAMPTZ NULL
signed_by           UUID NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Potential status:

```text
DRAFT
SIGNED
AMENDED
VOIDED
```

---

# 41. clinical_note_versions

```text
clinical_note_versions
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
clinical_note_id    UUID FK
version_number      INTEGER
content             TEXT
created_by          UUID FK
created_at          TIMESTAMPTZ
```

Constraint:

```text
UNIQUE(clinical_note_id, version_number)
```

---

# 42. vital_records

```text
vital_records
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
patient_id          UUID FK
encounter_id        UUID FK
recorded_by         UUID FK
recorded_at         TIMESTAMPTZ
created_at          TIMESTAMPTZ
```

---

# 43. vital_observations

```text
vital_observations
────────────────────────────────
id                  UUID PK
vital_record_id     UUID FK
type                VARCHAR
value_numeric       NUMERIC NULL
value_text          VARCHAR NULL
unit                VARCHAR NULL
```

For blood pressure, do not force:

```text
"120/80"
```

into a generic text value if structured systolic/diastolic data is needed.

A future specialized observation model can be introduced if required.

---

# 44. diagnoses

Reference catalog:

```text
diagnoses
────────────────────────────────
id                  UUID PK
code                VARCHAR
name                VARCHAR
description         TEXT NULL
coding_system       VARCHAR
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 45. encounter_diagnoses

```text
encounter_diagnoses
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
encounter_id        UUID FK
diagnosis_id        UUID FK
diagnosis_type      VARCHAR
clinical_status     VARCHAR NULL
recorded_by         UUID FK
created_at          TIMESTAMPTZ
```

Potential diagnosis types:

```text
PRIMARY
SECONDARY
```

---

# 46. procedures

Reference catalog:

```text
procedures
────────────────────────────────
id                  UUID PK
code                VARCHAR
name                VARCHAR
description         TEXT NULL
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 47. encounter_procedures

```text
encounter_procedures
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
encounter_id        UUID FK
procedure_id        UUID FK
performed_by        UUID FK
performed_at        TIMESTAMPTZ
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 48. medications

Clinical medication catalog:

```text
medications
────────────────────────────────
id                  UUID PK
generic_name        VARCHAR
brand_name          VARCHAR NULL
strength            VARCHAR NULL
dosage_form         VARCHAR NULL
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

This catalog should eventually support normalized medication concepts where required.

---

# 49. prescriptions

```text
prescriptions
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
patient_id          UUID FK
encounter_id        UUID FK
prescriber_id       UUID FK
status              VARCHAR
issued_at           TIMESTAMPTZ NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 50. prescription_items

```text
prescription_items
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
prescription_id     UUID FK
medication_id       UUID FK
dose                VARCHAR
dose_unit           VARCHAR NULL
route               VARCHAR NULL
frequency           VARCHAR
duration_value      INTEGER NULL
duration_unit       VARCHAR NULL
quantity            NUMERIC NULL
instructions        TEXT NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

The prescribed instructions should remain historically stable even if the medication catalog changes.

---

# 51. Laboratory Tables

## 51.1 lab_tests

```text
lab_tests
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
code                VARCHAR
name                VARCHAR
description         TEXT NULL
specimen_type       VARCHAR NULL
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Use organization-specific catalogs initially.

A global reference catalog can be introduced later.

---

# 52. lab_orders

```text
lab_orders
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
patient_id          UUID FK
encounter_id        UUID FK
ordering_provider_id UUID FK
facility_id         UUID FK
status              VARCHAR
ordered_at          TIMESTAMPTZ
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 53. lab_order_items

```text
lab_order_items
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
lab_order_id        UUID FK
lab_test_id         UUID FK
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 54. lab_results

```text
lab_results
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
lab_order_item_id   UUID FK
status              VARCHAR
performed_at        TIMESTAMPTZ NULL
verified_at         TIMESTAMPTZ NULL
verified_by         UUID NULL
released_at         TIMESTAMPTZ NULL
released_by         UUID NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 55. lab_result_observations

```text
lab_result_observations
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
lab_result_id       UUID FK
analyte             VARCHAR
value_numeric       NUMERIC NULL
value_text          TEXT NULL
unit                VARCHAR NULL
reference_range     VARCHAR NULL
flag                VARCHAR NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 56. Laboratory History

Verified/released results must be amendable without losing history.

A future version table may be:

```text
lab_result_versions
────────────────────────────────
id
lab_result_id
version_number
snapshot
changed_by
reason
created_at
```

Do not implement arbitrary overwriting.

---

# 57. Referrals

```text
referrals
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
patient_id          UUID FK
source_encounter_id UUID FK
from_provider_id    UUID FK
to_provider_id      UUID NULL
to_department_id    UUID NULL
reason              TEXT
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 58. Follow-ups

```text
follow_ups
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
patient_id          UUID FK
encounter_id        UUID FK
provider_id         UUID FK
recommended_date    DATE NULL
instructions        TEXT NULL
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 59. Inpatient Tables

## 59.1 admissions

```text
admissions
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
patient_id          UUID FK
facility_id         UUID FK
admitting_provider_id UUID FK NULL
status              VARCHAR
admitted_at         TIMESTAMPTZ
discharged_at       TIMESTAMPTZ NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 60. bed_assignments

```text
bed_assignments
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
admission_id        UUID FK
bed_id              UUID FK
assigned_at         TIMESTAMPTZ
released_at         TIMESTAMPTZ NULL
assigned_by         UUID FK
released_by         UUID NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Critical invariant:

```text
One bed cannot have overlapping active assignments.
```

This should be protected at the database level using the same range/concurrency principles as appointment booking.

---

# 61. Pharmacy Tables

Pharmacy is intentionally separate from clinical medication concepts.

## 61.1 drug_products

```text
drug_products
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
medication_id       UUID FK
brand_name          VARCHAR NULL
strength            VARCHAR NULL
dosage_form         VARCHAR NULL
manufacturer        VARCHAR NULL
pack_size           VARCHAR NULL
status              VARCHAR
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

---

# 62. drug_batches

```text
drug_batches
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
drug_product_id     UUID FK
batch_number        VARCHAR
manufacture_date    DATE NULL
expiry_date         DATE
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraint:

```text
UNIQUE(organization_id, drug_product_id, batch_number)
```

---

# 63. Inventory

Future initial structure:

```text
inventory_locations
────────────────────────────────
id
organization_id
facility_id
name
code
status
created_at
updated_at
```

Then:

```text
inventory_balances
────────────────────────────────
id
organization_id
inventory_location_id
drug_batch_id
quantity
reserved_quantity
created_at
updated_at
```

Unique:

```text
(inventory_location_id, drug_batch_id)
```

---

# 64. Stock Movements

```text
stock_movements
────────────────────────────────
id
organization_id
inventory_location_id
drug_batch_id
movement_type
quantity
reference_type
reference_id
performed_by
created_at
```

Potential movement types:

```text
PURCHASE
RECEIPT
DISPENSE
RETURN
ADJUSTMENT
TRANSFER
DAMAGE
EXPIRY
```

Never modify stock without considering whether a corresponding movement should exist.

---

# 65. Dispensing

Future structure:

```text
dispensations
────────────────────────────────
id
organization_id
patient_id
prescription_id
facility_id
dispensed_by
status
dispensed_at
created_at
updated_at
```

Items:

```text
dispensation_items
────────────────────────────────
id
dispensation_id
prescription_item_id
drug_product_id
drug_batch_id
quantity
created_at
```

Dispensing generates stock movements.

---

# 66. Billing Tables

## 66.1 invoices

```text
invoices
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
patient_id          UUID FK
facility_id         UUID FK
invoice_number      VARCHAR
status              VARCHAR
subtotal            NUMERIC
discount_total      NUMERIC
tax_total           NUMERIC
grand_total         NUMERIC
issued_at           TIMESTAMPTZ NULL
created_by          UUID FK
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Constraint:

```text
UNIQUE(organization_id, invoice_number)
```

Historical invoices should preserve their original financial values.

---

# 67. invoice_items

```text
invoice_items
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
invoice_id          UUID FK
description         TEXT
quantity            NUMERIC
unit_price          NUMERIC
discount_amount     NUMERIC
tax_amount          NUMERIC
total_amount        NUMERIC
source_type         VARCHAR NULL
source_id           UUID NULL
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Do not assume `source_id` can be a normal foreign key because billable sources can belong to multiple domains.

If stronger referential integrity is needed later, introduce domain-specific billing source tables.

---

# 68. Payments

```text
payments
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
invoice_id          UUID FK
amount              NUMERIC
payment_method      VARCHAR
reference_number    VARCHAR NULL
status              VARCHAR
received_at         TIMESTAMPTZ
received_by         UUID FK
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

Potential methods:

```text
CASH
CARD
UPI
BANK_TRANSFER
INSURANCE
OTHER
```

---

# 69. Refunds

```text
refunds
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
payment_id          UUID FK
amount              NUMERIC
reason              TEXT
status              VARCHAR
authorized_by       UUID FK
created_at          TIMESTAMPTZ
updated_at          TIMESTAMPTZ
```

A refund does not delete the original payment.

---

# 70. Audit Log

```text
audit_logs
────────────────────────────────
id                  UUID PK
organization_id     UUID NULL
actor_user_id       UUID NULL
action              VARCHAR
entity_type         VARCHAR
entity_id           UUID NULL
request_id          VARCHAR NULL
ip_address          INET NULL
user_agent          TEXT NULL
metadata            JSONB NULL
created_at          TIMESTAMPTZ
```

Do not store sensitive clinical payloads unnecessarily.

Audit logs should be append-oriented.

---

# 71. Documents

```text
documents
────────────────────────────────
id                  UUID PK
organization_id     UUID FK
entity_type         VARCHAR
entity_id           UUID
storage_key         TEXT
file_name           VARCHAR
mime_type           VARCHAR
file_size           BIGINT
uploaded_by         UUID FK
created_at          TIMESTAMPTZ
```

Files should live in object storage.

The database stores metadata and secure references.

---

# 72. Indexing Strategy

Indexes should be created based on access patterns.

Minimum high-value indexes:

```text
patients:
    (organization_id, uhid)
    (organization_id, person_id)
    (organization_id, phone)
    (organization_id, created_at)

patient_identifiers:
    (organization_id, identifier_type, identifier_value)

providers:
    (organization_id, status)

provider_facilities:
    (organization_id, facility_id, provider_id)

appointments:
    (organization_id, scheduled_start)
    (organization_id, provider_id, scheduled_start)
    (organization_id, patient_id, scheduled_start)
    (organization_id, facility_id, scheduled_start)

encounters:
    (organization_id, patient_id, started_at)
    (organization_id, provider_id, started_at)

lab_orders:
    (organization_id, patient_id, ordered_at)
    (organization_id, status)

admissions:
    (organization_id, patient_id, admitted_at)
    (organization_id, status)

invoices:
    (organization_id, patient_id, created_at)
    (organization_id, status)

audit_logs:
    (organization_id, created_at)
    (organization_id, entity_type, entity_id)
```

Do not create indexes on every column.

Every index has a write/storage cost.

---

# 73. Composite Tenant Indexes

For tenant-heavy queries, prefer:

```text
(organization_id, useful_filter)
```

over:

```text
(useful_filter)
```

when nearly every query includes organization scope.

Example:

```text
(organization_id, scheduled_start)
```

is generally more useful than:

```text
(scheduled_start)
```

for tenant-scoped appointment searches.

---

# 74. Foreign Keys

Foreign keys are mandatory for core relationships.

Examples:

```text
patients.organization_id → organizations.id

patients.person_id → persons.id

appointments.patient_id → patients.id

appointments.provider_id → providers.id

encounters.patient_id → patients.id

prescriptions.encounter_id → encounters.id
```

Do not rely entirely on application code for referential integrity.

---

# 75. Cross-Tenant Foreign Keys

A normal FK:

```text
patient_id → patients.id
```

does not prove:

```text
patient.organization_id
=
appointment.organization_id
```

For critical tables, consider composite tenant-aware foreign keys.

Example conceptual approach:

```text
patients:
    UNIQUE(id, organization_id)

appointments:
    FOREIGN KEY(patient_id, organization_id)
        REFERENCES patients(id, organization_id)
```

This is especially useful for preventing accidental cross-tenant references at the database level.

Use this pattern selectively where it provides meaningful protection without making the schema unnecessarily difficult to maintain.

---

# 76. Check Constraints

Use database constraints for basic invariants.

Examples:

```text
duration_minutes > 0

buffer_minutes >= 0

scheduled_start < scheduled_end

start_at < end_at

amount >= 0

quantity >= 0

grand_total >= 0
```

Business rules that require external context remain in the service/domain layer.

---

# 77. Status Values

Status values should be controlled.

Options:

### PostgreSQL ENUM

Good when:

- values are stable
- schema-level enforcement is desired

### VARCHAR + CHECK

Good when:

- values may evolve
- migrations should be simpler

### Reference table

Good when:

- organizations need configurable values
- statuses contain metadata

For the initial implementation, use enums/check constraints selectively.

Do not create 50 PostgreSQL enums before requirements stabilize.

---

# 78. Soft Delete

Do not add:

```text
deleted_at
```

to every table automatically.

For important clinical records prefer lifecycle states.

Examples:

```text
Prescription → DISCONTINUED
Lab Result → AMENDED
Clinical Note → VOIDED
Patient → MERGED / INACTIVE
Appointment → CANCELLED
```

Physical deletion should be rare and governed by retention requirements.

---

# 79. Data Retention

Retention policies are a product/legal requirement, not merely a database feature.

The architecture should support retention rules without assuming one universal period.

Different data categories may have different requirements.

Examples:

```text
clinical records
financial records
audit logs
system logs
documents
notifications
```

Do not implement automatic destructive deletion until retention requirements are defined.

---

# 80. Encryption

Sensitive data should be protected through:

```text
TLS in transit
encryption at rest
secure secret management
database access controls
object storage access controls
```

Field-level encryption may be considered for particularly sensitive identifiers if required.

Do not encrypt everything at the application layer without considering:

- indexing
- searching
- key management
- rotation
- operational complexity

---

# 81. Backups

Production database strategy must eventually include:

```text
automated backups
point-in-time recovery
backup encryption
restore testing
disaster recovery
retention
```

A backup that has never been restored/tested should not be considered reliable.

---

# 82. Migration Strategy

All schema changes must use migrations.

Never manually modify production schema as the normal workflow.

Migration sequence:

```text
Create migration
    ↓
Review
    ↓
Run locally
    ↓
Run tests
    ↓
Run staging
    ↓
Deploy
```

Migrations should be:

- deterministic
- reviewable
- reversible where practical
- safe for production

---

# 83. Seed Data

Seed only data required for development/system functionality.

Examples:

```text
system permissions
system roles
basic appointment statuses
development organization
development facility
```

Do not put real patient data into source control.

---

# 84. Database Transactions

Examples of transactional operations:

## Register Patient

```text
Create Person
+
Create Patient
+
Create UHID/Identifier
```

## Book Appointment

```text
Validate availability
+
Reserve slot
+
Create appointment
```

## Admit Patient

```text
Validate bed
+
Assign bed
+
Create admission
```

## Prescription

```text
Create prescription
+
Create prescription items
```

## Invoice

```text
Create invoice
+
Create invoice items
```

---

# 85. Concurrency-Critical Operations

These require special treatment:

```text
appointment booking
bed assignment
inventory decrement
payment processing
unique identifier generation
patient merge
```

Never assume:

```text
SELECT → check → INSERT
```

is automatically safe.

Use:

- database constraints
- transactions
- locks
- atomic updates
- exclusion constraints

where appropriate.

---

# 86. UHID Generation

UHID should be organization-scoped.

Example:

```text
ORG-A
    ABC-000001
    ABC-000002

ORG-B
    XYZ-000001
```

Do not generate:

```text
MAX(uhid) + 1
```

because concurrent requests can produce duplicates.

Use a database sequence/counter strategy or another concurrency-safe identifier generator.

---

# 87. Human-Readable Numbers

The same principle applies to:

```text
UHID
Employee Code
Appointment Number
Token Number
Invoice Number
Receipt Number
```

Human-facing numbers must be generated atomically.

They should not be the primary key.

---

# 88. Appointment Number

The system may have:

```text
Appointment ID:
UUID

Appointment Number:
APT-2026-000123
```

The UUID is internal.

The appointment number is for humans/UI/support.

---

# 89. Queue Token

Queue tokens may be scoped to:

```text
facility
department
date
queue
```

Example:

```text
CARD-023
```

Token generation must be concurrency-safe.

Do not use:

```text
count(queue_entries) + 1
```

---

# 90. Bed Occupancy Constraint

A bed should not have overlapping active assignments.

Conceptually:

```text
bed_id
+
tstzrange(assigned_at, released_at)
```

with an exclusion constraint.

Open-ended assignments may use:

```text
NULL released_at
```

and should be represented appropriately in range logic.

---

# 91. Database ERD — High-Level

```text
ORGANIZATIONS
│
├── FACILITIES
│   ├── DEPARTMENTS
│   ├── WARDS
│   │   └── ROOMS
│   │       └── BEDS
│   │
│   └── PROVIDER_FACILITIES
│
├── PERSONS
│   ├── PATIENTS
│   │   ├── PATIENT_IDENTIFIERS
│   │   ├── APPOINTMENTS
│   │   ├── ENCOUNTERS
│   │   ├── ADMISSIONS
│   │   └── INVOICES
│   │
│   ├── EMPLOYEES
│   └── PROVIDERS
│       ├── PROVIDER_SPECIALTIES
│       ├── PROVIDER_FACILITIES
│       ├── PROVIDER_SCHEDULES
│       ├── PROVIDER_LEAVES
│       └── APPOINTMENTS
│
├── USERS
│   └── USER_ROLE_ASSIGNMENTS
│       └── ROLES
│           └── ROLE_PERMISSIONS
│               └── PERMISSIONS
│
├── APPOINTMENT_TYPES
├── SCHEDULE_EXCEPTIONS
├── HOLIDAYS
│
├── APPOINTMENTS
│   ├── APPOINTMENT_HISTORY
│   ├── APPOINTMENT_CHECK_INS
│   └── QUEUE_ENTRIES
│
├── ENCOUNTERS
│   ├── CLINICAL_NOTES
│   │   └── CLINICAL_NOTE_VERSIONS
│   ├── VITAL_RECORDS
│   │   └── VITAL_OBSERVATIONS
│   ├── ENCOUNTER_DIAGNOSES
│   ├── ENCOUNTER_PROCEDURES
│   ├── PRESCRIPTIONS
│   │   └── PRESCRIPTION_ITEMS
│   ├── LAB_ORDERS
│   │   └── LAB_ORDER_ITEMS
│   │       └── LAB_RESULTS
│   │           └── LAB_RESULT_OBSERVATIONS
│   ├── REFERRALS
│   └── FOLLOW_UPS
│
├── ADMISSIONS
│   └── BED_ASSIGNMENTS
│
├── PHARMACY
│   ├── DRUG_PRODUCTS
│   ├── DRUG_BATCHES
│   ├── DISPENSATIONS
│   └── STOCK_MOVEMENTS
│
├── BILLING
│   ├── INVOICES
│   │   └── INVOICE_ITEMS
│   ├── PAYMENTS
│   └── REFUNDS
│
└── AUDIT_LOGS
```

---

# 92. Important Deliberate Omissions

Do not add the following to the first database migration set:

```text
FHIR tables
HL7 tables
DICOM tables
AI embeddings
analytics warehouse tables
event sourcing tables
CQRS read models
microservice-specific databases
complex accounting ledger
full insurance claim schema
```

These belong to later architectural decisions.

---

# 93. First Migration Groups

Recommended migration sequence:

```text
001_extensions_and_common.sql

002_organizations.sql

003_facilities.sql
004_departments.sql
005_wards_rooms_beds.sql

006_persons.sql
007_patients.sql
008_patient_identifiers.sql
009_employees.sql
010_providers.sql
011_provider_relationships.sql

012_users.sql
013_roles_permissions.sql
014_role_assignments.sql

015_audit_logs.sql

016_appointment_types.sql
017_provider_schedules.sql
018_schedule_exceptions.sql
019_provider_leaves.sql
020_holidays.sql
021_appointments.sql
022_appointment_history.sql
023_check_ins.sql
024_queue.sql

025_encounters.sql
026_clinical_notes.sql
027_vitals.sql
028_diagnoses.sql
029_procedures.sql
030_medications.sql
031_prescriptions.sql

032_lab_tests.sql
033_lab_orders.sql
034_lab_results.sql

035_admissions.sql
036_bed_assignments.sql

037_pharmacy.sql
038_inventory.sql

039_billing.sql
```

The migration numbering is a proposed starting convention, not a requirement.

---

# 94. Initial Database Scope

For the first working release, implement only:

```text
Organizations
Facilities
Departments
Persons
Patients
Providers
Users
Roles
Permissions
Audit Logs

Appointment Types
Provider Schedules
Schedule Exceptions
Provider Leaves
Holidays
Appointments
Appointment History
Check-ins
Queue

Encounters
Clinical Notes
Vitals
Diagnoses
Prescriptions

Lab Orders
Lab Results
```

Then expand into:

```text
Admissions
Pharmacy
Billing
Inventory
```

This prevents the first release from becoming unmanageably large.

---

# 95. Database Definition of Done

A table is not complete merely because it exists.

Before considering a table production-ready, verify:

- primary key
- foreign keys
- tenant scope
- unique constraints
- check constraints
- indexes
- timestamps
- lifecycle/status
- deletion strategy
- audit requirements
- concurrency requirements
- migration
- tests

---

# 96. Final Database Rule

The database must protect the system from invalid states.

Application code should provide business intelligence.

Frontend code should provide user experience.

Database constraints should protect fundamental invariants.

Therefore:

```text
Frontend
    ↓
API Validation
    ↓
Domain/Application Logic
    ↓
Database Constraints
```

All four layers have different responsibilities.

---

# 97. Next Artifact

After this document is reviewed, create:

```text
API_CONTRACTS.md
```

It will define:

- API conventions
- authentication
- authorization
- tenant context
- request/response structure
- pagination
- filtering
- sorting
- errors
- patient APIs
- provider APIs
- scheduling APIs
- clinical APIs
- lab APIs
- versioning
- idempotency
- concurrency behavior

After API contracts, implementation begins with the backend foundation.
