# Architectural Document — Ayurvedic Clinic Management Platform

## 1. Purpose

This document describes the system architecture of the Ayurvedic Clinic Management Platform, including architectural principles, high-level component interactions, technology choices, and cross-cutting concerns.

## 2. Architectural Goals and Principles

| Principle | Description |
|-----------|-------------|
| **Cloud-Native** | Designed for deployment on cloud infrastructure from day one. |
| **Scalability** | Horizontal scaling for all stateless services. |
| **Security by Design** | Authentication, authorisation, and data encryption built in at every layer. |
| **Separation of Concerns** | Clear boundaries between frontend, API, domain logic, and data layers. |
| **Observability** | Structured logging, metrics, and distributed tracing across all services. |
| **Maintainability** | Modular code structure, documented APIs, and automated testing. |

## 3. System Context

```
┌─────────────────────────────────────────────────────────────┐
│                    External Actors                          │
│  ┌──────────┐  ┌───────────┐  ┌──────────────────────────┐ │
│  │ Patients │  │   Staff   │  │  Practitioners (Vaidyas)  │ │
│  └────┬─────┘  └─────┬─────┘  └────────────┬─────────────┘ │
└───────┼──────────────┼─────────────────────┼───────────────┘
        │              │                     │
        ▼              ▼                     ▼
┌─────────────────────────────────────────────────────────────┐
│               Ayurvedic Clinic Management Platform          │
│                 (Web Application / REST API)                │
└─────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────┐
│             External Integrations (future)                  │
│  Payment Gateway │ SMS / Email Provider │ Healthcare APIs   │
└─────────────────────────────────────────────────────────────┘
```

## 4. Architecture Style

The platform follows a **layered monolith** architecture for v1.0, with clear internal module boundaries that allow future extraction into microservices. This reduces initial operational complexity while preserving the option to scale individual domains independently.

### Layers

| Layer | Responsibility |
|-------|----------------|
| **Presentation** | React-based web SPA; responsive for desktop and tablet |
| **API Gateway / BFF** | REST API, authentication enforcement, request routing |
| **Application / Domain** | Business logic modules (Patient, Appointment, Prescription, Inventory, Billing) |
| **Infrastructure** | Database access, external service adapters, caching |
| **Data Store** | Relational database (PostgreSQL) for transactional data; object storage for files |

## 5. Component Overview

```
┌──────────────────────────────────────────────────────────────┐
│  Frontend (React SPA)                                        │
└──────────────────────┬───────────────────────────────────────┘
                       │ HTTPS / REST
┌──────────────────────▼───────────────────────────────────────┐
│  API Layer (Node.js / .NET)                                  │
│  ┌─────────────┐ ┌──────────────┐ ┌───────────────────────┐  │
│  │  Auth/RBAC  │ │  Middleware  │ │  Route Handlers       │  │
│  └─────────────┘ └──────────────┘ └───────────────────────┘  │
└──────────────────────┬───────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────┐
│  Domain Modules                                              │
│  ┌──────────┐ ┌─────────────┐ ┌──────────┐ ┌────────────┐   │
│  │ Patient  │ │ Appointment │ │Prescription│ │ Inventory  │   │
│  └──────────┘ └─────────────┘ └──────────┘ └────────────┘   │
│  ┌──────────┐ ┌─────────────┐                               │
│  │ Billing  │ │  Reporting  │                               │
│  └──────────┘ └─────────────┘                               │
└──────────────────────┬───────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────┐
│  Data Layer                                                  │
│  ┌─────────────────────────┐  ┌──────────────────────────┐   │
│  │  PostgreSQL (primary)   │  │  Object Storage (files)  │   │
│  └─────────────────────────┘  └──────────────────────────┘   │
│  ┌─────────────────────────┐                                 │
│  │  Redis (session/cache)  │                                 │
│  └─────────────────────────┘                                 │
└──────────────────────────────────────────────────────────────┘
```

## 6. Technology Stack

| Concern | Technology | Rationale |
|---------|-----------|-----------|
| Frontend | React + TypeScript | Component-based UI, strong ecosystem |
| Backend API | .NET 8 (C#) / Node.js | Typed, performant, good tooling |
| Database | PostgreSQL | Reliable RDBMS, ACID compliance |
| Cache / Sessions | Redis | Fast in-memory store |
| File Storage | AWS S3 / Azure Blob | Managed, scalable object storage |
| Authentication | JWT + OAuth 2.0 | Stateless, standard-based auth |
| Container Runtime | Docker + Kubernetes | Portable, scalable deployments |
| CI/CD | GitHub Actions | Native to repository hosting |
| Observability | OpenTelemetry + Grafana | Vendor-neutral telemetry |

## 7. Security Architecture

- **Authentication**: All API endpoints require a valid JWT bearer token. Tokens are issued via an OAuth 2.0 / OIDC-compliant identity provider.
- **Authorisation**: Role-Based Access Control (RBAC) with roles: `Admin`, `Practitioner`, `Staff`, `Patient`.
- **Data Encryption**: All data encrypted in transit (TLS 1.2+) and at rest (AES-256).
- **Secrets Management**: Application secrets stored in a secrets manager (e.g., AWS Secrets Manager / Azure Key Vault); never in source code.
- **Input Validation**: Server-side validation on all API inputs; parameterised queries to prevent SQL injection.
- **Audit Logging**: All create/update/delete operations logged with user identity and timestamp.

## 8. Deployment Architecture

```
┌────────────────────────────────────────────────────────────────┐
│  Cloud Environment (AWS / Azure)                               │
│                                                                │
│  ┌──────────┐    ┌────────────────────────────────────────┐   │
│  │   CDN    │    │  Kubernetes Cluster                    │   │
│  │(static   │    │  ┌───────────┐  ┌──────────────────┐   │   │
│  │ assets)  │    │  │  Frontend │  │  API Pods (n)    │   │   │
│  └──────────┘    │  │  Pod      │  │                  │   │   │
│                  │  └───────────┘  └──────────────────┘   │   │
│                  └────────────────────────────────────────┘   │
│                          │                                     │
│                  ┌───────▼─────────────────────────────────┐  │
│                  │  Managed Data Services                  │  │
│                  │  PostgreSQL │ Redis │ Object Storage    │  │
│                  └─────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

## 9. Cross-Cutting Concerns

| Concern | Approach |
|---------|----------|
| Logging | Structured JSON logs; centralised log aggregation |
| Error Handling | Global error handler; standardised error response schema |
| Caching | Redis for session data and frequently-read reference data |
| Rate Limiting | API gateway-level rate limiting per client/IP |
| Internationalisation | i18n framework; English first, regional languages in future releases |
| Accessibility | WCAG 2.1 AA compliance target for frontend |

## 10. Architecture Decision Records

Architectural decisions are tracked as ADRs in [`docs/adr/`](../adr/README.md).

## 11. Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-07-11 | Platform Team | Initial draft |
