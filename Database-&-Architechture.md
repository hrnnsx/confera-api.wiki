# Database Architecture & Design

This document outlines the relational database architecture for the **Seminar and Conference Management System**. The database is designed to maintain data consistency, minimize redundancy through normalization, enforce referential integrity, and support the mandatory and selected bonus features defined in the project requirements.

> **Note:** For a visual representation of entity relationships and column-level data types, refer to the Entity Relationship Diagram (`consera-erd.jpg`) in the repository.

---

## 1. Design Principles & Overview

The database architecture follows several fundamental design principles:

- **Relational Normalization (3NF):** Data is separated into distinct entities to minimize redundancy and prevent insertion, update, and deletion anomalies. Reusable entities such as user profiles and speakers are separated from event-specific records such as registrations, sessions, and committee assignments.
- **Centralized User Model:** Administrators, committee members, and participants share a unified `PROFILES` table. Their system-level permissions are determined through the `ROLES` table.
- **Supabase Authentication Integration:** User authentication is handled by Supabase Auth. The application does not store or manage password hashes independently. Each application profile is linked to a Supabase Auth account through its UUID.
- **Transaction-Centric Participation:** Post-registration records, including papers, tickets, attendance, certificates, and reviews, reference `REGISTRATIONS`. This ensures that these records are associated with an actual participant registration.
- **Referential Integrity:** Primary keys, foreign keys, unique constraints, and check constraints enforce valid relationships and prevent inconsistent records.
- **Auditability & Lifecycle Tracking:** Core entities incorporate status fields and timestamps to track changes throughout the event lifecycle.
- **Scalable File Management:** Binary assets are stored using Supabase Storage, while the relational database maintains their corresponding storage paths or references.

### 1.1. Entity Relationship Diagram (ERD)

The database consists of 15 application tables organized around identity management, event management, scheduling, and participant activities.

Supabase's internal `auth.users` table is an external authentication dependency and is not counted as one of the 15 application tables.

```mermaid
erDiagram
    ROLES ||--o{ PROFILES : assigns

    CATEGORIES ||--o{ EVENTS : categorizes

    PROFILES ||--o{ REGISTRATIONS : submits
    EVENTS ||--o{ REGISTRATIONS : receives

    EVENTS ||--o{ EVENT_SPEAKERS : features
    SPEAKERS ||--o{ EVENT_SPEAKERS : participates

    EVENTS ||--o{ EVENT_COMMITTEES : managed_by
    PROFILES ||--o{ EVENT_COMMITTEES : assigned_to

    EVENTS ||--o{ SESSIONS : contains
    SPEAKERS o|--o{ SESSIONS : presents
    SPEAKERS o|--o{ SESSIONS : moderates

    EVENTS ||--o{ EVENT_AGENDAS : has
    SESSIONS o|--o{ EVENT_AGENDAS : references

    REGISTRATIONS ||--o| PAPERS : submits
    REGISTRATIONS ||--o| ATTENDANCES : records
    REGISTRATIONS ||--o| CERTIFICATES : receives
    REGISTRATIONS ||--o| TICKETS : owns
    REGISTRATIONS ||--o| REVIEWS : writes

    ROLES {
        smallint id PK
        varchar name UK
        text description
    }

    PROFILES {
        uuid id PK, FK
        smallint role_id FK
        varchar full_name
        varchar identity_number UK
        varchar phone
        varchar institution
        varchar profile_photo
        timestamp created_at
        timestamp updated_at
    }

    CATEGORIES {
        bigint id PK
        varchar name UK
        text description
        timestamp created_at
    }

    EVENTS {
        bigint id PK
        bigint category_id FK
        varchar title
        varchar theme
        text description
        timestamptz starts_at
        timestamptz ends_at
        varchar location
        decimal registration_fee
        int capacity
        varchar status
        timestamp created_at
        timestamp updated_at
    }

    SPEAKERS {
        bigint id PK
        varchar full_name
        varchar email
        varchar photo
        varchar institution
        varchar position
        text biography
        timestamp created_at
    }

    EVENT_SPEAKERS {
        bigint event_id PK, FK
        bigint speaker_id PK, FK
        varchar participation_role
    }

    EVENT_COMMITTEES {
        bigint event_id PK, FK
        uuid user_id PK, FK
        varchar position
        timestamp assigned_at
    }

    REGISTRATIONS {
        bigint id PK
        uuid user_id FK
        bigint event_id FK
        varchar registration_code UK
        varchar status
        timestamp registered_at
        timestamp updated_at
    }

    SESSIONS {
        bigint id PK
        bigint event_id FK
        bigint speaker_id FK
        bigint moderator_id FK
        varchar title
        text description
        timestamptz starts_at
        timestamptz ends_at
        varchar room
    }

    EVENT_AGENDAS {
        bigint id PK
        bigint event_id FK
        bigint session_id FK
        varchar title
        text description
        timestamptz starts_at
        timestamptz ends_at
        int sequence_number
    }

    PAPERS {
        bigint id PK
        bigint registration_id FK, UK
        varchar title
        text abstract
        varchar file_path
        varchar status
        timestamp submitted_at
        timestamp updated_at
    }

    ATTENDANCES {
        bigint id PK
        bigint registration_id FK, UK
        timestamptz checked_in_at
        varchar status
    }

    CERTIFICATES {
        bigint id PK
        bigint registration_id FK, UK
        varchar certificate_number UK
        varchar file_path
        varchar verification_code UK
        timestamp issued_at
    }

    TICKETS {
        bigint id PK
        bigint registration_id FK, UK
        varchar ticket_code UK
        varchar qr_token UK
        timestamp issued_at
    }

    REVIEWS {
        bigint id PK
        bigint registration_id FK, UK
        smallint rating
        text comment
        timestamp created_at
        timestamp updated_at
    }
```

<html>
<body>
<!--StartFragment--><!-- obsidian --><h3 data-heading="**1.2. Database Overview**"><strong>1.2. Database Overview</strong></h3>

Property | Specification
-- | --
Database Management System | PostgreSQL
Database Platform | Supabase
Authentication | Supabase Auth
Application Tables | 15
Normalization Target | Third Normal Form (3NF)
Primary Key Strategy | UUID and BIGINT Identity
Referential Integrity | Foreign Keys and Constraints
Access Control | Row Level Security (RLS)
File Storage | Supabase Storage
Application Language | English

<!--EndFragment-->
</body>
</html>

## **2. Database Normalization**

The database is designed to follow the principles of First Normal Form (1NF), Second Normal Form (2NF), and Third Normal Form (3NF).

Normalization minimizes data redundancy and prevents common database anomalies.


