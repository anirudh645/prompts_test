# Prompt 14 — Milestone 3 Frontend: Delegations Page & Window Timeline

> **Type:** Build (Frontend) | **Milestone:** M3.3 | **FRs:** `FR-21`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Tech Stack & Dependencies from Prompts 01–12
- React 19, TypeScript 5.x (strict, no `any`), SCSS + CSS custom properties, Redux Toolkit + RTK Query (`baseApi`), `Modal`, `Tabs`, `ConfirmDialog`, `Avatar`, `RoleBadge`, `StatusBadge`, `Button`, `EmptyState`, `ErrorState`, `Skeleton`, `toastService`.
- Backend endpoints ready:
  - `GET /delegations?tab=active|past&page=&size=&sort=`
  - `POST /delegations` (`{ delegateId, startDate, endDate }`)
  - `DELETE /delegations/{id}` (`204`)
  - `GET /users?picker=delegates` (same-role peers only, excluding self)

---

## Exact Visual Specs (Copied from Design Document) — Screens `58/78`, `59/78`
- H1: **`Delegations`**, subtitle `Hand over approvals while away. The delegate sees your pending items during the window.`, primary button **`+ New delegation`**.
- Tabs: **`Active & scheduled`** | **`Past`**.
- **Delegation Window Timeline (`DelegationTimeline`):** Horizontal Gantt timeline (desktop/tablet) covering the next ~21 days (`Today` vertical marker line, green `Active · ends Dec 24` bars, amber `Scheduled` bars).
- **Delegation Cards / List:**
  - Avatar + Delegate Name + `RoleBadge` + status pill (`Active` green, `Scheduled` amber, `Ended` / `Removed` gray — note: do NOT use `Approved`/`Pending`!)
  - Date range + relative hint (`ends in 8 days` / `starts in 14 days`)
  - Real count: **`{N} requests approved on your behalf`** (or `Not used yet`)
  - **`Remove`** button for active/scheduled delegations (opens `ConfirmDialog`: `"Remove delegation? {name} will immediately stop seeing your pending items. Past decisions remain recorded as 'on behalf of'."`)
- Info banner at bottom: **`When a delegation ends, the delegate immediately stops seeing your items. Decisions already taken stay on the record as "on behalf of".`**
- **`New delegation` Modal:**
  - Subtitle: `Choose who acts for you and for how long.`
  - `Delegate *`: searchable picker of **same-role peers only** (for `MANAGER` → other `MANAGER` users; for `HR` → other `HR` users; excluding self; `ADMIN` has no delegations page/button!)
  - `Dates *`: `From` / `To` date range (cannot be in the past; `endDate >= startDate`)
  - Inline server error box (e.g., **`Circular delegation. Isha Rao already delegates to you from Dec 26. Choose another delegate or dates.`**)
  - Actions: `Cancel` | **`Create delegation`** (**disabled until valid — `Q6-B`**).
- Mobile (`<768px`): stacked cards + full-screen `New delegation` sheet.

---

## Exact Files to Create or Modify
1. `client/src/features/delegations/{delegationTypes.ts,delegationsApi.ts,delegationsSlice.ts}`
2. Organisms: `DelegationTimeline.tsx` + `.module.scss`, `NewDelegationModal.tsx` + `.module.scss`
3. Page: `DelegationsPage.tsx` + `.module.scss`
4. Update `client/src/app/store.ts` & `client/src/routes/AppRoutes.tsx`
5. Tests: `DelegationsPage.test.tsx` (cover: create delegation, circular error rendered inline, delete calls `DELETE` and refreshes list, Employee blocked by `RoleRoute`).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
