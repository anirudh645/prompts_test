# Prompt 20 — Milestone 5 Hardening: Unified Filters, Global UI States, Responsiveness, Validation & README

> **Type:** Build / Polish | **Milestone:** M5.1–M5.4 | **FRs:** `FR-29`, `FR-30`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Scope & Dependencies (All M1–M4 Complete)
Perform a disciplined hardening pass across the client (and README/documentation at root) without changing backend API contracts or breaking passing tests.

---

## Exact Deliverables

### 1. Common Filtering Logic (M5.1)
- Verify and unify **all 5 list views** (`My Requests`, `Approval Inbox`, `Users`, `Workflows`, `Audit Explorer`) plus `All Requests` to use the **exact same `FilterBar` + `useListFilters` hook**:
  - Debounced text search (`300ms`, `/` keyboard shortcut focuses search input when not in a field)
  - Dropdown filters (status, type, role, action, employee, date range as appropriate)
  - Removable active filter chips + `× Clear filters`
  - **Clean reset on page unmount** (no stale filters bleeding when returning to a page!)
  - Mobile (`< 768px`): collapses into filter bottom sheet with primary `Show {N} results` button.

### 2. Global UI States — Screens `70/78`, `71/78` (M5.2)
- Create/upgrade **`useDelayedLoading(isLoading, 150, 300)`** hook so:
  - Skeletons appear **only after `150ms`** (never flash on fast loads)
  - Once shown, skeletons stay visible for at least **`300ms`**
  - Shimmer stops under `prefers-reduced-motion: reduce`
  - **Login form NEVER uses skeletons**
  - Buttons show inline spinner (never skeleton).
- Audit **every list & detail view** (`Dashboard`, `My Requests`, `Inbox`, `All Requests`, `Audit`, `Request Detail`, `Users`, `Workflows`, `Delegations`, `Notifications`) for:
  - Layout-matched `SkeletonLoader`
  - `EmptyState` (using exact boilerplate illustrations `ill-empty-requests.svg`, `ill-empty-inbox.svg`, `ill-empty-search.svg`, `ill-empty-notifications.svg`) with actionable CTA (`+ New request`, `Clear filters`)
  - `ErrorState` displaying the **server error message** + **`Try again`** button wired to RTK Query `refetch()`
  - Global **`OfflineBanner`** driven by `window` `'online'`/`'offline'` events (cleans up listeners on unmount!).

### 3. Responsive Layout & Accessibility Pass (M5.3)
- Audit across **`375px` (mobile)**, **`768px` (tablet)**, **`1280px` (desktop)**:
  - Zero horizontal overflow (except intentional scrollable tables if needed)
  - Desktop top nav → `<1024px` hamburger drawer → `<768px` bottom tab bar
  - Every table converts cleanly to card list `< 768px`
  - Every modal/dialog/drawer becomes full-screen sheet `< 768px`
  - **Every interactive control meets `44×44px` minimum tap target**
  - Form-level error banner summarises errors and moves focus to first invalid field
  - Focus ring (`3px solid var(--focus)` + `2px` offset) never removed.

### 4. Form Validation & UX Hardening (M5.4 + `Q6-B`)
- Audit **every single form & dialog** (`Login`, `Register`, `New Request`, `Sent Back Edit`, `Request a Manager`, `Edit User`, `WorkflowBuilder`, `New Delegation`, `Approve`, `Reject`, `Send Back`, `Manager Request Reject`):
  - All messages pulled from **`client/src/utils/validation.ts`** (no duplicated strings!)
  - Required fields validate **on `blur` AND on `submit`**
  - Password fields use `PasswordInput` show/hide toggle
  - **ALL submit buttons stay disabled until the form/dialog is valid (`Q6-B` — including Reject & Send Back!)**
  - Async email check shows inline spinner while checking
  - Server-side `fieldErrors` map directly onto matching form fields (`aria-describedby` linked!).

### 5. Documentation & Coverage (`README.md`)
- Update root `README.md` with:
  - Project overview, architecture & tech stack
  - Setup steps (standalone MongoDB `mongodb://127.0.0.1:27017/approveit` — no replica set required!)
  - Environment variable reference (client & server `.env.example`)
  - Database schema & 10-collection data model diagram (Mermaid `erDiagram`)
  - Design decisions & viva rationale (optimistic `version` + atomic conditional `findOneAndUpdate` + compensating rollback for standalone MongoDB, snapshot workflow, `crypto.scrypt` password hashing, strict same-role delegation, timeout auto-advance → auto-approve on final step, `tokenHelper`, HR self-request routing)
  - All 37 API endpoints with sample request/response JSON (pointing to `/api-docs`)
  - Demo accounts table (**including `hr2@approveit.test`**, password `Test@1234`)
  - Placeholder section to paste final Jest `--coverage` tables for client & server (`>= 75%`).

---

## Exact Files to Create or Modify
1. `client/src/hooks/useListFilters.ts`, `client/src/hooks/useDelayedLoading.ts`, `client/src/hooks/useOnlineStatus.ts`
2. Update `FilterBar.tsx`, `SkeletonLoader.tsx`, `EmptyState.tsx`, `ErrorState.tsx`, `OfflineBanner.tsx`, `validation.ts`
3. Targeted SCSS/TSX hardening edits across pages & dialogs listed above
4. Root `README.md`
5. Tests: `useListFilters.test.ts`, `useDelayedLoading.test.ts`, `useOnlineStatus.test.ts`, `validation.test.ts`

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
