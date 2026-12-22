# Prompt 07 — Milestone 2 Backend: Request Creation, Form Options, Path Preview, My Requests & Withdraw

> **Type:** Build (Backend) | **Milestone:** M2.2 | **FRs:** `FR-11`–`FR-14`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Dependencies from Prompts 01, 02, 05 & 06
- **Module system:** ESM (`"type": "module"`, `import`/`export` with `.js` extensions); plain JS validators (NO `zod`).
- Models: `User`, `Workflow`, `Category`, `Holiday`, `Counter`, `Request`, `AuditEntry`, `Notification`
- Services: `workflowService.evaluateWorkflowSteps`, `auditService.recordAudit`, `notificationService.createNotifications`
- Middleware: `authenticate`, `authorize`, `validate`
- Utilities: `AppError`, `asyncHandler`, `parsePagination`, `buildPaginatedResponse`

---

## Exact Confirmed Business Rules
- **Who can raise & list own requests:** `EMPLOYEE`, `MANAGER`, `HR`. **`ADMIN` gets `403`.**
- **Working days helper (`server/src/utils/dateUtils.js`):**
  - Parses `'YYYY-MM-DD'` strictly in UTC date-only format (no timezone off-by-one bugs!).
  - Counts days inclusive skipping **Saturday, Sunday**, and any date in the **`holidays`** DB collection.
  - Rejects `LEAVE` / `WFH` if `endDate < startDate`, if `startDate < today`, or if computed **`days === 0`** (weekend/holiday-only).
- **Blocked dates / Overlap check:**
  - Existing requests for the same `requesterId` with `type` in `['LEAVE', 'WFH']` and `status` in `['PENDING', 'SENT_BACK', 'APPROVED']` block dates.
  - Two ranges `[s1, e1]` and `[s2, e2]` overlap iff `s1 <= e2 && s2 <= e1`.
  - Overlapping `LEAVE`/`WFH` returns `400` with clear message (`fieldErrors: { startDate: 'Dates overlap an existing request (#2041)' }`).
- **Leave balance check:**
  - `available = user.leaveTotal - user.leaveUsed - user.leavePending`.
  - If `type === 'LEAVE'` and `days > available` → `400` (`fieldErrors: { startDate: 'Insufficient leave balance' }`).
  - When `LEAVE` is raised (standalone MongoDB — **NO transactions**): conditionally reserve pending leave atomically with `User.findOneAndUpdate({ _id: requesterId, $expr: { $gte: [{ $subtract: ['$leaveTotal', { $add: ['$leaveUsed', '$leavePending'] }] }, days] } }, { $inc: { leavePending: days } }, { new: true })` **before** inserting the request (if null → `400` insufficient balance; if `Request.create` fails, immediately compensate with `$inc: { leavePending: -days }`). Do NOT touch `leaveUsed` until final approval!
- **Expense validation:**
  - `category` required (must exist in DB `categories` for `EXPENSE`).
  - `amount` required, numeric, `> 0`.
  - `expenseDate` required, `'YYYY-MM-DD'`, **cannot be in the future** (`expenseDate <= today`).
- **Reason / Description limit (`Q4-B`):** required, trimmed, max **`250`** chars.
- **Missing workflow:** if no workflow exists for `type` → `400` `{ message: 'Approval workflow not set up, contact your Admin' }`.
- **Routing / Approver resolution (`HR` self-request rule included!):**
  - If requester role is `EMPLOYEE` or `MANAGER`:
    - Must have `requester.managerId` set! Otherwise → `400` `{ message: 'No reporting manager assigned. Requests need a manager to route to.', code: 'NO_MANAGER' }`.
    - Step 1 `REPORTING_MANAGER` assigns `approverId = requester.managerId`, `approverRole = null`.
    - Any `HR_ROLE` step assigns `approverId = null`, `approverRole = 'HR'`.
  - If requester role is **`HR`**:
    - **No reporting manager needed!** Check that at least one **other** `HR` user exists (`_id !== requester.id`). If none → `400` `{ message: 'No other HR user available to approve your request' }`.
    - Force Step 1 (and any step) to `approverRole = 'HR'`, `approverId = null` (so any *other* HR user can approve — nobody can ever approve their own request!).
- **Atomic running request number:**
  - `Counter.findOneAndUpdate({ name: 'requestNumber' }, { $inc: { value: 1 } }, { new: true, upsert: true })` → e.g. `2041`.
- **Withdraw (`POST /requests/{id}/withdraw`):**
  - Only owner (`requesterId === req.user.id`).
  - Allowed only when `status` is `'PENDING'` or `'SENT_BACK'` (otherwise `409`).
  - Atomically claim with `Request.findOneAndUpdate({ _id: id, requesterId, status: { $in: ['PENDING', 'SENT_BACK'] } }, { $set: { status: 'WITHDRAWN', dueAt: null }, $inc: { version: 1 } }, { new: true })` (if null → `409`); if `type === 'LEAVE'`, decrement `user.leavePending` by `days` (`$inc: { leavePending: -days }`). Record `WITHDRAWN` audit entry.

---

## Exact API Contracts (Base `/api/v1`)
| Method & Path | Access | Response |
|---|---|---|
| `GET /requests/form-options` | `EMPLOYEE`, `MANAGER`, `HR` | `{ leaveCategories: string[], expenseCategories: string[], holidays: { date, name }[], blockedRanges: { number, type, startDate, endDate, status }[] }` |
| `POST /requests/preview` | `EMPLOYEE`, `MANAGER`, `HR` | Body: `{ type, startDate?, endDate?, amount? }` → `{ workingDays, steps: { order, label, approverName, approverRole, timeoutMinutes, conditionApplied }[], hasManager, canSubmit, balanceAfter? }` |
| `POST /requests` | `EMPLOYEE`, `MANAGER`, `HR` | `201 { request: RequestDTO }` |
| `GET /requests` | `EMPLOYEE`, `MANAGER`, `HR` | `200 PaginatedResponse<RequestDTO>` (filters: `search` [number or reason], `status`, `type`, `from`, `to`; sorts: `createdAt`, `updatedAt`, `status`, `number`, `startDate`) |
| `POST /requests/{id}/withdraw` | Owner | `200 { request: RequestDTO }` |

*(NOTE: Register static routes `/form-options`, `/preview` **BEFORE** `/:id` in Express router!)*

---

## Exact Files to Create or Modify
1. `server/src/utils/dateUtils.js` (`getTodayStr`, `isValidDateStr`, `calculateWorkingDays`, `rangesOverlap`)
2. `server/src/validators/requestValidators.js`
3. `server/src/services/requestCreationService.js` (`getFormOptions`, `previewRequestPath`, `createRequest`, `listMyRequests`, `withdrawRequest`, `resolveRequestSteps`)
4. `server/src/controllers/requestController.js`
5. `server/src/routes/requestRoutes.js` (Swagger `@openapi` JSDoc)
6. Update `server/src/utils/mappers.js` (`toRequestDto`) & `server/src/app.js` (mount `/requests`)
7. Tests: `server/tests/dateUtils.test.js`, `server/tests/requestsCreate.test.js` (cover: weekend+Dec 25 holiday excluded, 0 working days rejected, overlapping Leave/WFH rejected, insufficient balance rejected, pending balance held & released on withdraw, expense future date rejected, reason `>250` rejected, HR self-request routes to other HR / fails if solo HR, no-manager Employee rejected with `NO_MANAGER`, Admin `403`, preview returns conditional HR step only when `days > 3` or `amount > 5000`, running `#2041` increments).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
