# Low Level Design (LLD) — Ayurvedic Clinic Management Platform

## 1. Purpose

This document provides detailed design specifications for the internal components of the Ayurvedic Clinic Management Platform. It complements the HLD by defining database schemas, API contracts, class/service structures, and component-level interactions.

---

## 2. Database Design

### 2.1 Entity-Relationship Overview

```
Clinic ──< Branch ──< Staff
                 ──< Appointment ──< Patient
                                ──< Practitioner
                                ──< Prescription ──< PrescriptionItem ──< InventoryProduct
                                ──< Invoice ──< InvoiceLineItem
```

---

### 2.2 Core Table Schemas

#### `clinics`

| Column | Type | Constraints |
|--------|------|-------------|
| id | UUID | PK |
| name | VARCHAR(255) | NOT NULL |
| address | TEXT | |
| phone | VARCHAR(20) | |
| email | VARCHAR(255) | |
| created_at | TIMESTAMP | NOT NULL DEFAULT NOW() |
| updated_at | TIMESTAMP | NOT NULL DEFAULT NOW() |

---

#### `branches`

| Column | Type | Constraints |
|--------|------|-------------|
| id | UUID | PK |
| clinic_id | UUID | FK → clinics.id |
| name | VARCHAR(255) | NOT NULL |
| address | TEXT | |
| phone | VARCHAR(20) | |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP | NOT NULL DEFAULT NOW() |

---

#### `users`

| Column | Type | Constraints |
|--------|------|-------------|
| id | UUID | PK |
| clinic_id | UUID | FK → clinics.id |
| email | VARCHAR(255) | UNIQUE NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| role | ENUM('admin','practitioner','staff','patient') | NOT NULL |
| first_name | VARCHAR(100) | NOT NULL |
| last_name | VARCHAR(100) | NOT NULL |
| phone | VARCHAR(20) | |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP | NOT NULL DEFAULT NOW() |
| updated_at | TIMESTAMP | NOT NULL DEFAULT NOW() |

---

#### `patients`

| Column | Type | Constraints |
|--------|------|-------------|
| id | UUID | PK |
| clinic_id | UUID | FK → clinics.id |
| user_id | UUID | FK → users.id (nullable, for patient portal login) |
| patient_code | VARCHAR(50) | UNIQUE NOT NULL |
| first_name | VARCHAR(100) | NOT NULL |
| last_name | VARCHAR(100) | NOT NULL |
| date_of_birth | DATE | |
| gender | ENUM('male','female','other') | |
| blood_group | VARCHAR(5) | |
| phone | VARCHAR(20) | NOT NULL |
| email | VARCHAR(255) | |
| address | TEXT | |
| medical_history | TEXT | |
| allergies | TEXT | |
| created_at | TIMESTAMP | NOT NULL DEFAULT NOW() |
| updated_at | TIMESTAMP | NOT NULL DEFAULT NOW() |

---

#### `appointments`

| Column | Type | Constraints |
|--------|------|-------------|
| id | UUID | PK |
| branch_id | UUID | FK → branches.id |
| patient_id | UUID | FK → patients.id |
| practitioner_id | UUID | FK → users.id |
| appointment_date | DATE | NOT NULL |
| start_time | TIME | NOT NULL |
| end_time | TIME | NOT NULL |
| status | ENUM('scheduled','completed','cancelled','no_show') | DEFAULT 'scheduled' |
| notes | TEXT | |
| created_by | UUID | FK → users.id |
| created_at | TIMESTAMP | NOT NULL DEFAULT NOW() |
| updated_at | TIMESTAMP | NOT NULL DEFAULT NOW() |

---

#### `prescriptions`

| Column | Type | Constraints |
|--------|------|-------------|
| id | UUID | PK |
| appointment_id | UUID | FK → appointments.id |
| patient_id | UUID | FK → patients.id |
| practitioner_id | UUID | FK → users.id |
| prescribed_at | TIMESTAMP | NOT NULL DEFAULT NOW() |
| diagnosis | TEXT | |
| notes | TEXT | |
| follow_up_date | DATE | |
| created_at | TIMESTAMP | NOT NULL DEFAULT NOW() |

---

#### `prescription_items`

| Column | Type | Constraints |
|--------|------|-------------|
| id | UUID | PK |
| prescription_id | UUID | FK → prescriptions.id |
| product_id | UUID | FK → inventory_products.id |
| dosage | VARCHAR(100) | |
| frequency | VARCHAR(100) | |
| duration_days | INT | |
| instructions | TEXT | |

---

#### `inventory_products`

| Column | Type | Constraints |
|--------|------|-------------|
| id | UUID | PK |
| clinic_id | UUID | FK → clinics.id |
| name | VARCHAR(255) | NOT NULL |
| category | VARCHAR(100) | |
| unit | VARCHAR(50) | |
| quantity_in_stock | DECIMAL(10,2) | NOT NULL DEFAULT 0 |
| reorder_level | DECIMAL(10,2) | DEFAULT 0 |
| unit_cost | DECIMAL(10,2) | |
| expiry_date | DATE | |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP | NOT NULL DEFAULT NOW() |
| updated_at | TIMESTAMP | NOT NULL DEFAULT NOW() |

---

#### `invoices`

| Column | Type | Constraints |
|--------|------|-------------|
| id | UUID | PK |
| clinic_id | UUID | FK → clinics.id |
| patient_id | UUID | FK → patients.id |
| appointment_id | UUID | FK → appointments.id (nullable) |
| invoice_number | VARCHAR(50) | UNIQUE NOT NULL |
| invoice_date | DATE | NOT NULL |
| subtotal | DECIMAL(10,2) | NOT NULL |
| tax_amount | DECIMAL(10,2) | NOT NULL DEFAULT 0 |
| discount_amount | DECIMAL(10,2) | NOT NULL DEFAULT 0 |
| total_amount | DECIMAL(10,2) | NOT NULL |
| payment_status | ENUM('pending','paid','partial','cancelled') | DEFAULT 'pending' |
| payment_mode | ENUM('cash','card','upi','bank_transfer','other') | |
| created_at | TIMESTAMP | NOT NULL DEFAULT NOW() |
| updated_at | TIMESTAMP | NOT NULL DEFAULT NOW() |

---

## 3. API Design

All APIs follow REST conventions and return JSON responses.

### Base URL
```
https://api.clinic-platform.example.com/v1
```

### Authentication Header
```
Authorization: ******
```

### Standard Response Envelope

**Success**
```json
{
  "success": true,
  "data": { ... },
  "meta": { "page": 1, "total": 100 }
}
```

**Error**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable message",
    "details": [ ... ]
  }
}
```

---

### 3.1 Patient Endpoints

| Method | Path | Description | Roles |
|--------|------|-------------|-------|
| POST | `/patients` | Register a new patient | Admin, Staff |
| GET | `/patients` | List patients (paginated, searchable) | Admin, Practitioner, Staff |
| GET | `/patients/:id` | Get patient details | Admin, Practitioner, Staff |
| PUT | `/patients/:id` | Update patient profile | Admin, Staff |
| DELETE | `/patients/:id` | Soft-delete a patient | Admin |

---

### 3.2 Appointment Endpoints

| Method | Path | Description | Roles |
|--------|------|-------------|-------|
| POST | `/appointments` | Book an appointment | Admin, Staff, Patient |
| GET | `/appointments` | List appointments (filterable by date, practitioner) | Admin, Practitioner, Staff |
| GET | `/appointments/:id` | Get appointment details | Admin, Practitioner, Staff |
| PUT | `/appointments/:id` | Update / reschedule appointment | Admin, Staff |
| PATCH | `/appointments/:id/status` | Update appointment status | Admin, Practitioner, Staff |
| DELETE | `/appointments/:id` | Cancel an appointment | Admin, Staff |

---

### 3.3 Prescription Endpoints

| Method | Path | Description | Roles |
|--------|------|-------------|-------|
| POST | `/prescriptions` | Create a prescription | Practitioner |
| GET | `/prescriptions` | List prescriptions | Admin, Practitioner, Staff |
| GET | `/prescriptions/:id` | Get prescription details | Admin, Practitioner, Staff, Patient (own) |
| PUT | `/prescriptions/:id` | Update a prescription | Practitioner |

---

### 3.4 Inventory Endpoints

| Method | Path | Description | Roles |
|--------|------|-------------|-------|
| POST | `/inventory/products` | Add a product | Admin |
| GET | `/inventory/products` | List products | Admin, Practitioner, Staff |
| GET | `/inventory/products/:id` | Get product details | Admin, Practitioner, Staff |
| PUT | `/inventory/products/:id` | Update product | Admin |
| PATCH | `/inventory/products/:id/stock` | Adjust stock quantity | Admin, Staff |

---

### 3.5 Invoice Endpoints

| Method | Path | Description | Roles |
|--------|------|-------------|-------|
| POST | `/invoices` | Create an invoice | Admin, Staff |
| GET | `/invoices` | List invoices | Admin, Staff |
| GET | `/invoices/:id` | Get invoice details | Admin, Staff, Patient (own) |
| PATCH | `/invoices/:id/payment` | Record payment | Admin, Staff |

---

## 4. Service Layer Design

Each module follows the same layered pattern:

```
Controller (HTTP handling)
    │
    ▼
Service (Business logic)
    │
    ▼
Repository (Database access)
    │
    ▼
Database (PostgreSQL)
```

### Example — AppointmentService

```
AppointmentService
├── createAppointment(dto: CreateAppointmentDto): Promise<Appointment>
│     - Validate patient exists
│     - Check practitioner availability (no overlapping appointments)
│     - Persist appointment
│     - Emit AppointmentCreatedEvent → NotificationService
│
├── rescheduleAppointment(id, dto): Promise<Appointment>
│     - Validate new slot availability
│     - Update appointment
│     - Emit AppointmentRescheduledEvent → NotificationService
│
├── cancelAppointment(id, reason): Promise<void>
│     - Update status to 'cancelled'
│     - Emit AppointmentCancelledEvent → NotificationService
│
└── completeAppointment(id): Promise<void>
      - Update status to 'completed'
      - Emit AppointmentCompletedEvent → BillingService
```

---

## 5. Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Request body or params failed validation |
| `UNAUTHORISED` | 401 | Missing or invalid token |
| `FORBIDDEN` | 403 | User lacks permission for the action |
| `NOT_FOUND` | 404 | Requested resource does not exist |
| `CONFLICT` | 409 | Duplicate record or scheduling conflict |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

---

## 6. Notification Service — Internal Design

```
NotificationService
├── sendEmail(to, template, context): Promise<void>
│     - Render template with context
│     - Send via email provider adapter
│
├── sendSms(to, message): Promise<void>
│     - Send via SMS gateway adapter
│
└── Adapters
      ├── SendGridAdapter (email)
      └── TwilioAdapter (SMS)
```

Adapters implement a common `INotificationAdapter` interface to allow swapping providers without changing business logic.

---

## 7. Security Considerations

- Passwords are hashed using **bcrypt** (cost factor ≥ 12).
- JWTs have a 1-hour expiry; refresh tokens are stored server-side and can be revoked.
- All database queries use parameterised statements (ORM-enforced).
- PII fields (email, phone) are indexed but not exposed in list endpoints without appropriate role.
- File uploads are scanned for malware before storage.

---

## 8. Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-07-11 | Platform Team | Initial draft |
