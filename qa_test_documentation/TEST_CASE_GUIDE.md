# Test Case Guide

Workbook: `hostel_management_test_cases.xlsx`

## Sheets
| Sheet | Use |
|---|---|
| Project_Overview | Stack and totals |
| README | Maintenance rules |
| Module_Inventory | 12 modules, controllers, services, entities, roles |
| Test_Cases | Single-API tests (positive, negative, boundary, security, validation, database, regression) |
| Workflow_Cases / Workflow_Steps | Multi-step business flows |
| DB_Queries | Read-only SELECT templates (Q-001..Q-015) |
| Environments | LOCAL (localhost:8080) + QA/STAGING placeholders |
| Test_Data | Dummy users, payloads, boundary values, enums |
| Coverage_Matrix | Endpoint -> test IDs -> workflows -> gaps |

## Conventions
- IDs: `TC-0001...`, `WF-001...`, `Q-001...`. Never reuse or renumber.
- `{{var}}` placeholders are runtime values: `{{token_admin}}`, `{{token_warden}}`, `{{token_student}}`, `{{admin_password}}`, `{{ts}}` (timestamp for unique transaction ids), and workflow variables (`{{room_id}}`, `{{student_id}}`, `{{payment_id}}`...).
- `Request_Body` is valid JSON (the only exception is the deliberate malformed-JSON case).
- `Expected_Status_Code` like `400 or 404` = either accepted; the code does not fix one value. Record actual and raise a defect if behaviour is wrong.
- Workflow `Variable_Name` format: `name <- JSONPath`, e.g. `room_id <- $.data.id`. A step with `Extract_Variable=Yes` stores it for later steps.
- `Stop_On_Failure=Y` aborts the workflow on a failed step.
- `Execution_Enabled` Y/N controls execution.

## Manual execution
1. Start MySQL + backend (`./mvnw spring-boot:run`). Obtain tokens via `POST /auth/login` for each role (admin password: from your environment; never commit it).
2. Run workflows WF-001 -> WF-005 first; they create the data (room, student, warden, fee structure) the other cases depend on.
3. For each test: set preconditions, send request, compare status/body, run `DB_Query_ID` and compare to `Expected_DB_Result`.
4. Log failures with Test_ID, request, actual response.

## Assumptions
- Missing JWT expected 403 and role-denied expected 403 (see risks in PROJECT_ANALYSIS.md); adjust if the team decides on 401.
- Test data uses `*.example.test` emails and `QA-` prefixes; clean up after runs.
- Cases whose expected result is "document actual" mark behaviours where code has no validation; decide the expected rule with the product owner.
- DB column names are inferred from entities; confirm against the real schema.
