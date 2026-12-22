# Prompt 09 — Milestone 2 Frontend: My Requests, Dynamic RequestForm, Overlap Calendar & Live Path Preview

> **Type:** Build (Frontend) | **Milestone:** M2.2 & M2.4 | **FRs:** `FR-11`–`FR-14`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Tech Stack & Dependencies from Prompts 01–08
- React 19, TypeScript 5.x (strict, no `any`), SCSS + CSS custom properties, Redux Toolkit + RTK Query (`baseApi`), `useDebounce`, `FilterBar`, `Pagination` (`[10, 20, 50]`), `Modal`, `SegmentedControl`, `StatusBadge`, `RequestTypeBadge`, `Button`, `Input`, `Skeleton`, `toastService`.
- Backend endpoints ready:
  - `GET /requests/form-options` → `{ leaveCategories, expenseCategories, holidays, blockedRanges }`
  - `POST /requests/preview` → `{ workingDays, steps[], hasManager, canSubmit, balanceAfter }`
  - `POST /requests` → `201 { request }`
  - `GET /requests` → paginated `{ items, page, size, totalItems, totalPages }`
  - `POST /requests/{id}/withdraw` → `{ request }`
  - `GET /leave-balance` → `{ leaveTotal, leaveUsed, leavePending, leaveAvailable }`
  - `GET /users?picker=managers` → manager/HR options
  - `POST /manager-change-requests`, `GET /manager-change-requests`

---

## Exact Visual Specs & Redlines (Copied from Design Document)

### 1. My Requests (`/requests`) — Screens `16/78`, `36/78`, `37/78`
- H1: **`My Requests`**, subtitle `Everything you have raised, newest first`, primary button **`+ New request`** (links to `/requests/new`).
- `FilterBar`: `Search requests...` (debounced via `useDebounce`), status chips (`All | Pending | Approved | Rejected`), `Type` dropdown, date range (`Last 30 days` / custom), active removable chips, `Clear`.
- **Desktop Data Table (NO checkboxes — `G-16`!):** Sticky header, `52px` rows, columns: `ID` (`#2041`), `TYPE` (`RequestTypeBadge`), `DATES`, `DAYS / AMOUNT` (`4 days` or `₹5,400`), `CURRENT STEP` (approver + `Step 2 of 2`, or `Approved by Priya Nair`), `STATUS ⇅` (sortable), `UPDATED`, trailing chevron `>`. Clicking row navigates to `/requests/:id`.
- **Tablet:** fewer columns (`TYPE`, `DATES`, `STEP`, `STATUS`).
- **Mobile (`< 768px`):** card list + filter bottom sheet (`Show {N} results`).
- Server-side `Pagination` (`Showing X–Y of Z`, `[10, 20, 50]`).

### 2. New Request (`/requests/new`) — Screens `14/78`, `18/78`, `38/78`, `39/78`, `44/78`, `75/78`
- Breadcrumb `My Requests / New request`, H1 **`New request`**, subtitle `Choose a type, fill in the details and review the approval path`.
- **No-Manager Blocked State (for `EMPLOYEE` and `MANAGER` with `managerId === null`; NOT `HR`!):**
  - Renders `ill-no-manager.svg`, **`No reporting manager yet`**, `Requests need a manager to be routed to. Ask an Admin to assign one — it usually takes a day.`
  - For `EMPLOYEE`: button **`Request a manager`** opens `RequestAManagerDialog` (or shows pending status badge if one is already pending!).
  - **`RequestAManagerDialog`:** Title `Request a manager`, subtitle `An Admin will review the request. Only Manager or HR users can be chosen.`, `Manager *` searchable picker (`GET /users?picker=managers`), **`Reason *`** (required, max `250` chars), `Cancel` | **`Send request`** (disabled until valid — `Q6-B`).
- **2-Column Desktop Layout (Form Left | Live Approval Path Preview Right):**
  - Segmented switcher: **`Leave`** (plane) | **`WFH`** (house) | **`Expense`** (receipt).
  - **Leave fields:** `Category *` (seeded `leaveCategories`), `From *` & `To *` with **`DateRangeCalendar`** popover (Mon–Sun, `Today` outline, `Holiday` amber dot from DB `holidays`, red hatched overlap highlight + inline warning `"{N} days overlap an existing request (#2041). Choose different dates to continue."`), green pill **`{N} working days`** (`Weekends and holidays are skipped`), **`LeaveBalanceMeter`** (`used` blue, `pending` hatched amber, `this request` pink preview, `available` green + `Available 9 → 5 days`), `Reason *` (`0 / 250`).
  - **WFH fields:** `From *` / `To *` (same overlap calendar), `{N} working days` pill, `Reason *` (`0 / 250`), info banner **`WFH does not use leave balance.`**
  - **Expense fields:** `Category *` (seeded `expenseCategories`), `Amount (₹) *` (`> 0`, inline hint if workflow adds HR step), `Expense date *` (cannot be in future), `Description *` (`0 / 250`).
  - Footer: `Cancel` | **`Submit request`** (**disabled until valid — `Q6-B`**).
- **Live Approval Path Preview Card (`POST /requests/preview`, `Q1-A`, Redlines `75/78`):**
  - Debounced **`250ms`** after changes to type/dates/amount.
  - Padding `18×20px`, `radius 16px`, `elevation 2`, max width `420px`.
  - Title **`This request will go through`**, subtle `updated just now` label.
  - Vertical node chain (`28px` circles, `2px` dashed `--primary-300` connectors): Requester → Step 1 → Conditional Step 2 (amber **`Added: ...`** badge, `220ms` slide-in + `450ms` pulse, instant under reduced motion!) → `Approved`.
  - On **Mobile (`< 768px`)**: collapses into **`Approval path · {N} steps`** accordion above sticky bottom `Cancel | Submit request` bar.
- **Request Submitted Modal (`43/78`):** `ill-success.svg`, **`Request submitted`**, summary line, `Done` (→ `/requests`) | **`View request`** (→ `/requests/:id`).

---

## RTK Query & Hooks Refactor (Milestone 2.4)
- Ensure ALL data fetching uses RTK Query with tag-based cache invalidation (`Requests`, `LeaveBalance`, `ManagerRequests`, `Dashboard`).
- Every search input uses `useDebounce` (`300ms`).
- All timers/effects/abortable preview requests clean up properly on unmount (no React state-update warnings when navigating away).

---

## Exact Files to Create or Modify
1. `client/src/features/requests/{requestTypes.ts,requestsApi.ts,requestsSlice.ts}`
2. Molecules: `DateRangeCalendar.tsx` + `.module.scss`, `LeaveBalanceMeter.tsx` + `.module.scss`, `RequestSummaryRow.tsx`
3. Organisms: `RequestForm.tsx`, `ApprovalPathPreview.tsx`, `RequestAManagerDialog.tsx`, `RequestSubmittedModal.tsx`
4. Pages: `MyRequestsPage.tsx`, `NewRequestPage.tsx` (with `.module.scss`)
5. Update `client/src/app/store.ts` & `client/src/routes/AppRoutes.tsx`
6. Tests: `useDebounce.test.ts`, `DateRangeCalendar.test.tsx`, `RequestForm.test.tsx`, `MyRequestsPage.test.tsx`, `ApprovalPathPreview.test.tsx` (cover: overlap warning blocks submit, weekend+holiday excluded, balance preview updates, live preview updates on amount change, no-manager shows Request a manager CTA, cache invalidates after create, zero console warnings).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
