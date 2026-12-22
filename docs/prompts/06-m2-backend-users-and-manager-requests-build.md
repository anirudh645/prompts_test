# Prompt 06 — Milestone 2 Backend: Users, Reporting Lines, Leave Balance & Manager-Change Requests

> **Type:** Build (Backend) | **Milestone:** M2.3 | **FRs:** `FR-08`–`FR-10`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Dependencies from Prompts 01, 02 & 05
- **Module system:** ESM (`"type": "module"`, `import`/`export` with `.js` extensions); plain JS validators (NO `zod`).
- Models: `User`, `ManagerRequest`, `Request`, `AuditEntry`, `Notification`
- Middleware: `authenticate`, `authorize`, `validate`
- Services: `auditService.recordAudit`, `notificationService.createNotifications`
- Utilities: `AppError`, `asyncHandler`, `parsePagination`, `buildPaginatedResponse`, `toUserDto`

---

## Exact Business Rules & Edge Cases
1. **`GET /users`:**
   - Accessible by `ADMIN`, `HR`; also accessible by `EMPLOYEE` and `MANAGER` **only with `?picker=managers` or `?picker=delegates`** (`picker=managers` returns `{ id, fullName, email, role }` for `MANAGER` and `HR` users; **`picker=delegates`** returns **same-role peers only** — other `MANAGER` users for a `MANAGER` caller, other `HR` users for an `HR` caller, excluding self; never exposes other users' balances!).
   - Query params: `page`, `size`, `sort`, `search` (matches `fullName` or `email` case-insensitively), `role`, `noManager` (`true` filters `managerId: null`), `picker` (`'managers' | 'delegates' | 'all'`).
   - For Admin user list, also attach `hasPendingManagerRequest: boolean` and `managerName: string | null`.
2. **`PUT /users/{id}` (`ADMIN` ONLY — returns `403` for all other roles):**
   - Body: `{ role?, managerId?: string | null, leaveTotal?: number }`
   - **No self-reporting:** `managerId === id` → `400` (`fieldErrors: { managerId: 'A user cannot report to themselves' }`).
   - **Valid manager role:** if `managerId` is non-null, target user must exist and hold role `'MANAGER'` or `'HR'` (`400` otherwise).
   - **Loop detection (catches direct AND multi-hop loops):** walk upward from `managerId` via `managerId` chain (using a `Set` of visited IDs); if `id` is encountered → `400` (`fieldErrors: { managerId: 'Choosing this manager would create a reporting loop' }`).
   - **Leave balance rule:** `leaveTotal` cannot be set below `user.leaveUsed` → `400` (`fieldErrors: { leaveTotal: 'Leave balance cannot be less than days already used' }`).
   - **Existing requests rule:** changing `managerId` affects **only new or resubmitted** requests; in-progress `PENDING` requests stay with their current approver!
   - **Audit:** record `USER_UPDATED` (`category: 'SYSTEM'`) capturing actor & field diffs.
3. **`GET /leave-balance` (Authenticated):**
   - Returns `{ leaveTotal, leaveUsed, leavePending, leaveAvailable: Math.max(0, leaveTotal - leaveUsed - leavePending) }`.
4. **`POST /manager-change-requests` (`EMPLOYEE`):**
   - Body: `{ requestedManagerId: string, reason: string }` (`reason` **required**, trimmed, 1–`250` chars).
   - `requestedManagerId` must exist, hold role `MANAGER` or `HR`, and not be the caller or create a reporting loop.
   - Only **1 pending request at a time** (catch Mongoose duplicate key `11000` on partial unique index → `409` `{ message: 'You already have a pending manager-change request' }`).
   - Notify all `ADMIN` users (`MANAGER_REQUEST`).
5. **`GET /manager-change-requests`:**
   - `EMPLOYEE`: returns **only own** requests.
   - `ADMIN`: returns **all** requests (filterable by `status`: `PENDING | DECIDED | APPROVED | REJECTED`, paginated).
   - Other roles (`MANAGER`, `HR`): `403`.
6. **`POST /manager-change-requests/{id}/decision` (`ADMIN` only):**
   - Body: `{ decision: 'APPROVE' | 'REJECT', comment?: string }`
   - If `decision === 'REJECT'`, **`comment` is required** (max `300` chars) → `400` `fieldErrors: { comment: 'A comment is required' }`.
   - Must be currently `PENDING` (otherwise `409`).
   - **On `APPROVE` (standalone MongoDB — conditional atomic update, NO transactions):**
     - Re-run loop check; atomically claim the pending request via `ManagerRequest.findOneAndUpdate({ _id: id, status: 'PENDING' }, { $set: { status: 'APPROVED', decidedBy, decidedAt, comment } }, { new: true })` (if null → `409`); update employee's `managerId` to `requestedManagerId` (rolling back status to `PENDING` if user update fails).
     - Existing `PENDING` requests stay with their current approver (do NOT reassign them).
   - **On `REJECT`:** set `status: 'REJECTED'`, `decidedBy`, `decidedAt`, `comment`.
   - **Audit:** record `MANAGER_REQUEST_DECIDED`.
   - **Notifications (BOTH employee AND requested manager notified either way!):**
     - Employee: decision outcome + comment (if any).
     - Requested manager: informed of approval/rejection.

---

## Exact Files to Create or Modify
1. `server/src/validators/userValidators.js`
2. `server/src/services/userService.js` (`listUsers`, `updateUser`, `getLeaveBalance`, `wouldCreateLoop`)
3. `server/src/services/managerRequestService.js` (`createManagerRequest`, `listManagerRequests`, `decideManagerRequest`)
4. `server/src/controllers/userController.js`
5. `server/src/controllers/managerRequestController.js`
6. `server/src/routes/userRoutes.js` (Swagger `@openapi` JSDoc)
7. `server/src/routes/managerRequestRoutes.js` (Swagger `@openapi` JSDoc)
8. `server/src/routes/leaveBalanceRoutes.js` (mount `GET /leave-balance` under `/api/v1`)
9. Update `server/src/utils/mappers.js` (`toManagerRequestDto`) & `server/src/app.js`
10. Tests: `server/tests/users.test.js`, `server/tests/managerRequests.test.js` (cover: non-Admin `PUT /users/:id` → `403`, self-report → `400`, 3-node loop `A→B→C→A` → `400`, `leaveTotal < leaveUsed` → `400`, picker mode hides balances, second pending manager request → `409`, reject without comment → `400`, approve updates managerId & notifies both + records audit).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
