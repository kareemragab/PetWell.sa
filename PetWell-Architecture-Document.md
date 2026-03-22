# PetWell Platform — Solution Architecture Document

**Platform:** petwell.sa
**Version:** 1.0.0
**Prepared by:** Kareem Ragab — Solution Architect
**Classification:** Confidential — Client Portfolio Sample

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Entity-Relationship Diagram](#2-entity-relationship-diagram)
3. [Module Dependency & Data Flow Map](#3-module-dependency--data-flow-map)
4. [API Structure](#4-api-structure)
5. [Permission Matrix](#5-permission-matrix)
6. [PDF / Document Generation Strategy](#6-pdf--document-generation-strategy)
7. [Deployment Architecture](#7-deployment-architecture)
8. [Tech Stack Recommendation](#8-tech-stack-recommendation)
9. [Non-Functional Requirements & SLA Targets](#9-non-functional-requirements--sla-targets)
10. [Security Architecture](#10-security-architecture)

---

## 1. Executive Summary

PetWell is a multi-tenant SaaS veterinary services platform serving the Kingdom of Saudi Arabia market. The platform connects pet owners with licensed veterinary clinics and doctors through a web application (petwell.sa) and a cross-platform mobile application distributed via Google Play and the Apple App Store.

The system is decomposed into **12 bounded modules**, each owning its data and exposing well-defined interfaces. The architecture prioritizes horizontal scalability, data sovereignty compliance with Saudi NDMO and PDPL regulations, sub-200ms API response times at the 95th percentile, and 99.9% uptime.

This document provides the authoritative technical blueprint for the platform's data model, module interactions, API surface, access control, document generation pipeline, deployment topology, and technology selections.

---

## 2. Entity-Relationship Diagram

The data model follows Third Normal Form (3NF) with strategic denormalization for read-heavy query paths (e.g., search, discovery). All tables include `created_at`, `updated_at`, and soft-delete (`deleted_at`) columns omitted below for brevity.

```mermaid
erDiagram
    USERS {
        uuid id PK
        varchar email UK
        varchar phone UK
        varchar password_hash
        enum role "SUPER_ADMIN | CLINIC_ADMIN | VET | PET_OWNER"
        varchar first_name
        varchar last_name
        varchar avatar_url
        varchar locale "ar | en"
        boolean is_verified
        boolean is_active
        timestamp last_login_at
    }

    PETS {
        uuid id PK
        uuid owner_id FK
        varchar name
        enum species "DOG | CAT | BIRD | RABBIT | OTHER"
        varchar breed
        date date_of_birth
        enum gender "MALE | FEMALE"
        decimal weight_kg
        varchar microchip_id UK
        varchar avatar_url
        text medical_notes
        jsonb vaccination_history
    }

    CLINICS {
        uuid id PK
        uuid admin_id FK
        varchar name_en
        varchar name_ar
        varchar license_number UK
        varchar phone
        varchar email
        text description_en
        text description_ar
        varchar logo_url
        varchar cover_image_url
        boolean is_verified
        boolean is_active
        decimal avg_rating
        int total_reviews
    }

    CLINIC_LOCATIONS {
        uuid id PK
        uuid clinic_id FK
        varchar address_en
        varchar address_ar
        varchar city
        varchar region
        varchar postal_code
        decimal latitude
        decimal longitude
        point geom "PostGIS GEOMETRY(Point, 4326)"
        jsonb operating_hours
        boolean is_primary
    }

    VETERINARIANS {
        uuid id PK
        uuid user_id FK
        uuid clinic_id FK
        varchar license_number UK
        varchar specialization
        int experience_years
        text bio_en
        text bio_ar
        decimal consultation_fee
        boolean is_available
        decimal avg_rating
        int total_reviews
    }

    SERVICES {
        uuid id PK
        uuid clinic_id FK
        varchar name_en
        varchar name_ar
        text description_en
        text description_ar
        decimal base_price
        int duration_minutes
        enum category "CONSULTATION | VACCINATION | SURGERY | GROOMING | BOARDING | LAB | EMERGENCY"
        boolean is_active
        int sort_order
    }

    VET_SERVICES {
        uuid id PK
        uuid vet_id FK
        uuid service_id FK
        decimal custom_price
        boolean is_active
    }

    AVAILABILITY_SLOTS {
        uuid id PK
        uuid vet_id FK
        uuid clinic_location_id FK
        enum day_of_week "SUN | MON | TUE | WED | THU | FRI | SAT"
        time start_time
        time end_time
        int slot_duration_minutes
        boolean is_active
    }

    APPOINTMENTS {
        uuid id PK
        varchar appointment_number UK "APT-20260322-XXXX"
        uuid pet_id FK
        uuid owner_id FK
        uuid vet_id FK
        uuid service_id FK
        uuid clinic_location_id FK
        timestamp scheduled_at
        int duration_minutes
        enum status "PENDING | CONFIRMED | IN_PROGRESS | COMPLETED | CANCELLED | NO_SHOW"
        text owner_notes
        text vet_notes
        text diagnosis
        text prescription
        decimal fee
        enum cancellation_reason "OWNER | VET | CLINIC | SYSTEM"
        timestamp cancelled_at
    }

    PAYMENTS {
        uuid id PK
        uuid appointment_id FK
        uuid payer_id FK
        varchar transaction_ref UK
        decimal amount
        varchar currency "SAR"
        enum method "CREDIT_CARD | MADA | APPLE_PAY | STC_PAY | WALLET"
        enum status "PENDING | AUTHORIZED | CAPTURED | REFUNDED | FAILED"
        varchar gateway_ref
        jsonb gateway_response
        timestamp paid_at
        timestamp refunded_at
    }

    INVOICES {
        uuid id PK
        uuid payment_id FK
        uuid appointment_id FK
        varchar invoice_number UK "INV-20260322-XXXX"
        decimal subtotal
        decimal vat_rate
        decimal vat_amount
        decimal total
        varchar pdf_url
        timestamp issued_at
    }

    REVIEWS {
        uuid id PK
        uuid author_id FK
        uuid vet_id FK
        uuid clinic_id FK
        uuid appointment_id FK
        int rating "1-5"
        text comment
        boolean is_visible
        timestamp moderated_at
    }

    NOTIFICATIONS {
        uuid id PK
        uuid recipient_id FK
        enum channel "PUSH | SMS | EMAIL | IN_APP"
        enum type "APPOINTMENT_REMINDER | BOOKING_CONFIRMED | PAYMENT_SUCCESS | REVIEW_REQUEST | PROMO"
        varchar title
        text body
        jsonb payload
        boolean is_read
        timestamp read_at
        timestamp sent_at
    }

    MEDIA {
        uuid id PK
        uuid uploaded_by FK
        uuid entity_id "polymorphic"
        enum entity_type "PET | CLINIC | VET | APPOINTMENT | REVIEW"
        varchar file_name
        varchar mime_type
        bigint file_size_bytes
        varchar storage_key
        varchar cdn_url
        varchar thumbnail_url
        enum purpose "AVATAR | DOCUMENT | LAB_RESULT | XRAY | PHOTO"
    }

    AUDIT_LOG {
        uuid id PK
        uuid actor_id FK
        enum action "CREATE | UPDATE | DELETE | LOGIN | EXPORT"
        varchar entity_type
        uuid entity_id
        jsonb old_values
        jsonb new_values
        varchar ip_address
        varchar user_agent
    }

    %% ── Relationships ──

    USERS ||--o{ PETS : "owns"
    USERS ||--o| CLINICS : "administers"
    USERS ||--o| VETERINARIANS : "profile"
    CLINICS ||--|{ CLINIC_LOCATIONS : "has"
    CLINICS ||--o{ SERVICES : "offers"
    CLINICS ||--o{ VETERINARIANS : "employs"
    VETERINARIANS ||--o{ VET_SERVICES : "provides"
    SERVICES ||--o{ VET_SERVICES : "assigned_to"
    VETERINARIANS ||--o{ AVAILABILITY_SLOTS : "has"
    CLINIC_LOCATIONS ||--o{ AVAILABILITY_SLOTS : "at"
    PETS ||--o{ APPOINTMENTS : "attends"
    USERS ||--o{ APPOINTMENTS : "books"
    VETERINARIANS ||--o{ APPOINTMENTS : "conducts"
    SERVICES ||--o{ APPOINTMENTS : "for_service"
    CLINIC_LOCATIONS ||--o{ APPOINTMENTS : "at_location"
    APPOINTMENTS ||--o| PAYMENTS : "paid_via"
    PAYMENTS ||--o| INVOICES : "generates"
    APPOINTMENTS ||--o| INVOICES : "invoiced_by"
    USERS ||--o{ REVIEWS : "writes"
    VETERINARIANS ||--o{ REVIEWS : "receives"
    CLINICS ||--o{ REVIEWS : "receives"
    APPOINTMENTS ||--o| REVIEWS : "reviewed_in"
    USERS ||--o{ NOTIFICATIONS : "receives"
    USERS ||--o{ MEDIA : "uploads"
    USERS ||--o{ AUDIT_LOG : "triggers"
```

---

## 3. Module Dependency & Data Flow Map

### 3.1 Module Dependency Graph

Arrows indicate "depends on." A module may only call downward or laterally — never upward — to prevent circular dependencies.

```mermaid
graph TD
    subgraph Tier 1 - Foundation
        A[Auth & User Management]
        N[Push Notifications]
        M[Media Management]
    end

    subgraph Tier 2 - Core Domain
        B[Pet Profiles]
        C[Clinic & Vet Profiles]
        D[Service Catalog]
        G[Location Discovery]
    end

    subgraph Tier 3 - Transactional
        E[Appointment Management]
        F[Payments & Billing]
    end

    subgraph Tier 4 - Engagement
        H[Ratings & Reviews]
    end

    subgraph Tier 5 - Operations
        K[Admin Dashboard]
        L[Reports & Analytics]
    end

    B -->|user context| A
    C -->|user context| A
    D -->|clinic context| C
    G -->|clinic locations| C

    E -->|pet data| B
    E -->|vet & service data| D
    E -->|vet availability| C
    E -->|user auth| A
    E -->|send reminders| N
    F -->|appointment ref| E
    F -->|user auth| A
    F -->|send receipt| N

    H -->|appointment context| E
    H -->|user auth| A
    H -->|prompt review| N

    K -->|all modules| A
    K -->|all modules| B
    K -->|all modules| C
    K -->|all modules| E
    K -->|all modules| F
    K -->|all modules| H
    L -->|read replicas| E
    L -->|read replicas| F
    L -->|read replicas| H
    L -->|read replicas| A

    M -.->|file storage| B
    M -.->|file storage| C
    M -.->|file storage| E
    M -.->|file storage| H
```

### 3.2 Runtime Data Flow — Appointment Booking (Primary Use Case)

```mermaid
sequenceDiagram
    autonumber
    participant Client as Mobile / Web Client
    participant GW as API Gateway
    participant Auth as Auth Service
    participant Appt as Appointment Module
    participant Svc as Service Catalog
    participant Pay as Payment Module
    participant PG as Payment Gateway (HyperPay)
    participant Queue as Job Queue (Bull)
    participant Notif as Notification Module
    participant DB as PostgreSQL
    participant Cache as Redis

    Client->>GW: POST /api/v1/appointments
    GW->>Auth: Validate JWT
    Auth-->>GW: 200 OK (user context)
    GW->>Appt: Forward request

    Appt->>Cache: Check slot availability (vet:{id}:slots)
    Cache-->>Appt: Slot available

    Appt->>DB: BEGIN TRANSACTION
    Appt->>DB: INSERT appointment (status=PENDING)
    Appt->>DB: Lock availability slot (SELECT ... FOR UPDATE)
    Appt->>DB: COMMIT

    Appt->>Svc: Get service price
    Svc-->>Appt: Price details

    Appt->>Pay: Create payment intent
    Pay->>PG: Initiate payment session
    PG-->>Pay: Session URL + token
    Pay-->>Appt: Payment session
    Appt-->>Client: 201 Created {appointment, payment_url}

    Client->>PG: Complete payment (redirect)
    PG->>Pay: Webhook: payment.captured
    Pay->>DB: UPDATE payment status=CAPTURED
    Pay->>Appt: Confirm appointment
    Appt->>DB: UPDATE appointment status=CONFIRMED
    Appt->>Cache: Invalidate slot cache

    Appt->>Queue: Enqueue notification jobs
    Queue->>Notif: Process: send owner confirmation
    Queue->>Notif: Process: send vet notification
    Queue->>Notif: Process: schedule reminder (T-24h)
    Notif-->>Client: Push notification delivered
```

---

## 4. API Structure

All endpoints are prefixed with `/api/v1`. Authentication is via Bearer JWT unless marked `[Public]`.

### 4.1 Authentication & User Management

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `POST` | `/auth/register` | Register new user (pet owner) | Public |
| `POST` | `/auth/login` | Email/phone + password login | Public |
| `POST` | `/auth/login/otp` | Request OTP via SMS | Public |
| `POST` | `/auth/login/otp/verify` | Verify OTP and issue tokens | Public |
| `POST` | `/auth/refresh` | Refresh access token | Refresh Token |
| `POST` | `/auth/logout` | Revoke refresh token | Bearer |
| `POST` | `/auth/forgot-password` | Initiate password reset | Public |
| `POST` | `/auth/reset-password` | Complete password reset | Reset Token |
| `GET` | `/users/me` | Get current user profile | Bearer |
| `PATCH` | `/users/me` | Update current user profile | Bearer |
| `PATCH` | `/users/me/avatar` | Upload/update avatar | Bearer |
| `DELETE` | `/users/me` | Soft-delete account (GDPR/PDPL) | Bearer |

### 4.2 Pet Profiles

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `POST` | `/pets` | Create pet profile | Bearer (Owner) |
| `GET` | `/pets` | List current user's pets | Bearer (Owner) |
| `GET` | `/pets/:id` | Get pet details | Bearer (Owner/Vet) |
| `PATCH` | `/pets/:id` | Update pet profile | Bearer (Owner) |
| `DELETE` | `/pets/:id` | Remove pet profile | Bearer (Owner) |
| `GET` | `/pets/:id/medical-history` | Get pet's medical history | Bearer (Owner/Vet) |
| `POST` | `/pets/:id/media` | Upload pet photo/document | Bearer (Owner/Vet) |

### 4.3 Clinics & Veterinarians

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/clinics` | List/search clinics | Public |
| `GET` | `/clinics/:id` | Get clinic details | Public |
| `POST` | `/clinics` | Register new clinic | Bearer (Clinic Admin) |
| `PATCH` | `/clinics/:id` | Update clinic profile | Bearer (Clinic Admin) |
| `GET` | `/clinics/:id/services` | List clinic services | Public |
| `GET` | `/clinics/:id/vets` | List clinic veterinarians | Public |
| `GET` | `/clinics/:id/reviews` | List clinic reviews | Public |
| `POST` | `/clinics/:id/locations` | Add clinic location | Bearer (Clinic Admin) |
| `GET` | `/vets` | List/search veterinarians | Public |
| `GET` | `/vets/:id` | Get vet details | Public |
| `PATCH` | `/vets/:id` | Update vet profile | Bearer (Vet) |
| `GET` | `/vets/:id/availability` | Get vet availability slots | Public |
| `PUT` | `/vets/:id/availability` | Set/update availability | Bearer (Vet) |

### 4.4 Service Catalog & Booking

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/services` | List all services (filterable) | Public |
| `GET` | `/services/:id` | Get service details | Public |
| `POST` | `/services` | Create service | Bearer (Clinic Admin) |
| `PATCH` | `/services/:id` | Update service | Bearer (Clinic Admin) |
| `DELETE` | `/services/:id` | Deactivate service | Bearer (Clinic Admin) |
| `GET` | `/slots/available` | Search available booking slots | Bearer |

### 4.5 Appointments

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `POST` | `/appointments` | Book appointment | Bearer (Owner) |
| `GET` | `/appointments` | List user's appointments | Bearer |
| `GET` | `/appointments/:id` | Get appointment details | Bearer |
| `PATCH` | `/appointments/:id` | Update appointment (reschedule) | Bearer |
| `POST` | `/appointments/:id/cancel` | Cancel appointment | Bearer |
| `POST` | `/appointments/:id/confirm` | Confirm appointment | Bearer (Vet) |
| `POST` | `/appointments/:id/complete` | Complete + add diagnosis | Bearer (Vet) |
| `GET` | `/appointments/:id/invoice` | Get/download invoice PDF | Bearer |

### 4.6 Payments & Billing

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `POST` | `/payments/initiate` | Create payment session | Bearer (Owner) |
| `GET` | `/payments/:id` | Get payment details | Bearer |
| `GET` | `/payments/history` | List payment history | Bearer |
| `POST` | `/payments/:id/refund` | Request refund | Bearer (Owner/Admin) |
| `POST` | `/payments/webhook` | Payment gateway callback | Webhook Signature |
| `GET` | `/invoices/:id/pdf` | Download invoice PDF | Bearer |

### 4.7 Location-Based Discovery

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/discovery/nearby` | Find clinics near coordinates | Public |
| `GET` | `/discovery/search` | Full-text + geo search | Public |
| `GET` | `/discovery/autocomplete` | Search autocomplete | Public |

### 4.8 Ratings & Reviews

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `POST` | `/reviews` | Submit review | Bearer (Owner) |
| `GET` | `/reviews/:id` | Get review details | Public |
| `PATCH` | `/reviews/:id` | Update own review | Bearer (Owner) |
| `DELETE` | `/reviews/:id` | Remove own review | Bearer (Owner) |
| `PATCH` | `/reviews/:id/moderate` | Approve/reject review | Bearer (Admin) |

### 4.9 Notifications

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `POST` | `/notifications/register-device` | Register FCM/APNs token | Bearer |
| `GET` | `/notifications` | List user notifications | Bearer |
| `PATCH` | `/notifications/:id/read` | Mark as read | Bearer |
| `POST` | `/notifications/read-all` | Mark all as read | Bearer |

### 4.10 Media Management

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `POST` | `/media/upload/presign` | Get presigned S3 upload URL | Bearer |
| `GET` | `/media/:id` | Get media metadata | Bearer |
| `DELETE` | `/media/:id` | Delete media file | Bearer |

### 4.11 Admin Dashboard

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/admin/dashboard/stats` | Platform KPI summary | Bearer (Admin) |
| `GET` | `/admin/users` | List/search all users | Bearer (Admin) |
| `PATCH` | `/admin/users/:id/status` | Activate/suspend user | Bearer (Super Admin) |
| `GET` | `/admin/clinics` | List all clinics | Bearer (Admin) |
| `PATCH` | `/admin/clinics/:id/verify` | Verify/reject clinic | Bearer (Super Admin) |
| `GET` | `/admin/audit-log` | Query audit trail | Bearer (Super Admin) |

### 4.12 Reports & Analytics

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/reports/revenue` | Revenue report (filterable) | Bearer (Admin/Clinic Admin) |
| `GET` | `/reports/appointments` | Appointment analytics | Bearer (Admin/Clinic Admin) |
| `GET` | `/reports/users/growth` | User growth metrics | Bearer (Admin) |
| `POST` | `/reports/export` | Export report as CSV/PDF | Bearer (Admin) |

---

## 5. Permission Matrix

| Module | Super Admin | Clinic Admin | Veterinarian | Pet Owner | Guest |
|--------|:-----------:|:------------:|:------------:|:---------:|:-----:|
| Auth & User Management | Full | R/W (own) | R/W (own) | R/W (own) | Register/Login only |
| Pet Profiles | Full | Read (clinic patients) | Read (assigned patients) | R/W (own pets) | None |
| Clinic & Vet Profiles | Full | R/W (own clinic) | R/W (own profile) | Read | Read |
| Service Catalog | Full | R/W (own clinic) | Read | Read | Read |
| Appointment Management | Full | R/W (own clinic) | R/W (assigned) | R/W (own) | None |
| Payments & Billing | Full | Read (own clinic) | Read (own) | R/W (own) | None |
| Location Discovery | Full | R/W (own locations) | Read | Read | Read |
| Ratings & Reviews | Full (+ moderate) | Read (own clinic) | Read (own) | R/W (own) | Read |
| Push Notifications | Full (+ broadcast) | Read (own clinic) | Read (own) | Read (own) | None |
| Media Management | Full | R/W (own clinic) | R/W (assigned) | R/W (own) | None |
| Admin Dashboard | Full | Read (own clinic stats) | None | None | None |
| Reports & Analytics | Full | Read (own clinic) | Read (own metrics) | None | None |

### Row-Level Security Rules

- **Clinic Admin** — can only access rows where `clinic_id` matches their assigned clinic.
- **Veterinarian** — can only access appointments and patient records where `vet_id` matches their profile.
- **Pet Owner** — can only access their own pets, appointments, payments, and reviews.
- **Soft-deleted records** — excluded from all non-admin queries via a global RLS policy on `deleted_at IS NULL`.

---

## 6. PDF / Document Generation Strategy

### 6.1 Architecture

```
API Request → Bull Queue (doc-generation) → Worker → Puppeteer/Chromium → PDF → S3 → Signed URL
```

### 6.2 Document Types

| Document | Trigger | Template Engine | Retention |
|----------|---------|----------------|-----------|
| Appointment Summary | Appointment completed | Handlebars → HTML → PDF | 3 years |
| Invoice / Tax Receipt | Payment captured | Handlebars → HTML → PDF | 7 years (ZATCA) |
| Pet Health Record | On-demand export | Handlebars → HTML → PDF | On-demand |
| Veterinary Report | Vet completes diagnosis | Handlebars → HTML → PDF | 5 years |
| Monthly Clinic Report | Cron (1st of month) | Handlebars → HTML → PDF | 2 years |

### 6.3 Technical Decisions

| Concern | Decision | Rationale |
|---------|----------|-----------|
| **Templating** | Handlebars (.hbs) | Logic-less, supports partials for headers/footers |
| **HTML → PDF** | Puppeteer (headless Chromium) | Pixel-perfect, supports Arabic RTL |
| **Localization** | Bilingual templates (AR/EN) | ZATCA requires both languages |
| **Storage** | S3 with lifecycle policies | IA after 90 days, Glacier after 1 year |
| **Access** | Pre-signed URLs (15-min expiry) | Secure, never stored in DB |
| **Concurrency** | Bull queue, 3 workers, 2 retries | Prevents memory issues |

---

## 7. Deployment Architecture

```mermaid
graph TB
    subgraph Clients
        WEB[Web App - Next.js SSR - petwell.sa]
        MOB[Mobile App - React Native - iOS & Android]
    end

    subgraph Edge Layer
        CF[CloudFront CDN]
        WAF[AWS WAF]
        R53[Route 53 DNS]
    end

    subgraph Application Layer
        ALB[Application Load Balancer]
        subgraph ECS Cluster - Fargate
            API1[API Server 1 - NestJS]
            API2[API Server 2 - NestJS]
            WORKER1[Worker - PDF Generation]
            WORKER2[Worker - Notifications]
        end
    end

    subgraph Data Layer
        PRIMARY[(PostgreSQL 16 Primary - Multi-AZ)]
        REPLICA[(Read Replica - Analytics)]
        REDIS[(ElastiCache Redis - Cache + Queue)]
    end

    subgraph Storage
        S3[S3 Buckets - Media + Documents]
        SES[Amazon SES - Email]
        SNS[Amazon SNS - Push + SMS]
    end

    subgraph Monitoring
        SENTRY[Sentry - Error Tracking]
        GRAFANA[Grafana - Dashboards]
        CW[CloudWatch - Logs + Metrics]
    end

    subgraph CI/CD
        GH[GitHub Monorepo]
        GHA[GitHub Actions]
        ECR[Amazon ECR]
    end

    WEB --> R53
    MOB --> R53
    R53 --> WAF
    WAF --> ALB
    R53 --> CF
    CF --> S3

    ALB --> API1
    ALB --> API2

    API1 --> PRIMARY
    API1 --> REDIS
    API1 --> S3

    REDIS --> WORKER1
    REDIS --> WORKER2
    WORKER1 --> S3
    WORKER2 --> SNS
    WORKER2 --> SES

    REPLICA -.-> GRAFANA

    GH --> GHA
    GHA --> ECR
    ECR --> API1
```

### Environment Strategy

| Environment | Purpose | Data |
|-------------|---------|------|
| **Local** | Developer workstation | Docker Compose + seeded fixtures |
| **Staging** | QA and UAT | Anonymized production snapshot |
| **Production** | Live traffic | Real data, encrypted at rest |

---

## 8. Tech Stack Recommendation

| Layer | Technology | Justification |
|-------|-----------|---------------|
| **Web Frontend** | Next.js 15 (React) | SSR for SEO, App Router, excellent Arabic/RTL support |
| **Mobile** | React Native (Expo) | Shared TypeScript types with web, EAS for OTA updates |
| **Backend** | NestJS (Node.js 22 LTS) | Enterprise-grade modules, built-in Swagger, TypeScript |
| **ORM** | TypeORM | Decorator-based, PostgreSQL-specific features (JSONB, PostGIS) |
| **Database** | PostgreSQL 16 | ACID for payments, PostGIS for geo queries, RLS for isolation |
| **Cache & Queue** | Redis 7 + BullMQ | Sub-ms reads, job queue for PDF gen and notifications |
| **Storage** | Amazon S3 | Unlimited, lifecycle policies, pre-signed URLs |
| **CDN** | CloudFront | Edge caching, auto image optimization |
| **Containers** | ECS Fargate | Serverless containers, auto-scaling, blue/green deploy |
| **CI/CD** | GitHub Actions | Native GitHub integration, OIDC with AWS |
| **Error Tracking** | Sentry | Real-time errors, performance monitoring |
| **Metrics** | Grafana + CloudWatch | Business + infrastructure dashboards |
| **Payments** | HyperPay | KSA market leader, MADA + Apple Pay + STC Pay |
| **SMS** | Unifonic | Saudi-based, reliable OTP delivery |
| **Push** | Firebase Cloud Messaging | Free, cross-platform, topic-based messaging |
| **Email** | Amazon SES | High deliverability, cost-effective |

### Key Architecture Decisions

**ECS Fargate over EKS** — Team of 4-6 engineers doesn't need Kubernetes complexity. Revisit at 50+ services.

**PostgreSQL over MongoDB** — Core domain involves financial transactions and relational data (user → pets → appointments → payments). ACID guarantees are non-negotiable.

**Monorepo with Turborepo** — Shared TypeScript types, Zod schemas, and constants between web, mobile, and API.

---

## 9. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| **Availability** | 99.9% uptime |
| **API Latency (p95)** | < 200ms reads, < 500ms writes |
| **Throughput** | 500 concurrent users, scalable to 5,000 |
| **Database Recovery** | RPO: 1 hour, RTO: 15 minutes |
| **Deploy Time** | < 15 minutes merge to production |
| **Error Rate** | < 0.1% 5xx responses |
| **Data Residency** | AWS me-south-1 (Bahrain) |

---

## 10. Security Architecture

| Layer | Control |
|-------|---------|
| **Transport** | TLS 1.3, HSTS headers |
| **Authentication** | JWT (RS256), 15-min access tokens, 7-day refresh tokens with rotation |
| **Authorization** | RBAC at API layer + PostgreSQL RLS at data layer |
| **Input Validation** | Zod schemas at controller entry, parameterized queries |
| **Rate Limiting** | 100 req/min per user, 20 req/min per IP for public endpoints |
| **Secrets** | AWS Secrets Manager, rotated every 90 days |
| **Encryption** | AES-256 at rest, TLS in transit, PII encrypted at application layer |
| **Audit Trail** | All mutations logged with actor, action, old/new values, IP |
| **Dependency Scanning** | Snyk in CI, Dependabot for automated PRs |
| **PDPL Compliance** | Consent management, right to deletion, data export endpoint |

---

*This architecture document is a living artifact. It will be updated as the platform evolves through discovery, implementation, and operational feedback cycles.*
