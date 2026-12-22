# Prompt 16 — Milestone 4 Backend: Dashboard Summary, All Requests, Audit Explorer & Notifications

> **Type:** Build (Backend) | **Milestone:** M4.1, M4.2, M4.4 | **FRs:** `FR-24`–`FR-28`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Dependencies from Prompts 01–12
- **Module system:** ESM (`"type": "module"`, `import`/`export` with `.js` extensions); plain JS validators (NO `zod`).
- Models: `User`, `Request`, `AuditEntry`, `Notification`, `Delegation`, `Workflow`, `ManagerRequest`
- Services: `delegationLookupService`, `auditService`, `notificationService`
- Middleware: `authenticate`, `authorize`
- Utilities: `AppError`, `asyncHandler`, `parsePagination`, `buildPaginatedResponse`, `dateUtils.getTodayStr`

---

## Exact API Contracts (Base `/api/v1`)

### 1. `GET /dashboard/summary` (Authenticated — Role-Adaptive Live DB Numbers!)
- **`EMPLOYEE`:**
  - `openRequestsCount` (`PENDING` + `SENT_BACK`), `sentBackCount`
  - `leaveBalance`: `{ leaveTotal, leaveUsed, leavePending, leaveAvailable }`
  - `approvedThisYearCount`, `rejectedThisYearCount`
  - `nextLeave`: `{ id, number, startDate, endDate, days, status } | null`
  - `recentRequests`: last 5 own requests (with `currentStep`, `dueAt`, `approverName`, `status`)
  - `latestRequest`: newest active/recent request with its `steps` snapshot (for mini vertical stepper!)
  - `pendingManagerRequest`: `{ id, requestedManagerName, status, createdAt } | null` (for Employee dashboard status card `67/78`!)
- **`MANAGER`:**
  - `waitingCount`, `overdueOver24hCount`
  - `avgDecisionTimeHours` (computed from last 30 days' `AuditEntry` decisions by this manager, or `null` if none)
  - `teamOutThisWeekCount` + `teamWeekCalendar`: direct reports with approved/pending `LEAVE`/`WFH` overlapping current Mon–Fri week
  - `activeDelegation`: `{ id, delegateName, startDate, endDate } | null`
  - `waitingItems`: top 5 waiting inbox items (sorted longest waiting first)
  - **`recentTeamRequests`**: last 5 requests raised by direct reports (required by PDF 4.1 & Decisions Doc p. 12!)
- **`HR` and `ADMIN`:**
  - `requestsThisMonthCount`, `pendingCount`, `overdueOver24hCount`
  - `avgDecisionTimeHours` (last 30 days org-wide, or `null`)
  - `escalationsThisMonthCount`
  - `byType`: `{ LEAVE, WFH, EXPENSE }` counts & percentages
  - `byStatus`: `{ APPROVED, PENDING, REJECTED, SENT_BACK, WITHDRAWN, CANCELLED }` counts
  - `longestWaiting`: top 5 `PENDING` requests ordered by `stepStartedAt` asc
  - **Only if `req.user.role === 'ADMIN'`:** `adminCounts`: `{ activeWorkflows, totalUsers, pendingManagerRequests }`

### 2. `GET /requests/all` (`HR`, `ADMIN` Only)
- Query: `page`, `size`, `sort`, `search` (request `#number` or requester name/email), `type`, `status`, `employeeId`, `from`, `to` (date range on `createdAt`).
- Returns `PaginatedResponse<RequestDTO>` (includes `requester: { id, fullName, email, role }`, `waitingAt`, `dueAt`, `stepStartedAt`).
- **Route order note:** register `/all` **BEFORE** `/:id` in `requestRoutes.js`!

### 3. `GET /audit` (`HR`, `ADMIN` Only)
- Query: `page`, `size`, `sort` (default newest `createdAt: -1`), `requestNumber` (or `requestId`), `actorId`, `event` (action type), `from`, `to`.
- Returns `PaginatedResponse<AuditEntryDTO>` populated with `actor: { id, fullName, role } | null`, `onBehalfOf: { id, fullName } | null`, `requestNumber`.

### 4. Notifications (`Q5-A` — `readAt` Timestamp!)
| Method & Path | Access | Notes |
|---|---|---|
| `GET /notifications` | Auth | Own notifications sorted `createdAt: -1`. Query: `filter=all \| unread`, `page`, `size`. Returns `{ items: NotificationDTO[], unreadCount: number, page, size, totalItems, totalPages }`. |
| `POST /notifications/{id}/read` | Auth (own) | Sets `readAt = new Date()` (idempotent if already read). `404` if not found or belongs to another user. Returns `{ notification, unreadCount }`. |
| `POST /notifications/read-all` | Auth | Marks all caller's unread notifications (`readAt: null`) with `readAt = new Date()`. Returns `{ updatedCount, unreadCount: 0 }`. |

---

## Exact Files to Create or Modify
1. `server/src/services/dashboardService.js`
2. `server/src/services/oversightService.js` (`listAllRequests`, `listAuditRecords`)
3. Update `server/src/services/notificationService.js` (add `listNotifications`, `markRead`, `markAllRead`)
4. Controllers: `dashboardController.js`, `oversightController.js`, `notificationController.js`
5. Routes (with Swagger `@openapi` JSDoc): `dashboardRoutes.js`, `auditRoutes.js`, `notificationRoutes.js`; update `requestRoutes.js` (`GET /requests/all` BEFORE `/:id`!)
6. Update `server/src/app.js`
7. Tests: `server/tests/dashboard.test.js`, `server/tests/oversight.test.js`, `server/tests/notifications.test.js` (cover: each role sees only its dashboard data, `adminCounts` only for Admin, Employee `403` on `/requests/all` & `/audit`, filters work accurately, `readAt` single & read-all persist, cannot mark another user's notification read).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
