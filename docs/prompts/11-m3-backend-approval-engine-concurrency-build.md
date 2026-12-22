# Prompt 11 — Milestone 3 Backend: Approval Engine, Inbox, Resubmit, Cancel, Transactions & Concurrency

> **Type:** Build (Backend) | **Milestone:** M3.1, M3.2, M3.4 | **FRs:** `FR-14`–`FR-20`, `FR-22`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Dependencies from Prompts 01–07
- **Module system:** ESM (`"type": "module"`, `import`/`export` with `.js` extensions); plain JS validators (NO `zod`).
- **MongoDB mode:** **Standalone MongoDB 8.x** — **NO `replicaSet=rs0`, NO `mongoose.startSession()` transactions!** Use atomic conditional `findOneAndUpdate` + optimistic `version` + compensating rollback.
- Models: `User`, `Workflow`, `Request`, `AuditEntry`, `Notification`, `Delegation`, `Holiday`, `Category`.
- Services: `workflowService.evaluateWorkflowSteps`, `requestCreationService.resolveRequestSteps`, `auditService.recordAudit`, `notificationService.createNotifications`.
- Helpers: `dateUtils.{calculateWorkingDays, rangesOverlap, getTodayStr}`, `AppError`, `asyncHandler`, `parsePagination`, `buildPaginatedResponse`.

---

## Exact Request Lifecycle Rules (Fixed & Immutable)
| Status | Who Can Act | Allowed Actions & Transition |
|---|---|---|
| `PENDING` | Current step approver (or active delegate; **never requester themselves!**) | `APPROVE` → next step (`PENDING`) or `APPROVED` if last step<br>`REJECT` (comment **required**, max `300`) → `REJECTED`<br>`SEND_BACK` (comment **required**, max `300`) → `SENT_BACK` |
| `PENDING` | Owner | `WITHDRAW` → `WITHDRAWN` (already built in Prompt 07) |
| `SENT_BACK` | Owner | `PUT /requests/{id}` edit & resubmit → `PENDING` restarting **Step 1 with latest workflow** (prior approvals cleared!)<br>`WITHDRAW` → `WITHDRAWN` |
| `APPROVED` | Owner (`LEAVE` only, **`startDate > today`**) | `CANCEL` → `CANCELLED` (**restores leave balance!**) |
| `REJECTED`, `WITHDRAWN`, `CANCELLED` | No one | Final statuses — any action returns `409` |

---

## Exact Concurrency Strategy (Standalone MongoDB — NO Transactions!)
Inside **`POST /requests/{id}/actions`** (`{ action: 'APPROVE' | 'REJECT' | 'SEND_BACK', version: number, comment?: string }`):
1. Load `request = await Request.findById(id)`. If not found → `404`.
2. **CHECK `version` FIRST (before checking who can act!)** — per Decisions PDF p. 11:
   - If `request.version !== body.version`: return **`409 Conflict`** with:
     ```json
     {
       "message": "This request was just updated by another user. Nothing has been changed.",
       "code": "CONFLICT",
       "conflict": {
         "actorName": "<last actor fullName or 'System'>",
         "actedAt": "<ISO timestamp>",
         "previousStep": "<label of step before>",
         "currentStep": "<label of current step or final status>",
         "currentStatus": "<request.status>"
       }
     }
     ```
   - *(Why version FIRST? So the slower approver gets `409 Conflict` instead of `403 Forbidden`!)*
3. Verify `request.status === 'PENDING'` (otherwise `409`).
4. **Authorize acting user:**
   - **NEVER allow self-approval:** `if (String(request.requesterId) === req.user.id)` → `403`.
   - Direct match: `request.approverId === req.user.id` OR (`request.approverRole === 'HR'` && `req.user.role === 'HR'`).
   - OR **active delegation match** (today between `startDate`..`endDate`, `removedAt === null`): delegator holds authority for the current step (set `onBehalfOfId = delegatorId`!).
   - Otherwise → `403`.
5. **Comment validation (`Q4-B`):** `REJECT` and `SEND_BACK` require non-empty `comment` (trimmed, max **`300`** chars) → `400` `fieldErrors: { comment: 'A comment is required' }`. `APPROVE` comment is optional (max `300`).
6. **Atomic single-document state claim (guarantees exactly ONE winner!):**
   - Execute `updated = await Request.findOneAndUpdate({ _id: id, status: 'PENDING', version: body.version }, { $set: updateFields, $inc: { version: 1 } }, { new: true })`.
   - If `!updated`: re-fetch latest request and return **`409 Conflict`** with the `conflict` metadata object above (NO balance changed, NO audit written!).
7. **Apply leave balance update AFTER winning the atomic lock (with compensating rollback if balance check fails):**
   - **Final `APPROVE` on `LEAVE`:**
     - Run conditional atomic update: `User.findOneAndUpdate({ _id: request.requesterId, $expr: { $gte: [{ $subtract: ['$leaveTotal', '$leaveUsed'] }, request.days] } }, { $inc: { leaveUsed: request.days, leavePending: -request.days } }, { new: true })`.
     - If null (balance dropped too low): **compensate** by restoring `request` back to its previous `PENDING` state (`version + 1`), then return `409` `{ message: 'Insufficient leave balance for final approval' }`.
     - On success: record `SYSTEM_NOTE` audit entry (`"Deducted N days from leave balance"`).
   - **`REJECT` or `SEND_BACK` on `LEAVE`:**
     - Decrement `user.leavePending` by `request.days` (`$inc: { leavePending: -request.days }`).
8. **Record audit & notifications:** append `APPROVED` / `REJECTED` / `SENT_BACK` (with `actorId`, `onBehalfOfId`, `comment`, `details`), notify requester, and if moving to next step notify next step approver(s) (`ACTION_REQUIRED`).

---

## Exact Contracts for All Endpoints
| Method & Path | Access | Notes |
|---|---|---|
| `GET /requests/inbox` | `MANAGER`, `HR` | Tabs via `?tab=waiting \| delegated \| decided` (`waiting` = directly assigned OR HR role excluding own requests; `delegated` = active delegations where caller is delegate; `decided` = acted on by caller). Supports `search` (requester name / `#number`), `type`, `page`, `size`, `sort` (default: longest waiting = `dueAt` asc). Returns `{ items, tabCounts: { waiting, delegated, decided }, page, size, totalItems, totalPages }`. |
| `GET /requests/{id}` | Owner, current/past approver, active delegate, `HR`, `ADMIN` | Returns `{ request: RequestDTO, permissions: { canApprove, canReject, canSendBack, canWithdraw, canCancel, canEditResubmit, actingOnBehalfOf?: { id, fullName, untilDate } }, requesterContext?: { leaveAvailable, approvedThisYear, rejectedCount, overlappingTeammates: { fullName, startDate, endDate }[] } }` (**`requesterContext` included when viewer is approver/delegate — `Q7-A`!**). |
| `PUT /requests/{id}` | Owner | Edit & resubmit **`SENT_BACK`** request only (type immutable!). Re-validates dates, working days, overlaps, balance, `reason <= 250`, copies **latest** workflow, resets to Step 1, re-holds `leavePending` for `LEAVE`, increments `version`, records `RESUBMITTED` audit + notifies Step 1 approver. |
| `POST /requests/{id}/cancel` | Owner | Cancel **`APPROVED` `LEAVE`** strictly before `startDate` (`startDate > today`). Atomically claims via `findOneAndUpdate({ _id, requesterId, type: 'LEAVE', status: 'APPROVED' }, { $set: { status: 'CANCELLED' }, $inc: { version: 1 } })` (if null → `409`), then `$inc: { leaveUsed: -request.days }`, records `CANCELLED` + `SYSTEM_NOTE` audit, notifies approver(s). |
| `POST /requests/{id}/actions` | Current approver / active delegate | Approve, Reject, or Send Back (rules above). |
| `GET /requests/{id}/history` | Same as `GET /requests/{id}` | Ordered `AuditEntryDTO[]` (supports `?filter=all \| decisions \| system`). |

*(Make sure `GET /requests/inbox` is mounted **BEFORE** `GET /requests/:id`!)*

---

## Exact Files to Create or Modify
1. `server/src/services/delegationLookupService.js` (`getActiveDelegationsForDelegate(userId, dateStr)`, `isActiveDelegateForStep(userId, request, dateStr)`)
2. `server/src/services/requestLifecycleService.js` (`getRequestDetail`, `getInbox`, `performAction`, `resubmitRequest`, `cancelApprovedLeave`, `getRequestHistory`, `computeRequesterContext`)
3. `server/src/validators/requestActionValidators.js`
4. Update `server/src/controllers/requestController.js`, `server/src/routes/requestRoutes.js` (Swagger `@openapi` JSDoc), `server/src/utils/mappers.js`
5. Tests: `server/tests/approvalEngine.test.js` (cover: multi-step flow Manager→HR→Approved, balance deducted **only once**, reject/send-back without comment `400`, resubmit restarts Step 1 w/ latest workflow, cancel approved leave restores balance, cancel after start date `409`, self-approval `403`, **concurrent double-approve returns exactly one `200` and one `409` with `conflict` payload**, `requesterContext` returned for approver, inbox `waiting`/`delegated`/`decided` counts, history filter).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
