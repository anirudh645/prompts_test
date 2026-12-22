# ApproveIt — UI Architecture, Contracts & Traceability Map

> **Status:** ✅ **Phase 2 COMPLETE — 13/13 Clarification Gate items resolved (incl. `Q6-B`: Submit disabled on all forms & dialogs until valid).**
> **Inputs:**
> - [design-context.md](file:///d:/Hashedin_University/react_node/docs/design-context.md) (78/78 files inspected; 72 unique slides + 6 duplicates)
> - [ApproveIt_Project_Document (1).pdf](file:///d:/Hashedin_University/react_node/ApproveIt_Project_Document%20(1).pdf)
> - [ApproveIt decisions document.pdf](file:///d:/Hashedin_University/react_node/ApproveIt%20decisions%20document.pdf)

---

## 1. Tech Stack & Project Layout

| Layer | Technology | Notes |
|---|---|---|
| Frontend | React 19, TypeScript 5.x, Vite, React Router, Redux Toolkit + RTK Query, SCSS + CSS custom properties | Functional components & hooks only; no `any` for domain data; Atomic Design |
| Frontend Icons & Font | Existing `client/src/assets/icons/` (103 Lucide SVGs) + `Inter` font | Built on existing boilerplate (`hu-reactnode-final-assignment-rchoud...`); preserve `.github/`, `Dockerfile`, `nginx.conf`, `default.conf`, `bypass`, `client/src/assets/*` |
| Frontend Testing | Jest + React Testing Library (`≥ 75%` coverage) | Separate Jest config for Vite client; keep `.oxlintrc.json` intact |
| Backend | Node.js 24 LTS (26 LTS accepted), Express, **ESM JavaScript (`"type": "module"`)** | Layering: `Routes → Controllers → Services → Models`; explicit `.js` imports; plain JS validators (NO `zod`/`helmet`/`cors`/`dotenv`/`nodemon`/`express-rate-limit`) |
| Database | MongoDB 8.x + Mongoose (**standalone — NO replica set / NO transactions**) | 10 collections; optimistic `version` conditional `findOneAndUpdate` + atomic `$inc` balance updates + compensating rollback |
| Auth & Docs | JWT Bearer token + **Node.js built-in `crypto.scrypt`** (random 16-byte salt + `timingSafeEqual`; **NO `bcrypt`/`bcryptjs`**) + `swagger-ui-express` (`/api-docs`) | Token stored exclusively via `tokenHelper` (`getToken`, `setToken`, `clearToken`) in `memory` or `sessionStorage` |
| Backend Testing | Jest + Supertest (`≥ 75%` coverage) | Unit + API integration tests |

---

## 2. Shared Component Library (Atomic Design)

### Atoms (`client/src/components/atoms/`)
- `Button` — Variants: `primary`, `secondary`, `ghost`, `danger`, `success`; sizes: `sm`, `md`, `lg`; states: `default`, `hover`, `focus`, `loading` (inline spinner), `disabled`; icon-only support (`44×44px` min tap target).
- `Input`, `Textarea`, `Select` — Height `42px`, leading/trailing icon slot, error state (`circle-alert` + inline helper), disabled lock icon, char counter (**`250`** for request reason/description, **`300`** for approve/reject/send-back comments — `Q4-B`).
- `PasswordInput` (`PasswordToggle`) — Show/hide eye toggle + optional 4-segment strength meter & rules checklist (`8+`, upper+lower, number, symbol).
- `NumberStepper` — `< value >` control (leave days, balance, timeout).
- `Checkbox`, `Radio`, `Toggle`, `SegmentedControl` — `Leave | WFH | Expense`, `min | hours`, theme toggle (if B-1 included).
- `StatusBadge` — 7 states (`Pending`, `Approved`, `Rejected`, `Sent Back`, `Withdrawn`, `Cancelled`, `Escalated`), 2 sizes, dot + label (color never sole indicator).
- `RoleBadge` — `Employee`, `Manager`, `HR`, `Admin` with matching icon.
- `RequestTypeBadge` — `Leave`, `Work from home`, `Expense claim`.
- `FilterChip` — Selectable / active removable (`×`).
- `Avatar` & `AvatarStack` — Initials fallback, 6 deterministic pastel hash colors, optional amber `on leave` dot (`G-18` confirmed).
- `Badge` / `CountBadge` — Unread count (`9+` cap), step count.
- `Tooltip`, `Keycap`, `Divider`.
- `LoadingSpinner`, `Skeleton` — `1.4s` shimmer loop; stops under `prefers-reduced-motion`; `150ms` show delay, `300ms` min display.
- `SLARing` — Circular gauge (`46px` stepper / `56px` lists / `40px` tables), green `>50%`, amber `15–50%`, red `<15%`, overdue `"+Xh"` + red halo, accessible text alternative.
- `StepperNode` — 7 states (`Done`, `Current`, `Upcoming`, `Escalated`, `Sent back`, `Rejected`, `Skipped`).

### Molecules (`client/src/components/molecules/`)
- `FormField` — Label + required asterisk + control + helper/error (`aria-describedby`).
- `SearchableSelect` (`ManagerPicker`) — Search input + avatar/name/email/role rows + checkmark.
- `DateRangeCalendar` — Mon–Sun grid, range selection, `Today` outline, `Holiday` amber dot (seeded Deloitte holidays), red hatched overlap warning.
- `FilterBar` — Debounced search (`useDebounce`, `/` hint), status pills, type/role/employee/date dropdowns, active removable chips, `Clear`, result count. Mobile opens bottom sheet (`Show N results`).
- `Pagination` — Server-side (`Showing 11–20 of 48`, `< 1 2 3 ... N >`, page-size selector **`[10, 20, 50]`** — `Q12-A`).
- `StatCard` — Colored top accent bar, icon, big live metric, subtitle, optional static sparkline SVG (`G-13` confirmed) & delta pill.
- `LeaveBalanceMeter` — Segmented bar (`used` blue, `pending` hatched amber, `this request` pink preview, `available` green).
- `CommentComposer` — Required/optional textarea + quick-reply suggestion chips (`G-18`).
- `ApproverRow` — Avatar + name + role + step subtitle + status/delegate chip.
- `ManagerRequestTracker` — 3-step horizontal indicator (`Requested → Admin review → Decision`).
- `RequestSummaryRow` — Type pill + summary + approver + status badge.
- `NotificationItem` — Unread tinted row + dot + relative time + optional `Open request` button.
- `ToastItem` — Success/Error/Warning/Info, 5 s progress bar (pauses on hover; static label under reduced motion), dismiss `×`.
- `Tabs`, `Breadcrumb`, `EmptyState`, `ErrorState`, `OfflineBanner`.
- `ConfirmDialog` & `Modal` — `220ms` decelerate, focus trap, `Esc` close, safe action left / destructive right; full-screen sheet on mobile. **Submit buttons stay disabled on ALL dialogs (incl. Reject & Send Back) until valid (`Q6-B`).**

### Organisms (`client/src/components/organisms/`)
- `AppShell` & `NavBar` — `64px` sticky top bar, role-based links, `NotificationBell`, `RoleBadge`, User menu (`Sign out`), `<1024px` hamburger drawer, `<768px` bottom tab bar.
- `NotificationBell` — Dropdown (`All | Unread`, `Mark all read`, grouped `TODAY | EARLIER`, `View all notifications`), 30 s polling.
- `ToastContainer` — Max 3 visible, `+N waiting`, newest at bottom, `Esc` dismisses top.
- `DataTable` / `ResponsiveCardList` — Sticky header, `52px` rows, sortable headers (`aria-sort`), expandable row detail (`220ms`), optional `Columns` toggle, **no checkboxes** (`G-16` resolved), transforms to card list `<768px`.
- `WorkflowBuilder` — Vertical pipeline (`Raised → Steps → Approved`), drag-and-drop + Up/Down buttons, inline step editor (`Approver`, `Escalation timeout min/hours`, `Condition`), `Path summary`, `Checks` panel, unsaved-changes guard.
- `RequestForm` — Dynamic `Leave | WFH | Expense` form, overlap & balance checks, no-manager blocked state, **live `ApprovalPathPreview`** (`POST /requests/preview` — `Q1-A`).
- `ApprovalStepper` — Horizontal (desktop) / vertical (mobile) approval chain with SLA ring, delegated/escalated/rejected/sent-back states.
- `AuditTimeline` — Grouped immutable event log (10 event types), `All | Decisions | System` filter, clamped 4-line comments (`Show more`), mobile compact 3-item mode.
- `RoleAwareActionBar` — Strict matrix from Slide 17; sticky bottom sheet on mobile.
- `ConflictNotice` — Modal explaining `409 Conflict` (who acted, when, step/status diff) + `View latest` refresh button.
- `ManagerTreePicker` — Indented org hierarchy picker with disabled rows + reasons (`This user`, `Would loop`, invalid role).
- `DelegationTimeline` — Horizontal Gantt window timeline (`Active`, `Scheduled`, `Today` marker).
- `UserEditDrawer` — `420px` slide-over drawer for Role, Reporting Manager, Leave Balance.

---

## 3. Route Tree & State Flow

### Routes & Guards
| Route | Guard | Allowed Roles | Page / Component |
|---|---|---|---|
| `/login` | Public (redirect to `/dashboard` if signed in) | Public | `LoginPage` |
| `/register` | Public (redirect to `/dashboard` if signed in) | Public | `RegisterPage` |
| `/health` | Public | Public | `HealthPage` (server + DB status badge) |
| `/unauthorized` | Public / Signed in | All | `UnauthorizedPage` |
| `/` | Redirect | — | Redirects to `/dashboard` (auth) or `/login` (guest) |
| `/dashboard` | `ProtectedRoute` | All 4 | `DashboardPage` (role-adaptive) |
| `/requests` | `RoleRoute` | `EMPLOYEE`, `MANAGER`, `HR` | `MyRequestsPage` (`Admin` → `/unauthorized`, `G-02` confirmed) |
| `/requests/new` | `RoleRoute` | `EMPLOYEE`, `MANAGER`, `HR` | `NewRequestPage` |
| `/requests/:id` | `ProtectedRoute` | Owner, current/past approver, active delegate, `HR`, `ADMIN` (enforced server-side) | `RequestDetailPage` (role-aware) |
| `/inbox` | `RoleRoute` | `MANAGER`, `HR` | `InboxPage` (`Waiting | Delegated | Decided`) |
| `/delegations` | `RoleRoute` | `MANAGER`, `HR` | `DelegationsPage` (`Active & scheduled | Past` + timeline) |
| `/requests/all` | `RoleRoute` | `HR`, `ADMIN` | `AllRequestsPage` |
| `/audit` | `RoleRoute` | `HR`, `ADMIN` | `AuditExplorerPage` |
| `/admin/workflows` | `RoleRoute` | `ADMIN` | `WorkflowsListPage` |
| `/admin/workflows/:type` | `RoleRoute` | `ADMIN` | `WorkflowBuilderPage` |
| `/admin/users` | `RoleRoute` | `ADMIN` | `UsersPage` + `UserEditDrawer` |
| `/admin/manager-requests` | `RoleRoute` | `ADMIN` | `ManagerRequestsPage` |
| `/notifications` | `ProtectedRoute` | All 4 | `NotificationsPage` (`Q5-A` confirmed) |
| `/analytics` | — | — | *Out of scope (Brownie `B-4` excluded per `Q13-A`)* |
| `*` | Public | All | `NotFoundPage` (404) |

> All feature pages are lazy-loaded via `React.lazy` + `Suspense`.

### Redux Toolkit State & RTK Query Architecture
- **Slices (`client/src/features/<feature>/<feature>Slice.ts`):**
  - `authSlice` — `user` (`id`, `fullName`, `email`, `role`, `managerId`), `isAuthenticated`, `isRehydrating` (token itself lives strictly in `tokenHelper`).
  - `requestsSlice` — client-only UI filter/sort state & draft preview state.
  - `inboxSlice` — active tab (`waiting | delegated | decided`), filters, keyboard selected row index (`J`/`K` if confirmed).
  - `workflowsSlice` — draft builder state & `isDirty` flag.
  - `delegationsSlice` — active tab (`active | past`).
  - `toastSlice` — queue of toasts (max 3 visible, auto-dismiss `5s`).
- **RTK Query (`client/src/services/api.ts` + feature `injectEndpoints`):**
  - Single `baseApi` using `fetchBaseQuery` with `prepareHeaders` calling `tokenHelper.getToken()`.
  - Global error middleware / baseQuery wrapper: on `401` → `tokenHelper.clearToken()` + logout + redirect `/login` + toast; on other errors → triggers `ToastService.error` (except validation errors mapped to fields or `409 Conflict` handled by `ConflictNotice`).
  - Tags: `Auth`, `Users`, `LeaveBalance`, `ManagerRequests`, `Workflows`, `Requests`, `Inbox`, `History`, `Audit`, `Delegations`, `Notifications`, `Dashboard`, `Analytics`.

---

## 4. API / Contract Bindings (`/api/v1`)

> Base URL: `/api/v1`. Auth header: `Authorization: Bearer <token>`.
> **Consistent List Envelope (all paginated endpoints accept `page`, `size`, `sort`):**
> `{ items: T[], page: number, size: number, totalItems: number, totalPages: number }` *(proposed clean shape — confirm in Phase 2/Gate if different)*.
> **Consistent Error Envelope:**
> `{ message: string, code?: string, fieldErrors?: Record<string, string>, conflict?: { actorName, actedAt, previousStep, currentStep, currentStatus } }`

| Method & Path | Access | Source | Purpose / Notes |
|---|---|---|---|
| `GET /health` | Public | PDF | Server & MongoDB status (`{ status: 'UP', db: 'UP' }`) |
| `GET /api-docs` | Public | PDF | Swagger UI |
| `POST /auth/register` | Public | PDF | Creates `EMPLOYEE` (`managerId: null`, `leaveTotal: 0`); ignores `role`/`managerId` |
| `GET /auth/email-available` | Public | Decisions PDF | Async email check (`?email=`) → `{ available: boolean }` |
| `POST /auth/login` | Public | PDF | Validates credentials → `{ token, user }` |
| `POST /auth/logout` | Auth | PDF | Returns `204 No Content` |
| `GET /auth/me` | Auth | PDF | Current user profile & role |
| `GET /users` | Admin, HR; Employee/Manager for pickers | PDF | Paginated user list (`search`, `role`, `noManager`, `pickers` mode) |
| `PUT /users/{id}` | Admin | PDF | Update `role`, `managerId`, `leaveTotal` (validates no self/loop, `leaveTotal >= leaveUsed`) |
| `POST /manager-change-requests` | Employee | PDF / Decisions PDF | Ask to change reporting manager (`requestedManagerId`, `reason` required; 1 pending max) |
| `GET /manager-change-requests` | Employee (own), Admin (all) | PDF | Paginated list (`status`: pending/decided) |
| `POST /manager-change-requests/{id}/decision` | Admin | PDF | `{ decision: 'APPROVE' \| 'REJECT', comment? }` (comment required to reject) |
| `GET /leave-balance` | Auth | PDF | `{ leaveTotal, leaveUsed, leavePending, leaveAvailable }` |
| `GET /workflows` | Admin | PDF | All workflows (3 types, each w/ steps, updatedAt, active request count) |
| `GET /workflows/{id}` | Admin | PDF | Workflow detail |
| `POST /workflows` | Admin | PDF | Create workflow (unique `requestType`, `≥1` step, `≥1` unconditional step) |
| `PUT /workflows/{id}` | Admin | PDF | Update workflow |
| `GET /requests/form-options` | Auth (`EMP`, `MGR`, `HR`) | Decisions PDF | Seeded `categories`, `holidays`, user's blocked date ranges |
| `POST /requests/preview` | Auth (`EMP`, `MGR`, `HR`) | Decisions PDF | Live approval path preview (`Q1-A` confirmed) |
| `POST /requests` | `EMPLOYEE`, `MANAGER`, `HR` | Decisions PDF + User | Raise request (atomic running `number`, copies workflow steps, checks overlaps/balance) |
| `GET /requests` | `EMPLOYEE`, `MANAGER`, `HR` | Decisions PDF + User | Own requests (paginated, sortable, filterable) |
| `GET /requests/{id}` | Owner, approver, active delegate, HR, Admin | PDF | Detail + steps + SLA fields + **`requesterContext` for approvers** (`Q7-A` confirmed) |
| `PUT /requests/{id}` | Owner | PDF | Edit & resubmit `SENT_BACK` request (restarts Step 1 w/ latest workflow; type immutable) |
| `POST /requests/{id}/withdraw` | Owner | PDF | Withdraw `PENDING` or `SENT_BACK` request |
| `POST /requests/{id}/cancel` | Owner | PDF | Cancel `APPROVED` Leave before `startDate` (restores balance atomically) |
| `GET /requests/inbox` | `MANAGER`, `HR` | PDF | Tabs: `waiting`, `delegated`, `decided` |
| `POST /requests/{id}/actions` | Current approver or active delegate | PDF | `{ action: 'APPROVE' \| 'REJECT' \| 'SEND_BACK', version, comment? }` (version check → `409` w/ conflict payload) |
| `GET /requests/{id}/history` | Owner, approver, delegate, HR, Admin | PDF | Ordered `auditEntries` (filterable: `all \| decisions \| system`) |
| `GET /requests/all` | `HR`, `ADMIN` | PDF | Org-wide paginated requests w/ filters |
| `GET /audit` | `HR`, `ADMIN` | PDF | System-wide audit explorer w/ filters |
| `GET /delegations` | `MANAGER`, `HR` | PDF | Own delegations (`active` / `past`) |
| `POST /delegations` | `MANAGER`, `HR` | PDF + User | Create delegation (**strict same-role: `MANAGER→MANAGER`, `HR→HR`; no delegate for `ADMIN`**; not past, no self, no overlapping circular) |
| `DELETE /delegations/{id}` | `MANAGER`, `HR` | PDF | Remove delegation → `204 No Content` |
| `GET /notifications` | Auth | PDF | User's notifications + `unreadCount` using **`readAt` timestamp** (`Q5-A` confirmed) |
| `POST /notifications/{id}/read` | Auth | PDF | Mark single notification read (`readAt = now`) |
| `POST /notifications/read-all` | Auth | Decisions PDF | Mark all read (`Q5-A` confirmed) |
| `GET /dashboard/summary` | Auth | PDF | Role-aware dashboard live metrics |
| `GET /analytics/summary` | `HR`, `ADMIN` | PDF | *Out of scope (`Q13-A` — M1–M5 only)* |

---

## 5. Requirements Coverage Matrix

| Requirement / FR | Description | Milestone | Key Screens / Files | Verification Focus |
|---|---|---|---|---|
| `FR-01` | Register (Employee only, pwd rules, async email) | M1.3, M5.4 | `RegisterPage` (`25–26/78`) | Role ignored; invalid/dup email blocked |
| `FR-02` | Login (token, inline error) | M1.2, M1.3 | `LoginPage` (`22–24/78`) | Refresh persists; 401 shows inline error |
| `FR-03` | Logout (clear token, redirect) | M1.3 | `AppShell` user menu (`27–28/78`) | 204; storage cleared; redirected |
| `FR-04` | Protected & Role Guards (UI + 403 API) | M1.4 | `UnauthorizedPage` (`30/78`) | Employee blocked from Admin UI + 403 API |
| `FR-05` | Workflow List (1 per type, chain preview) | M2.1 | `WorkflowsListPage` (`60/78`) | 3 types displayed with active count |
| `FR-06` | Workflow Builder (CRUD, reorder, timeout) | M2.1 | `WorkflowBuilderPage` (`61–63/78`, `74/78`) | Validation; drag + Up/Down; new requests use update |
| `FR-07` | Conditional steps (`days`/`amount > N`) | M2.1 | `WorkflowBuilderPage` (`61/78`) | At least 1 unconditional; condition skips correctly |
| `FR-08` | User administration (role, manager, balance) | M2.3 | `UsersPage` + `UserEditDrawer` (`64/78`) | Non-Admin 403; balance `>= used` |
| `FR-09` | Reporting-line rules (no self, no loops) | M2.3 | `ManagerTreePicker` (`65/78`) | Long loop rejected client + server |
| `FR-10` | Manager-change request & Admin decision | M2.3 | `ManagerRequestsPage` (`44/78`, `66–67/78`) | 1 pending max; reject requires comment; notifies both |
| `FR-11` | Raise Leave/WFH/Expense (`EMP`, `MGR`, `HR`) | M2.2 | `NewRequestPage` (`38–39/78`) | Dynamic fields; Admin denied |
| `FR-12` | Overlap, balance & no-manager checks | M2.2 | `NewRequestPage` (`38/78`, `44/78`) | Overlap/excess/no-manager rejected; holidays skipped |
| `FR-13` | My Requests (paged, sortable, filterable) | M2.2, M5.1 | `MyRequestsPage` (`36–37/78`) | Debounced search, filters, mobile cards |
| `FR-14` | Withdraw (`Pending`/`Sent Back`) & Cancel (`Approved` Leave) | M2.2, M3.1 | `RequestDetailPage`, dialogs (`40–43/78`) | Balance restored on cancel before start |
| `FR-15` | Edit & resubmit Sent Back (restarts Step 1) | M3.1 | `RequestDetailPage` (`44/78`) | Uses latest workflow; prior approvals cleared |
| `FR-16` | Approval Inbox (`Waiting | Delegated | Decided`) | M3.2 | `InboxPage` (`45–46/78`, `53/78`) | Shows direct + delegated items |
| `FR-17` | Decide (`Approve`, `Reject`, `Send Back`) | M3.1 | `RequestDetailPage`, dialogs (`54–55/78`) | Comment required for Reject/Send Back |
| `FR-18` | Detail & History (`AuditTimeline`) | M3.2 | `RequestDetailPage` (`40–42/78`, `54/78`) | Immutable ordered timeline + filters |
| `FR-19` | Concurrency conflicts (`409` + `ConflictNotice`) | M3.4 | `ConflictNotice` (`21/78`, `56–57/78`) | Simultaneous approves: 1 wins, 1 gets 409 diff |
| `FR-20` | Atomic balance deduction & restoration | M3.4 | Request action service | Balance updated exactly once |
| `FR-21` | Delegation (date range, no self/circular) | M3.3 | `DelegationsPage` (`58–59/78`) | Overlapping circular rejected; delete revokes access |
| `FR-22` | On-behalf-of acting & audit entry | M3.3 | `RequestDetailPage` (`56/78`) | Banner shown; timeline records delegate |
| `FR-23` | Step timeout auto-advance → auto-approve on final step (15 s job) | M3.3 | Server scheduler | Moves to next step on timeout; if no next step, auto-approves (once/step, atomic conditional balance deduct) |
| `FR-24` | All Requests (HR/Admin Oversight) | M4.2 | `AllRequestsPage` (`68/78`) | Multi-filter + link to detail |
| `FR-25` | Audit Explorer (HR/Admin Oversight) | M4.2 | `AuditExplorerPage` (`69/78`) | Filter by request/actor/action/date; side history |
| `FR-26` | Role-aware Dashboard | M4.1 | `DashboardPage` (`31–35/78`) | Live numbers per role; quick actions |
| `FR-27` | Notification Bell (unread, mark read, poll 30 s) | M4.4 | `NotificationBell` (`15/78`, `29/78`) | Updates on decision; mark 1 or all read |
| `FR-28` | Toast System (4 types, 5 s, queue max 3) | M4.4 | `ToastContainer` (`13/78`, `21/78`) | Auto-shows API errors; hover pauses |
| `FR-29` | Responsive Layouts (`<768`, `768–1024`, `>1024`) | M5.3 | All screens | No overflow at 375/768/1280px; `44×44px` targets |
| `FR-30` | Global Loading / Empty / Error / Offline States | M5.2 | All screens (`70–71/78`) | Skeletons (`150ms`/`300ms`), retry buttons |
| `B-1`–`B-5` | Dark mode, WCAG AA, Parallel approvers, Analytics, Infinite scroll | Optional | — | *Excluded from prompt pack per `Q13-A` (M1–M5 strictly)* |

*(Also satisfies M2.4 RTK Query + `useDebounce` + effect cleanup, M4.3 Redux Toolkit slices + DevTools, M5.4 central validation helpers.)*
