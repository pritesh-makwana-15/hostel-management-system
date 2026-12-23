# Project Analysis

## Stack
- Backend: Spring Boot 3.2.5 (Java), Spring Security + JWT (jjwt), Spring Data JPA, Lombok, Maven. Package `com.hms.hms`. Port 8080.
- Frontend: React 19 + Vite 7 (`frontend/`), Axios with JWT interceptor, port 5173.
- Database: **MySQL** `hostel_management_db`, `ddl-auto=update`. (Your planned framework mentions PostgreSQL; this project uses MySQL, so DB queries are plain SELECTs with `%(param)s` placeholders. Swap the driver/connection only.)
- Auth: `POST /auth/login` -> JWT (24h). Roles `ADMIN`, `WARDEN`, `STUDENT`. BCrypt passwords. Admin seeded by `DataInitializer`.
- No Swagger/OpenAPI present.

## Modules (12)
| ID | Module | Controllers | Entities |
|---|---|---|---|
| MOD-01 | Authentication | AuthController | User |
| MOD-02 | Admin Management | AdminController | Admin, User |
| MOD-03 | Admin Dashboard | AdminDashboardController | Student, Room, Bed, Complaint, StudentFeeRecord |
| MOD-04 | Student Management | StudentController, WardenStudentController | Student, User, Room, Bed |
| MOD-05 | Warden Management | WardenController, WardenProfileController | Warden, User |
| MOD-06 | Room & Bed | RoomController, WardenRoomController | Room, Bed |
| MOD-07 | Fee Structure | FeeStructureController | FeeStructure |
| MOD-08 | Fees & Payments | StudentFeeController, AdminController | StudentFeeRecord, FeePaymentTransaction |
| MOD-09 | Complaints | StudentProfileController, AdminController, WardenProfileController | Complaint |
| MOD-10 | Announcements | AnnouncementController | Announcement |
| MOD-11 | Student Profile | StudentProfileController, StudentApiController | Student, User |
| MOD-12 | Warden Dashboard | WardenProfileController | Complaint, Student, Room |

Not present in code (so **not** tested): visitor management, attendance, mess, expenses, certificates, leave, reports, notifications, role/permission management. Some frontend pages for these exist but have no backend.

## Database tables
`users`, `admin`, `warden`, `student`, `rooms`, `beds`, `complaint`, `announcements`, `fee_structures` (unique block+room_type), `student_fee_record` (unique per student+cycle), `fee_payment_transaction` (unique payment_id, transaction_id). Column names in DB_Queries are derived from entity annotations/conventions; verify FK column names (e.g. `user_id`, `fee_record_id`, `assigned_warden_id`) against the live schema before first run.

## Key business rules found in code
- Email must be unique across users ("Email already registered").
- Room: unique roomNumber; hostelBlock/roomType required; cannot reduce beds below occupied; assign fails when bed unavailable / room full / bed not found.
- Fee payment: amount > 0, <= balance; transactionId required and unique; no payment if cycle PAID; blocked when pending payments already cover remaining balance. Payment states PENDING -> VERIFIED / REJECTED; VERIFIED -> REFUNDED. Fee record status PENDING/PARTIAL/PAID.
- Complaint: title, category, description required; status Open -> In Progress (assign) -> Resolved; warden can update only complaints assigned to them.
- Exception mapping: RuntimeException -> 400, DataIntegrityViolation / FeeStructureConflict -> 409, other Exception -> 500.

## Risks observed (to verify during execution)
1. `GlobalExceptionHandler` catches `Exception`; `AccessDeniedException` from `@PreAuthorize` may become **500** instead of 403.
2. No `AuthenticationEntryPoint` -> missing/invalid JWT likely returns 403, not 401.
3. Most request DTOs (`RegisterRequest`, `RoomRequestDTO`, `FeeStructureDTO`, `PasswordChangeRequest`) have no Bean Validation; negative/empty values may be accepted.
4. Login with missing email/password may throw (500).
5. `GET /api/admin/fee-structures/health|public` sit under `/api/admin/**` so they require ADMIN despite the names.
6. Student/warden update endpoints use `Map` bodies with unchecked casts and `LocalDate.parse` (500 on bad input).
7. Default admin credentials are seeded in code and the DB password/JWT secret are in source config.
