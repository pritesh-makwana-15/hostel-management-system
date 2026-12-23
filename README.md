# Hostel Management System (HMS)

Full-stack hostel management app with role-based access for **Admin**, **Warden**, **Student**, plus public **Visitor** pages.

| Layer | Tech |
|---|---|
| Frontend (`frontend/`) | React 19, Vite 7, React Router 7, Axios, React Hook Form + Zod, TanStack Query, Recharts, Lucide, jsPDF |
| Backend (`hostel-management-system/`) | Spring Boot 3.2.5, Spring Security, JWT (jjwt), Spring Data JPA, Bean Validation, Lombok, Maven |
| Database | MySQL 8 (`hostel_management_db`), schema auto-managed by Hibernate (`ddl-auto=update`) |

Ports: frontend `5173`, backend `8080`, MySQL `3306`.

---

## Project Structure

```
d:\hostel-management-system
├── README.md
├── frontend/                       # React app
│   └── src/
│       ├── components/             # admin/, warden/, student/, Home/, layout/, ui/, common/
│       ├── pages/                  # admin/, warden/, student/, visitor/, Login.jsx
│       ├── routes/                 # AppRouter, PublicRoutes, AdminRoutes, WardenRoutes, StudentRoutes
│       ├── services/               # Axios API modules (api.js = base instance + JWT interceptor)
│       ├── context/AuthContext.jsx # JWT/user state, expiry check, logout
│       ├── layouts/                # AuthLayout, DashboardLayout
│       ├── hooks/useAuth.js
│       └── data/                   # Static/mock data (legacy)
└── hostel-management-system/       # Spring Boot backend (com.hms.hms)
    ├── pom.xml
    └── src/main/java/com/hms/hms/
        ├── config/                 # SecurityConfig, DataInitializer
        ├── controller/             # REST controllers
        ├── dto/                    # Request/response DTOs
        ├── entity/                 # JPA entities
        ├── repository/             # Spring Data repositories
        ├── service/ (+ impl/)      # Business logic
        ├── security/               # JwtUtil, JwtAuthenticationFilter, CustomUserDetailsService
        └── exception/              # GlobalExceptionHandler
```

---

## Getting Started

### Prerequisites
Node.js 18+, JDK 17+, Maven (or bundled `mvnw`), MySQL 8.

### 1. Database
```sql
CREATE DATABASE hostel_management_db;
```
Tables are created automatically on first backend start. Optional SQL helpers live in `hostel-management-system/src/main/resources/` (`create_admin.sql`, `create_announcements_table.sql`, `create_fee_structures_table.sql`).

### 2. Backend
Edit DB credentials in `hostel-management-system/src/main/resources/application.properties`
(`spring.datasource.url / username / password`), then:
```bash
cd hostel-management-system
./mvnw spring-boot:run
```
A default admin is seeded by `DataInitializer` on first run (`admin@hms.com` / `admin123`) — **change it immediately**.

### 3. Frontend
```bash
cd frontend
npm install
npm run dev        # http://localhost:5173
```
API base URL: `VITE_API_URL` (default `http://localhost:8080`).
Other scripts: `npm run build`, `npm run lint`, `npm run preview`.

---

## Authentication & Authorization

- `POST /auth/login` returns a JWT. Frontend stores it in `localStorage` (`hms_token`, `hms_user`) and sends `Authorization: Bearer <token>` via an Axios interceptor.
- `AuthContext` checks token expiry on load and periodically, and logs out when expired.
- Passwords hashed with BCrypt. Roles: `ADMIN`, `WARDEN`, `STUDENT`.

| Path pattern | Access |
|---|---|
| `/auth/**`, `/api/announcements/**` | Public |
| `/api/admin/**` | ADMIN |
| `/api/warden/**` | ADMIN, WARDEN |
| `/api/student/**` | ADMIN, WARDEN, STUDENT |

---

## Database Model

Tables: `users`, `admin`, `warden`, `student`, `rooms`, `beds`, `complaint`, `announcements`, `fee_structures`, `student_fee_record`, `fee_payment_transaction`.

Key relations:
- `admin`, `warden`, `student` each one-to-one with `users` (login account).
- `rooms` 1—N `beds` (cascade, orphan removal); `bed` 1—1 `student`.
- `student` N—1 room/bed/warden-related references; `warden` N—1 assigned block/room scope.
- `complaint` N—1 student, N—1 warden (assignee).
- `student_fee_record` N—1 student / fee structure; `fee_payment_transaction` N—1 student / fee record.
- `announcements`: title, message, audience, priority, status, publish/expiry dates, createdBy.

---

## REST API Summary

**Auth** — `POST /auth/login`

**Admin** (`/api/admin`)
- Admins: CRUD, `/me`, `/profile`, `/change-password`
- Dashboard: `/dashboard/stats | recent-activity | alerts | charts`
- Students: `/students` CRUD, `/{id}/profile`, `PATCH /{id}/status`, `POST /{id}/assign-room`
- Wardens: `/wardens` CRUD
- Rooms: `/rooms` (create, list, get, update), `/rooms/blocks`
- Fee structures: `/fee-structures` CRUD, by block / room type, `/exists`, `/public`
- Fees: `/fees`, `/fees/student/{id}`, `/fees/payments`, `PUT /fees/payments/{id}/verify | reject | refund`
- Complaints: `/complaints`, `/{id}`, `PUT /{id}/assign`, `PUT /{id}/resolve`

**Warden** (`/api/warden`)
- `/profile`, `/change-password`, `/sessions`, `/logout-all`
- `/dashboard/stats`, `/alerts`, `/activities`
- `/complaints`, `/complaints/pending`, `PUT /complaints/{id}/status`
- `/rooms` (list, `/{id}`, `POST /{id}/assign`)
- `/students` (list, `/{id}`, `/{id}/profile`, update, `PATCH /{id}/status`)

**Student** (`/api/student`)
- `/profile`, `/change-password`, `/logout-all`, `/roommates`
- `/fee-structure`, `/my-fee`, `/fees`, `POST /fees/pay`, `POST /fees/request`, `/fees/payments[/{id}]`, `/payment-history`
- `/complaints` (list, get, create, delete)

**Announcements** (`/api/announcements`) — `/all`, `/active`, `/audience/{audience}`, `/search`, `/stats`, CRUD, `POST /warden`

---

## Frontend Modules

- **Public:** Home, Facilities, Gallery, Contact/Inquiry, Login.
- **Admin:** Dashboard (stats, charts, alerts, activity), Students, Wardens (incl. block assignment), Rooms/Beds, Fees (structure, invoices, payments, records), Complaints (assign/respond), Announcements, Profile.
- **Warden:** Dashboard, Rooms/Beds, Students, Complaints, Announcements, Profile.
- **Student:** Dashboard, Room & roommates, Fees (pay, history, receipt PDF, certificate request), Complaints, Announcements, Profile.
- Route guards via `ProtectedRoute`; routes split per role in `src/routes/`.

---

## Known Gaps / Notes

- Some pages still use static data in `frontend/src/data/` (attendance, mess, expenses, certificates, employees, reports, leave are placeholders/"Coming Soon").
- DB password and JWT secret are in `application.properties` — move to environment variables before deploying.
- Security/SQL debug logging and `show-sql` are enabled; disable in production.
- `hostel-management-system/temp_announcements.sql` is a scratch file.
- Backend tests are minimal (context-load test only).
