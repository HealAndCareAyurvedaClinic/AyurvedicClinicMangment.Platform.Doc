# High Level Design (HLD) — Ayurvedic Clinic Management Platform

## 1. Purpose

This document provides a high-level design overview of the Ayurvedic Clinic Management Platform. It describes the major functional modules, their responsibilities, and how they interact, without going into detailed implementation specifics (those are covered in the LLD).

## 2. System Overview

The platform is composed of six core functional modules, a shared authentication/authorisation layer, and a notification subsystem.

```
┌─────────────────────────────────────────────────────────────────────┐
│                  Ayurvedic Clinic Management Platform               │
│                                                                     │
│  ┌───────────────┐  ┌─────────────────┐  ┌──────────────────────┐  │
│  │  Patient      │  │  Appointment    │  │  Prescription &      │  │
│  │  Management   │  │  Management     │  │  Treatment Plans     │  │
│  └───────┬───────┘  └────────┬────────┘  └──────────┬───────────┘  │
│          │                  │                       │               │
│  ┌───────▼───────┐  ┌────────▼────────┐  ┌──────────▼───────────┐  │
│  │  Inventory    │  │    Billing &    │  │  Reporting &         │  │
│  │  Management   │  │    Invoicing    │  │  Analytics           │  │
│  └───────────────┘  └─────────────────┘  └──────────────────────┘  │
│                                                                     │
│  ─────────────────── Shared Services ──────────────────────────     │
│  ┌──────────────────────┐  ┌────────────────────────────────────┐  │
│  │  Auth & RBAC         │  │  Notification Service              │  │
│  └──────────────────────┘  └────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

## 3. Module Descriptions

### 3.1 Patient Management

**Responsibility**: Manage the complete lifecycle of a patient — from registration to ongoing care.

**Key Features**:
- Patient registration (demographic, contact, and medical history).
- Unique patient identifier generation.
- Patient search and profile retrieval.
- Upload and storage of documents (lab reports, past prescriptions).
- Patient consent management.

**Interactions**:
- Source of patient data consumed by Appointment, Prescription, and Billing modules.

---

### 3.2 Appointment Management

**Responsibility**: Schedule, manage, and track patient appointments.

**Key Features**:
- Calendar view for practitioners and front-desk staff.
- Appointment booking, rescheduling, and cancellation.
- Waiting list management.
- Automated appointment reminders (via Notification Service).
- Walk-in patient support.

**Interactions**:
- Reads patient records from Patient Management.
- Triggers notifications via Notification Service.
- Feeds into Billing on appointment completion.

---

### 3.3 Prescription & Treatment Plans

**Responsibility**: Allow practitioners to create and manage Ayurvedic prescriptions and long-term treatment plans.

**Key Features**:
- Digital prescription creation (herbs, formulations, dosage, duration).
- Reusable treatment plan templates.
- Prescription history per patient.
- Printable / shareable prescription format.
- Linkage of prescriptions to inventory items.

**Interactions**:
- Linked to Patient records.
- Triggers inventory deduction requests in Inventory Management.
- Linked to Billing for prescription charges.

---

### 3.4 Inventory Management

**Responsibility**: Track herbal and medicinal inventory, procurement, and usage.

**Key Features**:
- Product catalogue (herbs, formulations, consumables).
- Stock tracking with low-stock alerts.
- Procurement request and purchase order management.
- Inventory usage recording (linked to prescriptions).
- Expiry date tracking and disposal management.

**Interactions**:
- Receives usage updates from Prescription module.
- Provides stock data to Reporting & Analytics.

---

### 3.5 Billing & Invoicing

**Responsibility**: Generate and manage patient bills and clinic revenue records.

**Key Features**:
- Invoice generation from appointments and prescriptions.
- Multiple payment mode support (cash, card, UPI).
- Credit/advance payment management.
- GST / tax configuration.
- Receipt printing and email delivery.

**Interactions**:
- Triggered by Appointment completion and Prescription module.
- Feeds revenue data to Reporting & Analytics.

---

### 3.6 Reporting & Analytics

**Responsibility**: Provide business and clinical insights to clinic owners and practitioners.

**Key Features**:
- Revenue reports (daily, weekly, monthly).
- Appointment statistics (booked, completed, no-shows).
- Patient visit trends and retention metrics.
- Inventory consumption reports.
- Customisable date-range reports and CSV/PDF export.

**Interactions**:
- Aggregates data from all other modules (read-only).

---

### 3.7 Auth & RBAC (Shared)

**Responsibility**: Authenticate users and enforce access control across all modules.

**Roles**:

| Role | Access |
|------|--------|
| Admin | Full access to all modules and settings |
| Practitioner | Patient, Appointment, Prescription; own clinic data |
| Staff | Appointment, Patient (limited); Billing |
| Patient | Own profile, appointment booking, own prescriptions |

---

### 3.8 Notification Service (Shared)

**Responsibility**: Deliver timely notifications to users via multiple channels.

**Channels**: Email, SMS (future: push notification).

**Events**:
- Appointment confirmation, reminder, and cancellation.
- Prescription ready / treatment plan update.
- Low inventory alert (to Admin).
- Invoice generated.

## 4. Data Flow — Patient Appointment Lifecycle

```
Staff / Patient
      │
      ▼
Book Appointment ──► Appointment Management ──► Notification Service
                              │                   (Confirmation SMS/Email)
                              │
                  (Appointment Completed)
                              │
                              ▼
                    Prescription Module ──► Inventory Module
                              │              (Deduct stock)
                              │
                              ▼
                        Billing Module ──► Patient Invoice
                              │
                              ▼
                    Reporting & Analytics
                       (Revenue update)
```

## 5. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Availability | 99.5 % uptime (excluding planned maintenance) |
| Response Time | API p95 < 500 ms under normal load |
| Concurrent Users | Support 100 concurrent users per clinic instance |
| Data Retention | Patient data retained for minimum 7 years |
| Backup | Daily automated backups; point-in-time recovery (PITR) |
| Security | TLS 1.2+, AES-256 at rest, RBAC enforced |

## 6. Integration Points

| System | Direction | Purpose |
|--------|-----------|---------|
| SMS Gateway (e.g., Twilio) | Outbound | Appointment reminders, OTP |
| Email Provider (e.g., SendGrid) | Outbound | Invoices, notifications |
| Payment Gateway | Inbound/Outbound | Online payment processing (future) |
| Object Storage (S3/Azure Blob) | Outbound | Document and file storage |

## 7. Assumptions

- Each clinic is a separate tenant; data is isolated per clinic.
- Multi-branch clinics share patient records but have independent appointment and billing.
- All monetary values are stored in the clinic's base currency.

## 8. Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-07-11 | Platform Team | Initial draft |
