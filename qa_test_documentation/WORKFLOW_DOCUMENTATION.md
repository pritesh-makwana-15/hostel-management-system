# Workflow Documentation

Defined in sheets `Workflow_Cases` and `Workflow_Steps` (14 workflows, 83 steps). Run in order where dependencies exist.

| ID | Name | Roles | Depends on | Key checks |
|---|---|---|---|---|
| WF-001 | Admin creates room | ADMIN | - | Room listed; beds = totalBeds; duplicate rejected |
| WF-002 | Warden creation and login | ADMIN, WARDEN | - | Warden can log in; denied on admin API |
| WF-003 | Student onboarding + room allocation | ADMIN, STUDENT | - | Student/user rows; bed assigned; occupancy 1/3; student profile shows room |
| WF-004 | Warden assigns bed | WARDEN | WF-002, WF-003 | Bed B2 occupied |
| WF-005 | Fee structure -> payment -> verify | ADMIN, STUDENT | WF-003 | PENDING doesn't change balance; VERIFIED reduces balance; history |
| WF-006 | Payment rejection | STUDENT, ADMIN | WF-005 | REJECTED; later verify fails; fee unchanged |
| WF-007 | Payment refund | ADMIN | WF-005 | REFUNDED; paid amount reduced; second refund fails |
| WF-008 | Complaint lifecycle | STUDENT, ADMIN, WARDEN | WF-002, WF-003 | Open -> In Progress -> Resolved visible to student |
| WF-009 | Complaint access control | WARDEN, STUDENT | WF-008 | Unassigned warden blocked; student blocked from admin API |
| WF-010 | Announcement lifecycle | ADMIN, public | - | Public active/audience listing; update; delete -> 404 |
| WF-011 | Role-based permissions | ADMIN, WARDEN, STUDENT | WF-003, WF-005 | Denied actions leave DB unchanged |
| WF-012 | Student delete frees allocation | ADMIN | WF-003 | Bed freed / FK behaviour documented |
| WF-013 | Password change + re-login | STUDENT | WF-003 | Old password 401, new works |
| WF-014 | Dashboard reflects new data | ADMIN | - | Student count +1; equals DB aggregate |

## Variable flow
Tokens: each `Login as <ROLE>` step extracts `token_<role> <- $.data.token`.
Ids: `room_id`, `student_id`, `warden_id`, `fee_structure_id`, `payment_id`, `complaint_code`, `complaint_id`, `announcement_id`, `room_ref`, `balance`, `stats_before`.
Variables persist across the entire run, so dependent workflows can reuse them if executed in the same session; otherwise run the dependency first.

## Notes
- WF-008 step 4 resolves the numeric complaint id from the admin list using the code returned to the student (student API exposes the code as `id`).
- WF-003 step 8 and WF-012 document behaviour where the code does not clearly define the rule (double allocation, delete with bed); decide the expected rule and tighten.
- Spreadsheet has no workflow for features absent in the backend (attendance, mess, visitors, leave, reports).
