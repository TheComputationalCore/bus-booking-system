<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  Bus Booking System (@TheComputationalCore)                                 -->
<!--  Full-Stack Transit Reservation Platform (React + Spring Boot + PostgreSQL) -->
<!--  Dual-Theme Vector Architecture (Auto-adapts to Dark & Light Mode)          -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner-dark.svg" width="100%" alt="Bus Booking System — Full-Stack Transit Reservation Platform" />
</picture>

<p align="center">
  <a href="https://github.com/TheComputationalCore/bus-booking-system"><strong>🚌 Source Repository</strong></a>
  &nbsp;·&nbsp;
  <code>React 18</code>
  &nbsp;·&nbsp;
  <code>Spring Boot 3</code>
  &nbsp;·&nbsp;
  <code>Java 17+</code>
  &nbsp;·&nbsp;
  <code>PostgreSQL 15</code>
  &nbsp;·&nbsp;
  <code>Spring Security (JWT)</code>
  &nbsp;·&nbsp;
  <code>Docker</code>
  &nbsp;·&nbsp;
  <a href="LICENSE"><code>MIT License</code></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ticker-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/ticker-light.svg" />
    <img src="assets/ticker-dark.svg" width="100%" alt="Animated Transit System Telemetry Ticker" />
  </picture>
</p>

<p align="center">
  <em>Enterprise-grade full-stack bus ticketing and reservation platform featuring <strong>stateless JWT authentication, dynamic route search, atomic multi-passenger seat allocation, and persistent booking ledgers</strong>—engineered on a layered Spring Boot 3 &amp; React 18 architecture.</em>
</p>

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  EXECUTIVE OVERVIEW & ENGINEERING DESIGN                                    -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🚌 Executive Overview & Engineering Design

Modern transit reservation systems demand strict transactional integrity to prevent double-booking, stateless security for horizontal scalability, and responsive client-side state synchronization.

The **Bus Booking System** addresses these requirements through a decoupled, layered client-server architecture:

- **Stateless Security Layer (`security/`):** Implements Spring Security with Bearer **JWT** token issuance, per-request filter validation, and automatic `401 Unauthorized` interception on the React client.
- **Transactional Booking Engine (`service/`):** Enforces seat uniqueness constraints, coach capacity bounds (`0–100` seats), and multi-passenger manifest validation via Spring Data JPA.
- **Modular React Single-Page Application (`frontend/`):** Separates Axios API transport (`api/`), custom authentication/state hooks (`hooks/`), and scoped CSS Modules (`styles/`) for maintainable UI scaling.
- **Containerized Packaging (`Dockerfile`):** Encapsulates Java 17+ runtime dependencies for reproducible, environment-agnostic container execution alongside PostgreSQL 15.

### Key Capabilities

| Domain | Implemented Features |
| :--- | :--- |
| **User Experience** | Secure account registration & login, dynamic origin-destination bus search, real-time seat availability inspection, multi-passenger ticket checkout, and itemized booking history. |
| **Backend Engineering** | Layered Controller-Service-Repository architecture, Jakarta Bean Validation rules, stateless JWT filter chain, clean RESTful error handling, and PostgreSQL schema persistence. |

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  SYSTEM ARCHITECTURE & API CONTRACT                                         -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## ⚙️ System Architecture & Request Lifecycle

```mermaid
flowchart LR
    UI[React 18 SPA<br/>Pages, Hooks & CSS Modules] -->|HTTPS + JWT Bearer<br/>Axios Interceptors| SEC[Spring Security Filter<br/>JWT Validation]
    SEC --> CTRL[REST Controllers<br/>Auth, Bus & Booking APIs]
    CTRL --> SVC[Service Layer<br/>Seat Allocation & Validation]
    SVC --> REPO[Spring Data JPA<br/>Repositories & Entities]
    REPO <-->|JDBC / SQL| DB[(PostgreSQL 15<br/>Relational Store)]
```

### Authentication & Client Transport Flow

1. **Token Issuance:** `POST /api/auth/login` verifies user credentials and returns a signed JWT stored in client `localStorage`.
2. **Automatic Header Injection:** Configured Axios request interceptors attach `Authorization: Bearer <token>` to every outbound protected API call.
3. **Session Expiry Guard:** Any `401` response triggers automatic token cleanup and redirects the user cleanly back to the login route.

### REST API Contract & Domain Validation Rules

| Method | Endpoint | Access | Domain & Payload Validation Constraints |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Valid email required; password $\ge 6$ chars; full name $\le 100$ chars. |
| `POST` | `/api/auth/login` | Public | Authenticates registered credentials and returns signed JWT bearer token. |
| `GET` | `/api/buses` | Protected | Queries scheduled routes; enforces valid departure/arrival windows & locations ($\le 100$ chars). |
| `GET` | `/api/buses/{id}` | Protected | Retrieves bus metadata and real-time available seat map (`0–100` capacity). |
| `POST` | `/api/bookings` | Protected | Commits multi-passenger reservation; enforces non-empty manifest, unique seat numbers, and passenger ages `1–120`. |
| `GET` | `/api/bookings/history` | Protected | Returns the authenticated user's historical reservations and assigned seat manifests. |

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  INTERFACE WALKTHROUGH & VERIFICATION SUITE                                 -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🖥 Application Showcase & Verification Suite

### Core Reservation Workflow

<table>
  <tr>
    <td width="33.3%" align="center" valign="top">
      <strong>🏠 Landing &amp; Entry Portal</strong><br />
      <sub>Platform overview &amp; authentication gateway</sub><br /><br />
      <img src="screenshots/homepage.png" alt="Home Page" width="100%" />
    </td>
    <td width="33.3%" align="center" valign="top">
      <strong>🔍 Dynamic Route Search</strong><br />
      <sub>Real-time schedule &amp; seat availability lookup</sub><br /><br />
      <img src="screenshots/search%20buses%20page.png" alt="Bus Search Page" width="100%" />
    </td>
    <td width="33.3%" align="center" valign="top">
      <strong>🎫 Confirmed Ticket Summary</strong><br />
      <sub>Multi-passenger seat allocation confirmation</sub><br /><br />
      <img src="screenshots/booking%20success%20page.png" alt="Booking Success Page" width="100%" />
    </td>
  </tr>
</table>

<details>
  <summary><strong>📸 Complete UI Walkthrough (Registration, Login, Seat Selection &amp; Profile — 4 Screenshots)</strong></summary>
  <br />
  <table>
    <tr>
      <td width="50%" align="center" valign="top">
        <strong>Registration Confirmation</strong><br />
        <sub>Account creation &amp; credential validation</sub><br /><br />
        <img src="screenshots/registration%20success.png" alt="Registration Success" width="100%" />
      </td>
      <td width="50%" align="center" valign="top">
        <strong>JWT Login Confirmation</strong><br />
        <sub>Token issuance &amp; session initialization</sub><br /><br />
        <img src="screenshots/login%20success%20page.png" alt="Login Success Page" width="100%" />
      </td>
    </tr>
    <tr>
      <td width="50%" align="center" valign="top">
        <strong>Interactive Ticket Booking</strong><br />
        <sub>Seat selection &amp; multi-passenger form</sub><br /><br />
        <img src="screenshots/ticket%20booking%20page.png" alt="Ticket Booking Page" width="100%" />
      </td>
      <td width="50%" align="center" valign="top">
        <strong>User Profile &amp; Booking Ledger</strong><br />
        <sub>Account details &amp; historical reservations</sub><br /><br />
        <img src="screenshots/user%20profile%20page.png" alt="User Profile Page" width="100%" />
      </td>
    </tr>
  </table>
</details>

<details>
  <summary><strong>🔌 REST API Verification Suite (Postman — 5 Endpoints)</strong></summary>
  <br />
  <table>
    <tr>
      <td width="50%" align="center" valign="top">
        <strong>POST /api/auth/register</strong><br /><br />
        <img src="screenshots/api-register-postman.png" alt="API Register Postman" width="100%" />
      </td>
      <td width="50%" align="center" valign="top">
        <strong>POST /api/auth/login</strong><br /><br />
        <img src="screenshots/api-login-postman.png" alt="API Login Postman" width="100%" />
      </td>
    </tr>
    <tr>
      <td width="50%" align="center" valign="top">
        <strong>GET /api/buses</strong><br /><br />
        <img src="screenshots/api-buses-postman.png" alt="API Buses Postman" width="100%" />
      </td>
      <td width="50%" align="center" valign="top">
        <strong>GET /api/buses/{id}</strong><br /><br />
        <img src="screenshots/api-busById-postman.png" alt="API Bus By ID Postman" width="100%" />
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center" valign="top">
        <strong>POST /api/bookings &amp; History Verification</strong><br /><br />
        <img src="screenshots/api-bookings-postman.png" alt="API Bookings Postman" width="65%" />
      </td>
    </tr>
  </table>
</details>

<details>
  <summary><strong>🗄️ PostgreSQL Schema &amp; Persistence Verification (4 Snapshots)</strong></summary>
  <br />
  <table>
    <tr>
      <td width="50%" align="center" valign="top">
        <strong>Database Table Verification I</strong><br /><br />
        <img src="screenshots/database%201.png" alt="Database Screenshot 1" width="100%" />
      </td>
      <td width="50%" align="center" valign="top">
        <strong>Database Table Verification II</strong><br /><br />
        <img src="screenshots/database%202.png" alt="Database Screenshot 2" width="100%" />
      </td>
    </tr>
    <tr>
      <td width="50%" align="center" valign="top">
        <strong>Database Table Verification III</strong><br /><br />
        <img src="screenshots/database%203.png" alt="Database Screenshot 3" width="100%" />
      </td>
      <td width="50%" align="center" valign="top">
        <strong>Database Table Verification IV</strong><br /><br />
        <img src="screenshots/database%204.png" alt="Database Screenshot 4" width="100%" />
      </td>
    </tr>
  </table>
</details>

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  TECHNOLOGY STACK & REPOSITORY ARCHITECTURE                                 -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🧰 Technology Stack

| Layer / Domain | Technology & Tooling |
| :--- | :--- |
| **Frontend Client** | React 18, React Router, Axios (JWT Interceptors), CSS Modules |
| **Backend Framework** | Java 17+, Spring Boot 3, Spring Web |
| **Security & Auth** | Spring Security, Stateless JSON Web Tokens (JWT) |
| **Data Persistence** | PostgreSQL 15, Spring Data JPA / Hibernate |
| **Containerization** | Docker (`Dockerfile`) |

## 📁 Repository Architecture

```text
bus-booking-system/
├── assets/
│   ├── banner-dark.svg             # Animated dark-mode transit & seat telemetry banner
│   ├── banner-light.svg            # Animated light-mode transit & seat telemetry banner
│   ├── ticker-dark.svg             # Full-width animated dark-mode API & persistence ticker
│   └── ticker-light.svg            # Full-width animated light-mode API & persistence ticker
├── frontend/
│   ├── public/                     # Static assets & HTML entry template
│   └── src/
│       ├── api/                    # Axios client & JWT header interceptors
│       ├── components/             # Reusable UI components (seat map, nav, cards)
│       ├── hooks/                  # Custom React state & auth hooks
│       ├── pages/                  # Route views (Search, Booking, Profile, Auth)
│       └── styles/                 # Scoped CSS Modules
├── src/
│   └── main/
│       ├── java/com/busbooking/
│       │   ├── controller/         # REST API endpoints (/api/auth, /api/buses, /api/bookings)
│       │   ├── service/            # Business logic, seat validation & booking transactions
│       │   ├── repository/         # Spring Data JPA database interfaces
│       │   ├── model/              # JPA entities & DTO schemas
│       │   └── security/           # JWT utility, filters & Spring Security config
│       └── resources/              # application.properties & runtime config
├── screenshots/                    # UI, Postman API & PostgreSQL verification captures
├── Dockerfile                      # Container build configuration
├── LICENSE                         # MIT License
└── README.md                       # Project documentation
```

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  LOCAL SETUP & EXECUTION                                                    -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🧪 Local Setup & Reproducible Execution

### 1. Clone Repository

```bash
git clone [https://github.com/TheComputationalCore/bus-booking-system.git](https://github.com/TheComputationalCore/bus-booking-system.git)
cd bus-booking-system
```

### 2. Configure & Start Spring Boot Backend

Update `src/main/resources/application.properties` with your PostgreSQL 15 instance credentials:

```properties
spring.datasource.url=jdbc:postgresql://HOST:PORT/DATABASE
spring.datasource.username=USER
spring.datasource.password=PASSWORD
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

Build and launch the Spring Boot API server:

```bash
mvn spring-boot:run
```

### 3. Start React Frontend Client

```bash
cd frontend
npm install
npm start
```

The frontend application will run at **`http://localhost:3000`**.

### 4. Containerized Backend Build (Optional)

```bash
docker build -t bus-booking-backend .
docker run -p 8080:8080 --env-file .env bus-booking-backend
```

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  ROADMAP, AUTHOR & LICENSE                                                  -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🗺️ Engineering Roadmap

| Milestone | Scope & Technical Objective | Status |
| :--- | :--- | :--- |
| **Core Reservation Engine** | JWT auth, route search, multi-passenger booking & booking history | ✅ Completed |
| **Role-Based Access Control (RBAC)** | Distinct `ROLE_USER` and `ROLE_ADMIN` permission boundaries | 🔜 Planned |
| **Admin Fleet Management Panel** | CRUD dashboard for bus operators, routes, pricing & schedules | 🔜 Planned |
| **Real-Time Seat Locking** | Pessimistic DB locking / Redis TTL holds during active checkout | 🔜 Planned |
| **Payment & E-Ticket Dispatch** | Payment gateway webhook integration & automated PDF/email receipts | 🔜 Planned |

---

<p align="center">
  <strong>MIT License</strong> © 2025–2026 <a href="https://github.com/TheComputationalCore"><strong>Dinesh Chandra (@TheComputationalCore)</strong></a> · <a href="https://www.youtube.com/@TheComputationalCore">YouTube</a><br />
  <sub>Full-Stack Engineering × Distributed Systems × Computational Architecture</sub>
</p>
