# Prompt 20b — Dedicated Test Coverage Audit & Gap-Closer (Client & Server `>= 75%`)

> **Type:** Testing & Coverage | **Milestone:** All M1–M5 | **Run After Prompt `20` and Before Prompt `21`**

---

## Mandatory Clarification Rule
If a pasted coverage report references a file whose source code is missing below, **STOP and ask me for that exact file** rather than guessing its internals or writing fake/mocked-out tests.

---

## Objective
Bring **both** `client` (Jest + React Testing Library) and `server` (Jest + Supertest) to **`>= 75%` coverage across ALL FOUR metrics**:
- Statements `>= 75%`
- Branches `>= 75%`
- Functions `>= 75%`
- Lines `>= 75%`

AND produce clean Markdown coverage summary tables ready to paste into the root `README.md`.

---

## Tech Stack & Test Config Constraints
- **Client (`client/`):** React 19, TypeScript 5.x, Jest + `ts-jest` + React Testing Library + `@testing-library/jest-dom` + `jest-environment-jsdom`. SCSS modules mocked via `identity-obj-proxy`.
- **Server (`server/`):** **ESM JavaScript (`"type": "module"`, explicit `.js` imports)**, Express, Mongoose (**standalone MongoDB — no replica set / no transactions**), Jest (ESM via `NODE_OPTIONS=--experimental-vm-modules`) + Supertest. **Ensure `escalationJob` interval is NOT left running** so Jest exits cleanly without `--forceExit`!
- **Commands to run first:**
  - In `server/`: `npm run test:coverage` (or `npx jest --coverage`)
  - In `client/`: `npm run test:coverage` (or `npx jest --coverage`)
- **Zero cheating rules:**
  - Do **NOT** lower `coverageThreshold` below `75%`.
  - Do **NOT** add `/* istanbul ignore */` or exclude real services/components/hooks from `collectCoverageFrom`.
  - Write **real behavior assertions** (not meaningless render-only smoke tests).

---

## High-Priority Areas to Cover First (Common Uncovered Gaps)

### Server (`server/tests/`)
- `src/utils/password.js`: `crypto.scrypt` hash/verify valid, wrong password, malformed stored hash (zero `bcrypt`).
- `src/utils/dateUtils.js`: weekend skipping, seeded holiday skipping (`2026-12-25`), `endDate < startDate`, `days === 0`, UTC/IST boundary safety, `rangesOverlap` edge cases.
- `src/utils/pagination.js` & `src/utils/mappers.js`: invalid page/size/sort fallback, `passwordHash` & `__v` stripped.
- `src/middleware/{auth,validate,errorHandler}.js`: missing/invalid/expired JWT → `401`, wrong role → `403`, plain JS validator `fieldErrors` → `400`, Mongo duplicate key `11000` → `409`, unknown error → `500`.
- `src/services/workflowService.js`: empty steps `400`, all-conditional `400`, duplicate `requestType` `409`, condition evaluation (`DAYS > 3`, `AMOUNT > 5000`).
- `src/services/userService.js` & `managerRequestService.js`: self-report `400`, 3-node loop `400`, `leaveTotal < leaveUsed` `400`, `picker=managers` vs `picker=delegates` (same-role only!), reject without comment `400`, approve notifies both.
- `src/services/requestCreationService.js`: overlap `400`, insufficient balance `400`, no-manager `NO_MANAGER`, HR solo self-request `400`, HR multi-HR routing, withdraw restores `leavePending`, `POST /requests/preview`.
- `src/services/requestLifecycleService.js`: multi-step `Manager → HR → Approved`, **double-approve concurrency (`200` + `409` with `conflict` payload)**, `version` checked BEFORE auth, self-approval `403`, cancel before vs after `startDate`, resubmit restarts Step 1 w/ latest workflow, `requesterContext` for approver vs hidden for owner.
- `src/services/delegationService.js`: Admin/Employee `403`, cross-role `MANAGER→HR` & `HR→MANAGER` rejected, past date `400`, self-delegate `400`, overlapping circular rejected, `DELETE` returns `204` and revokes access.
- `src/jobs/escalationJob.js`: `runEscalationSweep(now)` advances Step 1 → Step 2 using Step 2's timeout; final-step timeout **auto-approves** & deducts Leave balance once; insufficient balance blocks cleanly; never double-fires on same step.
- `src/services/{dashboard,oversight,notification}Service.js`: all 4 roles dashboard shapes (`adminCounts` only for Admin), `/requests/all` & `/audit` filters + `403`, `readAt` single & `read-all` + cannot read another user's notification.

### Client (`client/src/`)
- `utils/tokenHelper.ts` & `utils/validation.ts`: all branches of email, password strength (`8+`, upper, lower, number, symbol), length (`250` reason / `300` comment), date rules.
- `hooks/{useDebounce,useListFilters,useDelayedLoading,useOnlineStatus}.ts`: timer cleanup, `150ms`/`300ms` transitions, filter reset on unmount, online/offline events.
- `services/api.ts`: `Authorization` header attached via `getToken()`, `401` clears token & redirects & toasts, `409` does not swallow `conflict` payload.
- `features/*Slice.ts`: all reducers & selectors (`auth`, `requests`, `inbox`, `workflows`, `delegations`, `toasts`).
- Key components: `Button`, `StatusBadge`, `PasswordInput`, `SLARing` (green/amber/red/overdue), `FilterBar`, `Pagination`, `DateRangeCalendar`, `WorkflowBuilder` (Up/Down + validation), `ManagerTreePicker` (self/loop disabled), `RequestForm` + `ApprovalPathPreview`, `InboxPage` (`J`/`K` + `Enter`), `RequestDetailPage` (`RoleAwareActionBar` + `ConflictNotice`), `DecisionDialog` (`Q6-B` disabled when empty + quick chips), `DelegationsPage`, `DashboardPage` (4 roles), `AuditExplorerPage`, `NotificationBell` (`9+`, `read-all`).

---

## Output Format Instructions
1. Summarize every file below `75%` (statements / branches / functions / lines) from the pasted Jest output.
2. Output **complete, copy-paste-ready test files** targeting the exact uncovered lines and branches — **zero `// TODO` or skipped `.skip` tests**.
3. Provide the exact Jest rerun commands and a **README Coverage Summary Markdown template** to paste after passing `>= 75%`.

---

--- PASTE `npm run test:coverage` OUTPUT & ANY UNDER-COVERED SOURCE FILES BELOW ---
