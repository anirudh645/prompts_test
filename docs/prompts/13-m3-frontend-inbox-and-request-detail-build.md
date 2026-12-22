# Prompt 13 — Milestone 3 Frontend: Approval Inbox, Request Detail, Stepper, SLA Ring, AuditTimeline & ConflictNotice

> **Type:** Build (Frontend) | **Milestone:** M3.1, M3.2, M3.4 | **FRs:** `FR-14`–`FR-20`, `FR-22`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Tech Stack & Dependencies from Prompts 01–12
- React 19, TypeScript 5.x (strict, no `any`), SCSS + CSS custom properties, Redux Toolkit + RTK Query (`baseApi`), `useDebounce`, `FilterBar`, `Pagination`, `Modal`, `Tabs`, `StatusBadge`, `RoleBadge`, `RequestTypeBadge`, `Avatar`, `Button`, `Skeleton`, `toastService`.
- Backend endpoints ready:
  - `GET /requests/inbox?tab=waiting|delegated|decided`
  - `GET /requests/{id}` (returns `{ request, permissions, requesterContext? }`)
  - `GET /requests/{id}/history?filter=all|decisions|system`
  - `POST /requests/{id}/actions` (`{ action, version, comment? }` → `200` or `409` w/ `conflict` payload)
  - `PUT /requests/{id}` (edit & resubmit `SENT_BACK`)
  - `POST /requests/{id}/withdraw`, `POST /requests/{id}/cancel`

---

## Exact Visual Specs & Redlines (Copied from Design Document)

### 1. Approval Inbox (`/inbox`) — Screens `45/78`, `77/78`
- H1: **`Approval Inbox`**, subtitle `{waiting} waiting · {overdue} are over 24 hours`.
- Right keyboard hint (`Q12-A`): keycaps **`J`** **`K`** `move` · **`Enter`** `open`.
- **Keyboard navigation (`J`/`K` + `Enter`):** moving highlights row with `--primary-100` fill and announces selected row to screen readers; `Enter` navigates to `/requests/:id`. Ignore keys when focused inside an input.
- Tabs: **`Waiting for me [N]`** | **`Delegated to me [N]`** | **`Decided`**.
- Toolbar: `Search requester...` (debounced), type chips (`All types | Leave | WFH | Expense`), sort dropdown (`⇅ Longest waiting`).
- Table (desktop, NO checkboxes; cards on `<768px`): `TIME LEFT` (**`SLARing` `40px`**), `REQUESTED BY` (avatar + name), `TYPE`, `SUMMARY`, `WAITING AT`, `RAISED`, **`Review`** button (navigates to `/requests/:id` — Reject/Send Back always happen on detail page!).

### 2. `SLARing` Atom & Redlines — Screens `19/78`, `76/78`
- Sizes: `46px` (stepper, with `32px` avatar inside + `12px` initials), `56px` (lists), `40px` (tables); stroke `4–5px`; track `--bg-sunken`.
- Fill ratio = `timeLeft / timeoutMs`, animates `450ms` (`--ease-emphasis`; instant under reduced motion).
- Color switches: green (`> 50%`), amber (`15%–50%`), red (`< 15%`), **overdue** (`"+Xh"`, soft red halo `4px` at `25%`).
- A11y: text alternative e.g. `"22 hours left"` / `"Overdue by 2 hours"`.

### 3. Request Detail (`/requests/:id`) — Screens `40/78`, `42/78`, `54/78`, `56/78`, `57/78`
- **If acting as delegate:** top purple info banner **`Acting on behalf of {delegatorName} until {untilDate}. Your decision is recorded as "on behalf of".`**
- Header: Breadcrumb (`My Requests > #2041` or `Inbox > #2044`), H1 **`{Type} · {Dates/Amount}`** + `StatusBadge` + **`RoleAwareActionBar`** right-aligned (sticky bottom sheet on mobile with primary action first!).
  - **`RoleAwareActionBar` exact matrix (`21/78`):**
    - `Requester`: `PENDING` → `Withdraw` · `SENT_BACK` → `Edit & resubmit` + `Withdraw` · `APPROVED` (future Leave) → `Cancel leave` · Final → none
    - `Current approver` / `Active delegate`: `PENDING` → `Send back` | `Reject` (danger) | `Approve` (primary) · `SENT_BACK` → `"Waiting on requester"` · Others → none
    - `HR / Admin (read-only)`: none (already viewing history)
- **2-Column Desktop Grid:**
  - Left: **`Request details`** card (`#number`, `Requested by`, `Type` + category, `Dates` + working days or `Amount` + `Expense date`, `Reason`, `Balance impact`, `Raised`) + **`Approval chain`** card (**`ApprovalStepper`**: `<ol>`, horizontal desktop / vertical mobile, `32px` nodes, `118px` cols, `3px` connectors solid done / dashed upcoming, `aria-current="step"`, active SLA ring!).
  - Right: **`Requester context`** card (**only when `requesterContext` returned — `Q7-A`!**): `{N} d Available`, `{N} Approved this year`, `{N} Rejected`, plus amber warning banner if teammates overlap (`"{name} is also off on {dates}."`) + **`History`** card (**`AuditTimeline`** — **NO Comments tab per `Q3-A`!**).

### 4. `AuditTimeline` Organism — Screens `20/78`, `76/78`
- Filter tabs: **`All`** | **`Decisions`** | **`System`**.
- Ordered list `<ol>` grouped by stage/date, `28px` nodes (`2px` border, `14px` icon), `2px` vertical line, actor avatar + `"on behalf of {name}"` purple chip when delegated, `<time>` relative (`<24h`) / absolute tooltip, comment bubble (`border-radius: 4px 12px 12px 12px`, primary-soft, `12.5px`, `line-height: 1.5`, clamps at **4 lines** with `Show more` button `aria-expanded`).
- Mobile compact mode: latest 3 events + `Show full history` button.

### 5. Decision, Confirm & Sent-Back Dialogs — Screens `43/78`, `44/78`, `55/78`
- **Approve modal:** `Approve request`, summary, optional comment (`0 / 300`), `Cancel` | `Approve`.
- **Send back modal (`Q6-B`!):** `Send back to requester`, `The requester can edit and resubmit. The chain restarts from Step 1.`, **`Comment *`** (`0 / 300`), static quick-reply chips (**`Dates clash with release`**, **`Needs the bill`**, **`Check with HR`** — clicking appends chip text!), `Cancel` | **`Send back`** (**DISABLED until comment non-empty!** Error `"A comment is required"` on blur!).
- **Reject modal (`Q6-B`!):** `Reject request`, `This ends the request. The requester is notified with your comment.`, **`Comment *`** (`0 / 300`), same 3 quick-reply chips, `Cancel` | **`Reject`** (**DISABLED until comment non-empty!** Error `"A comment is required"` on blur!).
- **Withdraw modal:** `Withdraw this request?`, safe `Keep request` left | danger `Withdraw` right.
- **Cancel Leave modal:** `Cancel this approved leave?`, balance chip `Available balance: {old} → {new} days`, `Keep leave` | danger `Cancel leave`.
- **Sent Back Edit & Resubmit:** Purple banner quoting approver's send-back comment, editable form (type locked!), info callout (`Resubmitting restarts approval from Step 1. Earlier approvals no longer count.`), `Discard changes` | `Resubmit` (disabled until valid).

### 6. `ConflictNotice` Modal (`409 Conflict`) — Screens `21/78`, `56/78`, `57/78`
- Warning icon, **`This request was just updated`**, `"{actorName} acted on it {relativeTime}, so this action was not applied. Nothing has been changed."`
- Diff rows: `Current step: ~~{previousStep}~~ → {currentStep}`, `Status: {StatusBadge}`
- Actions: `Close` | **`View latest`** (primary w/ refresh icon — refetches `GET /requests/:id` & history!).

---

## Exact Files to Create or Modify
1. `client/src/features/inbox/{inboxApi.ts,inboxSlice.ts}`
2. Update `client/src/features/requests/requestsApi.ts` (add detail, history, action, resubmit, cancel endpoints)
3. Atoms: `SLARing.tsx` + `.module.scss`, `StepperNode.tsx` + `.module.scss`
4. Molecules: `CommentComposer.tsx` (with quick chips & `0 / 300`), `ConfirmDialog.tsx`, `RequesterContextCard.tsx`
5. Organisms: `ApprovalStepper.tsx`, `AuditTimeline.tsx`, `RoleAwareActionBar.tsx`, `ConflictNotice.tsx`, `DecisionDialog.tsx`, `SentBackEditor.tsx`
6. Pages: `InboxPage.tsx`, `RequestDetailPage.tsx` (with `.module.scss`)
7. Update `client/src/app/store.ts` & `client/src/routes/AppRoutes.tsx`
8. Tests: `SLARing.test.tsx`, `InboxPage.test.tsx` (tabs + `J`/`K` + `Enter`), `RequestDetailPage.test.tsx` (role-aware actions matrix, `requesterContext`, `ConflictNotice` on `409`), `DecisionDialog.test.tsx` (`Q6-B` disabled when comment empty, quick-reply chip inserts text).

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
