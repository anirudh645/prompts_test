# Prompt 08 — Milestone 2 Frontend: Admin Workflows, WorkflowBuilder, Users Drawer, Tree Picker & Manager Requests

> **Type:** Build (Frontend) | **Milestone:** M2.1 & M2.3 | **FRs:** `FR-05`–`FR-10`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Tech Stack & Dependencies from Prompts 01–06
- React 19, TypeScript 5.x (strict, no `any`), SCSS + CSS custom properties, Redux Toolkit + RTK Query (`baseApi`), `useDebounce`, `toastService`, existing Atoms (`Button`, `Input`, `RoleBadge`, `RequestTypeBadge`, `Avatar`, `Skeleton`, `LoadingSpinner`, `Icon`).
- Backend endpoints ready:
  - `GET /workflows`, `GET /workflows/{id}`, `POST /workflows`, `PUT /workflows/{id}`
  - `GET /users` (filters: `page`, `size`, `sort`, `search`, `role`, `noManager`, `picker`)
  - `PUT /users/{id}` (`{ role, managerId, leaveTotal }`)
  - `GET /manager-change-requests`, `POST /manager-change-requests/{id}/decision`

---

## Exact Visual Specs & Redlines (Copied from Design Document)

### 1. Admin Workflows List (`/admin/workflows`) — Screen `60/78`
- H1: **`Approval workflows`**, subtitle: `One workflow per request type. Changes apply to requests raised afterwards.`
- 3 cards (`Leave approval`, `Work from home approval`, `Expense approval`):
  - `RequestTypeBadge`, name, green **`Active`** pill
  - Horizontal step chain preview: `Reporting manager 48 h → HR 24 h · if days > 3`
  - Right meta: `Edited Dec 10 · 4 in progress` + **`Edit`** button (navigates to `/admin/workflows/:type`).

### 2. Admin WorkflowBuilder (`/admin/workflows/:type`) — Screens `17/78`, `61/78`, `63/78`, `74/78`
- Header bar: Breadcrumb `Workflows > Leave approval`, editable workflow name input, segmented switcher (`Leave | WFH | Expense`), amber **`Unsaved changes`** badge when dirty, **`Discard`**, primary **`Save workflow`** (check icon; **disabled when invalid — `Q6-B`**).
- Main vertical pipeline canvas (dotted bg):
  - **`Raised`** pill (`150×36px`, radius full)
  - Vertical connector (`2px`, `22–56px` tall; dashed when step is conditional) with circular `22px` **`+`** insert button and amber skip pill **`Skipped when days ≤ 3`**
  - **Step cards** (`max-width: 640px`, `~80px` collapsed, `radius 14px`, `padding 10×12px`, `1px` border; selected: `2px` primary ring + `5px` glow):
    - Drag handle (`grip-vertical`, `14px`, 60% opacity), `STEP n` (`10.5px 700 caps +0.5px`), `26×26px` **Up / Down reorder buttons** (announces `"Step 2 of 3"` to screen readers — full keyboard support!), overflow `⋯`
    - Approver icon box (`28×28px`, `radius 9px`), approver name (`13px 600`), timeout chip (`48 h`), condition chip (`Always` or `If days > 3`)
  - **Expanded Step Editor (in place, 2-col grid, `14px` gap):**
    - `Approver *` select (`Reporting manager` | `Role: HR`)
    - `Escalation timeout *` number input + segmented toggle (`min | hours`)
    - `Condition` (optional toggle/builder: field locked to `Days` for Leave/WFH or `Amount` for Expense, operator `>`, numeric threshold, live hint `Skipped when days ≤ 3`)
    - Actions: **`Delete step`** (danger, left) | **`Apply`** (primary, right)
  - **`Approved`** end pill (`150×36px`, radius full)
- Right summary column (`290px` desktop, stacks below on tablet/mobile):
  - **`Path summary`** card (live chain summary)
  - **`Checks`** card: live green/red checklist (`At least one step`, `At least one unconditional step`, `Every step has an approver`, `Timeouts are set`)
- **Unsaved changes guard:** Navigating away or switching type while dirty opens **`Leave without saving?`** modal (`Keep editing` | `Leave`).
- Responsive: On `<1024px`, single column; Up/Down buttons handle reordering without drag.

### 3. Admin Users (`/admin/users`) & Reporting-line Tree Picker — Screens `64/78`, `65/78`
- H1: **`Users`**, subtitle `{N} people · assign roles, managers and leave balances`.
- FilterBar: `Search name or email...` (debounced), chips `All roles | Employee | Manager | HR | No manager`.
- Table (NO checkboxes; transforms to cards `<768px`): `NAME` (avatar + name + email), `ROLE` (`RoleBadge`), `REPORTING MANAGER` (name or amber `⚠ Not assigned`), `LEAVE BALANCE` (`{used} / {total}` or `{avail} avail`), `Edit` action. Server-side `Pagination` (`[10, 20, 50]`).
- **`UserEditDrawer` (`420px` slide-over, full-screen sheet on mobile):**
  - Header: Avatar + Name + Email + close `×`
  - If user has pending manager request: amber banner `Manager request pending · wants {name}` with **`Review`** link → `/admin/manager-requests`
  - `Role *` select (`EMPLOYEE | MANAGER | HR | ADMIN`, helper `Only an Admin can change roles`)
  - `Reporting manager` button trigger opening **`ManagerTreePicker`** modal (`Opens the hierarchy picker`)
  - `Leave balance (days) *` `NumberStepper` (`New users start at 0`, cannot go below `leaveUsed`)
  - Footer: `Cancel` | **`Save changes`** (disabled when unchanged or invalid — `Q6-B`).
- **`ManagerTreePicker` modal:**
  - Title **`Choose reporting manager`**, subtitle `For {name} · only Manager or HR roles can be chosen.`, search input.
  - Indented org tree rendered from fetched users: valid Manager/HR rows selectable; **invalid rows stay visible but disabled with explicit tag**: **`This user`** (self), **`Would loop`** (direct/indirect report), or role ineligible (`Employee`/`Admin`).
  - Option to clear manager (`No manager`). Info note explaining disabled rows. `Cancel` | **`Assign {name}`**.

### 4. Admin Manager Requests (`/admin/manager-requests`) — Screens `66/78`, `67/78`
- H1: **`Manager requests`**, subtitle `Employees asking to be assigned a different reporting manager`.
- Tabs: **`Pending [N]`** | **`Decided`**.
- Request cards: avatar + employee name + timestamp, **`NOW`** (`Not assigned` or current manager) → **`REQUESTED`** (`Avatar + name`), quoted reason, **`Reject`** (danger) | **`Approve`** (primary).
- Amber warning banner when employee already has a manager: `Approving changes the manager for new requests only; requests already in progress stay with their current approver.`
- **Approve modal:** `Approve this request?`, `{emp} will report to {mgr}. Both are notified.`, visual chip `{emp} → {mgr}`, `Cancel` | `Approve`.
- **Reject modal (`Q6-B`!):** `Reject this request?`, `The employee is notified with your comment.`, required textarea (`0 / 300`), error **`A comment is required`** on blur, `Cancel` | **`Reject`** (**disabled until non-empty!**).

---

## Exact Files to Create or Modify
1. `client/src/features/workflows/{workflowTypes.ts,workflowsApi.ts,workflowsSlice.ts}`
2. `client/src/features/users/{userTypes.ts,usersApi.ts}`
3. `client/src/features/managerRequests/{managerRequestTypes.ts,managerRequestsApi.ts}`
4. Reusable molecules (if not created yet): `Pagination.tsx` (`[10, 20, 50]`), `FilterBar.tsx` (debounced search + chips + dropdowns + mobile sheet), `Modal.tsx` (`220ms`, focus trap, `Esc`), `Tabs.tsx`, `NumberStepper.tsx`, `SegmentedControl.tsx`
5. Organisms: `WorkflowBuilder.tsx`, `UserEditDrawer.tsx`, `ManagerTreePicker.tsx`
6. Pages: `WorkflowsListPage.tsx`, `WorkflowBuilderPage.tsx`, `UsersPage.tsx`, `ManagerRequestsPage.tsx` (with `.module.scss`)
7. Update `client/src/app/store.ts` & `client/src/routes/AppRoutes.tsx`
8. Tests: `WorkflowBuilder.test.tsx`, `ManagerTreePicker.test.tsx`, `UsersPage.test.tsx`, `ManagerRequestsPage.test.tsx` (cover: Up/Down reorder, validation blocks save, unsaved guard, tree disables self & loop, reject button disabled when comment empty).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or placeholders.
- Ensure RTK Query cache invalidation tags (`Workflows`, `Users`, `ManagerRequests`) automatically refresh lists after mutations.
