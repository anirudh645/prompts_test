# Prompt 18 — Milestone 4 Frontend: All Requests, Audit Explorer, NotificationBell, Notifications Page & Redux DevTools Check

> **Type:** Build (Frontend) | **Milestone:** M4.2, M4.3, M4.4 | **FRs:** `FR-24`, `FR-25`, `FR-27`, `FR-28`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Tech Stack & Dependencies from Prompts 01–17
- React 19, TypeScript 5.x (strict, no `any`), SCSS + CSS custom properties, Redux Toolkit + RTK Query (`baseApi`), `useDebounce`, `FilterBar`, `Pagination` (`[10, 20, 50]`), `AuditTimeline`, `SLARing`, `StatusBadge`, `RequestTypeBadge`, `Avatar`, `Button`, `Skeleton`, `EmptyState`, `ErrorState`, `toastService`.
- Backend endpoints ready:
  - `GET /requests/all` (`HR`, `ADMIN`)
  - `GET /audit` (`HR`, `ADMIN`)
  - `GET /requests/{id}/history`
  - `GET /notifications?filter=all|unread`
  - `POST /notifications/{id}/read`
  - `POST /notifications/read-all`
  - `GET /users?picker=all` (for employee/actor filter dropdowns)

---

## Exact Visual Specs (Copied from Design Document)

### 1. All Requests (`/requests/all`, `HR` & `ADMIN`) — Screen `68/78`
- H1: **`All requests`**, subtitle `Every request across the organisation`, top-right **`× Clear filters`**.
- Unified `FilterBar`: `Search ID or person...` (debounced), `Type` dropdown, `Status` dropdown, `Employee` searchable dropdown, date range (`From`–`To`), removable active filter chips, `{N} results`.
- Table (NO checkboxes; cards on `<768px`): `ID` (`#2041`), `REQUESTED BY` (avatar + name), `TYPE`, `DATES`, `WAITING AT`, `TIME LEFT` (`SLARing` `40px`), `STATUS`, trailing `>`. Clicking row opens `/requests/:id`.
- Server-side `Pagination` (`[10, 20, 50]`).

### 2. Audit Explorer (`/audit`, `HR` & `ADMIN`) — Screen `69/78`
- H1: **`Audit explorer`**, subtitle `Every action, in time order`, **`× Clear filters`**.
- Unified `FilterBar`: `Request ID...`, `Any actor` dropdown, `All actions` dropdown (all event types), date range.
- **Split Desktop Layout (stacks on `<1024px`):**
  - Left table: `WHEN`, `ACTOR` (avatar + name or `System`), `ACTION` badge, `REQUEST` (`#2041` clickable link → `/requests/:id` or `—`), `DETAIL`.
  - Right panel: **`History · #{selectedNumber}`** showing `AuditTimeline` (`All | Decisions | System`) for the selected row's request (fetched via `GET /requests/:id/history`). Clicking any table row updates the side panel!

### 3. `NotificationBell` Dropdown (Top Bar) — Screens `15/78`, `29/78`, `77/78`
- Replaces placeholder bell in `NavBar.tsx`!
- Accessible name includes unread count: `"Notifications, 3 unread"`.
- Red count pill shows exact count, capped at **`9+`** when `> 9`.
- **Polls every `30 seconds`** using RTK Query `pollingInterval: 30000` (stops automatically on unmount / logout!).
- Opens with `220ms` decelerate fade + `8px` rise (`elevation 3`), closes on outside click or `Esc`.
- Dropdown content:
  - Header: **`Notifications`** + **`Mark all read`** link (calls `POST /notifications/read-all`)
  - Tabs: **`All`** | **`Unread [{N}]`**
  - Grouped sections: **`TODAY`** / **`EARLIER`**
  - Row: unread tinted bg + blue dot, leading icon circle, title, subtitle, relative timestamp, optional **`Open request`** CTA (marks read + navigates to `/requests/:id`)
  - Empty state: **`You are all caught up`** / `No new notifications.`
  - Footer: **`View all notifications`** link → `/notifications` (`Q5-A`).

### 4. Dedicated Notifications Page (`/notifications`, All Roles — `Q5-A`)
- H1: **`Notifications`**, **`Mark all read`** primary/secondary btn, tabs `All | Unread`, paginated list using `NotificationItem` + `Pagination`.

### 5. Centralised State Check (Milestone 4.3)
- Confirm Redux store (`client/src/app/store.ts`) combines:
  - Slices: `auth`, `requests`, `inbox`, `workflows`, `delegations`, `toasts`
  - API: `baseApi` (RTK Query)
  - `devTools: import.meta.env.DEV` (Redux DevTools enabled in dev!)
  - Typed hooks `useAppDispatch`, `useAppSelector`, typed selectors per feature.

---

## Exact Files to Create or Modify
1. `client/src/features/oversight/{oversightTypes.ts,oversightApi.ts}`
2. `client/src/features/notifications/{notificationTypes.ts,notificationsApi.ts}`
3. Molecule: `NotificationItem.tsx` + `.module.scss`
4. Organism: `NotificationBell.tsx` + `.module.scss` (wire into `NavBar.tsx`!)
5. Pages: `AllRequestsPage.tsx`, `AuditExplorerPage.tsx`, `NotificationsPage.tsx` (with `.module.scss`)
6. Update `client/src/routes/AppRoutes.tsx` (wire `/requests/all`, `/audit`, `/notifications`) and `client/src/app/store.ts` (verify `devTools` & slices)
7. Tests: `AllRequestsPage.test.tsx`, `AuditExplorerPage.test.tsx`, `NotificationBell.test.tsx` (cover: unread `9+` cap, mark single & read-all persist, polling configured, AuditExplorer row click updates side History panel, Employee blocked from `/requests/all` & `/audit`).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
