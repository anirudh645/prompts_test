# ApproveIt — Complete Beginner-to-Interview Guide, File-by-File Walkthrough, Design Decisions & 100 Review Q&A

> **Note on Source Basis:** This guide is generated from the complete ApproveIt project specification, design system (`72` unique slides), `ApproveIt decisions document.pdf`, and the finalized 23-prompt implementation blueprint (`docs/prompts/00`–`21`, including `20b`). Because your live application code resides in your separate assignment repo (`hu-reactnode-final-assignment-rchoud...`), double-check any exact symbol name you may have slightly renamed (for example, `authenticate` vs. `requireAuth`) before your live code walkthrough.

---

## Table of Contents
1. [The Big Picture (Explained Simply for Beginners)](#1-the-big-picture-explained-simply-for-beginners)
2. [Tech Stack & Project Map (What Every File Does)](#2-tech-stack--project-map-what-every-file-does)
3. [Database Design (10 MongoDB Collections + ER Diagram)](#3-database-design-10-mongodb-collections--er-diagram)
4. [Step-by-Step File-by-File Request Flows (6 Core Journeys)](#4-step-by-step-file-by-file-request-flows-6-core-journeys)
5. [Design Decisions Log (Why We Chose This vs. Alternatives)](#5-design-decisions-log-why-we-chose-this-vs-alternatives)
6. [2-Hour Review Live-Demo Cheat Sheet](#6-2-hour-review-live-demo-cheat-sheet)
7. [100 Interview & Code-Review Questions with Clear Answers](#7-100-interview--code-review-questions-with-clear-answers)
8. [Bonus: 100 Tech Stack Interview Questions (Basics → Medium → Hard)](#8-bonus-100-tech-stack-interview-questions-basics--medium--hard)

---

## 1. The Big Picture (Explained Simply for Beginners)

### What Is ApproveIt?
Companies usually handle **Leave**, **Work From Home (WFH)**, and **Expense** requests over email or chat, where messages get buried and nobody knows who needs to approve next. **ApproveIt** turns that into a tracked, rule-based approval engine:
- An **Employee** (or **Manager** or **HR**) fills out a form and raises a request.
- The system looks up the **Workflow** rule for that type (configured by **Admin** in the database — no code changes needed!) and builds a step-by-step approval chain.
- Each approver gets a **deadline (SLA timer)**, can **Approve**, **Reject**, or **Send Back**, can **Delegate** their queue to a same-role peer while away, and every single action is permanently logged in an **immutable audit trail**.

### Simple Analogy (If You Are New to React + Node + MongoDB)
Think of ApproveIt like a **modern restaurant**:
| Term | Restaurant Analogy | In ApproveIt |
|---|---|---|
| **Frontend (React + TS)** | The dining room & menu the customer interacts with | Pages, forms, tables, buttons running in the browser (`client/`) |
| **HTTP API (`/api/v1/...`)** | The order slip passed between waiter and kitchen | JSON messages sent between `client/` and `server/` |
| **Backend (Node.js + Express)** | The kitchen manager & chefs enforcing rules | Checks passwords, permissions, leave balance, overlaps (`server/`) |
| **Middleware** | Security guard at the kitchen door | Checks JWT token (`auth.js`), checks input (`validate.js`), catches errors (`errorHandler.js`) |
| **Database (MongoDB)** | The permanent filing cabinet & pantry | Stores users, requests, workflows, balances, audit logs (`10` collections) |
| **JWT Token** | A stamped wristband given after ID check | Proves who you are on every API call without logging in again |
| **Redux Toolkit + RTK Query** | The restaurant's live digital order board | Caches fetched data, shares auth/toast state, auto-refreshes lists after edits |
| **Atomic Design** | LEGO bricks → furniture → full room | `atoms` (Button) → `molecules` (FilterBar) → `organisms` (WorkflowBuilder) → `pages` |

### The 4 Roles at a Glance
| Role | Can Raise Requests? | Can Approve? | Can Delegate? | Special Access |
|---|---|---|---|---|
| **EMPLOYEE** | Yes (`Leave`, `WFH`, `Expense`) | No | No | Track/withdraw/resubmit own; request a manager |
| **MANAGER** | Yes (own requests) | Yes (assigned steps & delegated) | Yes — **to another `MANAGER` only** | Approval Inbox, Team calendar, Delegations |
| **HR** | Yes (own → goes to other HR users) | Yes (`HR` role steps & delegated) | Yes — **to another `HR` only** | Approval Inbox, **All Requests**, **Audit Explorer** |
| **ADMIN** | **No** (`403`) | **No** (`C1-B`) | **No** (`403`) | Workflows, Users, Manager Requests, **All Requests**, **Audit Explorer** |

---

## 2. Tech Stack & Project Map (What Every File Does)

### Tech Stack (Minimal Dependencies — No Unnecessary Libraries)
- **Frontend (`client/`):** React 19, TypeScript 5.x (strict), Vite, React Router, Redux Toolkit + RTK Query, SCSS Modules + CSS custom properties, existing `client/src/assets/*` (`103` Lucide SVGs, `12` illustrations, logos, backgrounds, avatars), Jest + React Testing Library (`>= 75%`).
- **Backend (`server/`):** Node.js 24 LTS, Express, **ESM JavaScript (`"type": "module"`)**, MongoDB 8.x + Mongoose (**standalone — NO replica set required**), Node built-in **`crypto.scrypt` + `timingSafeEqual`** (NO `bcrypt`), `jsonwebtoken`, `swagger-ui-express` + `swagger-jsdoc` (`/api-docs`), plain JS validators (NO `zod`), inline CORS/security-header middleware (NO `cors`/`helmet`), Node `--env-file=.env` & `--watch` (NO `dotenv`/`nodemon`), Jest (ESM) + Supertest (`>= 75%`).

### Exact `client/` Folder Map
```text
client/src/
├── main.tsx                     # App entry: mounts React, Redux <Provider>, <BrowserRouter>, <App>
├── App.tsx                      # Triggers /auth/me session rehydration, renders ErrorBoundary, OfflineBanner, ToastContainer, AppRoutes
├── app/
│   ├── store.ts                 # Combines all slices + baseApi reducer/middleware; enables Redux DevTools in dev
│   └── hooks.ts                 # Typed useAppDispatch & useAppSelector
├── styles/
│   ├── _tokens.scss             # All CSS custom properties (colors, fonts, spacing, radii, shadows, motion, reduced-motion)
│   ├── _mixins.scss             # Breakpoint mixins (mobile <768, tablet 768–1024, desktop >1024), focus ring
│   └── global.scss              # CSS reset & base Inter typography
├── types/common.ts              # Shared TS types: Role, RequestType, RequestStatus, PaginatedResponse<T>, ApiError
├── utils/
│   ├── tokenHelper.ts           # THE ONLY FILE touching sessionStorage (getToken, setToken, clearToken)
│   └── validation.ts            # Single source of truth for all form rules & error strings (Q6-B: submit disabled until valid)
├── hooks/
│   ├── useAuth.ts               # Convenient current-user/role/logout hook
│   ├── useDebounce.ts           # Delays search/preview updates (cleans timer on unmount)
│   ├── useListFilters.ts        # Unified search/filter/sort/page state; resets cleanly on unmount
│   ├── useDelayedLoading.ts     # Skeleton shows after 150ms, stays >= 300ms (stops flicker!)
│   └── useOnlineStatus.ts       # Listens to window online/offline events (cleans listeners)
├── services/
│   ├── api.ts                   # Single RTK Query baseApi: attaches Bearer token, handles 401 logout & global error toasts
│   └── toastService.ts          # Helper to push success/error/warning/info toasts
├── routes/
│   ├── ProtectedRoute.tsx       # Blocks guests -> redirects to /login
│   ├── RoleRoute.tsx            # Blocks wrong role -> redirects to /unauthorized
│   └── AppRoutes.tsx            # All routes with React.lazy + Suspense code splitting
├── components/
│   ├── atoms/                   # Smallest indivisible UI: Button, Input, PasswordInput, StatusBadge, RoleBadge, RequestTypeBadge, Avatar, SLARing, StepperNode, Skeleton, LoadingSpinner, Icon
│   ├── molecules/               # Combined atoms: FormField, FilterBar, Pagination, Modal, ConfirmDialog, Tabs, NumberStepper, SegmentedControl, DateRangeCalendar, LeaveBalanceMeter, StatCard, CommentComposer, NotificationItem, RequesterContextCard, EmptyState, ErrorState
│   └── organisms/               # Complex UI: AppShell/NavBar/MobileDrawer/BottomTabBar, ToastContainer, NotificationBell, WorkflowBuilder, UserEditDrawer, ManagerTreePicker, RequestForm, ApprovalPathPreview, RequestAManagerDialog, ApprovalStepper, AuditTimeline, RoleAwareActionBar, ConflictNotice, DecisionDialog, SentBackEditor, DelegationTimeline, NewDelegationModal, Employee/Manager/OrgDashboard
├── features/                    # Domain state & RTK Query endpoints (injectEndpoints)
│   ├── auth/                    # authSlice, authApi, authTypes
│   ├── toasts/                  # toastSlice (queue max 3 visible, 5s auto-dismiss)
│   ├── workflows/               # workflowsSlice (draft + isDirty), workflowsApi, workflowTypes
│   ├── users/                   # usersApi, userTypes
│   ├── managerRequests/         # managerRequestsApi, managerRequestTypes
│   ├── requests/                # requestsSlice, requestsApi, requestTypes
│   ├── inbox/                   # inboxSlice (tab + J/K selected row), inboxApi
│   ├── delegations/             # delegationsSlice, delegationsApi, delegationTypes
│   ├── dashboard/               # dashboardApi, dashboardTypes
│   ├── oversight/               # oversightApi, oversightTypes (All Requests + Audit Explorer)
│   └── notifications/           # notificationsApi, notificationTypes (30s polling)
└── pages/                       # Thin screen wrappers connecting organisms + route params
```

### Exact `server/` Folder Map (Strict Layering: `Routes → Controllers → Services → Models`)
```text
server/
├── index.js                     # Connects to MongoDB, starts HTTP server, starts 15s escalationJob, handles graceful shutdown
└── src/
    ├── app.js                   # Express app: JSON body parser, inline CORS + security headers, /api-docs Swagger, /api/v1 routers, notFoundHandler, errorHandler
    ├── config/
    │   ├── env.js               # Reads & validates PORT, MONGO_URI, JWT_SECRET, JWT_EXPIRES_IN, CLIENT_ORIGIN
    │   ├── db.js                # connectDB(), disconnectDB(), getDbStatus()
    │   └── swagger.js           # OpenAPI 3.0 spec builder mounted at /api-docs
    ├── middleware/
    │   ├── auth.js              # authenticate (JWT verify + fresh DB user), authorize(...roles) (403)
    │   ├── validate.js          # Runs plain JS validator(input) -> { value, fieldErrors } (400 if invalid)
    │   └── errorHandler.js      # Converts AppError / Mongo 11000 / CastError / unknown errors to consistent JSON envelope
    ├── models/                  # 10 Mongoose schemas (User, Workflow, Category, Holiday, Counter, Request, AuditEntry, ManagerRequest, Notification, Delegation)
    ├── routes/                  # URL definitions + Swagger @openapi JSDoc + middleware chaining (ZERO business logic!)
    ├── controllers/             # Thin req -> service() -> res translators (wrapped in asyncHandler)
    ├── services/                # ALL business rules (auth, workflow, user, managerRequest, requestCreation, requestLifecycle, delegation, delegationLookup, dashboard, oversight, audit, notification)
    ├── validators/              # Plain JS validation functions returning { value, fieldErrors }
    ├── jobs/
    │   └── escalationJob.js     # Every 15s: auto-advances timed-out step OR auto-approves final step
    ├── utils/
    │   ├── AppError.js          # Custom error with statusCode, code, fieldErrors, conflict
    │   ├── asyncHandler.js      # Catches async errors and forwards to Express next(err)
    │   ├── password.js          # hashPassword / verifyPassword using Node crypto.scrypt + timingSafeEqual
    │   ├── dateUtils.js         # UTC date-only working days (skips weekends + DB holidays), range overlap
    │   ├── pagination.js        # parsePagination (page=1, size=10, max 100, sort=-createdAt) + buildPaginatedResponse
    │   └── mappers.js           # DTO mappers (strips passwordHash & __v, populates clean summaries)
    └── scripts/
        └── seed.js              # Idempotent seed: categories, 2026 holidays (incl. Dec 25), #2040 counter, 3 workflows, 9 demo accounts (incl. hr2)
```

---

## 3. Database Design (10 MongoDB Collections + ER Diagram)

```mermaid
erDiagram
    USERS ||--o{ USERS : "reports to (managerId, N:1)"
    USERS ||--o{ REQUESTS : "raises (requesterId)"
    USERS ||--o{ REQUESTS : "assigned (approverId)"
    USERS ||--o{ DELEGATIONS : "delegates (delegatorId / delegateId)"
    USERS ||--o{ MANAGER_REQUESTS : "requests / current / requested / decided"
    USERS ||--o{ NOTIFICATIONS : "receives (userId)"
    REQUESTS ||--o{ AUDIT_ENTRIES : "logs (requestId)"
    USERS ||--o{ AUDIT_ENTRIES : "acts (actorId / onBehalfOfId)"
    WORKFLOWS ||--o{ REQUESTS : "snapshotted into steps[]"
    CATEGORIES ||--o{ REQUESTS : "validates category"
    HOLIDAYS ||--o{ REQUESTS : "excluded from days"
    COUNTERS ||--o{ REQUESTS : "generates unique #number"
```

| Collection | Key Fields | Purpose / Special Constraint |
|---|---|---|
| `users` | `fullName`, `email` (unique), `passwordHash` (`select: false`), `role`, `managerId`, `leaveTotal`, `leaveUsed`, `leavePending` | `leaveAvailable` is computed (`leaveTotal - leaveUsed - leavePending`) |
| `workflows` | `name`, `requestType` (unique), `steps[]` (`order`, `approverType`, `timeoutMinutes`, `condition`), `updatedBy` | Exactly **1 workflow per request type**; min 1 step & min 1 unconditional step |
| `requests` | `number` (unique `#2041`), `type`, `requesterId`, `category`, `startDate`, `endDate`, `days`, `amount`, `expenseDate`, `reason`, `status`, `steps[]` (snapshot!), `currentStep`, `approverId`, `approverRole`, `dueAt`, `stepStartedAt`, `version` | `steps[]` is **copied** at creation so later workflow edits never alter in-progress requests; `version` enables optimistic locking |
| `auditEntries` | `event`, `category` (`DECISION`/`SYSTEM`), `requestId`, `requestNumber`, `actorId`, `onBehalfOfId`, `comment`, `details`, `createdAt` | **Append-only** — zero update or delete routes exist |
| `delegations` | `delegatorId`, `delegateId`, `startDate`, `endDate`, `removedAt` | Soft-delete via `removedAt` preserves history while revoking access immediately |
| `managerRequests` | `employeeId`, `currentManagerId`, `requestedManagerId`, `reason`, `status`, `comment`, `decidedBy`, `decidedAt` | **Partial unique index** `{ employeeId: 1 }` where `status: 'PENDING'` guarantees max 1 pending request in the DB itself |
| `notifications` | `userId`, `type`, `title`, `message`, `requestId`, `readAt` | `readAt === null` means unread |
| `categories` | `requestType`, `name` (compound unique) | Leave (`Casual`, `Annual`, `Sick`) & Expense (`Travel`, `Meals`, `Accommodation`, `Office supplies`, `Other`) |
| `holidays` | `date` (`YYYY-MM-DD`, unique), `name` | Seeded 2026 starter holidays (incl. `2026-12-25 Christmas Day`) |
| `counters` | `name` (unique), `value` | Atomic `$inc` produces `#2041`, `#2042`, … without collisions |

---

## 4. Step-by-Step File-by-File Request Flows (6 Core Journeys)

### Flow 1 — Register & Login
```mermaid
sequenceDiagram
    participant U as Browser (RegisterPage / LoginPage)
    participant API as RTK Query (authApi → baseApi)
    participant EX as Express (app.js → authRoutes)
    participant MW as validate.js / errorHandler.js
    participant SVC as authService.js + password.js
    participant DB as MongoDB (users)

    U->>API: Submit Register form (fullName, email, password)
    API->>EX: POST /api/v1/auth/register
    EX->>MW: validate(registerValidator)
    MW-->>U: 400 { fieldErrors } if invalid
    MW->>SVC: authController.register() → authService.register()
    SVC->>SVC: Ignores any role/managerId sent! Calls hashPassword() (crypto.scrypt + 16B salt)
    SVC->>DB: User.create({ role: 'EMPLOYEE', managerId: null, leaveTotal: 0 })
    DB-->>SVC: Saved user (passwordHash hidden via select: false)
    SVC-->>U: 201 { user: UserDTO } (passwordHash NEVER sent)

    U->>API: Submit Login form (email, password)
    API->>EX: POST /api/v1/auth/login
    EX->>SVC: authService.login() → verifyPassword() (crypto.timingSafeEqual)
    SVC->>SVC: jwt.sign({ sub: user.id, role: user.role })
    SVC-->>U: 200 { token, user: UserDTO }
    U->>U: tokenHelper.setToken(token) + dispatch(setCredentials) → /dashboard
```
**What happens in each file (plain English):**
1. **`RegisterPage.tsx`** checks fields on blur and disables Submit until valid (plus checks `GET /auth/email-available` via `useDebounce`).
2. **`authApi.ts`** sends the request through **`baseApi` (`services/api.ts`)** — no raw `fetch` anywhere.
3. **`app.js`** parses JSON, applies inline CORS & `X-Content-Type-Options` headers, and forwards `/api/v1/auth/*` to **`authRoutes.js`**.
4. **`validate.js`** checks the payload with plain JS rules (email format, 8+ char password with upper/lower/number/symbol).
5. **`authController.js`** simply calls **`authService.js`** and sends back the HTTP status code.
6. **`authService.js`** forces `role: 'EMPLOYEE'`, hashes the password via **`password.js` (`crypto.scrypt`)**, and saves to MongoDB **`User`**.
7. On login, **`tokenHelper.ts`** is the **only** file that saves the JWT into `sessionStorage`. On page refresh, **`App.tsx`** reads it via `getToken()` and calls **`GET /auth/me`** to keep the user logged in.

---

### Flow 2 — Raising a Leave / WFH / Expense Request
1. **`NewRequestPage.tsx`** mounts → calls **`GET /requests/form-options`** to load seeded `categories`, `holidays`, and user's `blockedRanges` from MongoDB (nothing hardcoded!).
2. As the user picks dates or types an amount, **`useDebounce(250ms)`** fires **`POST /requests/preview`**.
   - Backend **`requestCreationService.previewRequestPath()`** computes UTC working days via **`dateUtils.js`** (skipping Sat/Sun + DB holidays), evaluates the active **`Workflow`** rules via **`workflowService.evaluateWorkflowSteps()`**, and returns HTTP `200` with `steps[]`, `hasManager`, `canSubmit`, and `balanceAfter`.
   - **`ApprovalPathPreview.tsx`** draws the live path (sliding in conditional HR step with amber pulse when `days > 3` or `amount > ₹5,000`).
   - If `EMPLOYEE`/`MANAGER` has no `managerId`, the form is replaced by the **No Manager** card (`Request a manager` button for Employee). If caller is **`HR`**, no manager is required — it routes to all **other HR users**!
3. Clicking **`Submit request`** calls **`POST /api/v1/requests`**:
   - **`validate.js`** validates required fields, `reason <= 250`, `expenseDate <= today`, `startDate >= today` for Leave/WFH, `amount > 0`.
   - **`requestCreationService.createRequest()`** checks: workflow exists → no overlapping `PENDING/SENT_BACK/APPROVED` Leave/WFH → `workingDays > 0` → has manager (or another HR user exists).
   - For `LEAVE`, **atomically reserves `leavePending`** FIRST using `User.findOneAndUpdate({ _id, $expr: available >= days }, { $inc: { leavePending: days } })`. (If null → `400` insufficient balance!)
   - Atomically gets next running number (`#2041`) via **`Counter.findOneAndUpdate(..., { $inc: { value: 1 } }, { new: true, upsert: true })`**.
   - Inserts **`Request`** with a **snapshot copy** of `steps[]`, `currentStep: 1`, `version: 1`, `stepStartedAt: now`, `dueAt: now + step1.timeoutMinutes`. (If `Request.create` fails → **compensating rollback** decrements `leavePending` back!)
   - Calls **`auditService.recordAudit('SUBMITTED')`** and **`notificationService.createNotifications('ACTION_REQUIRED')`** (notifying manager + active delegate if any, or all other HR users).
4. RTK Query invalidates `['Requests', 'LeaveBalance', 'Dashboard']`, so `MyRequestsPage` and `DashboardPage` auto-refresh without manual reload.

---

### Flow 3 — Approving, Rejecting, Sending Back & Concurrent Conflict (`409`)
```mermaid
sequenceDiagram
    participant M1 as Approver Tab 1 (version 1)
    participant M2 as Approver Tab 2 (version 1)
    participant LC as requestLifecycleService.js
    participant DB as MongoDB (requests, users, auditEntries)

    M1->>LC: POST /requests/:id/actions { APPROVE, version: 1 }
    M2->>LC: POST /requests/:id/actions { APPROVE, version: 1 }
    LC->>DB: Tab 1: findOneAndUpdate({ _id, status:'PENDING', version:1 }, { $set:..., $inc:{version:1} })
    DB-->>LC: SUCCESS! (version is now 2)
    LC->>DB: If final LEAVE step: atomic $inc { leaveUsed: +days, leavePending: -days }
    LC->>DB: recordAudit('APPROVED') + notification
    LC-->>M1: 200 OK { request (version: 2) }

    LC->>DB: Tab 2: Request.findById(id) → sees version 2 !== 1!
    Note over LC: Version checked BEFORE auth!
    LC-->>M2: 409 Conflict { conflict: { actorName, actedAt, previousStep, currentStep, currentStatus } }
    M2->>M2: Opens ConflictNotice modal → "View latest" refetches GET /requests/:id
```
- **Why does `ConflictNotice` matter?** Two people (say a Manager and their Delegate, or two HR users) might open the same request at the same time. Only **one** action wins, leave balance changes **exactly once**, and the second person immediately sees *who* acted, *when*, and *what changed* — never a silent overwrite or confusing `403`.
- **On `REJECT` / `SEND_BACK`:** `comment` is **required** (max `300` chars; Submit button stays disabled until typed, per `Q6-B`). `leavePending` is released back to `available`.
- **On `SENT_BACK` Edit & Resubmit (`PUT /requests/:id`):** Owner edits details (type locked), server re-runs all checks, copies the **latest** workflow, resets to **Step 1**, re-reserves `leavePending`, increments `version`, and records `RESUBMITTED`.
- **On `APPROVED` Leave Cancel (`POST /requests/:id/cancel`):** Allowed **only** for `LEAVE` and **only** strictly before `startDate`. Atomically transitions to `CANCELLED` and decrements `leaveUsed` back.

---

### Flow 4 — Strict Same-Role Delegation & `"on behalf of"`
1. A **`MANAGER`** opens `/delegations` → calls `GET /users?picker=delegates` → receives **only other `MANAGER` users** (excluding self). An **`HR`** user receives **only other `HR` users**. **`ADMIN`** gets `403`.
2. **`POST /delegations`** validates: `startDate >= today`, `endDate >= startDate`, not self, **same role**, no overlapping existing delegation by the caller, and **BFS/DFS circular check** over overlapping active delegations (`A → B → A` rejected!).
3. During `[startDate, endDate]`, the delegate sees the delegator's items under **`Inbox → Delegated to me`**, sees the purple **`Acting on behalf of {name}`** banner on `RequestDetailPage`, and when they act, `AuditEntry.onBehalfOfId` records the delegator permanently.
4. Clicking **Remove** (`DELETE /delegations/:id`) sets `removedAt = now` (soft delete). Access stops **immediately**, while historical `"on behalf of"` audit entries stay untouched.

---

### Flow 5 — 15-Second Timeout Scheduler (`escalationJob.js`)
- Started in `server/index.js` (`setInterval` every `15s` with `.unref()`, cleanly stopped on `SIGINT`/`SIGTERM`, and **NOT** started during Jest tests!).
- Queries `Request.find({ status: 'PENDING', dueAt: { $lte: now } })`.
- Uses atomic conditional `Request.findOneAndUpdate({ _id, version, status: 'PENDING', dueAt: { $lte: now } })` so overlapping sweeps never double-fire.
- Checks `steps[currentStep - 1].escalated === false`:
  - **If there IS a next step:** moves `currentStep += 1`, assigns `approverId`/`approverRole` from the next step, restarts `dueAt = now + nextStep.timeoutMinutes * 60_000`, logs `ESCALATED`, and notifies next approver + requester.
  - **If there is NO next step:** **auto-approves** the request, atomically deducts Leave balance (or blocks cleanly with `SYSTEM_NOTE` if balance dropped too low), sets `dueAt: null`, logs `ESCALATED` + `SYSTEM_NOTE`, and notifies the requester!

---

### Flow 6 — Admin Workflows & Manager-Change Requests
- **`WorkflowBuilderPage.tsx` (`/admin/workflows/:type`):** Admin reorders steps (drag or Up/Down buttons), sets approver (`Reporting manager` or `Role: HR`), sets timeout (`min` or `hours`), sets optional condition (`Days > N` or `Amount > N`), and saves via `PUT /workflows/:id`. Unsaved changes trigger a leave-confirmation modal. Changes affect **only new or resubmitted requests**.
- **`UsersPage.tsx` (`/admin/users`):** Admin opens `UserEditDrawer` (`420px`), picks a role (blocked if demoting a manager who still has direct reports!), picks a manager via `ManagerTreePicker` (shows org hierarchy; self & descendants disabled with `"This user"` / `"Would loop"`), and sets `leaveTotal` (`>= leaveUsed`). Server re-validates loops by walking `managerId` pointers upward with a visited `Set`.
- **`ManagerRequestsPage.tsx` (`/admin/manager-requests`):** Employees with no manager (or wanting a change) submit `POST /manager-change-requests` (reason required, max `1` pending enforced by partial unique index). Admin approves (updates `managerId` for future requests only; in-progress requests stay with their current approver!) or rejects (comment required, `Q6-B`). **Both** employee and requested manager are notified either way.

---

## 5. Design Decisions Log (Why We Chose This vs. Alternatives)

| # | Decision | Why We Chose It | Other Options Considered & Trade-Off |
|---|---|---|---|
| 1 | **Standalone MongoDB + atomic `findOneAndUpdate({ version })` + compensating rollback** | Works on any standard local `mongod` with zero replica-set setup issues, while still guaranteeing 1 winner on races and exact-once balance updates. | *MongoDB replica-set transactions (`rs0`):* stronger multi-collection ACID, but harder local setup on Windows. *Mutex in Node memory:* breaks if you ever run 2 server instances. |
| 2 | **ESM (`"type": "module"`) in `server/`** | Matches the actual existing `server/package.json` & `server/index.js` boilerplate. | *CommonJS (`require`):* easier Jest setup historically, but would fight the repo boilerplate. |
| 3 | **Node built-in `crypto.scrypt` + `timingSafeEqual`** | Zero external dependency, no native C++ build errors on Windows, strong memory-hard salted KDF, constant-time compare prevents timing attacks. | *`bcrypt`/`bcryptjs`:* popular, but user/project forbade extra package when built-in `crypto` handles it. *SHA-256:* too fast (vulnerable to brute-force). *AES encryption:* wrong for passwords (reversible!). |
| 4 | **Plain JS validators & minimal deps (no `zod`, `helmet`, `cors`, `dotenv`, `nodemon`)** | Satisfies strict assignment dependency rules; Node 24 has `--env-file=.env` and `--watch` built in; tiny CORS middleware is 6 lines. | *`zod`/`joi`:* nicer schema DX, more third-party surface area. *`helmet`:* great default security headers in large prod apps. |
| 5 | **Snapshot `steps[]` onto each `Request`** | Editing a workflow later never breaks or rewrites history for already-running requests. | *Live join to `Workflow` collection:* causes bugs where a mid-flight request suddenly gains/loses steps or loses audit accuracy. |
| 6 | **`tokenHelper.ts` as single `sessionStorage` gateway** | One file to audit/swap to `HttpOnly` cookie or memory later; `sessionStorage` clears automatically when tab closes. | *`localStorage`:* persists forever across tabs/sessions (bigger XSS window). *Direct `sessionStorage.getItem` everywhere:* unmaintainable. |
| 7 | **JWT Bearer + fresh DB user lookup inside `authenticate`** | Stateless token transport + instant enforcement when Admin demotes a user's role or changes `managerId`. | *Trusting `role` purely inside JWT:* stale until token expires (security flaw after demotion!). *Server session store (Redis):* extra infra not needed here. |
| 8 | **Check `version` BEFORE authorization in `POST /requests/:id/actions`** | When Approver A wins Step 1, Approver B immediately gets **`409 Conflict`** explaining what changed instead of a confusing **`403 Forbidden`**. | *Auth first, version second:* causes slower approver to see "You are not allowed" after Step 1 already moved on. |
| 9 | **Strict same-role delegation (`MANAGER→MANAGER`, `HR→HR`, no `ADMIN`)** | Prevents privilege escalation (a Manager never inherits HR org-wide power) and keeps org responsibility clean. | *Cross-role delegation (`MANAGER↔HR`):* more flexible, but blurs role boundaries. |
| 10 | **Timeout rule: advance to next step; auto-approve if final step** | Directly implements the user's explicit SLA rule; keeps requests from stalling forever while giving every step its own timeline. | *Escalate up reporting line (stays `PENDING`):* safer for strict financial controls; chosen alternative trades strict manual sign-off for guaranteed SLA progression. |
| 11 | **Atomic `Counter` collection for `#2041` numbers** | Friendly human-readable IDs in UI/search/URLs with zero collision risk under parallel writes. | *MongoDB `_id` in UI:* ugly 24-hex strings. *`countDocuments() + 1`:* race condition + breaks if documents are ever deleted. |
| 12 | **Append-only `AuditEntry` collection** | Compliance-safe, queryable across the whole org (`Audit Explorer`), never grows a single `Request` document past MongoDB's 16 MB limit. | *Embedded array inside `Request`:* harder to query org-wide audit logs and mixes mutable/immutable data. |
| 13 | **Redux Toolkit + RTK Query (tag invalidation)** | Built-in caching, deduplication, loading/error flags, auto-refetch via tags, Redux DevTools debugging, zero manual `useEffect` race bugs. | *Raw `fetch` + `useEffect`:* repetitive boilerplate, stale UI after mutations. *React Query + Zustand:* great combo, but assignment specifically uses Redux Toolkit. |
| 14 | **Atomic Design + SCSS Modules + CSS Custom Properties** | Zero runtime CSS overhead, strict scoped class names, exact design tokens, future dark mode just swaps `:root` variables. | *Tailwind / MUI:* disallowed by styling rule (`CSS/SCSS` only) and less exact control over design-doc tokens. |
| 15 | **30s polling for Notification Bell & 15s `setInterval` for timeouts** | Simple, reliable, survives restarts (because `dueAt` is persisted in MongoDB!), zero extra infra. | *WebSockets / Socket.io:* instant push, but adds sticky-session/reconnection complexity not needed for approvals. *External cron/BullMQ:* great at multi-node scale, overkill for single server. |
| 16 | **HR self-requests route to all *other* HR users (+ `hr2@approveit.test`)** | Preserves the golden rule *"nobody can approve their own request"* even though HR users typically have no reporting manager. | *Allowing HR to self-approve:* huge compliance violation. *Forcing HR to have a manager:* unrealistic org chart. |
| 17 | **Submit disabled on ALL forms/dialogs until valid (`Q6-B`)** | Uniform rule matching Project PDF M5.4 strictly; prevents accidental empty submissions while still showing inline blur errors. | *Enabled on Reject/Send Back dialogs:* lets users click to reveal error, but contradicts the strict M5.4 rubric. |
| 18 | **Partial unique index on `managerRequests`** | Guarantees at the **database level** that two rapid clicks can never create 2 pending manager-change requests for the same employee. | *App-level `findOne()` check only:* vulnerable to TOCTOU (time-of-check to time-of-use) race condition. |

---

## 6. 2-Hour Review Live-Demo Cheat Sheet

### Demo Accounts (All use password **`Test@1234`**)
| Email | Role | Reports To | Name |
|---|---|---|---|
| `admin@approveit.test` | `ADMIN` | — | Dev Patel |
| `hr@approveit.test` | `HR` | — | Isha Rao |
| `hr2@approveit.test` | `HR` | — | Neha Verma |
| `manager1@approveit.test` | `MANAGER` | `hr@approveit.test` | Priya Nair |
| `manager2@approveit.test` | `MANAGER` | `hr@approveit.test` | Rahul Menon |
| `employee1@approveit.test` | `EMPLOYEE` | `manager1@approveit.test` | Alex Smith |
| `employee2@approveit.test` | `EMPLOYEE` | `manager1@approveit.test` | Jane Wilson |
| `employee3@approveit.test` | `EMPLOYEE` | `manager2@approveit.test` | Chris Jones |
| `employee4@approveit.test` | `EMPLOYEE` | `manager2@approveit.test` | Mei Tan |

### 10-Minute Live Demo Flow (Show Every Requirement)
1. **Health & Swagger:** Open `/health` (`UP`) and `/api-docs` (37 endpoints).
2. **Register + RBAC:** Register new user → show `EMPLOYEE` role with no manager → try visiting `/admin/users` → `/unauthorized` (and `403` in Network tab).
3. **No-Manager → Request Manager → Admin Approve:** Submit manager request → log in as `admin@approveit.test` → show `ManagerTreePicker` disabling self & loop → approve → both notified.
4. **Dynamic RequestForm + Live Preview:** Log in as `employee1` → show `Dec 21–25` = `4 working days` (Christmas skipped), overlap warning, `₹3,200` (1 step) vs `₹5,400` (2 steps adding HR!), submit.
5. **Multi-Step Approve & Balance Integrity:** Manager approves → `leavePending` stays held, `leaveUsed` unchanged → HR approves → `leaveUsed` increments **once**.
6. **Concurrent `409` Conflict:** Open same pending request in 2 tabs (e.g. `hr` and `hr2`, or Manager + Delegate) → approve in Tab 1 (`200`) → approve in Tab 2 (`409 ConflictNotice` modal → `View latest`).
7. **Send Back → Edit & Resubmit → Cancel Future Leave:** Send back w/ required comment → resubmit restarts Step 1 → approve → cancel before `startDate` → balance restored.
8. **Same-Role Delegation:** `manager1` delegates to `manager2` → show circular check error when reversed → `manager2` approves `"on behalf of"` → delete delegation (`204`) → access gone immediately.
9. **1-Minute Auto-Advance / Auto-Approve:** Admin sets a workflow step timeout to `1 min` in WorkflowBuilder → raise a new request → wait ~1 min without touching anything → show it moved to Step 2 (or auto-approved on final step) with `ESCALATED` audit entry!
10. **Oversight & Polish:** Show `Dashboard` (4 roles), `All Requests` filters, `Audit Explorer`, `NotificationBell` (mark read / read-all), Redux DevTools, responsive `375px / 768px / 1280px`, and `npm run test:coverage` (`>= 75%`).

---

## 7. 100 Interview & Code-Review Questions with Clear Answers

### A. Project Architecture, Domain & Roles (Q1–Q10)

**Q1. What problem does ApproveIt solve?**
It replaces untracked email/chat approval threads for Leave, WFH, and Expense requests with a configurable, auditable workflow engine enforcing deadlines, same-role delegation, leave-balance safety, and concurrency protection.

**Q2. Walk me through the four user roles and why Admin cannot raise or approve requests.**
`EMPLOYEE` raises/tracks requests and can request a manager; `MANAGER` approves assigned/delegated requests, delegates to peers, and raises own requests; `HR` handles HR approval steps, oversees all requests/audit, delegates to HR peers, and raises own requests (routed to other HR users); `ADMIN` manages workflows, users, reporting lines, and manager requests. Separating Admin (system configuration) from Approval/Requesting enforces **separation of duties** so the person defining the rules cannot bypass them for themselves.

**Q3. How is the codebase structured on the backend and why?**
Strict 4-layer architecture: `Routes → Controllers → Services → Models`. Routes only declare URLs, Swagger docs, and middleware. Controllers only extract `req` data and send `res` status codes. Services contain all business logic (making them easy to unit-test without HTTP). Models only define MongoDB schemas and indexes.

**Q4. How is the codebase structured on the frontend?**
Feature-based architecture paired with **Atomic Design**: `components/{atoms,molecules,organisms}` hold reusable UI bricks; `features/<domain>` hold Redux slices, RTK Query endpoints, and TS types; `pages/` compose them into routed screens; `services/api.ts` centralizes HTTP; `utils/tokenHelper.ts` isolates token storage.

**Q5. What is the difference between a request's `status` and the `ESCALATED` badge?**
A request has exactly **6 stored lifecycle statuses**: `PENDING`, `SENT_BACK`, `APPROVED`, `REJECTED`, `WITHDRAWN`, `CANCELLED`. `ESCALATED` is an **event** (recorded in `auditEntries` and shown as a badge on timelines) indicating a step timed out and auto-advanced/auto-approved. Keeping them separate preserves a clean finite state machine.

**Q6. What happens to in-progress requests when an Admin edits a workflow?**
Nothing! When a request is created, we **snapshot** the evaluated workflow steps into `request.steps[]`. Workflow edits only affect newly raised requests (and `SENT_BACK` requests when resubmitted, since resubmission restarts from Step 1).

**Q7. Who can view a specific request (`GET /requests/:id`)?**
The owner (`requesterId`), current/past approvers, active delegates covering the current step, **every `HR` user**, and **every `ADMIN` user**. Unrelated Employees and Managers receive `403 Forbidden`.

**Q8. How does an HR user raise their own request without breaking "no self-approval"?**
HR users do not need a reporting manager. When an HR user raises a request, the system checks that at least one *other* HR user exists (demo seeds `hr@approveit.test` and `hr2@approveit.test`) and routes the request to `approverRole: 'HR'` excluding `requesterId` from acting. If no other HR exists, raising is refused with `400`.

**Q9. Why do we have a `categories` and `holidays` collection instead of hardcoding arrays in React?**
Business data must live in the database so changing a leave category or holiday calendar requires zero frontend redeployment, and both client calendar display and server `calculateWorkingDays()` always agree from a single source of truth.

**Q10. How did you handle the separation between public and protected routes?**
Public routes: `/login`, `/register`, `/health`, `/unauthorized`, `*` (404). All app screens are wrapped in `ProtectedRoute` (requires authenticated session) and role-restricted screens are further wrapped in `RoleRoute` (redirects wrong roles to `/unauthorized`), backed by identical server-side `authenticate` + `authorize(...roles)` middleware.

---

### B. React 19, Hooks, Rendering & Performance (Q11–Q20)

**Q11. Why use functional components and hooks instead of class components?**
Hooks (`useState`, `useEffect`, `useMemo`, `useCallback`, custom hooks) let you reuse stateful logic cleanly (like `useDebounce`, `useListFilters`, `useDelayedLoading`) without wrapper hell, produce smaller bundles, and are the standard React 19 paradigm.

**Q12. How does `useDebounce` work, and why do you clean up its timer?**
It keeps a debounced copy of a fast-changing value (e.g., search text or preview form fields) and uses `setTimeout` inside `useEffect`. The cleanup function calls `clearTimeout(timer)` whenever the input changes or the component unmounts — preventing stale API calls on every keystroke and memory-leak warnings after navigation.

**Q13. What problem does `useDelayedLoading(isLoading, 150, 300)` solve?**
Fast responses (`<150ms`) never flash a jarring skeleton loader. If a load takes longer than `150ms`, the skeleton stays visible for at least `300ms` so it doesn't strobe on screen.

**Q14. Why do you lazy-load pages with `React.lazy` and `Suspense`?**
Route-based code splitting downloads each page's JS chunk only when visited — so an Employee never downloads the Admin `WorkflowBuilder` bundle on initial load, reducing initial load time.

**Q15. When should you use `useEffect` vs. computing a value directly during render?**
Compute derived values (like `leaveAvailable = total - used - pending` or filtered counts) **directly during render** (or `useMemo` if genuinely expensive). Reserve `useEffect` strictly for synchronizing with external systems: DOM listeners (`online`/`offline`, `J`/`K` keyboard keys, `Esc` modal close), timers, and focus management.

**Q16. How do you prevent stale closures inside event listeners like the `J`/`K` Inbox shortcut?**
Either include the dependencies in the `useEffect` dependency array (so the listener updates cleanly and removes the old one on cleanup) or read mutable values through a `useRef` synchronized on render.

**Q17. Why are `key` props important in lists like `ApprovalStepper` or `AuditTimeline`, and why avoid array index as `key`?**
React uses `key` to match items across renders. Using array index breaks state/animations when items are **reordered** (like steps inside `WorkflowBuilder`!) or filtered. Always use stable unique IDs (e.g., `step.id` or `audit.id`).

**Q18. How does React Error Boundary work, and what does it NOT catch?**
An Error Boundary catches JS errors thrown during rendering, lifecycle methods, and constructors of child components, displaying the `500 Something went wrong` screen instead of a white page. It does **not** catch async errors, event handler errors, or network/API failures (those are handled by RTK Query's `baseApi` error handler + `ToastContainer`).

**Q19. What triggers a React component to re-render?**
A change in its own `state`, a change in its `props`, a re-render of its parent (unless memoized with `React.memo`), or a change in a subscribed context/Redux selector (`useAppSelector`).

**Q20. How does `useListFilters` prevent stale filters when switching pages?**
It holds the list's search/filter/sort/page state scoped to the mounted page (or resets its slice on unmount via cleanup `useEffect`), so filtering `My Requests` to `Rejected` never leaks into `All Requests` or persists unexpectedly when returning later.

---

### C. TypeScript, Atomic Design, SCSS & Accessibility (Q21–Q30)

**Q21. Why use strict TypeScript without `any` for domain data?**
Strict typing catches mismatched API payloads, missing null checks (e.g., `managerId: string | null`), and invalid enum values at compile time instead of crashing live during evaluation. If you must accept an unknown error object, use `unknown` and narrow it with type guards.

**Q22. What is the difference between `interface` and `type` in TypeScript?**
Both describe object shapes. `interface` supports declaration merging and `extends`; `type` supports unions (`type RequestStatus = 'PENDING' | 'APPROVED' | ...`), intersections, and mapped/utility types (`Partial<T>`, `Pick<T, K>`, `Omit<T, K>`).

**Q23. Why does `StatusBadge` accept `RequestStatus | 'ESCALATED'` instead of adding `'ESCALATED'` to `RequestStatus`?**
Because `ESCALATED` is an **event**, not a stored request status. Using a union type at the presentation layer keeps the domain model mathematically honest while letting the UI badge component render all 7 visual pills cleanly.

**Q24. Explain Atomic Design using concrete ApproveIt examples.**
- **Atoms:** `Button`, `Input`, `StatusBadge`, `Avatar`, `SLARing` (no domain logic, reusable anywhere).
- **Molecules:** `FormField`, `FilterBar`, `Pagination`, `LeaveBalanceMeter`, `StatCard` (small functional groups).
- **Organisms:** `WorkflowBuilder`, `RequestForm`, `ApprovalStepper`, `AuditTimeline`, `ConflictNotice`, `NotificationBell` (feature-rich sections).
- **Pages:** `NewRequestPage`, `RequestDetailPage`, `InboxPage` (connect data/routing to organisms).

**Q25. Why SCSS Modules with CSS custom properties instead of plain global CSS?**
SCSS Modules automatically scope class names per component (preventing accidental style collisions like two `.card` classes clashing). CSS custom properties (`var(--bg-surface)`, `var(--primary-400)`) stay live in the browser at runtime — making theming/dark mode and consistent spacing trivial with zero runtime JS styling cost.

**Q26. How do you ensure responsive design across mobile (`375px`), tablet (`768px`), and desktop (`1280px`)?**
Breakpoint mixins (`<768px`, `768–1024px`, `>1024px`), CSS Grid/Flexbox fluid tracks (`minmax(0, 1fr)`), table-to-card transformation on mobile, top-nav → hamburger drawer (`<1024px`) → bottom tab bar (`<768px`), modals → full-screen sheets on mobile, and minimum `44×44px` tap targets.

**Q27. How does ApproveIt meet key WCAG 2.1 AA accessibility practices?**
Contrast ratios `>= 4.5:1` on all text pairs (dark ink on pastel fills gives `7.1:1`–`9.3:1`!), `3px` focus ring never removed, color never the sole indicator (badges pair dots/icons with text), semantic HTML (`<ol>` for stepper/timeline, `<time>` for timestamps, `aria-sort` on table headers, `aria-current="step"`), dialog focus traps + `Esc` close, `role="status"` vs `role="alert"` for toasts, and `aria-describedby` linking inline field errors.

**Q28. How does `@media (prefers-reduced-motion: reduce)` work in the app?**
When a user enables reduced motion in their OS, SCSS/CSS turns slides and fills into instant `80ms` fades, stops the `1.4s` skeleton shimmer, and replaces the animated toast countdown bar with a static timer label.

**Q29. How is `SLARing` drawn without an external chart library?**
With a lightweight inline **SVG** `<circle>` using `stroke-dasharray` and `stroke-dashoffset` driven by `timeLeft / timeoutMs`, switching color at `50%` (green → amber) and `15%` (amber → red), with a soft red halo when overdue (`+Xh`) and an accessible `aria-label` (e.g. `"22 hours left"`).

**Q30. Why keep all icons in `client/src/assets/icons/` instead of installing an icon library?**
The boilerplate already ships the exact 103 Lucide SVGs matching the design doc (`24px` grid, `1.5px` stroke, `currentColor`), so using them respects the minimal-dependency constraint and adds zero extra package weight.

---

### D. Redux Toolkit, RTK Query, Routing & Frontend Security (Q31–Q40)

**Q31. Why Redux Toolkit + RTK Query instead of plain React Context or `useState` + `fetch`?**
React Context re-renders every consumer whenever any value changes and has no built-in request caching/deduplication. RTK Query gives automatic caching, tag-based invalidation, loading/error states, polling (`30s` notification bell), and Redux DevTools inspection in far less code.

**Q32. What lives in Redux slices vs. RTK Query cache?**
**Server data** (requests, inbox, users, workflows, notifications, dashboard) lives in RTK Query cache. **Client-only UI state** (active tab, draft WorkflowBuilder steps + `isDirty`, keyboard-selected Inbox row, toast queue, authenticated user object) lives in Redux slices.

**Q33. Explain RTK Query tag invalidation with a concrete ApproveIt example.**
`GET /requests` provides tag `Requests`; `GET /leave-balance` provides `LeaveBalance`. When `POST /requests` succeeds, its mutation specifies `invalidatesTags: ['Requests', 'LeaveBalance', 'Dashboard']`. RTK Query automatically refetches all currently subscribed views carrying those tags — zero manual state patching!

**Q34. Why is `tokenHelper.ts` the only file allowed to call `sessionStorage`?**
Centralizing storage behind `getToken`, `setToken`, and `clearToken` prevents scattered storage bugs, guarantees consistent cleanup on logout/`401`, and lets you swap to memory-only storage or `HttpOnly` cookies in **one single file**.

**Q35. How does global `401` handling work in `services/api.ts`?**
A custom wrapper around `fetchBaseQuery` inspects every response. If `status === 401` (and it wasn't the `/auth/login` attempt itself), it calls `tokenHelper.clearToken()`, dispatches logout (resetting RTK Query cache via `baseApi.util.resetApiState()` so the next user never sees stale data!), shows an error toast, and redirects to `/login`.

**Q36. Why is resetting the RTK Query cache on logout critical for security?**
If User A logs out and User B logs in without reloading the tab, an uncleared cache could momentarily display User A's private requests or notifications!

**Q37. How does client-side validation interact with server-side validation?**
Client validation gives instant UX feedback (disabling Submit until valid per `Q6-B`, showing rules on blur). Server validation is the **real security boundary** (anyone can bypass the UI using curl/Postman/Swagger). Server `fieldErrors` are mapped right back onto the matching form fields.

**Q38. What happens if someone manually types `/admin/users` in the URL bar while logged in as an Employee?**
`RoleRoute` sees `user.role !== 'ADMIN'` and redirects them to `/unauthorized`. Even if they bypassed the React UI, calling `GET/PUT /api/v1/users` with an Employee JWT returns `403 Forbidden` from `authorize('ADMIN')` on the server.

**Q39. Why is the Login form designed to never show a skeleton loader?**
The Login page has no async data dependency before rendering — showing a skeleton would slow down perceived interactivity and look broken. Only its Submit button shows an inline spinner while authenticating.

**Q40. How does `NotificationBell` poll every 30 seconds without leaking after logout?**
RTK Query's `useGetNotificationsQuery(params, { pollingInterval: 30000, skip: !isAuthenticated })` automatically stops polling the moment `NotificationBell` unmounts or `isAuthenticated` becomes `false` — preventing endless `401` background calls.

---

### E. Node.js, ESM, Express & Middleware Layering (Q41–Q50)

**Q41. Why did we keep `"type": "module"` (ESM) in `server/`?**
It matches the existing boilerplate (`server/package.json` & `server/index.js`). With ESM, all relative imports require explicit `.js` extensions, and Jest runs with `NODE_OPTIONS=--experimental-vm-modules` and `transform: {}`.

**Q42. How does the Node.js event loop handle concurrent HTTP requests without multithreading?**
Node runs JS on a single main thread with non-blocking I/O (via libuv). While MongoDB executes a query or `crypto.scrypt` runs asynchronously on the thread pool, Node immediately picks up the next incoming request instead of blocking.

**Q43. Why use `asyncHandler` around Express controllers?**
In Express, unhandled rejected promises inside `async (req, res)` functions don't automatically reach `errorHandler` in older versions (Express 4). Wrapping controllers with `Promise.resolve(fn(req, res, next)).catch(next)` forwards every error cleanly to the central handler.

**Q44. What is the exact execution order of middleware in `server/src/app.js`?**
1. JSON body parser (`express.json()`)
2. Inline CORS & security-header middleware (`X-Content-Type-Options: nosniff`, `Access-Control-Allow-Origin` matching `CLIENT_ORIGIN`, handling `OPTIONS` preflight)
3. Swagger UI (`/api-docs`)
4. `/api/v1/*` route routers (each running `authenticate` → `authorize` → `validate` → `controller`)
5. `notFoundHandler` (`404` for unknown routes)
6. `errorHandler` (4-arg `(err, req, res, next)` middleware formatting the uniform JSON error envelope).

**Q45. Why must static Express routes like `/requests/form-options`, `/requests/inbox`, and `/requests/all` be declared BEFORE `/requests/:id`?**
Express matches routes top-to-bottom. If `/:id` comes first, Express treats the literal word `"inbox"` or `"all"` as an `:id` parameter and passes it to MongoDB, causing a `CastError` or `404`!

**Q46. How does your custom `validate(validatorFn, target)` middleware work without `zod`?**
It runs a plain JS validator on `req[target]` (`body`, `query`, or `params`), collecting `{ value, fieldErrors }`. If `Object.keys(fieldErrors).length > 0`, it responds `400` with `{ message: 'Validation failed', code: 'VALIDATION_ERROR', fieldErrors }`; otherwise it replaces `req[target]` with the sanitized `value` and calls `next()`.

**Q47. Why use a custom `AppError` class instead of `throw new Error(...)`?**
`AppError` attaches `statusCode`, `code`, `fieldErrors`, and optional `conflict` metadata — letting `errorHandler.js` distinguish intentional client errors (`400`, `401`, `403`, `404`, `409`) from unexpected server crashes (`500`, hiding internal stack traces in production!).

**Q48. Why does `server/index.js` stay separate from `server/src/app.js`?**
Separating Express app creation (`app.js`) from `connectDB()` / `app.listen()` (`index.js`) lets Jest + Supertest import `app` directly without binding to a fixed port or starting the `15s` escalation interval during tests.

**Q49. How does graceful shutdown work on `SIGINT` / `SIGTERM`?**
`server/index.js` calls `stopEscalationScheduler()` (clearing the `15s` `setInterval`), closes the HTTP server (`server.close()`), and calls `disconnectDB()` so in-flight requests finish cleanly and Node exits without dangling handles.

**Q50. Why keep `NODE_ENV`, `MONGO_URI`, `JWT_SECRET`, and `CLIENT_ORIGIN` in `.env` and validate them in `config/env.js`?**
Never hardcode secrets or environment-specific URLs in source control (`.env` is gitignored; `.env.example` documents required keys). Failing fast at startup when a required env var is missing beats failing mysteriously during the first API request.

---

### F. Authentication, Password Hashing (`crypto.scrypt`), JWT & RBAC (Q51–Q60)

**Q51. Why must passwords be *hashed*, never *encrypted*?**
Encryption is two-way (anyone who steals the key can decrypt every user's password). Hashing is one-way — even with full database + key access, the original password cannot be recovered.

**Q52. Why use `crypto.scrypt` with a random 16-byte salt instead of plain SHA-256?**
SHA-256 is designed to be super fast, letting attackers test billions of guesses per second on GPUs. `scrypt` is deliberately **slow and memory-hard**. A unique random **16-byte salt** per user ensures two users with the same password get completely different stored values (`saltHex:derivedKeyHex`), defeating rainbow tables.

**Q53. Why use `crypto.timingSafeEqual` instead of `===` when verifying passwords?**
Standard `===` stops comparing at the first mismatched character, leaking tiny timing differences that can be exploited in timing side-channel attacks. `crypto.timingSafeEqual` always takes constant time.

**Q54. How do you prevent privilege escalation during `POST /auth/register`?**
Never pass `req.body` directly into `User.create(req.body)` (mass assignment vulnerability!). Explicitly pick `{ fullName, email, passwordHash }` and hardcode `role: 'EMPLOYEE'`, `managerId: null`, `leaveTotal: 0`, `leaveUsed: 0`, `leavePending: 0`.

**Q55. Why return the exact same message (`"Invalid email or password"`) on wrong email vs. wrong password?**
Returning `"Email not found"` vs `"Wrong password"` enables **user enumeration**, letting attackers discover which accounts exist in the company.

**Q56. Why does `passwordHash` have `select: false` AND get stripped in `toUserDto`?**
Defense in depth! `select: false` ensures normal Mongoose queries never even pull the hash from MongoDB; only login explicitly requests `.select('+passwordHash')`. `toUserDto` acts as a second allowlist guaranteeing neither `passwordHash` nor `__v` ever leaks in JSON responses.

**Q57. What is inside the JWT payload, and why shouldn't you put sensitive data inside it?**
Only `{ sub: user.id, role: user.role }` plus standard `iat`/`exp` claims. JWTs are **Base64Url-encoded, NOT encrypted** — anyone with the token can decode and read the payload. Its signature only proves it wasn't tampered with.

**Q58. Why does `authenticate` still query MongoDB for the user on every request instead of trusting `req.user = decoded`?**
If an Admin demotes a Manager to Employee (or changes their `managerId`), trusting the JWT alone would let that user keep stale privileges until their token expired (`8h`). Loading fresh user fields enforces role/manager changes immediately.

**Q59. What is the difference between `401 Unauthorized` and `403 Forbidden`?**
`401` means *"I don't know who you are"* (missing, invalid, or expired token). `403` means *"I know who you are, and your role/ownership does not allow this action"* (e.g., Employee calling `PUT /users/:id`, or approving your own request).

**Q60. Why does `GET /auth/email-available` have a slight security trade-off in real-world systems?**
In production banking/consumer apps, email-availability checks can leak registered emails (user enumeration). For an internal enterprise assignment matching the design doc's instant Register UX, it's explicitly accepted — and in production you'd rate-limit it or move verification to an email link.

---

### G. MongoDB, Mongoose, Schema Design & Indexing (Q61–Q70)

**Q61. Why store `startDate`, `endDate`, and `expenseDate` as `'YYYY-MM-DD'` strings instead of `Date` objects?**
Leave dates represent calendar days, not instants in time. Storing `Date` timestamps introduces ugly IST/UTC off-by-one bugs (e.g. `Dec 25 00:00 IST` becoming `Dec 24 18:30 UTC`). Pure `'YYYY-MM-DD'` strings compare lexicographically and never shift across timezones!

**Q62. Why compute `leaveAvailable` (`leaveTotal - leaveUsed - leavePending`) instead of storing it as a 4th DB field?**
Storing derived data invites drift bugs where `leaveAvailable` disagrees with `leaveTotal - leaveUsed - leavePending`. Computing it inside `toUserDto` guarantees a single source of truth.

**Q63. How does the partial unique index on `managerRequests` work?**
`{ employeeId: 1 }` with `{ unique: true, partialFilterExpression: { status: 'PENDING' } }`. MongoDB lets an employee have many *historical* `APPROVED` or `REJECTED` manager requests, while making it physically impossible at the database layer to have two `PENDING` ones simultaneously (returns error code `11000` → mapped to `409`).

**Q64. Why store `AuditEntry` as its own collection instead of embedding `audit[]` inside `Request`?**
1. Easy org-wide querying/pagination in `Audit Explorer` (`GET /audit`) without scanning/unwinding huge nested arrays.
2. Logs non-request events too (`USER_UPDATED`, `DELEGATED`, `MANAGER_REQUEST_DECIDED`).
3. Strictly separates mutable request fields from append-only immutable compliance logs.

**Q65. What indexes should exist on `requests` and `notifications`, and why?**
- `requests`: unique `number`, `requesterId`, `status`, compound indexes like `{ approverId: 1, status: 1 }`, `{ status: 1, dueAt: 1 }` (speeds up the `15s` timeout scheduler query!).
- `notifications`: `{ userId: 1, readAt: 1, createdAt: -1 }` (makes bell unread count and dropdown list instant!).
- `auditEntries`: `{ requestId: 1, createdAt: 1 }` and `{ createdAt: -1 }`.

**Q66. What happens if MongoDB throws duplicate key error `11000` or `CastError` (invalid ObjectId)?**
`errorHandler.js` catches `err.code === 11000` and translates it to `409 Conflict` with a friendly message (never leaking raw Mongo internals). `CastError` on an invalid `:id` translates to `400` or `404` instead of crashing with `500`.

**Q67. Why is `seed.js` written to be idempotent (`upsert`)?**
Re-running `npm run seed` should safely refresh starter categories/holidays/workflows/demo users **without** creating duplicates or resetting the live `requestNumber` counter below already-created requests.

**Q68. What is the purpose of Mongoose `timestamps: true`?**
It automatically manages `createdAt` and `updatedAt` UTC timestamps on every document creation/update — powering `UPDATED` columns, date filters, and audit sorting without manual boilerplate.

**Q69. What is the difference between `populate()` and embedding/snapshotting in MongoDB?**
`populate()` performs a separate query to join referenced documents (great for current `fullName`/`email` of users). Snapshotting copies the data *at that moment* (essential for `request.steps[]` so future workflow edits never rewrite history!).

**Q70. Why does `DELETE /delegations/:id` set `removedAt = new Date()` (soft delete) instead of `deleteOne()`?**
Preserves historical accountability (we can still see past delegation windows in the `Past` tab and understand why a delegate acted on a request last month) while immediately removing access because active checks filter `removedAt: null`.

---

### H. Concurrency, Standalone Atomic Updates, Balance Safety & Idempotency (Q71–Q80)

**Q71. Why couldn't we just use `mongoose.startSession()` transactions?**
MongoDB multi-document transactions require a **replica set** (`mongod --replSet rs0`). Because the project runs on standard standalone MongoDB, we engineered **standalone-safe atomic single-document operations** (`findOneAndUpdate` + optimistic `version` + compensating rollback).

**Q72. Explain optimistic locking with `version` in ApproveIt.**
Every `Request` starts at `version: 1` and increments `version` on every change. When Approver A and Approver B both open the request at `version: 1` and click Approve simultaneously, both send `{ version: 1 }`. MongoDB executes `findOneAndUpdate({ _id, status: 'PENDING', version: 1 }, { $set: ..., $inc: { version: 1 } })` atomically on a single document. Exactly **one** succeeds (`200`, version becomes `2`); the other gets `null` → **`409 Conflict`**!

**Q73. Why must you check `version` BEFORE authorization inside `POST /requests/:id/actions`?**
Suppose Priya (Step 1) and Rahul (Delegate) both click Approve. Priya wins and advances Step 1 → Step 2 (`HR`). Now Rahul is no longer authorized for Step 2 (`HR`). Checking `version` **first** ensures Rahul receives **`409 Conflict` with the diff ("Priya approved it just now")** instead of a confusing **`403 Forbidden`**.

**Q74. How does reserving `leavePending` prevent overbooking leave across multiple pending requests?**
Suppose Alex has `5` available days and submits **two** 4-day Leave requests at once. Checking `available >= 4` in JS first would let both pass (TOCTOU race!). Instead, we run a single atomic MongoDB update:
`User.findOneAndUpdate({ _id, $expr: { $gte: [{ $subtract: ['$leaveTotal', { $add: ['$leaveUsed', '$leavePending'] }] }, days] } }, { $inc: { leavePending: days } })`.
MongoDB serializes writes to Alex's document, so only the **first** succeeds (`leavePending` becomes `4`), and the second sees only `1` day left and fails with `400`.

**Q75. What is a compensating rollback, and give two places ApproveIt uses it?**
Without multi-document transactions, if Step 1 succeeds and Step 2 fails, we explicitly undo Step 1:
1. **Raising Leave:** reserve `leavePending` first → if `Request.create()` fails, immediately `$inc: { leavePending: -days }`.
2. **Final Approval of Leave:** claim `Request` as `APPROVED` first → if conditional `User` balance deduction returns `null`, restore `Request` back to `PENDING` (`version + 1`) and return `409`.

**Q76. What is the honest trade-off of standalone atomic updates + rollback vs. true replica-set transactions?**
If the Node process literally loses power in the ~2 milliseconds between Step 1 and the compensating rollback, a tiny inconsistency could remain (solvable in production with a replica set / outbox reconciliation job). For a single-server standalone deployment, single-document atomic locks + rollback eliminate 99.99% of race bugs with zero infra complexity.

**Q77. How does `Counter.findOneAndUpdate({ name: 'requestNumber' }, { $inc: { value: 1 } }, { new: true, upsert: true })` prevent duplicate `#2041` numbers?**
`$inc` inside `findOneAndUpdate` is atomic inside MongoDB — even if 50 users submit requests in the exact same millisecond, every caller gets a guaranteed distinct sequential integer.

**Q78. Why is leave balance deducted ONLY on final approval — not on submission or Step 1?**
Because intermediate rejections, send-backs, or withdrawals shouldn't consume `leaveUsed`. Instead, `leavePending` holds the days while in flight, preventing double-spending while keeping `leaveUsed` accurate as truly *taken/approved* leave.

**Q79. Why is `POST /notifications/:id/read` idempotent?**
Setting `readAt` (only if `readAt === null`, or returning the already-read notification without error) means calling the endpoint twice produces the exact same safe end state.

**Q80. What prevents the `15s` `escalationJob` from double-advancing or double-approving a request if two sweeps overlap?**
Each sweep runs `Request.findOneAndUpdate({ _id, status: 'PENDING', version, dueAt: { $lte: now }, 'steps.<idx>.escalated': false }, ...)`. Because the lock flips `escalated: true` and increments `version` atomically, a second overlapping sweep finds nothing to modify.

---

### I. Workflow Engine, Delegation, Timeout Rule & Edge Cases (Q81–Q90)

**Q81. How does `evaluateWorkflowSteps(workflow, requestData)` decide which steps apply?**
It sorts `workflow.steps` by `order` and keeps every step where `condition === null` (unconditional) OR the condition matches (`field === 'DAYS'` checks `days > condition.value`; `field === 'AMOUNT'` checks `amount > condition.value`). Because at least one step is enforced to be unconditional, the resulting chain always has `>= 1` step.

**Q82. Why is `POST /requests/preview` needed if `GET /workflows` is Admin-only?**
Employees, Managers, and HR need to see their live approval path before submitting (`days > 3` or `amount > ₹5,000`), without exposing the Admin-only workflow configuration endpoints. `POST /requests/preview` evaluates the rules server-side and returns only the safe projected preview for *that* user's request.

**Q83. How does `calculateWorkingDays` work, and what edge cases does it catch?**
Iterates day-by-day in pure UTC from `startDate` to `endDate`, skipping `Saturday (6)`, `Sunday (0)`, and any `'YYYY-MM-DD'` in the `holidays` collection (e.g., `2026-12-25` makes Dec 21–25 equal **`4` working days**, not `5`!). Rejects `endDate < startDate`, `startDate < today`, and `days === 0` (weekend/holiday-only range).

**Q84. How do you test if two date ranges `[s1, e1]` and `[s2, e2]` overlap?**
`s1 <= e2 && s2 <= e1`! Since `'YYYY-MM-DD'` strings sort chronologically, string comparison is exact, inclusive of boundary dates (so `Dec 21–23` and `Dec 23–25` rightly overlap on `Dec 23`).

**Q85. Which request statuses block overlapping dates?**
`PENDING`, `SENT_BACK`, and `APPROVED`. `REJECTED`, `WITHDRAWN`, and `CANCELLED` requests are finished and immediately free their dates.

**Q86. How does reporting-line loop detection work in `PUT /users/:id`?**
Starting from the proposed `managerId`, walk upward (`current = user.managerId`) using a `visited` `Set`. If we ever encounter the target user's own `id`, accepting it would create a loop (`A → B → C → A`), so we reject with `400`! Both the visual `ManagerTreePicker` (disabling descendants with `"Would loop"`) and the server enforce this.

**Q87. How does circular delegation detection differ from reporting-line loop detection?**
Reporting lines are permanent, so loops are always forbidden. Delegations have **date ranges**, so we BFS/DFS through active (`removedAt: null`) delegations starting from `delegateId` **only following edges whose date range overlaps the proposed `[startDate, endDate]`**. That allows `A → B` in Jan and `B → A` in Feb, while blocking overlapping `A → B → A`!

**Q88. Why can't a Manager delegate to HR, or an Admin set a delegate?**
Per our strict same-role delegation policy: `MANAGER` delegates only to another `MANAGER`, `HR` delegates only to another `HR`, and `ADMIN` has no delegations (`403`) — preventing unintended cross-role privilege escalation.

**Q89. Walk through what happens when a `SENT_BACK` request is edited and resubmitted.**
The owner can edit details (request `type` is locked because each type has its own workflow). On `PUT /requests/:id`, the server re-validates dates/overlaps/balance, fetches the **latest** workflow, overwrites `steps[]` fresh starting at **Step 1** (prior approvals no longer count!), re-reserves `leavePending` for `LEAVE`, increments `version`, logs `RESUBMITTED`, and notifies Step 1 approver(s).

**Q90. Explain the exact timeout behavior (`C2`) for a 2-step Leave request (`Manager 1m → HR 1m`).**
When Step 1 (`Manager`) reaches `dueAt` with `escalated === false`: it marks Step 1 `AUTO_ADVANCED`, advances `currentStep` to **Step 2 (`HR`)**, restarts `dueAt = now + step2.timeoutMinutes`, logs `ESCALATED`, and notifies HR + requester. If Step 2 (`HR`, the final step) also reaches `dueAt` untouched: because there is **no next step**, the scheduler **auto-approves** the request, deducts Leave balance once atomically (or blocks cleanly with `SYSTEM_NOTE` if balance is too low), sets `dueAt: null`, logs `ESCALATED`, and notifies the requester!

---

### J. Testing, API Design, Swagger, Debugging & System Scaling (Q91–Q100)

**Q91. What is the difference between unit tests and integration tests in ApproveIt?**
**Unit tests** test small pure helpers in isolation (`dateUtils`, `password.js`, `pagination`, `validation.ts`, `useDebounce`, Redux slice reducers). **Integration tests** test multiple layers working together — e.g., Supertest hitting Express routes through middleware, services, and MongoDB (testing `401`, `403`, `409` concurrency races), or RTL rendering `RequestForm` with user interactions and assertions on what a real user sees.

**Q92. How did you reliably test concurrent double-approval in Jest + Supertest?**
Fire two requests simultaneously with `const [r1, r2] = await Promise.all([approve(req.id, 1), approve(req.id, 1)])`, assert statuses sorted equal `[200, 409]`, assert the `409` body includes `conflict` metadata, and query `User` to confirm `leaveUsed` increased by **exactly `days` once**!

**Q93. How do you test the `15s` timeout scheduler without waiting 60 seconds in Jest?**
Keep `runEscalationSweep(now)` exported separately from `setInterval`. Tests insert a request with `dueAt` in the past, call `await runEscalationSweep(new Date())`, and immediately assert Step 2 advancement or final-step auto-approval in milliseconds! And never start `setInterval` when importing `app.js` so Jest exits cleanly without hanging handles.

**Q94. What do the 4 Jest coverage metrics mean?**
- **Statements:** `%` of executable statements run.
- **Branches:** `%` of `if/else`, ternary, `&&`/`||`, `switch` paths taken (usually the hardest to reach `75%`!).
- **Functions:** `%` of declared functions called.
- **Lines:** `%` of source lines executed.
*(All four must be `>= 75%` on both client and server!)*

**Q95. Why is Swagger / OpenAPI (`/api-docs`) valuable beyond grading?**
It serves as live, interactive API documentation generated directly beside the Express routes — letting frontend teammates, evaluators, and QA inspect every endpoint's auth rules, request payload, status codes (`200`, `201`, `400`, `401`, `403`, `409`), and try requests right in the browser.

**Q96. How does `GET /requests/all` stay fast if the database grows to 100,000+ requests?**
Server-side pagination (`page`, `size` capped at `100`, `skip`/`limit`) prevents ever sending huge arrays to the browser. Add compound MongoDB indexes matching the most common filter combinations (`{ status: 1, type: 1, createdAt: -1 }`, `{ requesterId: 1, createdAt: -1 }`). For ultra-deep paging, switch from offset (`skip`) to **cursor-based pagination** (`createdAt < lastSeenCreatedAt`).

**Q97. If you scaled ApproveIt to run 3 backend server instances behind a load balancer, what would you change first?**
1. Upgrade MongoDB to a **replica set** for true multi-document ACID transactions.
2. Move the `15s` `escalationJob` out of the web process into a **single dedicated worker / distributed queue** (e.g., BullMQ + Redis) or keep a distributed lock so 3 servers don't waste cycles sweeping the same docs.
3. Add **structured logging + request correlation IDs**, rate limiting, and **WebSockets / SSE** for instant bell updates instead of `30s` polling.

**Q98. How would you debug a `409 Conflict` or leave-balance bug reported in production?**
1. Pull the request's `#number` in **`Audit Explorer`** (`/audit`) — inspect the exact chronological sequence of `SUBMITTED`, `APPROVED`, `ESCALATED`, `SYSTEM_NOTE`, `actorId`, `onBehalfOfId`, and timestamps.
2. Check server logs for the `version` mismatch / rollback log.
3. Cross-check `sum(APPROVED future/past LEAVE days)` against `user.leaveUsed` and `sum(PENDING/SENT_BACK LEAVE days)` against `user.leavePending`.

**Q99. How do you verify your frontend has zero leaked tokens, zero raw `fetch` calls, and zero `any` types?**
Run quick codebase searches:
- `sessionStorage` should match **only** `client/src/utils/tokenHelper.ts` (+ its test).
- `fetch(` / `axios` should match **only** RTK Query's `services/api.ts`.
- `bcrypt` / `zod` / `helmet` should return **zero** matches in `server/package.json`.
- `npm run build` (`tsc`) confirms strict TypeScript passes cleanly.

**Q100. If you had one more week to improve ApproveIt, what would you build next?**
1. **True replica-set transactions** (or outbox pattern) + dead-letter alerting for any failed balance reconciliation.
2. **Dark mode toggle** (CSS custom properties are already prepared in `_tokens.scss`!).
3. **Parallel approvers** (multiple required approvers on one step) & **Analytics page** (median wait heatmap, rejection rate by type, slowest approvers).
4. **Email / Slack webhook notifications** alongside the in-app bell, plus **file attachments** (expense receipts stored in S3/blob storage with signed URLs).
5. **Refresh-token rotation + `HttpOnly; Secure; SameSite=Strict` cookies** inside `tokenHelper.ts` / auth service to harden against XSS completely.

---

## 8. Bonus: 100 Tech Stack Interview Questions (Basics → Medium → Hard)

> General interview questions covering every technology used in ApproveIt — ordered **Basic → Medium → Hard** within each category so you can revise systematically for any 2-hour panel.

### A. JavaScript Fundamentals (TS-Q1 to TS-Q10)

**TS-Q1 (Basic). What is the difference between `var`, `let`, and `const`?**
`var` is function-scoped and hoisted initialized to `undefined` (allows redeclaration). `let` and `const` are block-scoped, hoisted into the Temporal Dead Zone (TDZ — accessing before declaration throws `ReferenceError`), and cannot be redeclared in the same scope. `const` prevents reassignment of the binding (not mutation of an object's properties).

**TS-Q2 (Basic). What is the difference between `==` and `===`?**
`==` performs loose equality with type coercion (`'5' == 5` is `true`, `null == undefined` is `true`). `===` performs strict equality checking both type and value (`'5' === 5` is `false`). Always prefer `===`.

**TS-Q3 (Basic). Explain `null` vs `undefined`.**
`undefined` means a variable has been declared but not assigned a value (or a missing property/parameter). `null` is an intentional assignment meaning "no value". `typeof undefined === 'undefined'`, while `typeof null === 'object'` (historic JS quirk).

**TS-Q4 (Basic). What are `map`, `filter`, and `reduce`?**
All are non-mutating array higher-order methods: `map` transforms each item into a new array of the same length; `filter` returns a subset matching a predicate; `reduce` folds all items into a single accumulated value (number, object, array, etc.).

**TS-Q5 (Medium). What is a closure? Give a practical use case.**
A closure is a function that remembers and accesses variables from its outer lexical scope even after the outer function has returned. Practical uses: debouncing (`useDebounce` keeping `timerId` inside scope), private state/memoization, and event-handler factories.

**TS-Q6 (Medium). Explain `Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any`.**
- `Promise.all`: resolves when all succeed, **rejects immediately** on the first rejection.
- `Promise.allSettled`: waits for all and returns `{ status, value | reason }` for each (never rejects).
- `Promise.race`: settles with whichever promise settles first (fulfilled or rejected).
- `Promise.any`: resolves with the first **fulfilled** promise (rejects only if all fail with `AggregateError`).

**TS-Q7 (Medium). Explain hoisting and the Temporal Dead Zone (TDZ).**
During creation phase, JS registers declarations in memory before executing code. Function declarations are fully hoisted (callable before definition). `var` is initialized to `undefined`. `let`/`const` are hoisted but uninitialized until their line runs — the period before that is the TDZ.

**TS-Q8 (Hard). Walk through the JavaScript Event Loop (Call Stack, Microtasks, Macrotasks).**
1. Synchronous code executes on the **Call Stack**.
2. Async callbacks wait in queues: **Microtask Queue** (`Promise.then/catch/finally`, `queueMicrotask`, `await` continuations) and **Macrotask Queue** (`setTimeout`, `setInterval`, I/O).
3. Whenever the Call Stack empties, JS drains **ALL** microtasks first before picking **one** macrotask, then drains microtasks again. That's why `Promise.resolve().then(...)` always runs before `setTimeout(..., 0)`.

**TS-Q9 (Hard). How does `this` binding work in regular functions vs arrow functions?**
Regular functions determine `this` dynamically based on how they are called (default/global, implicit object dot, explicit `call`/`apply`/`bind`, or `new`). Arrow functions have **no own `this`** — they lexically inherit `this` from the enclosing scope and cannot be rebound with `call`/`bind` or used with `new`.

**TS-Q10 (Hard). What is the difference between shallow copy and deep copy, and how do you deep-clone safely?**
Shallow copy (`{ ...obj }`, `Object.assign`) copies only top-level properties; nested objects still share references. Deep copy duplicates nested structures recursively — modern JS provides `structuredClone(obj)` (handles Dates, Maps, Sets, circular refs; does not clone functions).

---

### B. TypeScript (TS-Q11 to TS-Q20)

**TS-Q11 (Basic). Why use TypeScript over plain JavaScript?**
Static type checking catches property typos, null/undefined bugs, and mismatched API contracts at compile time, improves IDE autocomplete/refactoring, and makes large multi-person codebases self-documenting.

**TS-Q12 (Basic). What is the difference between `any`, `unknown`, and `never`?**
- `any`: disables type checking completely (unsafe!).
- `unknown`: type-safe top type — you must narrow/validate it (`typeof`, `in`, type guard) before using it.
- `never`: represents values that never occur (functions that always throw/loop forever, or exhaustive `switch` checks).

**TS-Q13 (Basic). What are union (`|`) and intersection (`&`) types?**
Union (`A | B`) means a value can be **either** `A` or `B` (e.g., `RequestStatus | 'ESCALATED'`). Intersection (`A & B`) combines **both** shapes into one type containing all properties of `A` and `B`.

**TS-Q14 (Medium). Explain generics with an example.**
Generics let you write reusable, type-safe components or types parameterized by type variables — e.g., `interface PaginatedResponse<T> { items: T[]; page: number; size: number; totalItems: number; totalPages: number; }`. Using `PaginatedResponse<RequestDTO>` preserves exact typing on `items`.

**TS-Q15 (Medium). Name 5 useful TypeScript utility types.**
- `Partial<T>` (all fields optional)
- `Required<T>` (all fields required)
- `Pick<T, K>` (select subset of keys)
- `Omit<T, K>` (exclude keys)
- `Record<K, V>` (object dictionary mapping keys `K` to values `V`, e.g., `Record<string, string>` for `fieldErrors`).

**TS-Q16 (Medium). What is type narrowing / discriminated unions?**
Discriminated unions share a literal tag field (e.g., `{ type: 'LEAVE'; days: number } | { type: 'EXPENSE'; amount: number }`). Checking `if (req.type === 'LEAVE')` narrows the type automatically so TypeScript knows `req.days` exists inside that branch.

**TS-Q17 (Medium). Explain `readonly`, `as const`, and enums vs union literals.**
`readonly` prevents mutating object/array fields at compile time. `as const` freezes a literal into its narrowest readonly literal type. String union literals (`'ADMIN' | 'HR'`) emit zero runtime JS and tree-shake cleanly compared to numeric TS `enum`s.

**TS-Q18 (Hard). What is a custom type guard (`value is Foo`)?**
A function returning a type predicate tells TS what type a variable holds when it returns `true` — e.g., `function isApiError(err: unknown): err is ApiError { return typeof err === 'object' && err !== null && 'message' in err; }`.

**TS-Q19 (Hard). Explain structural typing vs nominal typing in TypeScript.**
TypeScript is **structurally typed** ("duck typing"): two types are compatible if they have the same shape/properties, even with different names. Nominal languages (Java/C#) require matching declared type names/inheritance.

**TS-Q20 (Hard). What happens to TypeScript types at runtime?**
TypeScript **erases all types during compilation** — zero type checks exist in the browser at runtime! That's why runtime validation (plain JS validators on the backend + response guards on unknown errors) is still mandatory.

---

### C. React 19 & Hooks (TS-Q21 to TS-Q30)

**TS-Q21 (Basic). What is the Virtual DOM and reconciliation?**
React keeps a lightweight in-memory tree of UI elements. When state/props change, React computes the new tree, **diffs** it against the previous tree (reconciliation), and batches only the minimal real DOM updates needed.

**TS-Q22 (Basic). What is the difference between `props` and `state`?**
`props` are read-only inputs passed from a parent component. `state` is mutable data owned and managed by the component itself; updating state triggers a re-render.

**TS-Q23 (Basic). What are controlled vs uncontrolled form inputs?**
**Controlled:** React state is the single source of truth (`value={email} onChange={...}`), enabling live validation, strength meters, and disabled submit buttons. **Uncontrolled:** the DOM holds the value and you read it on submit via a `ref`.

**TS-Q24 (Medium). Explain `useEffect` dependency array variants.**
- No array: runs after **every** render.
- Empty array `[]`: runs **once** on mount (and cleanup on unmount).
- `[a, b]`: runs on mount and whenever `a` or `b` changes (compared via `Object.is`).

**TS-Q25 (Medium). What is the difference between `useMemo` and `useCallback`?**
`useMemo(() => compute(), [deps])` caches the **computed value**. `useCallback(fn, [deps])` caches the **function reference** itself (equivalent to `useMemo(() => fn, [deps])`). Both are only worthwhile when passing stable props to `React.memo` children, effect dependencies, or avoiding genuinely expensive calculations.

**TS-Q26 (Medium). Why do we use `useRef`?**
1. To access a real DOM node imperatively (focusing the first invalid input on error, trapping focus in a modal).
2. To persist mutable values across renders **without triggering a re-render** (e.g., timer IDs, previous values).

**TS-Q27 (Medium). What are the Rules of Hooks?**
1. Only call hooks at the **top level** (never inside loops, conditions, or nested functions) so React can track them by call order.
2. Only call hooks from React function components or custom hooks.

**TS-Q28 (Hard). Why does React 18/19 StrictMode invoke `useEffect` twice in development?**
To surface missing cleanup bugs immediately! If mounting → cleaning up → remounting causes duplicate listeners, double timers, or broken requests, StrictMode exposes the leak before production.

**TS-Q29 (Hard). Explain prop drilling, Context API, and composition (`children`).**
Prop drilling passes props through intermediate components that don't use them. You can avoid it via **component composition** (`children`/slot props — best for layout like `AppShell`), **Context API** (great for low-frequency globals like theme/locale), or **Redux Toolkit** (best for frequently updated shared/server state).

**TS-Q30 (Hard). What causes wasted re-renders and how do you optimize them correctly?**
Causes: parent re-rendering, new inline object/function props passed to memoized children, giant Context objects changing often, or overly broad Redux selectors. Fix: **measure first** (React DevTools Profiler), co-locate state near where it's used, use fine-grained selectors, split contexts, and apply `React.memo`/`useMemo`/`useCallback` strategically (not blindly everywhere).

---

### D. Redux Toolkit, RTK Query & Routing (TS-Q31 to TS-Q40)

**TS-Q31 (Basic). Explain the core Redux data flow.**
UI event → **`dispatch(action)`** → **Reducer** (pure function producing next immutable state) → **Store** notifies subscribers → React component re-renders via **`useSelector`**.

**TS-Q32 (Basic). Why must reducers be pure functions?**
Given the same `(state, action)`, a reducer must always return the same next state with zero side effects (no API calls, no `Math.random()`, no mutating inputs directly) so updates are predictable and time-travel debugging works.

**TS-Q33 (Medium). How does Redux Toolkit let you write `state.count += 1` safely?**
RTK uses **Immer** internally inside `createSlice` — it wraps `state` in a Draft Proxy, records your mutations, and produces a brand-new immutable state object under the hood.

**TS-Q34 (Medium). What is the difference between `createAsyncThunk` and RTK Query?**
`createAsyncThunk` manages async lifecycle actions (`pending/fulfilled/rejected`), but you still write loading/error state and caching yourself. **RTK Query** automates caching, deduplication, polling, tag invalidation, and generated React hooks (`useGetRequestsQuery`).

**TS-Q35 (Medium). Explain how RTK Query deduplicates requests.**
If three components on the same page simultaneously call `useGetAuthMeQuery()`, RTK Query checks its cache key and sends **only one** HTTP request, sharing the result across all three subscribers.

**TS-Q36 (Medium). What is `provideTags` vs `invalidatesTags` in RTK Query?**
Queries declare `providesTags` (labeling cached data, e.g., `'Requests'` or `{ type: 'Requests', id }`). Mutations declare `invalidatesTags`; on success, RTK Query marks matching tags stale and automatically refetches active queries.

**TS-Q37 (Hard). What is the difference between optimistic updates and pessimistic updates?**
**Optimistic:** update UI cache *immediately* before server responds, and roll back on error (feels instant, e.g., liking a post). **Pessimistic:** wait for server confirmation before updating state (safer for critical data like **approvals and leave balances** — what ApproveIt uses!).

**TS-Q38 (Basic). What is the difference between `<Link>`/`useNavigate` and `<a href>` in React Router?**
`<a href>` triggers a full browser page reload (losing all JS/Redux memory state). `<Link>` and `useNavigate` use the HTML5 History API to swap components client-side instantly without reloading.

**TS-Q39 (Medium). What is the difference between path params (`/requests/:id`) and query params (`/requests?status=PENDING&page=2`)?**
Path params identify a **specific resource** (`:id`). Query params filter, sort, search, or paginate a **collection** and make URLs shareable/bookmarkable.

**TS-Q40 (Hard). What is Redux middleware, and how would you write a simple logger or error middleware?**
Middleware sits between `dispatch(action)` and the reducer: `const middleware = store => next => action => { ... return next(action); }`. RTK Query uses middleware to manage cache lifetimes, and you can intercept rejected actions globally to trigger error toasts.

---

### E. HTML, CSS, SCSS & Accessibility (TS-Q41 to TS-Q50)

**TS-Q41 (Basic). Explain the CSS Box Model and `box-sizing: border-box`.**
Every element consists of **content + padding + border + margin**. With default `content-box`, `width: 100px` plus `padding: 20px` renders as `140px`. With `box-sizing: border-box`, padding and border are included inside `100px` — making layouts dramatically more predictable.

**TS-Q42 (Basic). When should you use Flexbox vs CSS Grid?**
**Flexbox** is **1-dimensional** (a single row *or* column — navbars, button rows, centering). **CSS Grid** is **2-dimensional** (rows *and* columns simultaneously — dashboard KPI grids, 2-column form+preview layouts).

**TS-Q43 (Basic). Explain CSS specificity order.**
`!important` > Inline `style=""` > ID (`#id`) > Class / attribute / pseudo-class (`.btn`, `:hover`) > Element / pseudo-element (`div`, `::before`). SCSS Modules keep selectors flat (single class), avoiding specificity wars.

**TS-Q44 (Medium). Explain `position: static | relative | absolute | fixed | sticky`.**
- `static`: normal document flow.
- `relative`: offset from its normal spot; creates positioning context for `absolute` children.
- `absolute`: removed from flow; positioned relative to nearest positioned ancestor.
- `fixed`: relative to the viewport (toasts, modals, bottom tab bar).
- `sticky`: acts `relative` until a scroll threshold (`top: 0` navbar, `top: 88px` preview card), then sticks!

**TS-Q45 (Medium). What is the difference between `px`, `rem`, `em`, `%`, and `vw/vh`?**
`px` is fixed; `rem` scales relative to the root `<html>` font-size (best for accessible typography); `em` scales relative to parent font-size; `%` scales relative to parent dimension; `vw/vh` scale to viewport width/height.

**TS-Q46 (Medium). Explain SCSS variables (`$var`) vs CSS custom properties (`--var`).**
SCSS `$var` is compiled away at build time (cannot change in the browser!). CSS custom properties `--var` live in the DOM at runtime, cascade through inheritance, and can be switched dynamically (e.g., `[data-theme="dark"]` or responsive tokens).

**TS-Q47 (Medium). What is `z-index` and a stacking context?**
`z-index` controls front-to-back order only for positioned/flex/grid items **within the same stacking context**. Properties like `opacity < 1`, `transform`, or `isolation: isolate` create a *new* stacking context — explaining why a dropdown sometimes unexpectedly renders behind a header!

**TS-Q48 (Basic). Why use semantic HTML (`<button>`, `<nav>`, `<main>`, `<label>`, `<ol>`) instead of clickable `<div>`s?**
Semantic elements give free keyboard accessibility (`Enter`/`Space`), screen-reader roles/names, focus handling, and better SEO/maintainability.

**TS-Q49 (Medium). What is the difference between `aria-label`, `aria-labelledby`, and `aria-describedby`?**
- `aria-label`: provides an invisible accessible name string (e.g., icon-only close button `"Close dialog"`).
- `aria-labelledby`: points to another element's ID whose text is the label (e.g., modal title).
- `aria-describedby`: points to supplemental help or **inline error text** read right after the label.

**TS-Q50 (Hard). What is a focus trap and why must every modal/drawer implement one?**
When a modal opens, keyboard `Tab` / `Shift+Tab` must cycle **only inside the modal** (never tabbing into background buttons behind the scrim), pressing `Esc` must close it, and focus must return to the button that opened it.

---

### F. Node.js & Runtime Internals (TS-Q51 to TS-Q60)

**TS-Q51 (Basic). What is Node.js and why is it good for I/O-heavy REST APIs?**
Node.js is a server-side JavaScript runtime built on Chrome's V8 engine and `libuv`. Because I/O (database queries, network calls, file reads) is non-blocking, a single Node process handles thousands of concurrent API requests efficiently without spawning a thread per request.

**TS-Q52 (Basic). What is the difference between synchronous and asynchronous functions?**
Synchronous code blocks the main thread until it finishes (freezing all other users' requests!). Asynchronous code starts an operation, lets Node serve other requests, and resumes via a Promise/`async-await` when ready.

**TS-Q53 (Basic). What is the difference between `CommonJS` (`require`) and `ES Modules` (`import`)?**
`CommonJS` loads modules synchronously at runtime using `require`/`module.exports`. `ES Modules` (`"type": "module"` in `package.json`) use static `import`/`export` syntax (enabling tree-shaking and top-level `await`), and relative imports must include `.js` extensions in Node.

**TS-Q54 (Medium). What is `package.json` vs `package-lock.json`, and `dependencies` vs `devDependencies`?**
`package.json` declares allowed semver ranges (e.g., `^4.21.0`). `package-lock.json` pins the **exact** installed tree so every teammate/CI machine gets identical packages. `dependencies` run in production (`express`, `mongoose`); `devDependencies` are only for dev/testing (`jest`, `supertest`).

**TS-Q55 (Medium). Explain semantic versioning (`MAJOR.MINOR.PATCH`).**
- `PATCH` (`1.2.3 → 1.2.4`): backwards-compatible bug fixes.
- `MINOR` (`1.2.3 → 1.3.0`): backwards-compatible new features (`^` allows these).
- `MAJOR` (`1.2.3 → 2.0.0`): breaking changes.

**TS-Q56 (Medium). Explain Node.js `process.nextTick`, `setImmediate`, and `setTimeout(..., 0)`.**
`process.nextTick` runs immediately after the current operation, before the Promise microtask queue drains. `setImmediate` runs in the **check** phase right after I/O polls. `setTimeout(..., 0)` runs in the **timers** phase (minimum ~1ms).

**TS-Q57 (Medium). What is the difference between CPU-bound and I/O-bound work in Node.js?**
**I/O-bound** (DB queries, HTTP requests) waits on external systems — Node excels at this. **CPU-bound** (heavy loops, image resizing, large JSON parsing) blocks the single JS thread — offload heavy CPU work to `worker_threads` or a separate service.

**TS-Q58 (Hard). What does `timer.unref()` do in `escalationJob.js`?**
Calling `.unref()` on a `setInterval` handle tells Node.js *"don't keep the event loop alive solely for this timer"* — so if the HTTP server closes (or during shutdown/tests), Node can exit cleanly without hanging.

**TS-Q59 (Hard). How does Node's built-in `crypto.scrypt` avoid blocking the event loop?**
The asynchronous form `crypto.scrypt(password, salt, keylen, callback)` runs the expensive memory-hard hashing on `libuv`'s background worker thread pool (default 4 threads), keeping the main event loop responsive for other HTTP requests.

**TS-Q60 (Hard). What causes memory leaks in Node.js apps?**
Unbounded global caches/arrays growing forever, forgotten `setInterval` timers, unremoved event listeners (`EventEmitter`), or holding references to large `req`/`res` objects in closures. Detect with `--inspect` + Chrome DevTools heap snapshots.

---

### G. Express & REST API Design (TS-Q61 to TS-Q70)

**TS-Q61 (Basic). What is REST, and name the main HTTP methods and their meanings.**
- `GET`: read resource (safe, idempotent)
- `POST`: create resource / trigger action (generally not idempotent)
- `PUT`: replace/update full resource (idempotent)
- `PATCH`: partially update resource
- `DELETE`: remove resource (idempotent)

**TS-Q62 (Basic). List the most common HTTP status codes.**
`200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `429 Too Many Requests`, `500 Internal Server Error`, `503 Service Unavailable`.

**TS-Q63 (Basic). What is Express middleware?**
A function `(req, res, next)` that runs between receiving the request and sending the response — it can inspect/modify `req`/`res`, end the request early (e.g., `401`), or call `next()` to continue.

**TS-Q64 (Medium). How does Express distinguish error-handling middleware from normal middleware?**
By **arity (parameter count)** — error-handling middleware takes **4 parameters**: `(err, req, res, next)`. Calling `next(err)` skips all normal middleware and jumps straight to the next 4-argument handler.

**TS-Q65 (Medium). What is CORS, and why does it happen only in browsers (not Postman/curl)?**
Cross-Origin Resource Sharing is a **browser security policy** (Same-Origin Policy) blocking JS on `http://localhost:5173` from reading responses from `http://localhost:5000` unless the server explicitly sends `Access-Control-Allow-Origin` headers. Postman/curl are not browsers, so they skip CORS.

**TS-Q66 (Medium). What is an `OPTIONS` preflight request?**
Before sending cross-origin requests with custom headers (like `Authorization: Bearer ...`) or `PUT`/`DELETE`/JSON, browsers automatically send an `OPTIONS` request asking the server if those methods/headers are permitted (`204 No Content` with `Access-Control-Allow-Methods` & `Access-Control-Allow-Headers`).

**TS-Q67 (Medium). What does "idempotent" mean in REST APIs?**
Calling the same request **once or multiple times** leaves the server in the **exact same state** (e.g., `DELETE /delegations/:id`, `POST /notifications/:id/read`, `PUT /workflows/:id`).

**TS-Q68 (Medium). Why version REST APIs (`/api/v1/...`)?**
Allows introducing breaking payload changes in `/api/v2` later without breaking existing frontend clients, mobile apps, or integrations still using `/api/v1`.

**TS-Q69 (Hard). Explain offset pagination (`skip`/`limit`) vs cursor pagination.**
**Offset (`page`, `size`):** simple (`skip = (page - 1) * size`), supports jumping to page 5, **but** slows down on huge offsets (`skip(100000)`) and can skip/duplicate rows if new items are inserted mid-scroll. **Cursor (`createdAt < last`):** consistently fast (`O(log N)` with index) and stable under concurrent inserts, ideal for infinite scroll.

**TS-Q70 (Hard). What security headers should an API include even without `helmet`?**
`X-Content-Type-Options: nosniff` (stops MIME-sniffing), `X-Frame-Options: DENY` (anti-clickjacking), `Referrer-Policy: no-referrer`, disabling `X-Powered-By` (`app.disable('x-powered-by')`), and strict `Access-Control-Allow-Origin` (never `*` with credentials!).

---

### H. MongoDB & Mongoose (TS-Q71 to TS-Q80)

**TS-Q71 (Basic). SQL (Relational) vs NoSQL (MongoDB) — when do you choose each?**
**SQL (Postgres/MySQL):** rigid schema, heavy multi-table joins, complex financial ACID transactions. **MongoDB:** flexible/document-shaped data (like a `Request` with embedded snapshotted `steps[]`), fast reads of whole aggregates, horizontal sharding.

**TS-Q72 (Basic). What is the difference between MongoDB and Mongoose?**
**MongoDB** is the database server itself. **Mongoose** is an ODM (Object Data Modeling) library in Node that adds schemas, validation, hooks, `populate()`, casting, and convenient query methods on top of the MongoDB driver.

**TS-Q73 (Basic). What are `find()`, `findOne()`, `findById()`, and `lean()`?**
- `find()`: returns an array of all matches.
- `findOne()` / `findById()`: returns the first match or `null`.
- `.lean()`: skips hydrating full Mongoose documents and returns plain fast JS objects (great for read-only list endpoints!).

**TS-Q74 (Medium). What is a MongoDB index, and what is the cost of adding too many?**
An index is a B-tree structure letting MongoDB locate matching docs in `O(log N)` instead of doing a full collection scan (`COLLSCAN`). **Cost:** extra RAM/disk storage and slightly slower writes (`insert`/`update`/`delete`) because every index must be updated too.

**TS-Q75 (Medium). Explain the ESR rule for compound MongoDB indexes.**
Order fields in a compound index as: **E**quality (`status: 'PENDING'`) → **S**ort (`dueAt: 1`) → **R**ange (`createdAt >= ...`). Following ESR minimizes scanned keys and avoids expensive in-memory sorts.

**TS-Q76 (Medium). What is the MongoDB Aggregation Pipeline?**
A multi-stage data-processing framework (`$match`, `$group`, `$sort`, `$lookup`, `$project`, `$count`) running inside the database — ideal for `GET /dashboard/summary` (e.g., counting requests by `type` and `status` without loading every document into Node RAM!).

**TS-Q77 (Medium). Explain `$inc`, `$set`, `$push`, `$pull`, and `$expr` update operators.**
- `$set`: updates specific fields.
- `$inc`: atomically adds/subtracts a number (safe under concurrency!).
- `$push` / `$pull`: adds/removes items from arrays.
- `$expr`: allows comparing two fields **inside the same document** in a query filter (used in ApproveIt's balance check!).

**TS-Q78 (Hard). What is the difference between optimistic locking and pessimistic locking?**
**Optimistic:** assume conflicts are rare; include a `version` check on write (`findOneAndUpdate({ _id, version })`) and fail the loser with `409 Conflict` (no waiting locks!). **Pessimistic:** acquire an exclusive DB lock while reading/editing, blocking other writers until released (risks deadlocks and lower throughput).

**TS-Q79 (Hard). Explain ACID properties and how MongoDB supports them.**
**A**tomicity (all-or-nothing), **C**onsistency (rules/constraints hold), **I**solation (concurrent ops don't corrupt each other), **D**urability (committed writes survive crashes). MongoDB guarantees ACID **automatically on every single document** (even standalone!). Multi-document ACID requires replica-set transactions.

**TS-Q80 (Hard). What is the N+1 query problem and how do you avoid it in MongoDB?**
Querying a list of 20 requests (`1` query) and then running `User.findById(r.requesterId)` inside a loop (`20` extra queries = `N+1`). Fix with `.populate()`, a single `$in` batch lookup (`User.find({ _id: { $in: ids } })`), or `$lookup`.

---

### I. Web Security, Auth & HTTP (TS-Q81 to TS-Q90)

**TS-Q81 (Basic). Authentication vs Authorization.**
**Authentication** verifies *who you are* (login + JWT). **Authorization** verifies *what you are allowed to do* (RBAC role checks + ownership checks like "only owner can withdraw").

**TS-Q82 (Basic). Explain the 3 parts of a JWT (`header.payload.signature`).**
1. **Header:** algorithm (`HS256`) & type (`JWT`).
2. **Payload:** claims (`sub`, `role`, `iat`, `exp`) — Base64Url-encoded, **readable by anyone!**
3. **Signature:** `HMAC_SHA256(base64(header) + "." + base64(payload), JWT_SECRET)` — proves authenticity and detects tampering.

**TS-Q83 (Medium). `localStorage` vs `sessionStorage` vs `HttpOnly` Cookie for storing JWTs.**
- `localStorage`: survives tab close & browser restart; **vulnerable to XSS**.
- `sessionStorage`: scoped to a single tab and clears when closed; still **vulnerable to XSS** (ApproveIt isolates it inside `tokenHelper.ts`).
- `HttpOnly; Secure; SameSite` Cookie: **JS cannot read it (safe from XSS!)**, requires CSRF protection (mitigated by `SameSite=Lax/Strict`).

**TS-Q84 (Medium). What is XSS (Cross-Site Scripting) and how does React protect against it?**
XSS injects malicious JS into a page (e.g., inside a request reason `<script>...</script>`). React automatically **escapes** rendered JSX strings (`{req.reason}`), neutralizing HTML tags. Danger occurs only if you use `dangerouslySetInnerHTML` or unvalidated `href="javascript:..."`.

**TS-Q85 (Medium). What is CSRF (Cross-Site Request Forgery)?**
Tricking a victim's browser into sending an authenticated request (with automatic cookies) to your site from an attacker's site. APIs using `Authorization: Bearer` headers (not auto-sent cookies) are inherently immune to classic CSRF; cookie-based apps defend with `SameSite` + CSRF tokens.

**TS-Q86 (Medium). What is NoSQL Injection and how do you prevent it?**
Passing untrusted objects into MongoDB queries, e.g. `{ email: { "$ne": "" } }` to bypass login! Prevent by validating that inputs are strictly **strings/primitives** (`typeof email === 'string'`) in plain JS validators before querying.

**TS-Q87 (Hard). What is Mass Assignment, and give an ApproveIt example?**
Trusting `req.body` directly in `Model.create(req.body)` or `findByIdAndUpdate(id, req.body)`. An attacker sending `{ role: 'ADMIN', leaveTotal: 999 }` on `/auth/register` would hijack the system! Prevent by **explicitly allowlisting fields**.

**TS-Q88 (Hard). What is a TOCTOU (Time-of-Check to Time-of-Use) vulnerability?**
Checking a condition (`if (available >= 4)`) in one step and mutating state (`available -= 4`) in a separate step — allowing two parallel requests to both pass the check! Fix with **atomic conditional DB writes** (`$expr` + `$inc`) or partial unique indexes.

**TS-Q89 (Hard). Why do JWTs make immediate "force logout" hard, and what are the solutions?**
Because JWTs are stateless, a stolen valid token still works until `exp`. Solutions: short expiry (`15 min`) + refresh tokens stored in DB, a token `revocation`/denylist (Redis), or a `tokenVersion` integer on `User` checked inside `authenticate`.

**TS-Q90 (Hard). What is the Principle of Least Privilege?**
Give every user, role, API endpoint, and database query the **minimum** access needed — e.g., `GET /users?picker=managers` returns only `{ id, fullName, email, role }`, never other users' leave balances or password hashes.

---

### J. Testing (Jest, RTL, Supertest), Git & Debugging (TS-Q91 to TS-Q100)

**TS-Q91 (Basic). Explain the AAA pattern in tests.**
**Arrange** (set up data/mocks/rendered component) → **Act** (call function / click button / send HTTP request) → **Assert** (verify output, DOM state, status code, DB change).

**TS-Q92 (Basic). What is the difference between `jest.fn()`, `jest.spyOn()`, and `jest.mock()`?**
- `jest.fn()`: creates a standalone mock function tracking calls/args/return values.
- `jest.spyOn(obj, 'method')`: wraps an existing method so you can assert calls (and optionally mock it), restorable afterward.
- `jest.mock('./module')`: replaces an entire module's exports.

**TS-Q93 (Basic). What is React Testing Library's golden rule?**
*"Test your software the way your users use it."* Query by **accessible role/label/text** (`getByRole('button', { name: 'Submit request' })`, `getByLabelText(/email/i)`), simulate real events with `userEvent`, and avoid testing internal state or CSS class names.

**TS-Q94 (Medium). `getBy` vs `queryBy` vs `findBy` in React Testing Library.**
- `getBy*`: **throws immediately** if not found (assert something **IS** present).
- `queryBy*`: returns **`null`** if not found (assert something is **NOT** present: `expect(queryByText(...)).not.toBeInTheDocument()`).
- `findBy*`: **async** (waits/polls until found, great for API responses after click).

**TS-Q95 (Medium). Why do Jest tests sometimes hang with "Jest did not exit one second after the test run has completed"?**
Open handles! Common causes: unclosed Mongoose connection (missing `afterAll(() => disconnectDB())`), an active `setInterval` (`escalationJob`), or an open HTTP server. Diagnose with `jest --detectOpenHandles`.

**TS-Q96 (Medium). Why is `beforeEach` / `afterEach` cleanup important for deterministic tests?**
Shared mutable DB rows or mocks cause tests to pass individually and fail randomly in different orders (**flaky tests**). Every test must set up its own data and clean up after itself.

**TS-Q97 (Basic). Explain `git merge` vs `git rebase` and `git fetch` vs `git pull`.**
- `merge`: joins two branches preserving history with a merge commit. `rebase`: replays your branch commits linearly on top of target (never rebase shared branches like `main`!).
- `fetch`: downloads remote commits without changing your working branch. `pull`: `fetch` + `merge` (or `--rebase`).

**TS-Q98 (Medium). What is the difference between `git reset --soft`, `--mixed`, and `--hard`?**
- `--soft HEAD~1`: undoes commit, keeps changes **staged**.
- `--mixed HEAD~1` (default): undoes commit & unstages, keeps files in working tree.
- `--hard HEAD~1`: **deletes** working-tree edits permanently (use with caution!).

**TS-Q99 (Hard). How do you diagnose a slow page or failing API call in Chrome DevTools?**
1. **Console:** JS runtime errors, React hydration/key/state warnings.
2. **Network:** exact status code, request payload, response JSON, CORS headers, TTFB/duration (filter `Fetch/XHR`).
3. **Application:** verify `sessionStorage` token presence (and absence after logout!).
4. **React / Redux DevTools:** inspect component props, wasted re-renders, dispatched actions, RTK Query cache tags.

**TS-Q100 (Hard). What makes a project "production-ready" beyond working features?**
Automated CI pipeline (lint + typecheck + tests + coverage gate), structured logging & monitoring/alerts, graceful shutdown & health/readiness probes, secret management, input validation & security headers, DB backups & migration strategy, rollback plan, and clear documentation (`README` + Swagger).
