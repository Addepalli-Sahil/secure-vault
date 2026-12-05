# SecureVault

SecureVault is a document locker I’m building as a project. It lets people upload and organize documents, keep track of versions, search document text with OCR, and share files with other users. I built the frontend with React and the API with Spring Boot. The project also includes role-based approvals, audit logs, and QR-based document verification.

## About me

I’m Sahil Addepalli, a final-year B.Tech Computer Science and Engineering student at Vellore Institute of Technology, India, graduating in 2027. I have industry experience with Python, Flask, React, REST APIs, MySQL, and AI. I enjoy working on secure, collaborative, and practical software. SecureVault is my project, and I’ve worked on it with contributions from my teammates.

---

## Contents

- [System Architecture](#system-architecture)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Default Accounts and Roles](#default-accounts-and-roles)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Local Development Setup](#local-development-setup)
  - [Run with Docker Compose](#run-with-docker-compose)
- [Environment Variables](#environment-variables)
- [API Documentation](#api-documentation)
- [Project Structure](#project-structure)
- [Tests](#tests)
- [Security](#security)
- [Roadmap](#roadmap)

---

## System Architecture

```mermaid
graph TB
    subgraph Client_Layer ["Client Layer (React 18 SPA)"]
        UI["Web Browser (React SPA :3000)"]
        Redux["Redux Toolkit Auth & Doc State"]
        Axios["Axios Interceptor (JWT Bearer Injection)"]
        UI --> Redux --> Axios
    end

    subgraph Security_Perimeter ["Spring Security Filters (:8080)"]
        CORS["Strict CORS Filter"]
        RateLimit["IP & User Rate Limiter"]
        Lockout["Brute-Force Login Guard (5 attempts/15 min)"]
        JWTFilter["JwtAuthenticationFilter"]
        StatelessCheck["RevokedTokenBlocklist (Stateless Logout)"]
        Axios --> CORS --> RateLimit --> Lockout --> JWTFilter --> StatelessCheck
    end

    subgraph Controller_Layer ["REST API Controllers"]
        AuthCtrl["AuthController"]
        DocCtrl["DocumentController"]
        ApprCtrl["ApprovalController"]
        VerifCtrl["VerificationController"]
        ShareCtrl["DocumentShareController"]
        AdminCtrl["AdminController & AuditLogController"]
        AnalyticsCtrl["AnalyticsController"]
    end
    StatelessCheck --> Controller_Layer

    subgraph Service_Layer ["Core Business Services"]
        DocSvc["DocumentService"]
        VerSvc["VersionService (SHA-256 Deduplication)"]
        OCRSvc["OcrService (Async Apache Tesseract)"]
        ApprSvc["ApprovalService"]
        VerifySvc["VerificationService (ZXing QR + Tamper Hash)"]
        ShareSvc["SharingService (VIEW / DOWNLOAD / EDIT)"]
        AuditSvc["AuditService (Comprehensive Tamper Trail)"]
    end
    Controller_Layer --> Service_Layer

    subgraph Persistence_Layer ["Storage & Persistence"]
        MySQL[("MySQL 8.0 Database\nInnoDB + FULLTEXT Indexes")]
        DiskStorage[("Isolated Filesystem Storage\nUUID Storage Paths")]
        QRStorage[("Generated QR Codes Storage")]
    end
    DocSvc --> MySQL
    DocSvc --> DiskStorage
    OCRSvc --> MySQL
    VerifySvc --> QRStorage
    AuditSvc --> MySQL
```

---

## Key Features

1. **Sign-in and account security**
   - JWT-based authentication with a token blocklist for logout.
   - Failed-login throttling and temporary lockouts.
   - BCrypt password hashing.

2. **Roles and permissions**
   - Four roles: `ADMIN`, `EMPLOYEE`, `REVIEWER`, and `VERIFIER`.
   - Access checks at both the endpoint and document-owner level.

3. **Document storage**
   - Checks file types and content before accepting an upload.
   - Stores files under generated names rather than using the uploaded filename as a path.

4. **Version history**
   - Saves a new version when a document is updated.
   - Records a SHA-256 checksum for each version and supports restoring an earlier one.

5. **OCR and search**
   - Extracts text from supported documents in the background using Tesseract.
   - Searches document details and extracted text, while applying the user’s access permissions.

6. **Approvals**
   - Reviewers can approve or reject submitted documents and leave comments.
   - Approved documents can be issued a verification QR code.

7. **Document verification**
   - Generates QR codes that link to a public verification page.
   - Lets visitors check a document’s status or compare an uploaded file’s checksum without seeing private document contents.

8. **Sharing**
   - Owners can share documents with `VIEW`, `DOWNLOAD`, or `EDIT` permissions.
   - Shares can have an expiry date and can be revoked.

9. **Folders and trash**
   - Organizes documents in folders.
   - Deleted documents can be restored from Trash during the retention period before permanent removal.

10. **Audit logs and analytics**
    - Records important user and document actions.
    - Admins can review and export audit logs; dashboards show document and activity summaries.

---

## Technology Stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| **Frontend** | React.js | 18.2.0 | Reactive Single Page Application |
| | Redux Toolkit | 1.9.7 | Centralized state management (Auth, Docs, Folders) |
| | React Router DOM | 6.30.1 | Page routing |
| | Axios | 1.11.0 | API requests and JWT headers |
| | Lucide React | 0.544.0 | Icons |
| | Recharts | 3.10.1 | Charts |
| **Backend** | Spring Boot | 2.7.0 | REST API |
| | Spring Security | 5.7.1 | Authentication and authorization |
| | Java | 11 (17 in Docker) | Backend runtime |
| | Spring Data JPA | 2.7.0 | Database access |
| | JJWT | 0.11.5 | JWT creation and validation |
| | Apache Tika | 2.8.0 | File type detection |
| | Tess4J | 5.8.0 | OCR integration |
| | ZXing | 3.5.1 | QR code generation |
| | springdoc-openapi | 1.6.15 | OpenAPI and Swagger UI |
| **Database** | MySQL | 8.0 | Relational database |
| **Testing** | JUnit 5 and Mockito | 5.8.2 / 4.5.1 | Backend tests |
| | JaCoCo | 0.8.10 | Java code coverage |
| | Jest and React Testing Library | 27.5.1 / 13.4.0 | Frontend tests |
| **DevOps** | Docker Compose | 3.8 file format | Local multi-container setup |

---

## Default Accounts and Roles

The system seeds standard accounts on first launch via [`DatabaseSeeder.java`](springapp/src/main/java/com/securevault/config/DatabaseSeeder.java):

| Role | Default Email | Password | Permissions & Scope |
|---|---|---|---|
| `ADMIN` | `admin@securevault.com` | Set with `ADMIN_PASSWORD` | Manage users and roles, review system activity, export audit logs, and access documents. |
| `EMPLOYEE` | Register through `/register` | Set during registration | Upload and manage documents, organize folders, and share files. |
| `REVIEWER` | Assigned by an admin | Set for the account | Review submitted documents and approve or reject them. |
| `VERIFIER` | Assigned by an admin | Set for the account | Check approved documents and verify files or QR codes. |

### Role permissions

| Capability | Admin | Employee | Reviewer | Verifier | Public |
|---|:---:|:---:|:---:|:---:|:---:|
| User Registration & Login | ✅ | ✅ | ✅ | ✅ | ✅ |
| Upload & Version Documents | ✅ | ✅ | ❌ | ❌ | ❌ |
| View / Download Own Documents | ✅ | ✅ | ❌ | ❌ | ❌ |
| View Shared Documents | ✅ | ✅ | ✅ | ✅ | ❌ |
| Approve / Reject Documents | ✅ | ❌ | ✅ | ❌ | ❌ |
| Issue & Revoke QR Codes | ✅ | ❌ | ✅ | ❌ | ❌ |
| Public Document Verification | ✅ | ✅ | ✅ | ✅ | ✅ |
| Manage User Roles & Accounts | ✅ | ❌ | ❌ | ❌ | ❌ |
| Export Audit Trail CSV | ✅ | ❌ | ❌ | ❌ | ❌ |
| View Analytics Dashboards | ✅ | ✅ (Own) | ✅ (Own) | ❌ | ❌ |

---

## Getting Started

### Prerequisites

For a local run, install Java 11 or 17, Maven 3.8 or later, Node.js 16 or later with npm, and MySQL 8. Install Tesseract if you want OCR when running outside Docker.

---

### Local Development Setup

Create the database in MySQL:

```sql
CREATE DATABASE document_management CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Set the database environment variables before starting the backend. `.env.example` is a reference; Spring Boot does not load a root `.env` file when you run Maven directly. The Docker Compose service settings are in `docker-compose.yml`; change its demo credentials and secrets before using real data.

For example, in PowerShell:

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/document_management?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true"
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "your_mysql_password"
$env:ADMIN_EMAIL = "admin@securevault.com"
$env:ADMIN_PASSWORD = "replace-with-a-strong-password"
```

Start the backend:

```bash
cd springapp
mvn spring-boot:run
```

The API runs on port `8080`. On first startup, it creates the roles and seed admin account. Swagger UI is available at `http://localhost:8080/swagger-ui`.

In another terminal, install the frontend dependencies and start React:

```bash
cd reactapp
npm install --legacy-peer-deps
npm start
```

The frontend runs at `http://localhost:3000`. Sign in with the admin email and password you set above, or register an employee account.

### Run with Docker Compose

To start MySQL, the API, and the frontend together, make sure Docker Desktop is running and run:

```sh
docker compose up --build -d
```

The frontend is at `http://localhost:3000`, the API at `http://localhost:8080`, and Swagger UI at `http://localhost:8080/swagger-ui/`.

Stop the containers with:

```sh
docker compose down
```

---

## Environment Variables

The app reads these settings from environment variables. Use your own database password and JWT secret, and do not commit a real `.env` file.

| Variable Name | Default Value | Description |
|---|---|---|
| `DB_URL` | Local MySQL URL | JDBC connection string |
| `DB_USERNAME` | `root` | MySQL user |
| `DB_PASSWORD` | Empty | MySQL password |
| `JWT_SECRET` | Development fallback | JWT signing key; use a unique secret of at least 256 bits |
| `JWT_EXPIRATION` | `3600000` | Token lifetime in milliseconds |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:3000` | Comma-separated allowed frontend origins |
| `ADMIN_NAME` | `Admin User` | Name for the seed admin account |
| `ADMIN_EMAIL` | `admin@securevault.com` | Email for the seed admin account |
| `ADMIN_PASSWORD` | Development fallback | Seed admin password; set a unique value before deployment |
| `UPLOAD_DIR` | `storage/documents` | Location for uploaded files |
| `QR_DIR` | `storage/qr` | Location for generated QR codes |
| `MAX_DOC_SIZE` | `10485760` | Maximum document size in bytes |
| `MAX_IMAGE_SIZE` | `5242880` | Maximum image size in bytes |
| `MAX_LOGIN_ATTEMPTS` | `5` | Failed login attempts before lockout |
| `LOCKOUT_DURATION_MINUTES` | `15` | Lockout duration |
| `OCR_ENABLED` | `true` | Whether background OCR is enabled |
| `TESSDATA_PREFIX` | `storage/tessdata` | Tesseract language data directory |

---

## API Documentation

The API has an OpenAPI 3.0 specification and a Swagger UI page:

- **Interactive Swagger UI:** [`http://localhost:8080/swagger-ui`](http://localhost:8080/swagger-ui)
- **Raw OpenAPI 3.0 JSON:** [`http://localhost:8080/v3/api-docs`](http://localhost:8080/v3/api-docs)
- **Repository Export:** Stored directly in the project at [`openapi.json`](openapi.json) and [`docs/openapi.json`](docs/openapi.json).
- **Postman Collection:** [`postman/SecureVault.postman_collection.json`](postman/SecureVault.postman_collection.json)

To try endpoints that require authentication, log in through the API, copy the returned token, and select **Authorize** in Swagger UI.

---

## Project Structure

```
secure-vault/
├── docker-compose.yml
├── .env.example
├── README.md
├── FINAL_PROJECT_REPORT.md
├── TEST_DOCUMENTATION.md
├── docs/                  # OpenAPI export
├── postman/               # Postman collection and environment
├── springapp/              # Spring Boot API and tests
│   ├── pom.xml
│   └── src/
└── reactapp/               # React frontend and tests
    ├── package.json
    └── src/
```

---

## Tests

There are JUnit tests for the backend and Jest tests for the React app.

Run the backend tests from the project root:

```sh
mvn -f springapp/pom.xml clean test
```

Run the concurrent search test:

```sh
mvn -f springapp/pom.xml test -Dtest=ConcurrentSearchPerformanceTest
```

Run the frontend tests:

```sh
npm --prefix reactapp test -- --watchAll=false
```

The project test report records 232 backend tests, 40 frontend tests, and 83.09% service-layer coverage. See [`TEST_DOCUMENTATION.md`](TEST_DOCUMENTATION.md) for the recorded results.

---

## Security

Security-related features in the project include:

- Endpoint and document-owner checks for access control.
- BCrypt password hashing, signed JWTs, and token revocation on logout.
- File type checks and SHA-256 checksums.
- Login throttling and audit logs.
- A public verification response that excludes private document contents and owner details.

These are project features, not a security certification. Set strong, unique secrets and review the deployment settings before using the app with real data.

---

## Roadmap

I’d like to add cloud storage, improve search for larger collections, send notifications for sharing and reviews, and explore document classification and redaction.

---
