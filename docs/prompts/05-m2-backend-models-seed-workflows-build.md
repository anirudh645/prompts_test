# Prompt 05 — Milestone 2 Backend: Remaining Models, Seed Script, Audit/Notification Services & Workflows API

> **Type:** Build (Backend) | **Milestone:** M2.1 + shared M2/M3/M4 models | **FRs:** `FR-05`–`FR-07`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Tech Stack & Dependencies from Prompts 01–02
- Node.js 24 LTS, Express, **ESM JavaScript (`"type": "module"`, explicit `.js` imports)**, Mongoose (MongoDB 8.x local replica set `rs0`), **plain JS validator functions (NO `zod`)**, Jest (ESM) + Supertest.
- Existing files: `server/src/models/User.js`, `server/src/middleware/{auth,validate,errorHandler}.js`, `server/src/utils/{AppError,asyncHandler,pagination,mappers}.js`, `server/src/app.js`.
- **Consistent Paginated Envelope:** `{ items, page, size, totalItems, totalPages }`.
- **Consistent Error Envelope:** `{ message, code?, fieldErrors? }`.

---

## Exact MongoDB Collections & Mongoose Schemas (9 New Models)

1. **`Workflow` (`workflows`)**:
   - `name`: `String` required (e.g. `'Leave approval'`)
   - `requestType`: `String` enum `['LEAVE', 'WFH', 'EXPENSE']`, **unique**, required
   - `steps`: array of subdocuments (min 1 step, **at least 1 unconditional step**):
     - `order`: `Number` required (`1..N`)
     - `approverType`: `String` enum `['REPORTING_MANAGER', 'HR_ROLE']`, required
     - `timeoutMinutes`: `Number` required, integer, min `1`
     - `condition`: `{ field: 'DAYS' | 'AMOUNT', value: Number }` or `null` (operator is always `greater than` — `DAYS` for `LEAVE`/`WFH`, `AMOUNT` for `EXPENSE`, `value >= 0`)
   - `updatedBy`: `ObjectId` ref `'User'`
   - `timestamps: true`

2. **`Category` (`categories`)**:
   - `requestType`: `String` enum `['LEAVE', 'EXPENSE']`, required
   - `name`: `String` required (unique compound index `{ requestType, name }`)

3. **`Holiday` (`holidays`)**:
   - `date`: `String` (`'YYYY-MM-DD'`), unique, required
   - `name`: `String`, required

4. **`Counter` (`counters`)**:
   - `name`: `String`, unique, required (e.g. `'requestNumber'`)
   - `value`: `Number`, required (start seed at `2040` so first request is `#2041`)

5. **`Request` (`requests`)**:
   - `number`: `Number`, unique, required (running human-readable ID like `2041`)
   - `type`: `String` enum `['LEAVE', 'WFH', 'EXPENSE']`, required
   - `requesterId`: `ObjectId` ref `'User'`, required, indexed
   - `category`: `String` (required for `LEAVE`/`EXPENSE`, `null` for `WFH`)
   - `startDate`: `String` (`'YYYY-MM-DD'`, for `LEAVE`/`WFH`)
   - `endDate`: `String` (`'YYYY-MM-DD'`, for `LEAVE`/`WFH`)
   - `days`: `Number` (working days excluding weekends & holidays, for `LEAVE`/`WFH`)
   - `amount`: `Number` (INR, `> 0`, for `EXPENSE`)
   - `expenseDate`: `String` (`'YYYY-MM-DD'`, not in future, for `EXPENSE`)
   - `reason`: `String` (required, max **`250`** chars; stores description for `EXPENSE`)
   - `status`: `String` enum `['PENDING', 'SENT_BACK', 'APPROVED', 'REJECTED', 'WITHDRAWN', 'CANCELLED']`, default `'PENDING'`, indexed
   - `steps`: snapshot array copied when raised/resubmitted:
     - `{ order, approverType, approverId: ObjectId|null, approverRole: 'HR'|null, timeoutMinutes, conditionApplied: string|null, escalated: boolean, escalatedAt: Date|null, actedBy: ObjectId|null, onBehalfOfId: ObjectId|null, action: string|null, comment: string|null, actedAt: Date|null }` (`action` includes `'APPROVE' | 'REJECT' | 'SEND_BACK' | 'AUTO_ADVANCED'`)
   - `currentStep`: `Number` (1-indexed, `0` or last when finished)
   - `approverId`: `ObjectId|null` ref `'User'` (for `REPORTING_MANAGER` or escalated manager)
   - `approverRole`: `String|null` (`'HR'` when step is HR role / HR self-request)
   - `dueAt`: `Date|null` (when current step times out for escalation)
   - `stepStartedAt`: `Date|null`
   - `version`: `Number`, default `1` (incremented on every state change for optimistic locking)
   - `timestamps: true`

6. **`AuditEntry` (`auditEntries`) — APPEND ONLY (no update/delete API or helpers)**:
   - `event`: `String` enum `['SUBMITTED', 'APPROVED', 'REJECTED', 'SENT_BACK', 'RESUBMITTED', 'ESCALATED', 'DELEGATED', 'WITHDRAWN', 'CANCELLED', 'SYSTEM_NOTE', 'USER_UPDATED', 'MANAGER_REQUEST_DECIDED']`
   - `category`: `String` enum `['DECISION', 'SYSTEM']` (powers `All | Decisions | System` filter)
   - `requestId`: `ObjectId|null` ref `'Request'`, indexed
   - `requestNumber`: `Number|null`
   - `actorId`: `ObjectId|null` ref `'User'` (`null` = System)
   - `onBehalfOfId`: `ObjectId|null` ref `'User'`
   - `comment`: `String|null`
   - `details`: `Mixed` (e.g. `{ summary, fromStep, toStep, deltaDays, fieldChanges }`)
   - `createdAt`: `Date`, default `Date.now`, immutable

7. **`ManagerRequest` (`managerRequests`)**:
   - `employeeId`: `ObjectId` ref `'User'`, required
   - `currentManagerId`: `ObjectId|null` ref `'User'`
   - `requestedManagerId`: `ObjectId` ref `'User'`, required
   - `reason`: `String`, required, max `250` chars
   - `status`: `String` enum `['PENDING', 'APPROVED', 'REJECTED']`, default `'PENDING'`
   - `comment`: `String|null`, max `300` chars
   - `decidedBy`: `ObjectId|null` ref `'User'`
   - `decidedAt`: `Date|null`
   - **Partial unique index:** `{ employeeId: 1 }` with `{ unique: true, partialFilterExpression: { status: 'PENDING' } }` so DB enforces **max 1 pending request per employee**!
   - `timestamps: true`

8. **`Notification` (`notifications`)**:
   - `userId`: `ObjectId` ref `'User'`, required, indexed
   - `type`: `String` enum `['ACTION_REQUIRED', 'DECISION', 'ESCALATION', 'MANAGER_REQUEST', 'DELEGATION', 'SYSTEM']`
   - `title`: `String`, required
   - `message`: `String`, required
   - `requestId`: `ObjectId|null` ref `'Request'`
   - `readAt`: `Date|null`, default `null` (`null` = unread — `Q5-A`)
   - `timestamps: true`

9. **`Delegation` (`delegations`)**:
   - `delegatorId`: `ObjectId` ref `'User'`, required, indexed
   - `delegateId`: `ObjectId` ref `'User'`, required, indexed
   - `startDate`: `String` (`'YYYY-MM-DD'`), required
   - `endDate`: `String` (`'YYYY-MM-DD'`), required
   - `removedAt`: `Date|null`, default `null`
   - `timestamps: true`

---

## Exact Seed Script (`server/src/scripts/seed.js`) — Idempotent (`upsert`)
- **Categories:**
  - `LEAVE`: `Casual`, `Annual`, `Sick`
  - `EXPENSE`: `Travel`, `Meals`, `Accommodation`, `Office supplies`, `Other`
- **Holidays (editable 2026 starter list per `Q2-B`, includes `2026-12-25`):**
  - `2026-01-01` New Year's Day
  - `2026-01-26` Republic Day
  - `2026-03-04` Holi
  - `2026-05-01` May Day
  - `2026-08-15` Independence Day
  - `2026-10-02` Gandhi Jayanti
  - `2026-10-20` Dussehra
  - `2026-11-08` Diwali
  - `2026-12-25` Christmas Day
  *(Clearly commented at top of `seed.js` so dates can be swapped with official Deloitte calendar easily.)*
- **Counter:** `{ name: 'requestNumber', value: 2040 }` (only insert if missing so re-seeding never resets live numbers!)
- **3 Workflows (exact per Decisions PDF p. 4):**
  - `LEAVE` (`Leave approval`): Step 1 `REPORTING_MANAGER` `2880` min (`48 h`), unconditional · Step 2 `HR_ROLE` `1440` min (`24 h`), condition `{ field: 'DAYS', value: 3 }`
  - `WFH` (`Work from home approval`): Step 1 `REPORTING_MANAGER` `2880` min (`48 h`), unconditional
  - `EXPENSE` (`Expense approval`): Step 1 `REPORTING_MANAGER` `2880` min (`48 h`), unconditional · Step 2 `HR_ROLE` `1440` min (`24 h`), condition `{ field: 'AMOUNT', value: 5000 }`
- **Demo Accounts (password `Test@1234`, hashed using `server/src/utils/password.js` [`crypto.scrypt` — NO `bcrypt`/`bcryptjs`], `leaveTotal: 20` for employees/managers/HR, `Q8-A` includes second HR account):**
  - `admin@approveit.test` (`ADMIN`, no manager)
  - `hr@approveit.test` (`HR`, no manager)
  - **`hr2@approveit.test`** (`HR`, no manager) — **required for HR self-request approvals**
  - `manager1@approveit.test` (`MANAGER`, reports to `hr@approveit.test`)
  - `manager2@approveit.test` (`MANAGER`, reports to `hr@approveit.test`)
  - `employee1@approveit.test`, `employee2@approveit.test` (`EMPLOYEE`, report to `manager1@approveit.test`)
  - `employee3@approveit.test`, `employee4@approveit.test` (`EMPLOYEE`, report to `manager2@approveit.test`)

---

## Exact Workflows API Contracts (Admin Only)
| Method & Path | Access | Response / Rules |
|---|---|---|
| `GET /workflows` | `ADMIN` | `{ items: WorkflowDTO[] }` (supports `search`, `type`, `page`, `size`, `sort`; each item includes `inProgressCount` of `PENDING` requests of that type) |
| `GET /workflows/{id}` | `ADMIN` | `{ workflow: WorkflowDTO }` (`404` if missing) |
| `POST /workflows` | `ADMIN` | `201 { workflow: WorkflowDTO }`; `409` if `requestType` already has a workflow |
| `PUT /workflows/{id}` | `ADMIN` | `200 { workflow: WorkflowDTO }` (normalizes `order: 1..N`, records `updatedBy`; applies only to new/resubmitted requests) |

**Validation:** `name` required; `steps.length >= 1`; **at least 1 step with `condition: null`**; `timeoutMinutes >= 1`; `condition.field === 'DAYS'` for `LEAVE`/`WFH`, `'AMOUNT'` for `EXPENSE`; `condition.value >= 0`.

---

## Exact Files to Create or Modify
1. `server/src/models/{Workflow,Category,Holiday,Counter,Request,AuditEntry,ManagerRequest,Notification,Delegation}.js`
2. `server/src/scripts/seed.js` (also add `"seed": "node src/scripts/seed.js"` in `server/package.json`)
3. `server/src/services/auditService.js` (`recordAudit(entry, session?)` — append-only, supports MongoDB transaction session!)
4. `server/src/services/notificationService.js` (`createNotification(payload, session?)`, `createNotifications(payloads, session?)`)
5. `server/src/services/workflowService.js` (`listWorkflows`, `getWorkflowById`, `createWorkflow`, `updateWorkflow`, **`evaluateWorkflowSteps(workflow, requestData)`** reusable by preview & request creation!)
6. `server/src/validators/workflowValidators.js`
7. `server/src/controllers/workflowController.js`
8. `server/src/routes/workflowRoutes.js` (Swagger `@openapi` JSDoc)
9. Update `server/src/utils/mappers.js` (add `toWorkflowDto`, `toAuditDto`, `toNotificationDto`) & `server/src/app.js` (mount `/workflows`)
10. Tests: `server/tests/workflows.test.js` (cover CRUD, non-Admin `403`, duplicate `requestType` `409`, empty steps `400`, all-conditional `400`, condition evaluation for `DAYS > 3` and `AMOUNT > 5000`).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or placeholders.
