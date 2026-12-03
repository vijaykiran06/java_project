# UCS553: Enterprise Web Application
## Mini Project Report

---

<div align="center">

# **JANSEVA AI**
### *Unified Multi-Department Civic Grievance Redressal & 24-Hour SLA Enforcement Platform*

**Under the Guidance of**  
*[Guide Name — e.g., Dr. ABC]*  
Assistant Professor  
Computer Science and Engineering Department  
Thapar Institute of Engineering and Technology, Patiala

---

**Submitted By:**

| Roll Number | Student Name | Role / Contribution |
| :--- | :--- | :--- |
| `[Roll No. 1]` | **Vijaykiran** | Full-Stack Architecture, Java Spring Boot Backend, Supabase Migration & UI/UX |
| `[Roll No. 2]` | **Pratham** | Python FastAPI ML Pipeline, NLP Classification & Safety Override Engine |
| `[Roll No. 3]` | **Keshav** | React Frontend Dashboards, SLA Telemetry, GIS & API Integration |

---

**Computer Science and Engineering Department**  
**Thapar Institute of Engineering and Technology, Patiala**  

*In Partial Fulfilment of the Requirements for the Degree of*  
**Bachelor of Engineering in Computer Engineering**  

**November / December 2026**

</div>

---

## Abstract

**JanSeva AI** is an enterprise-grade, multi-tier civic technology platform designed to modernize municipal grievance lodging, automated routing, and time-bound resolution. Traditional civic portals rely on rigid manual forms, slow departmental triage, and lack transparent Service Level Agreement (SLA) accountability. JanSeva AI addresses these gaps through a decoupled three-tier architecture:

1. **Frontend Presentation Layer (React 18 + Vite 6):** Provides role-specific workspaces for Citizens, Department Field Officers, and Super/Department Administrators, including a conversational **AI Grievance Assistant** with bilingual voice/text input, live 24-hour SLA countdown timers, GIS spatial hotspot mapping, and a Citizen Profile & Jurisdiction portal.
2. **Enterprise Backend Layer (Java 21 + Spring Boot 3.4.3):** Implements a strict MVC architecture with stateless HS256 JWT authentication, role-based access control (`CITIZEN`, `OFFICER`, `DEPARTMENT_ADMIN`, `SUPER_ADMIN`), automated officer workload balancing, an `@Scheduled` 24-hour SLA escalation engine polling every 30 seconds, and relational persistence via Spring Data JPA / Hibernate backed by Supabase PostgreSQL (with SQLite support for local development).
3. **Offline Machine Learning Microservice (Python FastAPI + Scikit-Learn):** Performs 100% local, zero-external-API-key grievance classification (`TF-IDF + Calibrated LinearSVC` trained on 2,200 samples with 5,528 extracted features across 10 civic categories), deterministic life-hazard safety overrides, and cosine-similarity duplicate detection.

---

## Table of Contents

1. **Chapter 1: Introduction**
   - 1.1 Introduction to the Project
   - 1.2 Problem Statement
   - 1.3 Objectives of the Project
   - 1.4 Scope of the Project
2. **Chapter 2: System Design**
   - 2.1 System Architecture
   - 2.2 Use Case Diagram
   - 2.3 Class Diagram
   - 2.4 Activity Diagram
   - 2.5 Database Design / ER Diagram
   - 2.6 Module Description
3. **Chapter 3: Implementation**
   - 3.1 Technologies and Tools Used
   - 3.2 Project Structure / Package Structure
   - 3.3 Description of Classes and Interfaces
   - 3.4 Implementation of Major Modules
   - 3.5 Exception Handling
   - 3.6 Collection Framework Usage
   - 3.7 Database Connectivity
   - 3.8 Important Code Snippets
4. **Chapter 4: Results and Screenshots**
   - 4.1 Main Application Screen
   - 4.2 Functional Screenshots
   - 4.3 Input and Output Demonstrations
   - 4.4 Error Handling Demonstrations
5. **References**

---

## Chapter 1: Introduction

### 1.1 Introduction to the Project
Urban local bodies and municipal corporations handle thousands of civic complaints daily—ranging from water pipeline bursts and road potholes to uncollected municipal waste, broken streetlights, and live electrical hazards. **JanSeva AI** is a Unified Civic Grievance Redressal Portal that bridges the gap between citizens and municipal authorities using conversational Artificial Intelligence and automated SLA governance.

Instead of forcing citizens to navigate complex bureaucratic category trees, JanSeva AI allows users to describe their issue naturally in English or Hindi (via text or browser speech recognition). The complaint is processed by an on-device Python FastAPI machine learning microservice, routed to the exact municipal department and least-loaded field officer by the Java Spring Boot backend, and tracked under a strict **24-hour SLA deadline** with automated escalation and citizen verification before closure.

### 1.2 Problem Statement
Existing municipal grievance systems suffer from four critical limitations:
1. **Complex Intake Forms:** Citizens often abandon complaints because they do not know which municipal department handles a specific issue (e.g., PWD vs. Traffic vs. Jal Board).
2. **Manual Triage Bottlenecks:** Human operators spend hours reading, categorizing, and forwarding complaints, delaying emergency response for critical hazards such as sparking transformers or open manholes.
3. **Lack of SLA Accountability:** Without automated countdowns and escalation triggers, complaints frequently remain unresolved indefinitely.
4. **Premature Ticket Closure:** Officials may mark tickets as resolved without citizen confirmation, eroding public trust.

### 1.3 Objectives of the Project
- To build a **decoupled enterprise web application** using Java Spring Boot 3.4.3, React 18, and a Python FastAPI ML microservice.
- To automate grievance classification (category, subcategory, department, priority, and confidence score) **100% locally** using Scikit-Learn (`TF-IDF + LinearSVC`) without paid external LLM APIs.
- To enforce a **deterministic safety override layer** that immediately flags life-threatening hazards (e.g., live wires, gas leaks) as `CRITICAL`.
- To implement an **automated 24-hour SLA monitoring and escalation engine** (`@Scheduled` every 30 seconds) that escalates overdue tickets to senior administrators.
- To provide **role-based dashboards** for Citizens, Department Officers, and Super/Department Admins, alongside duplicate incident clustering and GIS hotspot visualization.

### 1.4 Scope of the Project
The scope of JanSeva AI covers:
- **Multi-Role Authentication & Profile Management:** Registration, login, JWT session management, and citizen jurisdiction/security profile settings.
- **10 Municipal Departments:** Water Supply, Electricity, Sanitation, Roads & PWD, Traffic & Parking, Parks & Urban Forestry, Health, Connectivity, Encroachment, and Public Records.
- **End-to-End Grievance Lifecycle:** Conversational intake → AI classification → Workload-balanced officer assignment → Field progress updates → Resolution proof submission → Citizen verification or reopen flow.
- **Administrative Command Console:** KPI telemetry, 24-hour SLA radar, duplicate vector clustering, GIS spatial hotspots, and executive analytics.

---

## Chapter 2: System Design

### 2.1 System Architecture

JanSeva AI follows a three-tier decoupled microservice architecture where the React frontend communicates with the Java Spring Boot API gateway over REST/JSON, and Spring Boot delegates NLP inference and duplicate clustering to the Python FastAPI microservice.

```mermaid
flowchart TD
    subgraph Client["Presentation Tier — React 18 + Vite 6 (Port 3000)"]
        UI1["HomePage & Auth (Login / Register)"]
        UI2["Citizen Dashboard & Profile Page"]
        UI3["AI Grievance Assistant (Voice / Text)"]
        UI4["Officer Case Board"]
        UI5["Admin Operations Console & GIS Map"]
    end

    subgraph Backend["Application Tier — Java 21 + Spring Boot 3.4.3 (Port 8080)"]
        SEC["Spring Security + HS256 JWT Filter"]
        CTRL["REST Controllers (Auth, Grievance, Admin, AI, Incident, Dept)"]
        SVC["Business Services (Grievance, Routing, SLA, Duplicate, Analytics)"]
        SCHED["@Scheduled SLA Escalation Engine (30s Poll)"]
        CLIENT["Spring RestClient (Internal ML Client)"]
        EX["@RestControllerAdvice GlobalExceptionHandler"]
    end

    subgraph ML["Intelligence Tier — Python FastAPI (Port 8001)"]
        NLP["TF-IDF + Calibrated LinearSVC (10 Categories)"]
        SAFE["Deterministic Life-Hazard Safety Override"]
        DUP["Cosine Similarity Duplicate Detector"]
        LOC["Regex & Keyword Location Extractor"]
    end

    subgraph DB["Persistence Tier"]
        PG[("Supabase PostgreSQL / SQLite\n(users, grievances, departments, escalations,\nstatus_history, incidents, audit_logs)")]
    end

    Client -->|REST / JSON via Vite Proxy /api| SEC
    SEC --> CTRL
    CTRL --> SVC
    SVC --> SCHED
    SVC --> CLIENT
    CTRL -.-> EX
    CLIENT -->|HTTP POST /ml/analyze, /ml/duplicates| NLP
    NLP --> SAFE
    NLP --> LOC
    SVC -->|Spring Data JPA / Hibernate| PG
```

---

### 2.2 Use Case Diagram

```mermaid
flowchart LR
    Citizen(["👤 Citizen"])
    Officer(["👷 Department Officer"])
    Admin(["🛡️ Super / Dept Admin"])
    SlaBot(["⏱️ SLA Scheduler"])

    subgraph JanSevaSystem["JanSeva AI Platform"]
        UC1["Register / Login & Manage Profile"]
        UC2["Lodge Grievance via AI Assistant (Voice/Text)"]
        UC3["Track Grievance Status & 24h SLA Timer"]
        UC4["Verify Resolution or Reopen Ticket"]
        UC5["View Assigned Department Queue"]
        UC6["Update Field Progress & Submit Proof"]
        UC7["Monitor 24h SLA Telemetry & KPIs"]
        UC8["Assign Officers & Cluster Duplicates"]
        UC9["View GIS Hotspots & Analytics"]
        UC10["Auto-Escalate Breached SLA Tickets"]
    end

    Citizen --> UC1
    Citizen --> UC2
    Citizen --> UC3
    Citizen --> UC4

    Officer --> UC1
    Officer --> UC5
    Officer --> UC6

    Admin --> UC1
    Admin --> UC7
    Admin --> UC8
    Admin --> UC9

    SlaBot --> UC10
```

---

### 2.3 Class Diagram

The backend domain model leverages OOP inheritance (`BaseEntity` → `TimestampedEntity` → Domain Entities), layered service abstractions (`MLService` interface implemented by `PythonMLService`), and Spring Data JPA repositories.

```mermaid
classDiagram
    class BaseEntity {
        <<MappedSuperclass>>
        -Long id
        +getId() Long
        +setId(Long id) void
    }

    class TimestampedEntity {
        <<MappedSuperclass>>
        -String createdAt
        -String updatedAt
        +onPrePersist() void
        +onPreUpdate() void
    }

    class User {
        -String name
        -String email
        -String passwordHash
        -String role
        -Long departmentId
        -String phone
        -String zone
    }

    class Grievance {
        -String trackingNumber
        -Long citizenId
        -String category
        -String subcategory
        -String department
        -String priority
        -String description
        -String locationText
        -Double latitude
        -Double longitude
        -String status
        -Double aiConfidence
        -Long assignedOfficerId
        -String slaDeadline
        -Integer isEscalated
        -Integer escalationLevel
        -Integer isDuplicate
    }

    class Department {
        -String name
        -String description
        -String headEmail
    }

    class Escalation {
        -Long grievanceId
        -Long escalatedFromOfficerId
        -Long escalatedToOfficerId
        -String reason
        -Integer escalationLevel
    }

    class GrievanceStatusHistory {
        -Long grievanceId
        -String oldStatus
        -String newStatus
        -Long changedBy
        -String remarks
    }

    class MLService {
        <<Interface>>
        +analyze(text, language) AnalyzeResponse
        +predictIntent(text) IntentResponse
        +findDuplicates(target, candidates) DuplicateResponse
    }

    class PythonMLService {
        -RestClient restClient
        +analyze(text, language) AnalyzeResponse
        +predictIntent(text) IntentResponse
        +findDuplicates(target, candidates) DuplicateResponse
    }

    class GrievanceService {
        -GrievanceRepository grievanceRepo
        -RoutingService routingService
        -SlaService slaService
        -MLService mlService
        +createGrievance(req, citizenId) Grievance
        +updateStatus(id, req, user) Grievance
        +verifyResolution(id, req, citizenId) Grievance
    }

    class SlaService {
        -GrievanceRepository grievanceRepo
        -EscalationRepository escalationRepo
        +setSLAForGrievance(id, priority) String
        +scheduledSlaMonitor() void
        +processSLAEscalations() int
    }

    BaseEntity <|-- TimestampedEntity
    TimestampedEntity <|-- User
    TimestampedEntity <|-- Grievance
    TimestampedEntity <|-- Department
    TimestampedEntity <|-- Escalation
    TimestampedEntity <|-- GrievanceStatusHistory
    MLService <|.. PythonMLService
    GrievanceService --> MLService
    GrievanceService --> SlaService
    GrievanceService --> Grievance
    SlaService --> Escalation
```

---

### 2.4 Activity Diagram

The following activity flow illustrates the end-to-end grievance lifecycle from citizen submission through AI analysis, routing, 24-hour SLA enforcement, and final citizen verification.

```mermaid
flowchart TD
    A([Start: Citizen Opens AI Assistant]) --> B["Enter Complaint (English/Hindi Text or Voice)"]
    B --> C["Spring Boot Calls Python ML /ml/analyze"]
    C --> D{"Life-Hazard Keyword Detected?"}
    D -- Yes --> E["Override Priority = CRITICAL"]
    D -- No --> F["Use LinearSVC Predicted Priority & Category"]
    E --> G{"Location Provided?"}
    F --> G
    G -- No --> H["Prompt Citizen for Landmark or GPS"]
    H --> G
    G -- Yes --> I["Save Grievance (Status = SUBMITTED)"]
    I --> J["RoutingService Picks Least-Loaded Dept Officer"]
    J --> K["SlaService Sets 24-Hour Deadline (WITHIN_SLA)"]
    K --> L["Officer Acknowledges & Performs Field Work"]
    L --> M{"Resolved Within 24h?"}
    M -- No --> N["@Scheduled SlaService Escalates to Admin (ESCALATED)"]
    N --> L
    M -- Yes --> O["Officer Submits Resolution Proof (RESOLVED)"]
    O --> P{"Citizen Satisfied?"}
    P -- Yes --> Q["Citizen Verifies (CITIZEN_VERIFIED / CLOSED)"]
    P -- No --> R["Citizen Reopens Ticket (REOPENED)"]
    R --> L
    Q --> S([End])
```

---

### 2.5 Database Design / ER Diagram

```mermaid
erDiagram
    USERS ||--o{ GRIEVANCES : "submits (citizen_id)"
    USERS ||--o{ GRIEVANCES : "assigned_to (assigned_officer_id)"
    DEPARTMENTS ||--o{ USERS : "employs (department_id)"
    GRIEVANCES ||--o{ GRIEVANCE_STATUS_HISTORY : "tracks"
    GRIEVANCES ||--o{ GRIEVANCE_ASSIGNMENT_HISTORY : "audits"
    GRIEVANCES ||--o{ ESCALATIONS : "triggers"
    GRIEVANCES ||--o{ AI_ANALYSIS : "stores"
    INCIDENTS ||--o{ INCIDENT_GRIEVANCES : "groups"
    GRIEVANCES ||--o{ INCIDENT_GRIEVANCES : "linked_to"

    USERS {
        bigint id PK
        varchar name
        varchar email UK
        varchar password_hash
        varchar role
        bigint department_id FK
        varchar phone
        varchar zone
        varchar created_at
    }

    GRIEVANCES {
        bigint id PK
        varchar tracking_number UK
        bigint citizen_id FK
        varchar category
        varchar subcategory
        varchar department
        varchar priority
        text description
        varchar location_text
        double latitude
        double longitude
        varchar status
        double ai_confidence
        bigint assigned_officer_id FK
        varchar sla_deadline
        int is_escalated
        int escalation_level
    }

    DEPARTMENTS {
        bigint id PK
        varchar name UK
        varchar description
        varchar head_email
    }

    ESCALATIONS {
        bigint id PK
        bigint grievance_id FK
        bigint escalated_from_officer_id
        bigint escalated_to_officer_id
        varchar reason
        int escalation_level
    }

    GRIEVANCE_STATUS_HISTORY {
        bigint id PK
        bigint grievance_id FK
        varchar old_status
        varchar new_status
        bigint changed_by
        varchar remarks
    }
```

---

### 2.6 Module Description
1. **Authentication & Profile Module (`AuthController`, `AuthService`, `JwtService`, `ProfilePage`):** Handles citizen registration, BCrypt password hashing, HS256 JWT token generation/validation, `/api/auth/me` session hydration, and `/api/auth/profile` updates.
2. **Conversational AI Intake Module (`AiController`, `ConversationAiService`, `AIGrievanceAssistant`):** Guides citizens through natural-language complaint reporting, extracts missing location/GPS coordinates, and returns structured classification previews.
3. **ML Classification & Safety Microservice (`backend-java/python-ml-service/`):** Runs `TF-IDF + Calibrated LinearSVC` models (`model_metadata.json` v2.0.0: 2,200 training samples, 5,528 features, 10 categories) with deterministic hazard overrides and duplicate similarity scoring.
4. **Grievance Lifecycle & Routing Module (`GrievanceController`, `GrievanceService`, `RoutingService`):** Generates unique tracking numbers (`GRV-YYYY-XXXX`), assigns the least-loaded department officer, records status/assignment history, and enforces citizen verification before final closure.
5. **24-Hour SLA Escalation Engine (`SlaService`):** Automatically sets a 24-hour deadline upon submission and runs every 30 seconds (`@Scheduled`) to detect breaches, increment escalation levels, and reassign/notify senior administrators.
6. **Admin Operations & Analytics Module (`AdminController`, `AdminAnalyticsService`, `IncidentService`, `AdminDashboard`):** Provides city-wide KPI metrics, SLA telemetry breakdown (`SAFE`, `APPROACHING`, `CRITICAL`, `BREACHED`), FAISS/cosine duplicate incident clustering, and GIS spatial hotspot views.

---

## Chapter 3: Implementation

### 3.1 Technologies and Tools Used

| Layer | Technology / Tool | Version / Details |
| :--- | :--- | :--- |
| **Backend Language & Framework** | Java, Spring Boot | Java 21/23, Spring Boot 3.4.3 |
| **Security & Auth** | Spring Security, JJWT, BCrypt | `jjwt` 0.12.6 (HS256), Stateless Filter |
| **ORM & Database** | Spring Data JPA, Hibernate, PostgreSQL, SQLite | Supabase PostgreSQL + SQLite JDBC `3.47.1.0` |
| **Frontend** | React, Vite, React Router, Lucide Icons | React 18.3.1, Vite 6.1.0, `react-router-dom` 7.1.5 |
| **ML Microservice** | Python, FastAPI, Uvicorn, Scikit-Learn, Joblib | Local TF-IDF + Calibrated LinearSVC |
| **Build & Testing** | Apache Maven, npm, JUnit 5, Mockito, Pytest | Maven 3.10.1, Spring Boot Starter Test |

### 3.2 Project Structure / Package Structure

```text
jansevai/
├── backend-java/
│   ├── pom.xml
│   └── src/main/java/com/janseva/
│       ├── JanSevaApplication.java
│       ├── config/          (AppConfig, CorsConfig, DatabaseSchemaVerifier, DotenvEnvironmentPostProcessor, MLServiceProperties)
│       ├── controller/      (AdminController, AiController, AuthController, DepartmentController, GrievanceController, HealthController, IncidentController)
│       ├── dto/             (AiDtos, AuthDtos, DepartmentDtos, ErrorResponse, GrievanceDtos, IncidentDtos)
│       ├── entity/          (BaseEntity, TimestampedEntity, User, Grievance, Department, Escalation, GrievanceStatusHistory, GrievanceAssignmentHistory, Incident, IncidentGrievance, AiAnalysis, AuditLog, LocationRecord, SlaRule)
│       ├── exception/       (BadRequestException, ForbiddenException, GlobalExceptionHandler, MLServiceException, ResourceNotFoundException, UnauthorizedException)
│       ├── integration/     (TranslationService, GoogleTranslationService)
│       ├── migration/       (SqliteToSupabaseMigrator)
│       ├── ml/              (MLService, PythonMLService, MLDtos)
│       ├── repository/      (13 Spring Data JPA Repositories)
│       ├── security/        (SecurityConfig, JwtService, JwtAuthenticationFilter, CustomUserDetails, CustomUserDetailsService)
│       ├── service/         (AuthService, GrievanceService, RoutingService, SlaService, DuplicateService, IncidentService, AdminAnalyticsService, ConversationAiService, DepartmentService)
│       └── util/            (DomainConstants, IdGenerator)
├── backend-java/python-ml-service/
├── frontend/
│   └── src/
│       ├── constants/       (civicImages.js)
│       ├── context/         (AuthContext.jsx)
│       ├── components/      (Navbar, AdminDashboard, OfficerDashboard, AIGrievanceAssistant, AIAdminAssistant, GISMap, GrievancePreviewCard, GrievanceTimeline, SLACountdownBadge, FormattedMessage)
│       └── pages/           (HomePage, Login, Register, CitizenDashboard, NewGrievancePage, ProfilePage)
└── ml/                      (Training scripts, datasets, and serialized .joblib models)
```

### 3.3 Description of Classes and Interfaces
- **`BaseEntity` & `TimestampedEntity`:** Abstract `@MappedSuperclass` entities providing auto-generated primary keys (`id`) and automatic ISO-8601 `created_at` / `updated_at` lifecycle hooks via `@PrePersist` and `@PreUpdate`.
- **`MLService` (Interface) & `PythonMLService` (Class):** Defines the contract for AI grievance analysis, intent prediction, and duplicate detection, decoupled from the HTTP transport (`RestClient`) to enable clean unit testing and future model swaps.
- **`SecurityConfig` & `JwtAuthenticationFilter`:** Configures stateless `SessionCreationPolicy.STATELESS` security, permits `/api/auth/**` and `/api/health`, and enforces role-based authorization on `/api/admin/**` and `/api/grievances/**`.
- **`GlobalExceptionHandler`:** `@RestControllerAdvice` translating custom runtime exceptions (`BadRequestException`, `UnauthorizedException`, `ForbiddenException`, `ResourceNotFoundException`, `MLServiceException`) into uniform JSON `ErrorResponse` payloads.

### 3.4 Implementation of Major Modules
- **Conversational Intake & ML Analysis:** `ConversationAiService` coordinates multi-turn chat state, invokes `PythonMLService.analyze()`, and checks for missing location data before presenting `GrievancePreviewCard` to the citizen.
- **Automated Officer Routing:** `RoutingService` queries active officers matching the predicted department and selects the officer with the fewest open grievances, preventing uneven workload bottlenecks.
- **24-Hour SLA Monitor:** `SlaService.scheduledSlaMonitor()` runs on a fixed 30-second interval, queries `grievanceRepository.findSlaBreached(nowIso)`, updates `status = "ESCALATED"`, records an `Escalation` row, and logs a `GrievanceStatusHistory` entry inside an `@Transactional` boundary.

### 3.5 Exception Handling
All REST endpoints rely on centralized exception handling in `com.janseva.exception.GlobalExceptionHandler`:
- `BadRequestException` → `400 Bad Request`
- `UnauthorizedException` → `401 Unauthorized`
- `ForbiddenException` / `AccessDeniedException` → `403 Forbidden`
- `ResourceNotFoundException` → `404 Not Found`
- `MLServiceException` → `502 Bad Gateway`
- `MethodArgumentNotValidException` → `400 Bad Request` (aggregates field validation messages using Java Streams `Collectors.joining("; ")`)

### 3.6 Collection Framework Usage
The backend makes extensive use of the Java Collections Framework and Stream API:
- `List<Grievance>`, `List<User>`, `List<Department>`: Used across repositories and services for batch queries and SLA scans (`List.of("DEPARTMENT_ADMIN", "SUPER_ADMIN")`).
- `Map<String, Object>` / `HashMap` & `LinkedHashMap`: Used in `AdminAnalyticsService` and `DepartmentService` to aggregate department-wise counts, SLA metrics, and dashboard telemetry payloads.
- `Set<String>`: Used for deduplicating role permissions and category sets.
- **Java Streams (`stream().map().collect()`)**: Used in `GlobalExceptionHandler` for validation error aggregation and in service layers to map entities into immutable Java `record` DTOs.

### 3.7 Database Connectivity
Database connectivity is managed by **Spring Data JPA** and **Hibernate ORM**:
- **Production / Cloud Mode:** Connects to **Supabase PostgreSQL** (`org.postgresql.Driver`) using HikariCP connection pooling, with credentials injected securely from `.env` via `DotenvEnvironmentPostProcessor`.
- **Local / Dev Mode:** Supports **SQLite** (`org.xerial:sqlite-jdbc` + `hibernate-community-dialects`) for zero-setup offline execution.
- `DatabaseSchemaVerifier` validates schema integrity on startup, and `SqliteToSupabaseMigrator` supports migrating local records to Supabase PostgreSQL.

### 3.8 Important Code Snippets

#### 1. Centralized Exception Handling (`GlobalExceptionHandler.java`)
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(MLServiceException.class)
    public ResponseEntity<ErrorResponse> handleMLServiceError(MLServiceException ex) {
        return ResponseEntity.status(HttpStatus.BAD_GATEWAY)
                .body(new ErrorResponse("Failed to process request with Python ML service.", ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        String msg = ex.getBindingResult().getFieldErrors().stream()
                .map(err -> err.getField() + ": " + err.getDefaultMessage())
                .collect(Collectors.joining("; "));
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(new ErrorResponse(msg));
    }
}
```

#### 2. Automated 24-Hour SLA Escalation Engine (`SlaService.java`)
```java
@Scheduled(fixedDelayString = "${janseva.sla.poll-interval-ms:30000}")
public void scheduledSlaMonitor() {
    if (!schedulerEnabled) return;
    try {
        processSLAEscalations();
    } catch (Exception ex) {
        log.error("SLA Worker Error: {}", ex.getMessage());
    }
}
```

#### 3. Immutable DTO Records (`AuthDtos.java`)
```java
@JsonInclude(JsonInclude.Include.NON_NULL)
public record UserSummary(
        Long id,
        String name,
        String email,
        String role,
        @JsonProperty("department_id") Long departmentId,
        String phone,
        String zone
) {}
```

---

## Chapter 4: Results and Screenshots

### 4.1 Main Application Screen
- **Public Civic Landing Page (`http://localhost:3000/`):** Displays the white-and-green JanSeva AI hero portal with a live New Delhi Smart Civic Command banner, Live Civic Telemetry Feed, 3-step AI resolution workflow, and 6 municipal department cards with real-world civic photography.
  - *[Insert Screenshot: HomePage at `localhost:3000`]*

### 4.2 Functional Screenshots
1. **Citizen Grievance Portal & Profile (`http://localhost:3000/dashboard`, `/profile`):** Displays personal KPI cards, quick civic service categories, active complaint tracking with 24h SLA countdowns, and a 4-tab Citizen Profile & DigiLocker ID card page.
   - *[Insert Screenshot: Citizen Dashboard & Profile Page]*
2. **AI Grievance Assistant (`http://localhost:3000/citizen/grievance/new`):** Interactive bilingual chat and voice intake bot with GPS coordinate capture and live NLP extraction preview card.
   - *[Insert Screenshot: AI Grievance Assistant]*
3. **Admin Operations Console & 24h SLA Command:** Displays city-wide KPIs, 4-bucket SLA live telemetry (`Safe >12h`, `Approaching 6–12h`, `Critical <6h`, `Breached`), searchable/filterable grievance operations table, worker assignment modal, and GIS hotspot map.
   - *[Insert Screenshot: Admin Operations Console]*

### 4.3 Input and Output Demonstrations

**Sample Input (Citizen Complaint via AI Assistant):**
> `"Severe water pipe burst near Sector 12 Metro Station flooding the road since morning"`

**ML Classification & Routing Output (`POST /api/ai/chat`):**
```json
{
  "category": "Water Supply",
  "subcategory": "Pipeline Burst / Leakage",
  "department": "Delhi Jal Board",
  "priority": "HIGH",
  "ai_confidence": 0.94,
  "location_text": "Sector 12 Metro Station",
  "sla_deadline": "2026-12-04T18:30:00Z",
  "status": "ASSIGNED"
}
```

### 4.4 Error Handling Demonstrations
- **Invalid Credentials (`POST /api/auth/login`):** Returns HTTP `401 Unauthorized` with `{ "error": "Invalid email or password." }`.
- **Insufficient Role Permissions:** Accessing `/api/admin/**` with a `CITIZEN` JWT returns HTTP `403 Forbidden` with `{ "error": "Forbidden. Insufficient role permissions." }`.
- **Frontend Runtime Protection:** A React `ErrorBoundary` in `App.jsx` catches unexpected component errors and provides a safe **Return to Dashboard** recovery action.
- **Build & Compilation Verification:**
  - `mvn test-compile -DskipTests` (`backend-java`): **BUILD SUCCESS**
  - `npm run build` (`frontend`): **Built cleanly (`dist/assets/index-DEMtLx97.js`, 433.58 kB)**

---

## References

1. **Spring Boot Reference Documentation** (v3.4.3) — https://docs.spring.io/spring-boot/index.html
2. **Spring Security & JWT (JJWT) Documentation** — https://spring.io/projects/spring-security
3. **React 18 Official Documentation** — https://react.dev/
4. **FastAPI Framework Documentation** — https://fastapi.tiangolo.com/
5. **Scikit-Learn User Guide (`TfidfVectorizer` & `LinearSVC`)** — https://scikit-learn.org/stable/
6. **PostgreSQL & Supabase Documentation** — https://supabase.com/docs
7. **Craig Walls**, *Spring in Action*, 6th Edition, Manning Publications.
