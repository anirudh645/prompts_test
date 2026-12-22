# Prompt 12 — Milestone 3 Backend: Delegations & Auto-Escalation Scheduler

> **Type:** Build (Backend) | **Milestone:** M3.3 | **FRs:** `FR-21`–`FR-23`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Dependencies from Prompts 01–11
- **Module system:** ESM (`"type": "module"`, `import`/`export` with `.js` extensions); plain JS validators (NO `zod`).
- Models: `User`, `Delegation`, `Request`, `AuditEntry`, `Notification`
- Services: `delegationLookupService`, `auditService.recordAudit`, `notificationService.createNotifications`
- Utilities: `dateUtils.{getTodayStr, rangesOverlap}`, `AppError`, `asyncHandler`, `parsePagination`, `buildPaginatedResponse`

---

## Exact Delegation Business Rules (`MANAGER` & `HR` Only)
- **Access:** Only `MANAGER` and `HR` (`EMPLOYEE` and `ADMIN` → `403`).
- **`GET /delegations`:**
  - Query: `?tab=active | past` (`active` = `removedAt === null && endDate >= today`; `past` = `removedAt !== null || endDate < today`), `page`, `size`, `sort`.
  - Returns `{ items: DelegationDTO[] }` where each item includes `id`, `delegate: { id, fullName, email, role }`, `startDate`, `endDate`, `status` (`'ACTIVE' | 'SCHEDULED' | 'ENDED' | 'REMOVED'`), `approvedOnBehalfCount` (real count of `AuditEntry` docs with `event: 'APPROVED'` and `onBehalfOfId: delegatorId` during that delegation window!).
- **`POST /delegations`:**
  - Body: `{ delegateId: string, startDate: 'YYYY-MM-DD', endDate: 'YYYY-MM-DD' }`.
  - **Dates:** valid, `endDate >= startDate`, **`startDate >= today`** (no past dates).
- **Delegate role (STRICT SAME-ROLE RULE):**
  - **NO delegate for `ADMIN`** (`403`).
  - If caller is `MANAGER`, delegate **MUST** hold role **`'MANAGER'`** (reject `'HR'`, `'EMPLOYEE'`, `'ADMIN'`).
  - If caller is `HR`, delegate **MUST** hold role **`'HR'`** (reject `'MANAGER'`, `'EMPLOYEE'`, `'ADMIN'`).
  - **No self-delegation:** `delegateId === req.user.id` → `400` (`fieldErrors: { delegateId: 'You cannot delegate approvals to yourself' }`).
  - **One delegate at a time for overlapping dates:** if caller already has an active/scheduled delegation (`removedAt: null`) overlapping `[startDate, endDate]` → `409` (`fieldErrors: { startDate: 'You already have a delegation covering these dates' }`).
  - **No overlapping circular delegation (`A → B → ... → A`):**
    - BFS/DFS through active/non-removed delegations starting from `delegateId` whose date ranges overlap `[startDate, endDate]`. If `req.user.id` is reached → **`400` / `409`** with clear message: `"Circular delegation. {delegateName} already delegates to you from {startDate}. Choose another delegate or dates."`
  - Record `DELEGATED` audit entry (`requestId: null`, `category: 'SYSTEM'`) and send `DELEGATION` notification to `delegateId`.
- **`DELETE /delegations/{id}`:**
  - Only owner (`delegatorId === req.user.id`).
  - Soft-remove by setting `removedAt: new Date()` so delegate **immediately** loses access, while historical `"on behalf of"` audit records remain intact!
  - Returns **`204 No Content`**.

---

## Exact Timeout Auto-Advance & Auto-Approve Scheduler (`server/src/jobs/escalationJob.js`)
- Runs on the server every **15 seconds** (`setInterval`, **NOT** started during Jest unit tests — expose `runEscalationSweep(now)` for deterministic testing!).
- Uses `.unref()` on timer and cleanly stops on `SIGINT`/`SIGTERM` shutdown.
- **Query:** `Request.find({ status: 'PENDING', dueAt: { $lte: now } })`.
- **Single-fire per step rule (confirmed `C2`):** check the current step snapshot (`steps[currentStep - 1]`).
  - **If `step.escalated === true`:** DO NOT process again!
  - **If `step.escalated === false` (standalone MongoDB — atomic conditional `findOneAndUpdate({ _id, version, status: 'PENDING', dueAt: { $lte: now } })` to prevent duplicate sweeps, NO transactions):**
    - Mark current step: `step.escalated = true`, `step.escalatedAt = now`, `step.action = 'AUTO_ADVANCED'`.
    - **Case A — There IS a next step (`request.currentStep < request.steps.length`):**
      - Advance `request.currentStep += 1` to the next step in `request.steps`.
      - Set `request.approverId` / `request.approverRole` from `nextStep`.
      - Restart countdown using **`nextStep.timeoutMinutes`**: `request.stepStartedAt = now`, `request.dueAt = now + nextStep.timeoutMinutes * 60_000`.
      - Record `ESCALATED` audit entry (`actorId: null`, `category: 'SYSTEM'`, comment: `"Timed out at Step {k}; automatically moved to Step {k+1} ({label})."`).
      - Notify next step approver(s) (`ACTION_REQUIRED`) and requester (`ESCALATION`).
    - **Case B — There is NO next step (`request.currentStep === request.steps.length`):**
      - **Automatically APPROVE the request** (atomic conditional update + compensating rollback if balance fails — NO transactions!):
      - If `request.type === 'LEAVE'`:
        - Re-verify requester has `leaveTotal - leaveUsed >= request.days`.
        - If sufficient: atomically update requester `$inc: { leaveUsed: request.days, leavePending: -request.days }` + record `SYSTEM_NOTE` audit (`"Deducted N days from leave balance"`).
        - If insufficient: keep `status: 'PENDING'`, set `dueAt: null`, notify requester & approver(s), and record `SYSTEM_NOTE` (`"Auto-approval blocked: insufficient leave balance"`).
      - If approved: set `request.status = 'APPROVED'`, `request.dueAt = null`.
      - Record `ESCALATED` audit entry (`actorId: null`, `category: 'SYSTEM'`, comment: `"Timed out at final step; request automatically approved."`).
      - Notify requester (`DECISION`).
    - Increment `request.version` on every update.
- *(Note: Each step/role gets its own independent timeout from `step.timeoutMinutes` and never fires twice.)*

---

## Exact Files to Create or Modify
1. `server/src/validators/delegationValidators.js`
2. `server/src/services/delegationService.js` (`listDelegations`, `createDelegation`, `removeDelegation`, `hasOverlappingCircularDelegation`)
3. `server/src/controllers/delegationController.js`
4. `server/src/routes/delegationRoutes.js` (Swagger `@openapi` JSDoc)
5. `server/src/jobs/escalationJob.js` (`runEscalationSweep`, `startEscalationScheduler`, `stopEscalationScheduler`)
6. Update `server/src/utils/mappers.js` (`toDelegationDto`), `server/src/app.js` (mount `/delegations`), `server/index.js` (start/stop scheduler cleanly)
7. Tests: `server/tests/delegations.test.js`, `server/tests/escalation.test.js` (cover: Employee/Admin `403`, cross-role Manager→HR / HR→Manager rejected, past date `400`, self-delegate `400`, direct & 3-node overlapping circular rejected, non-overlapping reverse delegation allowed, DELETE returns `204` & revokes inbox access, sweep **advances Step 1 → Step 2** using Step 2's timeout, sweep on **final step auto-approves** & deducts Leave balance once atomically, insufficient balance blocks auto-approval cleanly, never double-fires on the same step).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
