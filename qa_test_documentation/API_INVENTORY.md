# API Inventory

Source: controller classes in `hostel-management-system/src/main/java/com/hms/hms/controller`. Total: **100** endpoint+method pairs. Base URL `http://localhost:8080`. Auth: `Authorization: Bearer <JWT>` (except `/auth/**`, `/api/announcements/active|audience`).

SecurityConfig: `/api/admin/**` ADMIN; `/api/warden/**` ADMIN or WARDEN; `/api/student/**` any role; method-level `@PreAuthorize` further restricts (e.g. student/warden profile endpoints are STUDENT/WARDEN only). Responses use `ApiResponse{status,message,data}`.

| Module | Sub-module | Method | Endpoint | Roles | Purpose |
|---|---|---|---|---|---|
| MOD-01 | Login | POST | `/auth/login` | Public | Login returns JWT, role, name, email |
| MOD-02 | Admin CRUD | GET | `/api/admin` | ADMIN | List admins |
| MOD-02 | Admin CRUD | POST | `/api/admin` | ADMIN | Create admin |
| MOD-02 | Admin CRUD | GET | `/api/admin/{id}` | ADMIN | Get admin by id |
| MOD-02 | Admin CRUD | PUT | `/api/admin/{id}` | ADMIN | Update admin |
| MOD-02 | Admin CRUD | DELETE | `/api/admin/{id}` | ADMIN | Delete admin |
| MOD-02 | Admin Profile | GET | `/api/admin/me` | ADMIN | Current admin (AdminMeDTO) |
| MOD-02 | Admin Profile | GET | `/api/admin/profile` | ADMIN | Current admin profile |
| MOD-02 | Admin Profile | PUT | `/api/admin/profile` | ADMIN | Update own profile |
| MOD-02 | Admin Profile | POST | `/api/admin/change-password` | ADMIN | Change own password |
| MOD-03 | Dashboard | GET | `/api/admin/dashboard/stats` | ADMIN | Dashboard statistics |
| MOD-03 | Dashboard | GET | `/api/admin/dashboard/recent-activity` | ADMIN | Recent activity |
| MOD-03 | Dashboard | GET | `/api/admin/dashboard/alerts` | ADMIN | Alerts |
| MOD-03 | Dashboard | GET | `/api/admin/dashboard/charts` | ADMIN | Chart data |
| MOD-04 | Admin-Students | POST | `/api/admin/students` | ADMIN | Create student (creates User with role STUDENT) |
| MOD-04 | Admin-Students | GET | `/api/admin/students?page=0&size=10` | ADMIN,WARDEN | Paged student list |
| MOD-04 | Admin-Students | GET | `/api/admin/students/{id}` | ADMIN,WARDEN | Student by id |
| MOD-04 | Admin-Students | GET | `/api/admin/students/{id}/profile` | ADMIN,WARDEN | Student profile incl. fees/complaint counts |
| MOD-04 | Admin-Students | PUT | `/api/admin/students/{id}` | ADMIN | Update student |
| MOD-04 | Admin-Students | PATCH | `/api/admin/students/{id}/status` | ADMIN | Update student status |
| MOD-04 | Admin-Students | POST | `/api/admin/students/{id}/assign-room` | ADMIN | Assign room/bed |
| MOD-04 | Admin-Students | DELETE | `/api/admin/students/{id}` | ADMIN | Delete student |
| MOD-04 | Warden-Students | GET | `/api/warden/students?page=0&size=10` | WARDEN | Warden paged student list |
| MOD-04 | Warden-Students | GET | `/api/warden/students/{id}` | WARDEN | Warden student by id |
| MOD-04 | Warden-Students | GET | `/api/warden/students/{id}/profile` | WARDEN | Warden student profile |
| MOD-04 | Warden-Students | PUT | `/api/warden/students/{id}` | WARDEN | Warden update student |
| MOD-04 | Warden-Students | PATCH | `/api/warden/students/{id}/status` | WARDEN | Warden update student status |
| MOD-05 | Admin-Wardens | POST | `/api/admin/wardens` | ADMIN | Create warden |
| MOD-05 | Admin-Wardens | GET | `/api/admin/wardens` | ADMIN | List wardens |
| MOD-05 | Admin-Wardens | GET | `/api/admin/wardens/{id}` | ADMIN | Warden by id |
| MOD-05 | Admin-Wardens | PUT | `/api/admin/wardens/{id}` | ADMIN | Update warden |
| MOD-05 | Admin-Wardens | DELETE | `/api/admin/wardens/{id}` | ADMIN | Delete warden |
| MOD-05 | Warden Profile | GET | `/api/warden/profile` | WARDEN | Own warden profile |
| MOD-05 | Warden Profile | PUT | `/api/warden/profile` | WARDEN | Update own profile |
| MOD-05 | Warden Profile | POST | `/api/warden/change-password` | WARDEN | Change password |
| MOD-05 | Warden Profile | GET | `/api/warden/sessions` | WARDEN | Active sessions |
| MOD-05 | Warden Profile | POST | `/api/warden/logout-all` | WARDEN | Logout all devices |
| MOD-06 | Admin-Rooms | POST | `/api/admin/rooms` | ADMIN | Add room with beds |
| MOD-06 | Admin-Rooms | GET | `/api/admin/rooms` | ADMIN | List rooms |
| MOD-06 | Admin-Rooms | GET | `/api/admin/rooms/{id}` | ADMIN | Room by id |
| MOD-06 | Admin-Rooms | PUT | `/api/admin/rooms/{id}` | ADMIN | Update room |
| MOD-06 | Admin-Rooms | GET | `/api/admin/rooms/blocks` | ADMIN | Unique blocks |
| MOD-06 | Admin-Rooms | GET | `/api/admin/rooms/test` | ADMIN | Test endpoint |
| MOD-06 | Warden-Rooms | GET | `/api/warden/rooms` | WARDEN | Warden room list |
| MOD-06 | Warden-Rooms | GET | `/api/warden/rooms/{id}` | WARDEN | Warden room by id (String id e.g. R001) |
| MOD-06 | Warden-Rooms | POST | `/api/warden/rooms/{id}/assign` | WARDEN | Assign student to bed |
| MOD-07 | Fee Structure | GET | `/api/admin/fee-structures/health` | ADMIN | Health (plain text; under /api/admin/** so ADMIN) |
| MOD-07 | Fee Structure | GET | `/api/admin/fee-structures/public` | ADMIN | Public test (plain text; still ADMIN via SecurityConfig) |
| MOD-07 | Fee Structure | POST | `/api/admin/fee-structures` | ADMIN | Create fee structure |
| MOD-07 | Fee Structure | GET | `/api/admin/fee-structures` | ADMIN | List |
| MOD-07 | Fee Structure | GET | `/api/admin/fee-structures/{id}` | ADMIN | By id |
| MOD-07 | Fee Structure | PUT | `/api/admin/fee-structures/{id}` | ADMIN | Update |
| MOD-07 | Fee Structure | DELETE | `/api/admin/fee-structures/{id}` | ADMIN | Delete |
| MOD-07 | Fee Structure | GET | `/api/admin/fee-structures/block/QA%20Block` | ADMIN | By hostel block |
| MOD-07 | Fee Structure | GET | `/api/admin/fee-structures/room-type/AC` | ADMIN | By room type |
| MOD-07 | Fee Structure | GET | `/api/admin/fee-structures/exists?hostelBlock=QA Block&roomType=AC` | ADMIN | Exists check |
| MOD-08 | Student Fees | GET | `/api/student/fee-structure` | STUDENT | Fee structures for student |
| MOD-08 | Student Fees | GET | `/api/student/my-fee` | STUDENT | My fee details |
| MOD-08 | Student Fees | GET | `/api/student/fees?academicCycle=2026-27` | STUDENT | My fee summary |
| MOD-08 | Student Fees | POST | `/api/student/fees/pay` | STUDENT | Submit payment (status PENDING) |
| MOD-08 | Student Fees | POST | `/api/student/fees/request` | STUDENT | Submit payment request |
| MOD-08 | Student Fees | GET | `/api/student/fees/payments` | STUDENT | My payments |
| MOD-08 | Student Fees | GET | `/api/student/fees/payments/{id}` | STUDENT | My payment by paymentId |
| MOD-08 | Admin Fees | GET | `/api/admin/fees` | ADMIN | All fee records |
| MOD-08 | Admin Fees | GET | `/api/admin/fees/student/{id}` | ADMIN | Fee records of student |
| MOD-08 | Admin Fees | GET | `/api/admin/fees/student/{id}/payments` | ADMIN | Payments of student |
| MOD-08 | Admin Fees | GET | `/api/admin/fees/payments` | ADMIN | All payments |
| MOD-08 | Admin Fees | PUT | `/api/admin/fees/payments/{id}/verify` | ADMIN | Verify payment |
| MOD-08 | Admin Fees | PUT | `/api/admin/fees/payments/{id}/reject` | ADMIN | Reject payment |
| MOD-08 | Admin Fees | PUT | `/api/admin/fees/payments/{id}/refund` | ADMIN | Refund payment |
| MOD-09 | Student Complaints | GET | `/api/student/complaints` | STUDENT | My complaints |
| MOD-09 | Student Complaints | GET | `/api/student/complaints/{id}` | STUDENT | Complaint by id |
| MOD-09 | Student Complaints | POST | `/api/student/complaints` | STUDENT | Create complaint (status Open) |
| MOD-09 | Student Complaints | DELETE | `/api/student/complaints/{id}` | STUDENT | Delete complaint |
| MOD-09 | Admin Complaints | GET | `/api/admin/complaints` | ADMIN | All complaints |
| MOD-09 | Admin Complaints | GET | `/api/admin/complaints/{id}` | ADMIN | Complaint by id |
| MOD-09 | Admin Complaints | PUT | `/api/admin/complaints/{id}/assign` | ADMIN | Assign to warden (status In Progress) |
| MOD-09 | Admin Complaints | PUT | `/api/admin/complaints/{id}/resolve` | ADMIN | Resolve |
| MOD-09 | Warden Complaints | GET | `/api/warden/complaints` | WARDEN | Warden complaints |
| MOD-09 | Warden Complaints | GET | `/api/warden/complaints/pending` | WARDEN | Pending complaints |
| MOD-09 | Warden Complaints | PUT | `/api/warden/complaints/{id}/status` | WARDEN | Warden update status |
| MOD-10 | Announcements | GET | `/api/announcements/all` | ADMIN | All announcements |
| MOD-10 | Announcements | POST | `/api/announcements` | ADMIN | Create announcement |
| MOD-10 | Announcements | POST | `/api/announcements/warden` | ADMIN,WARDEN | Create as warden/admin |
| MOD-10 | Announcements | GET | `/api/announcements/{id}` | ADMIN | By id |
| MOD-10 | Announcements | PUT | `/api/announcements/{id}` | ADMIN | Update |
| MOD-10 | Announcements | DELETE | `/api/announcements/{id}` | ADMIN | Delete |
| MOD-10 | Announcements | GET | `/api/announcements/active` | Public | Active (permitAll) |
| MOD-10 | Announcements | GET | `/api/announcements/audience/STUDENTS` | Public | By audience (permitAll) |
| MOD-10 | Announcements | GET | `/api/announcements/search?keyword=QA&page=0&size=10` | ADMIN | Search paged |
| MOD-10 | Announcements | GET | `/api/announcements/stats` | ADMIN | Stats |
| MOD-11 | Student Profile | GET | `/api/student/profile` | STUDENT | Own profile |
| MOD-11 | Student Profile | PUT | `/api/student/profile` | STUDENT | Update own profile (map keys) |
| MOD-11 | Student Profile | POST | `/api/student/change-password` | STUDENT | Change password |
| MOD-11 | Student Profile | GET | `/api/student/payment-history` | STUDENT | Payment history (profile DTO) |
| MOD-11 | Student Profile | POST | `/api/student/logout-all` | STUDENT | Logout all |
| MOD-11 | Student Profile | GET | `/api/student/roommates?room=QA-101` | STUDENT | Roommates |
| MOD-12 | Warden Dashboard | GET | `/api/warden/dashboard/stats` | WARDEN | Warden stats |
| MOD-12 | Warden Dashboard | GET | `/api/warden/alerts` | WARDEN | Warden alerts |
| MOD-12 | Warden Dashboard | GET | `/api/warden/activities` | WARDEN | Warden activities |
