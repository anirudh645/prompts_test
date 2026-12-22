# Prompt 17 — Milestone 4 Frontend: Role-Aware Dashboards (`Employee`, `Manager`, `HR`, `Admin`)

> **Type:** Build (Frontend) | **Milestone:** M4.1 | **FRs:** `FR-26`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Tech Stack & Dependencies from Prompts 01–16
- React 19, TypeScript 5.x (strict, no `any`), SCSS + CSS custom properties, Redux Toolkit + RTK Query (`baseApi`), `Avatar`, `StatusBadge`, `RequestTypeBadge`, `SLARing`, `LeaveBalanceMeter`, `Button`, `Skeleton`, `EmptyState`, `ErrorState`.
- Endpoint: `GET /dashboard/summary` (returns role-adapted live DB metrics).
- Confirmed decision `G-13`: **All numbers come live from the DB; small decorative sparkline SVGs may be static.**

---

## Exact Visual Specs (Copied from Design Document) — Screens `13/78`, `31/78`, `33/78`, `34/78`, `35/78`

### Shared `StatCard` Molecule
- White card (`--bg-surface`), `radius 16px`, `padding 20px`, `elevation 1`, **colored `3px` top accent bar** (blue/amber/green/red/purple).
- Top row: label + pastel icon well. Main value: bold H1/H2 live metric. Subtitle below. Optional decorative static mini sparkline SVG (`aria-hidden="true"`).

### 1. Employee Dashboard (`EMPLOYEE`) — Screen `31/78`
- Greeting: **`Good morning, {firstName}`** (time-aware greeting), subtitle `{date} · Your manager is {name | Not assigned}`, primary CTA **`+ New request`** (→ `/requests/new`).
- 4 `StatCard`s: **`Open requests`**, **`Leave available`** (`{N} days`), **`Approved this year`**, **`Next leave`**.
- Main 2-col layout:
  - Left: **`My recent requests`** card (`View all` → `/requests`, table: `TYPE`, `DATES`, `CURRENT STEP` w/ `SLARing`, `STATUS`; cards on mobile).
  - Right: **`Leave balance`** card (`LeaveBalanceMeter`), **`Latest request`** mini vertical stepper card, and (if pending/recently decided) **`Manager request`** status card (`67/78`).
- Quick action cards: `Raise a request`, `View my requests`, `Request a manager` (if no manager).

### 2. Manager Dashboard (`MANAGER`) — Screen `33/78`
- Greeting + `{waiting} requests are waiting for you · {overdue} are over 24 hours`, primary CTA **`Open inbox`** (→ `/inbox`).
- 4 `StatCard`s: **`Waiting for you`**, **`Avg decision time`**, **`Team out this week`**, **`Delegation`**.
- Left: **`Waiting for you`** card (`View inbox` → `/inbox`, rows w/ `SLARing`, `Avatar`, `RequestTypeBadge`, summary, `due in X h`, **`Review`** btn) + **`Recent team requests`** card (per PDF 4.1 & Decisions Doc p. 12!).
- Right: **`Team this week`** Mon–Fri avatar grid + **`Delegation active`** banner (when active, links to `/delegations`).

### 3. HR & Admin Dashboard (`HR`, `ADMIN`) — Screen `34/78`
- Header: **`Organisation overview`**, `{Month Year} · all teams`, primary CTA **`All requests`** (→ `/requests/all`).
- 4 `StatCard`s: **`Requests this month`**, **`Pending`**, **`Avg decision time`**, **`Escalations`**.
- 3-card middle row (responsive stacking):
  - **`By request type`** SVG donut chart (`Leave %`, `WFH %`, `Expense %`, chart palette `#97A5F7`, `#7FD1B3`, `#F5B94A`)
  - **`Status mix`** horizontal stacked bar + legend (`Approved`, `Pending`, `Rejected`, `Sent Back` live counts)
  - **`Longest waiting`** list (avatar, name, meta, wait time + step, clicks to `/requests/:id`)
- **Admin-only dashed shortcut strip (`ADMIN` only!):** **`Workflows · {N} active`** (→ `/admin/workflows`), **`Users · {N}`** (→ `/admin/users`), **`Manager requests · {N} pending`** (→ `/admin/manager-requests`).

### Responsive — Screen `35/78`
- Tablet: 2-col KPI cards, stacked sections.
- Mobile (`< 768px`): 2-col compact KPI cards, primary CTA full-width above bottom tab bar.

---

## Exact Files to Create or Modify
1. `client/src/features/dashboard/{dashboardTypes.ts,dashboardApi.ts}`
2. Molecules: `StatCard.tsx` + `.module.scss`, `QuickActionCard.tsx` + `.module.scss`
3. Organisms: `EmployeeDashboard.tsx`, `ManagerDashboard.tsx`, `OrgDashboard.tsx` (with lightweight inline SVG donut & status bar — no heavy chart library required!)
4. Page: `DashboardPage.tsx` (selects view by `user.role`, handles skeleton loading / error retry)
5. Update `client/src/routes/AppRoutes.tsx`
6. Tests: `DashboardPage.test.tsx` (verify Employee, Manager, HR, and Admin render distinct live-data sections; Admin-only strip hidden for HR; quick actions navigate correctly).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
