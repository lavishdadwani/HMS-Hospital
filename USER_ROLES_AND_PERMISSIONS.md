# HospitalOS — User Roles & Permissions Specification

> **Document:** `USER_ROLES_AND_PERMISSIONS.md`
> **Version:** 1.0
> **Status:** Architecture Design
> **Last Updated:** 2026-08-12
> **Parent Document:** `PROJECT_CONTEXT.md`

---

# 1. Purpose

This document defines the authorization model for HospitalOS.

The authorization system must determine:

1. Who can access the system?
2. What can the user see?
3. What can the user create?
4. What can the user modify?
5. What can the user delete/cancel?
6. Which hospital/branch/department can they access?
7. Which sensitive information can they access?
8. Which actions require additional authorization?
9. Which actions must be audited?

HospitalOS must never rely only on frontend visibility for authorization.

Every protected operation must be authorized on the backend.

---

# 2. Authorization Model

HospitalOS uses:

```text
User
  ↓
Role
  ↓
Permissions
  ↓
Scope
  ↓
Resource-level rules
```

Example:

```text
Dr. Sharma
    ↓
DOCTOR
    ↓
patient.read
clinical.read
clinical.write
prescription.create
lab.order
    ↓
Cardiology Department
    ↓
Assigned / permitted patients
```

---

# 3. RBAC + Scope

HospitalOS will use **RBAC (Role-Based Access Control)** as the primary authorization mechanism.

RBAC will be combined with scope-based restrictions.

The system must support:

### Role

What type of user is this?

### Permission

What action can the user perform?

### Scope

Where can the user perform it?

### Resource restriction

Which specific records can the user access?

---

# 4. Scope Hierarchy

HospitalOS supports the following organizational hierarchy:

```text
Platform
   │
   └── Organization
          │
          ├── Hospital / Branch
          │      │
          │      ├── Department
          │      │      │
          │      │      └── Unit / Ward
          │      │
          │      └── Users
          │
          └── Hospital / Branch
```

A permission should never automatically imply access to every hospital.

---

# 5. Scope Types

The system will support:

```text
GLOBAL
ORGANIZATION
HOSPITAL
BRANCH
DEPARTMENT
UNIT
WARD
SELF
ASSIGNED
```

Examples:

### GLOBAL

Platform administrator.

### ORGANIZATION

Hospital chain administrator.

### HOSPITAL

Hospital administrator.

### DEPARTMENT

Department manager.

### SELF

A doctor accessing their own profile.

### ASSIGNED

A nurse accessing patients assigned to their care.

---

# 6. Initial Roles

HospitalOS will initially provide:

```text
1. PLATFORM_ADMIN
2. ORGANIZATION_ADMIN
3. HOSPITAL_ADMIN
4. DEPARTMENT_ADMIN
5. DOCTOR
6. NURSE
7. RECEPTIONIST
8. LAB_TECHNICIAN
9. LAB_MANAGER
10. PHARMACIST
11. PHARMACY_MANAGER
12. BILLING_EXECUTIVE
13. BILLING_MANAGER
14. ACCOUNTANT
15. INVENTORY_MANAGER
16. PROCUREMENT_MANAGER
17. RADIOLOGIST
18. OT_STAFF
19. EMERGENCY_STAFF
20. MRD_STAFF
21. DIETICIAN
22. HOUSEKEEPING_STAFF
23. BIOMEDICAL_ENGINEER
24. INSURANCE_MANAGER
25. HR_MANAGER
26. PATIENT
```

Not every role must be enabled for every hospital.

Hospitals can enable only the roles they need.

---

# 7. Permission Naming Convention

Permissions follow:

```text
resource.action
```

Examples:

```text
patient.read
patient.create
patient.update

appointment.read
appointment.create
appointment.cancel

clinical.read
clinical.create
clinical.update

lab.order
lab.result.create
lab.result.verify
```

For more complex resources:

```text
billing.invoice.create
billing.invoice.cancel
billing.payment.create
billing.refund.create

pharmacy.prescription.dispense
pharmacy.inventory.read

inventory.stock.adjust
inventory.purchase.create
```

---

# 8. Standard Actions

The system should support these common actions:

```text
read
create
update
delete
cancel
approve
reject
verify
assign
transfer
dispense
order
complete
export
print
refund
manage
```

Not every resource needs every action.

---

# 9. Permission Categories

Permissions are organized by domain.

```text
AUTH
HOSPITAL
USER
ROLE
PATIENT
DOCTOR
DEPARTMENT
APPOINTMENT
QUEUE
CLINICAL
EMR
PRESCRIPTION
LAB
RADIOLOGY
PHARMACY
INVENTORY
BILLING
PAYMENT
INSURANCE
IPD
BED
NURSING
EMERGENCY
OT
PROCUREMENT
BLOOD_BANK
DIET
HOUSEKEEPING
EQUIPMENT
HR
ACCOUNTING
REPORTING
NOTIFICATION
INTEGRATION
AI
WORKFLOW
AUDIT
```

---

# 10. Authentication Permissions

```text
auth.login
auth.logout
auth.refresh
auth.change_password
auth.reset_password
auth.enable_2fa
auth.disable_2fa
auth.manage_sessions
```

Normal users should not receive administrative authentication permissions.

---

# 11. Hospital Administration Permissions

```text
hospital.read
hospital.create
hospital.update
hospital.manage_settings

branch.read
branch.create
branch.update

department.read
department.create
department.update
department.archive

ward.read
ward.create
ward.update

room.read
room.create
room.update

bed.read
bed.create
bed.update
bed.block
bed.unblock
```

---

# 12. User Management Permissions

```text
user.read
user.create
user.update
user.deactivate
user.reactivate
user.reset_password
user.assign_role
user.remove_role
user.assign_department
user.assign_hospital
```

Only authorized administrative roles may manage users.

---

# 13. Role Management Permissions

```text
role.read
role.create
role.update
role.assign
role.remove
```

Custom roles may be supported in later versions.

Hospital administrators should not automatically be allowed to create unrestricted permissions.

Dangerous permissions must require elevated authorization.

---

# 14. Patient Permissions

```text
patient.read
patient.create
patient.update
patient.merge
patient.archive
patient.export
patient.print
patient.view_sensitive
```

### Important

Deleting a patient should generally NOT be supported as a normal operation.

Healthcare records may require retention.

Use:

```text
archive
merge
deactivate
```

instead of destructive deletion wherever appropriate.

---

# 15. Patient Sensitive Information

Sensitive information should have additional permission checks.

Examples:

```text
patient.view_sensitive
patient.view_documents
patient.view_insurance
patient.view_financial
patient.view_clinical_history
```

A receptionist may be able to see:

```text
Name
UHID
Appointment
Contact
```

but should not automatically see:

```text
Detailed clinical history
Diagnosis
Clinical notes
Prescription
```

---

# 16. Doctor Permissions

A doctor may receive:

```text
patient.read
patient.view_clinical_history

appointment.read
appointment.manage

queue.read

clinical.read
clinical.create
clinical.update

vital.read

diagnosis.create
diagnosis.update

prescription.create
prescription.update

lab.order
radiology.order

lab.result.read
radiology.report.read

followup.create
```

A doctor should NOT automatically receive:

```text
billing.refund
inventory.adjust
user.manage
role.manage
audit.delete
```

---

# 17. Doctor Patient Scope

Doctors should be able to access:

```text
Patients assigned to them
Patients currently under their care
Patients they have consulted
Patients explicitly authorized for consultation
```

Hospital policy may optionally allow department-level access.

Example:

```text
Doctor A
Cardiology
```

can access:

```text
Cardiology patients
```

but not automatically:

```text
HR employee records
Payroll
Pharmacy procurement
```

---

# 18. Nurse Permissions

Nurses can generally access:

```text
patient.read
patient.view_clinical_history

vital.read
vital.create
vital.update

nursing_task.read
nursing_task.complete

medication.read
medication.administer

care_plan.read
care_plan.update

intake_output.read
intake_output.create

doctor_instruction.read

handover.read
handover.create
```

Nurses should not automatically have:

```text
prescription.create
billing.refund
inventory.adjust
user.manage
```

---

# 19. Receptionist Permissions

Receptionists focus on front-desk operations.

```text
patient.read
patient.create
patient.update

appointment.read
appointment.create
appointment.update
appointment.cancel

queue.read
queue.manage

billing.read
billing.create
payment.create

patient.print
appointment.print
receipt.print
```

Receptionists should generally NOT access detailed clinical information.

---

# 20. Laboratory Technician Permissions

```text
patient.read
lab.order.read

lab.sample.create
lab.sample.collect
lab.sample.update

lab.result.create
lab.result.update

lab.report.generate
```

A technician should not necessarily be able to verify/finalize their own results.

---

# 21. Laboratory Manager Permissions

Everything required by the technician plus:

```text
lab.result.verify
lab.result.reject
lab.test.manage
lab.reference_range.manage
lab.analyzer.manage
lab.report.approve
lab.quality_control.manage
lab.inventory.read
lab.inventory.manage
lab.reports.read
```

---

# 22. Critical Laboratory Result

A critical result should trigger a controlled workflow.

Example:

```text
Lab Technician
     ↓
Creates Result
     ↓
Lab Manager / Authorized Reviewer
     ↓
Verifies Result
     ↓
System Creates Critical Alert
     ↓
Doctor / Nurse Notification
```

The system must not allow unauthorized users to bypass verification.

---

# 23. Pharmacist Permissions

```text
patient.read

prescription.read

pharmacy.stock.read

pharmacy.dispense

pharmacy.return

billing.read

pharmacy.batch.read
pharmacy.expiry.read
```

---

# 24. Pharmacy Manager Permissions

```text
pharmacy.inventory.read
pharmacy.inventory.manage

pharmacy.batch.create
pharmacy.batch.update

pharmacy.stock.adjust
pharmacy.stock.transfer

pharmacy.purchase.read
pharmacy.purchase.create

pharmacy.supplier.manage

pharmacy.expiry.manage

pharmacy.reports.read
```

Stock adjustments should always be audited.

---

# 25. Billing Executive Permissions

```text
billing.read
billing.invoice.create
billing.invoice.update

billing.payment.create
billing.payment.read

billing.receipt.create
billing.receipt.print

patient.read
appointment.read
```

Billing executives should not automatically have refund permissions.

---

# 26. Billing Manager Permissions

```text
billing.invoice.create
billing.invoice.update
billing.invoice.cancel

billing.payment.read
billing.payment.create

billing.refund.create
billing.refund.approve

billing.discount.create
billing.discount.approve

billing.package.manage

billing.reports.read

insurance.read
```

High-value refunds and discounts should support approval workflows.

---

# 27. Four-Eyes Principle

Sensitive financial operations should support separation of duties.

Example:

```text
Billing Executive
       ↓
Creates Refund Request
       ↓
Billing Manager
       ↓
Approves Refund
       ↓
Payment System
```

The same user should not automatically be allowed to create and approve sensitive transactions.

---

# 28. Accountant Permissions

```text
billing.read
payment.read

accounting.read
accounting.create
accounting.update

ledger.read
ledger.create

accounts_receivable.read
accounts_payable.read

reconciliation.create

financial_reports.read
```

Accountants should not automatically access detailed clinical records.

---

# 29. Inventory Manager Permissions

```text
inventory.read
inventory.create
inventory.update

inventory.stock.read
inventory.stock.adjust
inventory.stock.transfer

inventory.batch.manage
inventory.expiry.manage

supplier.read
supplier.manage

purchase_request.create

inventory.reports.read
```

---

# 30. Procurement Manager Permissions

```text
supplier.read
supplier.create
supplier.update

purchase_request.read
purchase_request.approve

purchase_order.create
purchase_order.update
purchase_order.approve

goods_receipt.create

procurement.reports.read
```

---

# 31. Radiologist Permissions

```text
patient.read
radiology.order.read

radiology.study.read
radiology.report.create
radiology.report.update
radiology.report.finalize

radiology.history.read
```

Finalized reports should not be silently edited.

Corrections should generate an amendment/version.

---

# 32. OT Staff Permissions

```text
patient.read

ot.schedule.read
ot.schedule.manage

ot.case.read
ot.case.update

ot.staff.assign

ot.equipment.read

ot.consumables.read
ot.consumables.consume

ot.record.create
```

Sensitive clinical decisions remain with authorized clinical staff.

---

# 33. Emergency Staff Permissions

```text
patient.read
patient.create

emergency.triage.create
emergency.triage.update

emergency.encounter.create
emergency.encounter.update

vital.create
clinical.read
clinical.create

lab.order
radiology.order

bed.read
admission.create
```

Emergency access should support **break-glass access**.

---

# 34. Break-Glass Access

In emergencies, an authorized clinical user may need access to information outside their normal scope.

Example:

```text
Emergency Doctor
       ↓
Patient normally outside assigned department
       ↓
Emergency Access
       ↓
System requires reason
       ↓
Temporary access granted
       ↓
Everything audited
```

Break-glass access must:

* require a reason
* be time-limited where appropriate
* be fully audited
* trigger security monitoring
* not permanently expand user permissions

---

# 35. MRD Permissions

Medical Records Department:

```text
patient.read
patient.documents.read

medical_record.read
medical_record.archive

medical_document.manage

discharge_summary.read

medical_record.export
medical_record.print

medical_record.audit.read
```

MRD should not automatically modify clinical notes authored by doctors.

---

# 36. Insurance Manager Permissions

```text
patient.read
insurance.read
insurance.create
insurance.update

insurance.eligibility.check

insurance.pre_auth.create
insurance.pre_auth.update
insurance.pre_auth.submit

insurance.claim.create
insurance.claim.update
insurance.claim.submit

insurance.remittance.read

insurance.reconciliation.create

insurance.reports.read
```

---

# 37. HR Manager Permissions

HR should primarily access employee information.

```text
employee.read
employee.create
employee.update

attendance.read
attendance.manage

leave.read
leave.manage

shift.read
shift.manage

payroll.read
payroll.manage

hr.reports.read
```

HR should not automatically access patient clinical information.

---

# 38. Biomedical Engineer Permissions

```text
equipment.read
equipment.create
equipment.update

equipment.maintenance.create
equipment.maintenance.update

equipment.calibration.manage

equipment.warranty.read

equipment.service_history.read

equipment.reports.read
```

---

# 39. Dietician Permissions

```text
patient.read
diet_plan.read
diet_plan.create
diet_plan.update

diet_order.read
diet_order.create
diet_order.update

diet_reports.read
```

Clinical information should be limited to what is necessary for dietary care.

---

# 40. Housekeeping Permissions

Housekeeping staff should have minimal access.

```text
bed.read
room.read

housekeeping.task.read
housekeeping.task.update
housekeeping.task.complete
```

They should not have access to clinical records.

---

# 41. Department Admin

Department administrators manage their department.

Permissions may include:

```text
department.read
department.update

department.users.read
department.users.assign

department.schedule.manage

department.queue.read

department.reports.read

department.resources.read
```

They should not automatically receive hospital-wide administrative access.

---

# 42. Hospital Admin

Hospital administrators have broad operational access:

```text
hospital.manage

user.manage
role.assign

department.manage
ward.manage
bed.manage

patient.read
appointment.manage

billing.read
reports.read

inventory.read
procurement.read

audit.read

integration.manage
```

However:

> Hospital Admin must not automatically receive unrestricted access to every clinical or financial operation.

Sensitive permissions should remain separately assignable.

---

# 43. Organization Admin

For hospital chains:

```text
Organization
    ├── Hospital A
    ├── Hospital B
    └── Hospital C
```

Organization Admin may have:

```text
hospital.read
hospital.create
hospital.update

organization.users.manage

organization.roles.manage

organization.reports.read

organization.billing.read

organization.analytics.read
```

They should not automatically be able to modify individual clinical records.

---

# 44. Platform Admin

Platform Admin manages the HospitalOS SaaS platform.

```text
tenant.manage
organization.manage
system.configuration.manage

platform.audit.read
platform.monitoring.read

subscription.manage
integration.configuration.manage
```

Platform Admin must NOT automatically have unrestricted access to patient clinical data.

This is extremely important.

---

# 45. Patient Role

Patients receive access to their own information.

```text
profile.read
profile.update

appointments.read
appointments.create
appointments.cancel

prescriptions.read

lab_results.read
radiology_reports.read

billing.read
payment.create

documents.read

followup.read

notifications.read
```

Patient access must always be:

```text
SELF
```

A patient cannot access another patient's records.

---

# 46. Permission Matrix — Core Operations

Legend:

```text
R = Read
C = Create
U = Update
A = Approve
X = Restricted
S = Scoped
```

| Resource     | Hospital Admin | Doctor | Nurse | Reception | Lab   | Pharmacist | Billing |
| ------------ | -------------- | ------ | ----- | --------- | ----- | ---------- | ------- |
| Patient      | R/W            | R/S    | R/S   | R/W       | R/S   | R/S        | R/S     |
| Appointment  | R/W            | R/S    | R     | R/W       | R     | R          | R       |
| Queue        | R/W            | R/S    | R/S   | R/W       | R     | R          | R       |
| Clinical     | R              | R/W/S  | R/S   | X         | R/S   | X          | X       |
| Prescription | R              | C/U/S  | R/S   | X         | X     | R/S        | R       |
| Lab Order    | R              | C/S    | R/S   | X         | R/W/S | X          | R       |
| Lab Result   | R              | R/S    | R/S   | X         | C/U/S | X          | X       |
| Pharmacy     | R              | R      | R     | X         | X     | R/W        | R       |
| Billing      | R              | R/S    | X     | C         | X     | R          | R/W     |
| Payment      | R              | X      | X     | C         | X     | R          | R/W     |
| Inventory    | R              | X      | X     | X         | R/S   | R/W        | X       |
| Reports      | R              | R/S    | R/S   | R/Limited | R/S   | R/S        | R/S     |

The exact matrix will be finalized after the module specification and workflow design.

---

# 47. Scope Rules

A permission alone is not enough.

Example:

```text
patient.read
```

does not mean:

> User can read every patient in the database.

The authorization engine must evaluate:

```text
Permission
+
Hospital
+
Branch
+
Department
+
Assignment
+
Resource
+
Patient relationship
```

---

# 48. Authorization Example

Request:

```text
GET /patients/123
```

Authorization engine:

```text
Is authenticated?
        ↓
Does user have patient.read?
        ↓
Does user belong to the correct hospital?
        ↓
Is patient within user's scope?
        ↓
Does user have permission to view sensitive fields?
        ↓
ALLOW / DENY
```

---

# 49. Field-Level Authorization

Some information should be restricted at the field level.

Example:

A receptionist might receive:

```json
{
  "name": "Rahul Sharma",
  "uhid": "HSP-10021",
  "phone": "********21",
  "appointment": "10:30 AM"
}
```

A doctor may receive:

```json
{
  "name": "Rahul Sharma",
  "uhid": "HSP-10021",
  "phone": "...",
  "medicalHistory": [],
  "allergies": [],
  "diagnoses": [],
  "prescriptions": []
}
```

The backend must filter sensitive fields.

Do not send the entire patient object to the frontend and merely hide fields with CSS.

---

# 50. API Authorization

Every protected API endpoint must explicitly define its authorization requirements.

Example:

```typescript
@RequirePermission('patient.read')
@Get(':id')
getPatient() {}
```

For scoped operations:

```typescript
@RequirePermission('clinical.read')
@RequireScope('assigned')
@Get(':id/clinical')
getClinicalRecord() {}
```

The exact implementation will be defined during backend architecture.

---

# 51. Frontend Authorization

Frontend authorization is for UX only.

Example:

```text
Doctor sees:
[Create Prescription]

Receptionist does not see:
[Create Prescription]
```

But the backend must still enforce:

```text
prescription.create
```

The frontend must never be considered a security boundary.

---

# 52. Permission Caching

Permissions may be cached for performance.

However:

* permission changes must invalidate cache
* revoked users must not retain stale permissions indefinitely
* sensitive actions should perform appropriate authorization checks

Redis may be used for permission caching.

---

# 53. Session Security

Sessions should support:

```text
Login
Logout
Refresh token rotation
Session revocation
Device/session listing
Password change
2FA
Suspicious login detection
```

Example:

```text
User → Settings → Active Sessions

MacBook
Chrome
New York
Active

iPhone
Safari
Active
```

User can revoke a session.

---

# 54. Sensitive Operations

The following operations should require stronger controls:

```text
Refund
Large discount
Prescription amendment
Clinical record amendment
Lab result finalization
Critical result override
Inventory adjustment
Stock write-off
User role assignment
Permission assignment
Break-glass access
Patient merge
Data export
Bulk data export
```

Potential controls:

```text
Approval
2FA
Reason
Audit log
Supervisor authorization
```

---

# 55. Patient Merge

Patient merging is dangerous.

Example:

```text
Patient A
Patient B
     ↓
Potential duplicate detected
     ↓
Authorized user reviews
     ↓
Merge
     ↓
Audit event
```

Never expose a generic:

```text
DELETE PATIENT
```

operation.

---

# 56. Data Export

Exporting patient data should require explicit permission.

```text
patient.export
medical_record.export
billing.export
report.export
```

Exports should be audited.

Example:

```text
User:
MRD Manager

Export:
Patient medical records

Patients:
125

Reason:
Insurance audit

Timestamp:
...
```

---

# 57. Bulk Operations

Bulk operations should require additional safeguards.

Examples:

```text
Bulk patient export
Bulk billing adjustment
Bulk inventory adjustment
Bulk user assignment
```

The system should show:

```text
Affected records: 142

Continue?
```

and record the operation.

---

# 58. Audit Requirements by Permission

High-risk actions must always generate audit logs.

Examples:

```text
patient.merge
patient.export

clinical.update
clinical.amend

prescription.create
prescription.update

lab.result.verify
lab.result.amend

billing.refund.create
billing.refund.approve

inventory.stock.adjust

user.assign_role
role.update

breakglass.access
```

---

# 59. Custom Roles

Later, hospitals may create custom roles.

Example:

```text
ROLE:
Senior Receptionist

Permissions:
patient.read
patient.create
appointment.manage
queue.manage
billing.read
payment.create
```

Custom roles must not be allowed to grant permissions beyond the administrator's own authority.

Principle:

> A user cannot grant a permission they do not possess.

---

# 60. Permission Hierarchy

Permissions may eventually support hierarchical relationships.

Example:

```text
billing.manage
```

may represent:

```text
billing.read
billing.invoice.create
billing.invoice.update
billing.payment.read
```

However, explicit permissions should be stored and evaluated rather than relying on ambiguous string matching.

---

# 61. Separation of Duties

Some workflows require two different users.

Examples:

```text
Refund Creation
      ↓
Refund Approval

Lab Result Creation
      ↓
Lab Result Verification

Purchase Request
      ↓
Purchase Approval

Inventory Adjustment
      ↓
Supervisor Approval
```

This prevents one user from controlling an entire sensitive workflow.

---

# 62. Authorization Service

HospitalOS should eventually have a centralized authorization service/module.

Conceptually:

```text
AuthorizationService

can(
    user,
    permission,
    resource,
    context
)
```

Example:

```typescript
authorization.can(
  user,
  'patient.read',
  patient,
  context
);
```

This keeps authorization rules out of individual controllers.

---

# 63. Authorization Context

The authorization context may contain:

```text
userId
roleIds
permissions
organizationId
hospitalId
branchId
departmentId
resourceId
patientId
relationship
```

Example:

```json
{
  "userId": "user-123",
  "hospitalId": "hospital-001",
  "departmentId": "cardiology",
  "permission": "clinical.read",
  "resourceId": "patient-999"
}
```

---

# 64. Security Principle — Deny by Default

If authorization cannot confidently determine that a user is allowed to perform an action:

```text
DENY
```

Never:

```text
ALLOW
```

because permission data is missing.

---

# 65. Security Principle — Least Privilege

Users should receive only the access necessary for their work.

Example:

A housekeeping employee should not need:

```text
patient.clinical_history.read
```

A pharmacist should not need:

```text
hr.payroll.read
```

A doctor should not automatically need:

```text
billing.refund.approve
```

---

# 66. Security Principle — No Trust From Client

Never trust:

```text
role
userId
hospitalId
departmentId
```

provided by the client.

The backend must derive these values from authenticated identity and authorized server-side data.

---

# 67. Example Request

Client:

```http
GET /api/v1/patients/123
Authorization: Bearer <token>
```

Backend:

```text
Authenticate token
        ↓
Load user
        ↓
Load roles/permissions
        ↓
Evaluate patient.read
        ↓
Evaluate hospital scope
        ↓
Evaluate sensitive fields
        ↓
Return permitted fields
```

---

# 68. Future Attribute-Based Access Control

RBAC should remain the primary model.

However, HospitalOS may eventually introduce ABAC for complex scenarios.

Example:

```text
Doctor
+
Department = Cardiology
+
Patient is currently admitted
+
Doctor assigned to patient
```

allows access to detailed records.

This can coexist with RBAC.

---

# 69. Example: Patient Access

Patient:

```text
User ID:
U-100

Role:
PATIENT

Patient ID:
P-500
```

Request:

```text
GET /patients/P-501
```

Authorization:

```text
patient.read
+
scope = SELF
+
P-501 != P-500
```

Result:

```text
403 Forbidden
```

---

# 70. Example: Doctor Access

Doctor:

```text
User:
Dr. Sharma

Department:
Cardiology
```

Patient:

```text
Patient:
Rahul

Assigned Doctor:
Dr. Sharma
```

Request:

```text
GET /patients/Rahul/clinical
```

Result:

```text
ALLOW
```

Another patient:

```text
Assigned Doctor:
Dr. Patel
```

Result:

```text
DENY
```

unless hospital policy grants department-level access.

---

# 71. Example: Emergency Break-Glass

Doctor requests:

```text
GET /patients/123/clinical
```

Normal scope:

```text
DENY
```

Doctor activates:

```text
Emergency Access
```

System requires:

```text
Reason:
"Patient unconscious and requires emergency treatment."
```

System:

```text
Temporary access
+
Audit
+
Security notification
```

---

# 72. Role Assignment Rules

When assigning a role:

```text
User A
```

may assign only permissions that:

```text
User A
```

is authorized to delegate.

A Hospital Admin cannot grant:

```text
platform.admin
```

---

# 73. Permission Database Model

Initial conceptual model:

```text
User
  │
  ├── UserRole
  │       │
  │       ▼
  │      Role
  │       │
  │       └── RolePermission
  │                 │
  │                 ▼
  │             Permission
  │
  └── UserScope
```

Additional entities:

```text
RoleScope
UserHospital
UserDepartment
UserAssignment
```

The exact schema will be finalized in `DATABASE_ERD.md`.

---

# 74. Initial Role Hierarchy

Roles should NOT automatically inherit all permissions from a simple hierarchy.

Instead:

```text
Role
  ↓
Explicit Permissions
```

This avoids accidental privilege escalation.

Some roles may have predefined permission bundles.

---

# 75. Recommended Default Permission Bundles

HospitalOS should provide templates:

```text
Doctor
Nurse
Receptionist
Lab Technician
Lab Manager
Pharmacist
Pharmacy Manager
Billing Executive
Billing Manager
Accountant
Inventory Manager
Hospital Admin
```

Hospitals may customize these templates.

---

# 76. Default Access Philosophy

When a hospital creates a new employee:

```text
Create User
    ↓
Select Role
    ↓
Select Hospital
    ↓
Select Branch
    ↓
Select Department
    ↓
Select optional Unit/Ward
    ↓
Assign
```

The system should show the resulting access before saving.

Example:

```text
Access Summary

Hospital:
City Hospital

Department:
Cardiology

Role:
Doctor

Access:
✓ Patient clinical records
✓ OPD
✓ Prescriptions
✓ Lab orders
✓ Radiology orders

Restricted:
✕ Billing refunds
✕ HR
✕ Procurement
✕ User management
```

---

# 77. Admin Permission Preview

Administrators should be able to inspect:

> "What can this user do?"

Example:

```text
Dr. Sharma

Hospital:
City Hospital

Department:
Cardiology

Permissions:

Patient
✓ Read
✓ Clinical history

Clinical
✓ Read
✓ Create
✓ Update

Prescription
✓ Create
✓ Update

Billing
✓ Read

Refund
✕
```

This will reduce authorization mistakes.

---

# 78. Permission Change Audit

Whenever permissions change:

```text
User:
Hospital Admin

Action:
ASSIGN_ROLE

Target:
Dr. Sharma

Previous:
DOCTOR

New:
DEPARTMENT_ADMIN

Changed By:
Admin A

Timestamp:
...

Reason:
Promotion
```

---

# 79. MVP Authorization Scope

The MVP does NOT need every permission listed in this document.

Initial implementation should focus on:

```text
Authentication
Users
Roles
Permissions
Hospital scope
Department scope
Patient scope
RBAC
Basic field-level filtering
Audit logs
```

Initial roles:

```text
HOSPITAL_ADMIN
DOCTOR
NURSE
RECEPTIONIST
LAB_TECHNICIAN
PHARMACIST
BILLING_EXECUTIVE
INVENTORY_MANAGER
PATIENT
```

Additional roles can be introduced as modules are implemented.

---

# 80. MVP Permission Groups

### Patient

```text
patient.read
patient.create
patient.update
```

### Appointment

```text
appointment.read
appointment.create
appointment.update
appointment.cancel
```

### Queue

```text
queue.read
queue.manage
```

### Clinical

```text
clinical.read
clinical.create
clinical.update
```

### Prescription

```text
prescription.read
prescription.create
prescription.update
```

### Laboratory

```text
lab.order
lab.sample.collect
lab.result.create
lab.result.verify
lab.result.read
```

### Pharmacy

```text
pharmacy.read
pharmacy.dispense
pharmacy.inventory.read
pharmacy.inventory.manage
```

### Billing

```text
billing.read
billing.invoice.create
billing.payment.create
billing.refund.create
billing.refund.approve
```

### Administration

```text
user.read
user.create
user.update
user.deactivate
role.assign
department.manage
```

### Audit

```text
audit.read
```

---

# 81. Authorization Acceptance Criteria

The authorization system is considered complete for MVP when:

```text
✓ Users authenticate securely

✓ Users receive roles

✓ Roles provide permissions

✓ Permissions are checked server-side

✓ Hospital scope is enforced

✓ Department scope is enforced where applicable

✓ Patient scope is enforced where applicable

✓ Sensitive fields are protected

✓ Unauthorized APIs return 403

✓ Users cannot grant permissions they do not possess

✓ Sensitive operations are audited

✓ Patient cannot access another patient's data

✓ Doctor cannot automatically access unrelated administrative data

✓ Receptionist cannot access detailed clinical records

✓ Pharmacist cannot modify clinical diagnosis

✓ Billing executive cannot approve their own sensitive refund

✓ Frontend permissions are treated only as UX controls
```

---

# 82. Future Authorization Capabilities

Later versions may include:

```text
ABAC
Dynamic policies
Temporary permissions
Delegation
Shift-based access
Location-based access
Break-glass analytics
Advanced data masking
Consent-based access
External identity providers
SSO
SCIM
Enterprise identity integration
```

These are intentionally outside the MVP.

---

# 83. Final Authorization Principle

HospitalOS authorization must follow:

```text
AUTHENTICATE
     ↓
IDENTIFY
     ↓
CHECK PERMISSION
     ↓
CHECK SCOPE
     ↓
CHECK RESOURCE
     ↓
CHECK SENSITIVE DATA
     ↓
ALLOW / DENY
     ↓
AUDIT WHEN REQUIRED
```

The core rule is:

> **A user should have exactly the access necessary to perform their job—and nothing more.**

---

# 84. Next Document

This role/permission catalog is consumed by the canonical domain model:

```text
docs/DOMAIN_MODEL.md
```

That document defines each HospitalOS domain in detail:

```text
Module
   ↓
Purpose
   ↓
Actors
   ↓
Features
   ↓
Business Rules
   ↓
Workflows
   ↓
Entities
   ↓
Permissions
   ↓
Events
   ↓
APIs
   ↓
UI Screens
```

Only after the module specification is complete should we finalize:

```text
DATABASE_ERD.md
```

because the database should represent the actual business workflows rather than being designed from generic CRUD assumptions.
