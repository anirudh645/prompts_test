# ApproveIt — Master Prompt Pack Execution Order

> **Purpose:** Run these 22 self-contained prompt files **one by one in exact order** inside any AI coding assistant (even stateless / restricted AIs with no repo access, no images, and no prior conversation memory). Every prompt carries its own tech stack, existing boilerplate constraints, exact file paths, design tokens, visual specs, API contracts, and schemas.

> **Scope Confirmed:** Strictly **Milestones 1–5** (`Q13-A`). No Brownie (`B-1`–`B-5`) prompts are included, though SCSS uses CSS custom properties so dark mode can be layered later.

---

## Execution Checklist (01 → 21)

| # | Prompt File | Type | What It Creates / Verifies | Milestones / FRs / ACs |
|---|---|---|---|---|
| 01 | `01-project-setup-and-design-system.md` | Setup | Env files, MongoDB `rs0` config, Express skeleton + response/error/pagination helpers + Swagger `/api-docs` + server Jest setup; client SCSS CSS custom properties + tokens + `Inter` + Vite/Jest config + core Atomic primitives | M1.1, M1.2 foundation |
| 02 | `02-m1-backend-auth-and-health-build.md` | Build | `User` model, `GET /health`, `POST /auth/register`, `GET /auth/email-available`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`, JWT + role + validation + global error middleware, Supertest/Jest tests | M1.1, M1.2, M1.3, M1.4, FR-01..FR-04 |
| 03 | `03-m1-frontend-shell-auth-guards-build.md` | Build | `tokenHelper`, RTK Query `baseApi`, `toastSlice` + `ToastContainer`, `authSlice`, `ProtectedRoute`/`RoleRoute`, `AppShell`/`NavBar` + mobile drawer/tabs, `LoginPage`, `RegisterPage`, `HealthPage`, `Unauthorized`/`404`/`500`/`Offline`, RTL tests | M1.1..M1.4, FR-01..FR-04, FR-28, M5.4 |
| 04 | `04-m1-verify-and-debug.md` | Verify | Visual, API, RBAC, token, validation, responsive & coverage audit for Milestone 1 | M1 ACs |
| 05 | `05-m2-backend-models-seed-workflows-build.md` | Build | Models (`workflows`, `categories`, `holidays`, `counters`, `requests`, `auditEntries`, `managerRequests`, `notifications`, `delegations`), `seed.js` (2026 starter holidays incl. Dec 25, categories, 3 workflows, demo users incl. `hr2@approveit.test`), `/workflows` CRUD + audit/notification services, tests | M2.1, FR-05..FR-07 |
| 06 | `06-m2-backend-users-and-manager-requests-build.md` | Build | `GET /users`, `PUT /users/:id` (role, reporting-line loop check, `leaveTotal >= leaveUsed`), `GET /leave-balance`, `POST/GET /manager-change-requests`, `POST /manager-change-requests/:id/decision`, tests | M2.3, FR-08..FR-10 |
| 07 | `07-m2-backend-requests-and-preview-build.md` | Build | `GET /requests/form-options`, `POST /requests/preview`, `POST /requests` (atomic `#2041` counter, step snapshot, working days skipping weekends+holidays, overlaps, balance, HR self-request routing), `GET /requests`, `POST /requests/:id/withdraw`, tests | M2.2, FR-11..FR-14 |
| 08 | `08-m2-frontend-workflows-users-and-manager-requests-build.md` | Build | `WorkflowsListPage`, `WorkflowBuilderPage` (pipeline, drag + Up/Down, inline editor, redlines, unsaved guard), `UsersPage` + `UserEditDrawer` + `ManagerTreePicker`, `ManagerRequestsPage` + dialogs, tests | M2.1, M2.3, FR-05..FR-10 |
| 09 | `09-m2-frontend-my-requests-and-new-request-build.md` | Build | RTK Query endpoints + `useDebounce` + effect cleanup, `FilterBar` + `Pagination` (`[10, 20, 50]`), `MyRequestsPage` (table → mobile cards, no checkboxes), `NewRequestPage` (`RequestForm`, `DateRangeCalendar`, `LeaveBalanceMeter`, live `ApprovalPathPreview`, no-manager blocked + `RequestAManagerDialog`), tests | M2.2, M2.4, FR-11..FR-14 |
| 10 | `10-m2-verify-and-debug.md` | Verify | Visual, workflow evaluation, reporting-line loop, request validation, RTK Query cache & coverage audit for Milestone 2 | M2 ACs |
| 11 | `11-m3-backend-approval-engine-concurrency-build.md` | Build | Request lifecycle service, `GET /requests/:id` (incl. `requesterContext` for approvers), `PUT /requests/:id` (Sent Back edit/resubmit), `POST /requests/:id/cancel`, `GET /requests/inbox`, `POST /requests/:id/actions` (MongoDB transaction + optimistic `version` → `409` w/ conflict diff, atomic balance deduct/restore), `GET /requests/:id/history`, tests | M3.1, M3.2, M3.4, FR-14..FR-20 |
| 12 | `12-m3-backend-delegations-and-escalation-build.md` | Build | `GET/POST/DELETE /delegations` (strict same-role: Manager→Manager, HR→HR, no Admin; no past/self/overlapping circular), 15 s timeout scheduler (**advance to next step; if no next step, auto-approve** w/ transactional balance deduct), tests | M3.3, FR-21..FR-23 |
| 13 | `13-m3-frontend-inbox-and-request-detail-build.md` | Build | `InboxPage` (`Waiting | Delegated | Decided`, `J`/`K`+`Enter`, SLA rings), `RequestDetailPage` (`RequesterContextCard`, `ApprovalStepper`, `SLARing`, `AuditTimeline`, `RoleAwareActionBar`), Decision dialogs (`Q6-B` disabled when invalid, quick chips, `300` chars), Sent Back resubmit, Withdraw/Cancel dialogs, `ConflictNotice`, tests | M3.1, M3.2, M3.4, FR-14..FR-20, FR-22 |
| 14 | `14-m3-frontend-delegations-build.md` | Build | `DelegationsPage` (`Active & scheduled | Past`, `NewDelegationModal` w/ circular error, `DelegationTimeline` Gantt, remove action, mobile cards), tests | M3.3, FR-21 |
| 15 | `15-m3-verify-and-debug.md` | Verify | Visual, multi-step lifecycle, concurrent `409` race test, balance atomicity, delegation, escalation & coverage audit for Milestone 3 | M3 ACs |
| 16 | `16-m4-backend-dashboard-oversight-notifications-build.md` | Build | `GET /dashboard/summary`, `GET /requests/all`, `GET /audit`, `GET /notifications` (`readAt`), `POST /notifications/:id/read`, `POST /notifications/read-all`, tests | M4.1, M4.2, M4.4, FR-24..FR-28 |
| 17 | `17-m4-frontend-dashboards-build.md` | Build | `DashboardPage` (Employee, Manager incl. recent team requests & team week grid, HR/Admin w/ Admin-only strip), `StatCard` (real DB numbers + optional static sparklines), `LeaveBalanceMeter`, quick actions, tests | M4.1, FR-26 |
| 18 | `18-m4-frontend-all-requests-audit-and-notifications-build.md` | Build | `AllRequestsPage`, `AuditExplorerPage` (split table + side History panel), `NotificationBell` (dropdown + 30 s polling + `Mark all read`), `NotificationsPage` (`/notifications`), Redux DevTools verification, tests | M4.2, M4.3, M4.4, FR-24, FR-25, FR-27, FR-28 |
| 19 | `19-m4-verify-and-debug.md` | Verify | Visual, role-aware dashboard, oversight filters, bell polling, toast queue, Redux state & coverage audit for Milestone 4 | M4 ACs |
| 20 | `20-m5-frontend-hardening-states-validation-responsive-build.md` | Build | Unified `FilterBar` across 5 lists, global `SkeletonLoader` (`150ms`/`300ms`/reduced motion), `EmptyState`/`ErrorState`/`OfflineBanner`, `375`/`768`/`1280px` responsive + `44×44px` audit, centralized validation (`Q6-B` disabled everywhere, blur+submit, server field errors), `README.md` + coverage report | M5.1..M5.4, FR-29, FR-30 |
| 20b | `20b-test-coverage-gap-closer.md` | Test | Dedicated client & server Jest coverage audit + gap-closing test suites (`>= 75%` statements/branches/functions/lines) + README coverage tables | All M1–M5 testing ACs |
| 21 | `21-m5-verify-and-debug.md` | Verify | Final pre-evaluation audit: all 72 unique slides, all 37 API endpoints in Swagger, demo accounts rehearsal, `≥ 75%` Jest coverage on client & server, clean git check | All M1–M5 ACs |

---

## Key Confirmed Decisions (Locked In Across All Prompts)

- **Server module system & minimal dependencies:** `server/` uses **ESM (`"type": "module"`)** with `import`/`export` and explicit `.js` relative imports (Jest runs with `transform: {}` + `NODE_OPTIONS=--experimental-vm-modules`). **Do NOT install `zod`, `helmet`, `express-rate-limit`, `cors`, `dotenv`, `nodemon`, or `bcrypt`/`bcryptjs`** — use plain JS validators, tiny CORS & security-header middleware, Node 24 built-in `--env-file=.env` / `--watch`, and Node built-in `crypto.scrypt`.
- **Pagination & `StatusBadge` defaults:** `page = 1` (1-indexed), `size = 10` (max `100`, UI options `[10, 20, 50]`), default sort `-createdAt` (allowlisted). `StatusBadge` accepts `status: RequestStatus | 'ESCALATED'` (keeping `RequestStatus` strictly to the 6 stored statuses).
- **Delegation (strict same-role):** **NO delegate for `ADMIN` (`403`)**. `MANAGER` can ONLY delegate to another `MANAGER`. `HR` can ONLY delegate to another `HR`.
- **Roles (`C1-B`):** `EMPLOYEE`, `MANAGER`, `HR` can raise requests (`POST/GET /requests`). `ADMIN` cannot raise or approve requests (no `My Requests` / `+ New Request` / `Inbox` nav links). Approver types are strictly `REPORTING_MANAGER` and `HR_ROLE`.
- **Timeout rule (`C2`):** Every 15 s, if a step times out (`dueAt <= now`, `escalated === false`): **move to the next step in the workflow** (restarting countdown for that step's timeout); **if there is no next step, automatically APPROVE the request** (deducting Leave balance atomically in the same MongoDB transaction!).
- **Visibility (`C3-A`):** Owner, current/past approver, active delegate, **every `HR`**, and **every `ADMIN`** can view a request.
- **HR's own requests:** Route to all other `HR` users (second demo HR account `hr2@approveit.test` included in seed).
- **Working days & holidays:** Weekends + seeded 2026 starter holiday list (`holidays` collection, editable in `server/src/scripts/seed.js`, includes `2026-12-25`) are excluded.
- **Validation limits:** Password = `8+` chars, upper + lower case, number, symbol. Request `reason`/`description` = max **`250`** chars. Approve/Reject/Send back comments = max **`300`** chars. Expense date cannot be in the future. Leave/WFH start today or later.
- **Submit button rule (`Q6-B`):** Submit buttons stay **disabled** on **ALL** forms and dialogs — **including Reject and Send Back** — until valid. Errors display on `blur` and on server rejection.
- **Approval Path Preview (`Q1-A`):** Included via `POST /requests/preview` before submitting.
- **Comments (`Q3-A`):** No standalone Comments tab; only action comments displayed in `AuditTimeline`.
- **Requester Context (`Q7-A`):** Included in `GET /requests/:id` for approvers (`leaveAvailable`, `approvedThisYear`, `rejectedCount`, `overlappingTeammates`).
- **Notifications (`Q5-A`):** `readAt` timestamp (`null` = unread) on `notifications` collection, `POST /notifications/{id}/read`, `POST /notifications/read-all`, 30 s polling, + dedicated `/notifications` page.
- **Transactions (`Q10-A`):** MongoDB transactions (local single-member replica set `rs0`) + optimistic `version` check returning `409 Conflict` with diff metadata.
- **Table checkboxes (`G-16`):** Omitted (no bulk action function). Human-readable running `#2041` `number` via `counters` collection.
- **Minor UI (`Q12-A`):** `J`/`K` + `Enter` row selection in Inbox, page sizes `[10, 20, 50]`, static quick-reply chips (`Dates clash with release`, `Needs the bill`, `Check with HR`), amber dot on avatar = on leave today.
- **Repo boilerplate (`Q9`):** Build directly on the existing `client/` (Vite + React + TS + `.oxlintrc.json` + `src/assets/{avatars,backgrounds,brand,icons,illustrations}`) and `server/` (Express JS) repo; do not modify `.github/`, `Dockerfile`, `nginx.conf`, `default.conf`, or `bypass`.
