# landnexus 
# LandNexus

**Unified Digital Land Acquisition and Management Platform**

LandNexus is a web platform that manages the complete land acquisition lifecycle in one system: from project proposal and scrutiny, through land records, survey, notices, objections, award and possession, to compensation, rehabilitation and resettlement (R&R) and monitoring.

It was built as a final year project in response to **Smart India Hackathon 2026, Problem Statement SIH26016**: *Real-Time National Land Acquisition & Management System for End-to-End Digital Monitoring and Decision Support* (Ministry of Rural Development, Department of Land Resources).

> **Academic project.** All data is synthetic demonstration data. Payments are simulated, and there are no live integrations with government systems. See [Limitations](#limitations).

---

## The problem

Land acquisition for highways, railways, canals, schools and similar projects passes through many offices that often work with separate files, registers and spreadsheets. This leads to repeated data entry, lost deadlines, compensation that is hard to reconstruct, and no clear view of pending work.

## What LandNexus provides

| Area | Capabilities |
|---|---|
| **Proposals and projects** | Online proposal submission, scrutiny, approval with maker-checker, routing rules, versioning |
| **Land records** | Parcels, owners and ownership shares, mutations, versioned documents with SHA-256 hashes |
| **Acquisition** | Survey, verification, notices, objections, award and possession, with stage gates |
| **Compensation and R&R** | Rule-based, versioned compensation estimates, per-owner simulated payments, family-based R&R tracking |
| **GIS** | Parcel boundaries and project alignments, corridor-based conflict analysis (PostGIS) |
| **Monitoring** | Dashboards, MIS reports, milestone progress and SLA alerts |
| **Security and audit** | Role-based and district-level access, data masking, append-only audit trail |

## Architecture

LandNexus is a **three-tier modular monolith**:

- **Presentation:** React single-page application
- **Application:** one Spring Boot backend divided into eight modules: Administration, Projects, Land Records, Acquisition, Compensation, GIS, Reporting and Shared
- **Data:** PostgreSQL with PostGIS, plus a document store outside the web root

Approving a proposal creates the project and exactly one acquisition case in a single local transaction, so no distributed transaction is needed.

The backend has 36 REST controllers, 222 endpoint mappings, 54 entities and 26 Flyway migrations.

## Technology stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 4.1.2, Spring MVC, Spring Security, Spring Data JPA/Hibernate |
| Database | PostgreSQL 18 with PostGIS |
| Migrations | Flyway (V1–V26) |
| Authentication | Stateless JWT (HS256), refresh-token rotation, BCrypt (cost 12) |
| Frontend | React 18.3, TypeScript 5.6, Vite 6, Redux Toolkit, React Router 6, Tailwind CSS 3 |
| Maps and charts | Leaflet, vardhan-maps, Recharts |
| Testing | JUnit and Spring Boot tests (backend); Vitest, React Testing Library and MSW (frontend) |
| Tooling | Maven Wrapper, npm |

## Getting started

### Prerequisites

- Java 21
- Node.js and npm
- PostgreSQL 18 with the PostGIS extension

### 1. Database

Create an empty PostgreSQL database and enable PostGIS:

```sql
CREATE DATABASE landnexus;
\c landnexus
CREATE EXTENSION IF NOT EXISTS postgis;
```

Flyway applies the schema migrations automatically when the backend starts.

### 2. Backend

Set your database connection and JWT secret in the backend configuration (do not commit real secrets), then run:

```bash
cd backend            # use your backend folder name
./mvnw spring-boot:run        # on Windows: mvnw.cmd spring-boot:run
```

### 3. Frontend

```bash
cd frontend           # use your frontend folder name
npm install
npm run dev
```

Open the address printed by Vite in your browser.

## Testing

```bash
# Backend
./mvnw test           # on Windows: mvnw.cmd test

# Frontend
npm test
npm run build         # TypeScript compile and production build
```

The end-to-end script `scripts/full-demo.ps1` (PowerShell) runs a full workflow against a running backend in a fresh DEMO district and prints a PASS or FAIL line for every check.

### Recorded verification results

| Check | Result |
|---|---|
| Backend automated tests | 579 passed, 0 failures (89 test classes) |
| Frontend tests | 250 passed (50 files) |
| End-to-end workflow script | 193 checks passed on each of two runs |
| Frontend production build | Passed (chunk-size warning only) |

## Security highlights

- 15-minute access token with a rotating refresh token
- BCrypt password hashing, account lockout and IP throttling
- Role permissions combined with district scope; records outside a user's district return 404
- Maker-checker: the person who prepares or uploads an item cannot approve or verify it
- Owner names masked for users without permission
- Upload checks by file signature and size, with a SHA-256 hash for each document version
- Audit events written in the same transaction as the business change

## Limitations

- Payments are **simulated**; there is no PFMS or DBT connection
- No live integration with BhuNaksha, Mahabhulekh or other government record systems
- Maps use OpenStreetMap; Bhuvan satellite imagery is not integrated
- No OCR or AI features; uploaded files are not virus-scanned or encrypted at rest
- Access scope goes down to district level only
- No load testing, penetration testing or continuous integration pipeline
- Not tried with real district data

## Future scope

- PFMS or DBT payment integration
- Revenue record integration (BhuNaksha, Mahabhulekh)
- Bhuvan satellite imagery
- OCR, virus scanning, encryption at rest and digital signatures
- Offline mobile app for field survey
- Taluka and village level access, time-bound delegation
- Configurable workflows


