# Workflows — Ayurvedic Clinic Management Platform

## 1. Purpose

This document describes the key business and system workflows of the Ayurvedic Clinic Management Platform. Each workflow defines the actors involved, the sequence of steps, and any decision points or alternative paths.

---

## 2. Workflow Index

| # | Workflow | Section |
|---|----------|---------|
| 1 | Patient Registration | [§3](#3-patient-registration) |
| 2 | Appointment Booking (by Staff) | [§4](#4-appointment-booking-by-staff) |
| 3 | Appointment Booking (by Patient — Self-Service) | [§5](#5-appointment-booking-by-patient--self-service) |
| 4 | Patient Consultation & Prescription | [§6](#6-patient-consultation--prescription) |
| 5 | Inventory Replenishment | [§7](#7-inventory-replenishment) |
| 6 | Billing & Payment Collection | [§8](#8-billing--payment-collection) |
| 7 | User Onboarding (New Clinic) | [§9](#9-user-onboarding-new-clinic) |

---

## 3. Patient Registration

**Actors**: Front-desk Staff, System

```
Staff
 │
 ├──► Open "New Patient" form
 │
 ├──► Enter patient details
 │      (name, DOB, gender, contact, medical history, allergies)
 │
 ├──► Submit form
 │
 │    System
 │     ├──► Validate required fields
 │     │       └─ Validation fails? ──► Return error to Staff ──► Staff corrects and resubmits
 │     │
 │     ├──► Check for duplicate patient (by phone / name + DOB)
 │     │       └─ Duplicate found? ──► Show warning, allow Staff to link or create new
 │     │
 │     ├──► Generate unique Patient Code (e.g., PAT-00001)
 │     │
 │     └──► Save patient record
 │
 └──► Display patient profile with generated Patient Code
```

**Outcome**: New patient record created and visible to Practitioners and Staff.

---

## 4. Appointment Booking (by Staff)

**Actors**: Front-desk Staff, System, Notification Service

```
Staff
 │
 ├──► Search for existing patient (or register new — see §3)
 │
 ├──► Select "Book Appointment"
 │
 ├──► Choose Practitioner and Branch
 │
 ├──► View Practitioner's availability calendar
 │
 ├──► Select date and time slot
 │
 ├──► Confirm booking
 │
 │    System
 │     ├──► Check slot availability (prevent double-booking)
 │     │       └─ Slot taken? ──► Show next available slots ──► Staff selects alternative
 │     │
 │     ├──► Create appointment record (status: scheduled)
 │     │
 │     └──► Trigger Notification Service
 │               └──► Send confirmation SMS/Email to Patient
 │
 └──► Display appointment confirmation with appointment ID
```

**Outcome**: Appointment booked; patient notified.

---

## 5. Appointment Booking (by Patient — Self-Service)

**Actors**: Patient, System, Notification Service

```
Patient
 │
 ├──► Log in to Patient Portal
 │
 ├──► Navigate to "Book Appointment"
 │
 ├──► Select preferred Practitioner (optional) and Branch
 │
 ├──► Browse available date/time slots
 │
 ├──► Select slot and confirm
 │
 │    System
 │     ├──► Validate slot still available
 │     │       └─ Slot taken? ──► Show updated availability ──► Patient re-selects
 │     │
 │     ├──► Create appointment record (status: scheduled)
 │     │
 │     └──► Trigger Notification Service
 │               ├──► Confirmation SMS/Email to Patient
 │               └──► Notification to Practitioner / Staff
 │
 └──► Show appointment summary page
```

**Outcome**: Patient self-books appointment; both patient and clinic notified.

---

## 6. Patient Consultation & Prescription

**Actors**: Practitioner, System, Notification Service

```
Practitioner
 │
 ├──► Open scheduled appointment from dashboard
 │
 ├──► Review patient history and previous prescriptions
 │
 ├──► Record consultation notes and diagnosis
 │
 ├──► Create Prescription
 │     ├──► Search and add inventory products (herbs/formulations)
 │     ├──► Specify dosage, frequency, and duration for each item
 │     └──► Add instructions and follow-up date
 │
 ├──► Save and finalise prescription
 │
 │    System
 │     ├──► Save prescription linked to appointment and patient
 │     │
 │     ├──► Deduct prescribed quantities from inventory
 │     │       └─ Low stock detected? ──► Raise low-stock alert to Admin
 │     │
 │     ├──► Update appointment status to "completed"
 │     │
 │     └──► Trigger Billing Service
 │               └──► Generate invoice draft
 │
 └──► Optionally print or share prescription with Patient
```

**Outcome**: Consultation recorded, prescription saved, inventory updated, invoice draft created.

---

## 7. Inventory Replenishment

**Actors**: Admin / Staff, System

```
System (automated)
 │
 └──► Monitor stock levels continuously
          │
          └──► Stock falls below reorder_level?
                    └──► Raise low-stock alert to Admin

Admin / Staff (manual trigger or in response to alert)
 │
 ├──► Review inventory dashboard (filter by low-stock items)
 │
 ├──► Create Purchase Order
 │     ├──► Select products and quantities
 │     └──► Specify supplier details
 │
 ├──► Approve and dispatch Purchase Order
 │
 ├──► On delivery, record stock receipt
 │     ├──► Enter received quantities and batch/expiry details
 │     └──► Submit
 │
 │    System
 │     ├──► Update inventory quantities
 │     └──► Clear low-stock alert if reorder_level met
 │
 └──► Stock replenished and available for prescriptions
```

**Outcome**: Inventory restocked; low-stock alerts cleared.

---

## 8. Billing & Payment Collection

**Actors**: Front-desk Staff, Patient, System

```
System (triggered on appointment completion — see §6)
 │
 └──► Generate invoice draft with line items from appointment / prescription

Staff
 │
 ├──► Review invoice draft
 │
 ├──► Apply any discounts (if authorised)
 │
 ├──► Confirm invoice and present to Patient
 │
 ├──► Record payment
 │     ├──► Select payment mode (cash / card / UPI / bank transfer)
 │     └──► Enter payment amount
 │
 │    System
 │     ├──► Update invoice status
 │     │     ├──► Full payment? ──► Status: "paid"
 │     │     └──► Partial payment? ──► Status: "partial"; record balance
 │     │
 │     ├──► Generate receipt
 │     │
 │     └──► Update Reporting & Analytics (revenue record)
 │
 └──► Print / email receipt to Patient
```

**Outcome**: Payment recorded; receipt issued; revenue data updated.

---

## 9. User Onboarding (New Clinic)

**Actors**: Clinic Admin, Platform Super Admin (internal), System

```
Clinic Admin
 │
 ├──► Request account via sign-up form
 │     (clinic name, contact, number of branches)
 │
 │    Platform Super Admin
 │     ├──► Review request
 │     │       └─ Reject? ──► Notify Clinic Admin with reason
 │     └──► Approve and create clinic account
 │
 │    System
 │     ├──► Create Clinic record
 │     ├──► Create default Branch
 │     ├──► Create Admin user account
 │     └──► Send welcome email with login credentials and setup guide
 │
 Clinic Admin
 │
 ├──► Log in with initial credentials
 │
 ├──► Change password (forced on first login)
 │
 ├──► Configure clinic settings
 │     (working hours, appointment duration, tax rate)
 │
 ├──► Add Branches (if multi-branch)
 │
 ├──► Invite Practitioners and Staff
 │     └──► System sends invitation emails with one-time setup link
 │
 └──► Import existing patient data (optional, via CSV upload tool)
```

**Outcome**: Clinic is fully onboarded and operational on the platform.

---

## 10. Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-07-11 | Platform Team | Initial draft |
