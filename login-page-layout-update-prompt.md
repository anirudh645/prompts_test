# Prompt — `/login` Page Layout & Illustration Alignment Update

> **Target Route:** `/login` (`LoginPage.tsx` + `LoginPage.module.scss`)
> **Reference Design Slide:** `Login · Desktop` (`22/78` — light mode) & `Login · Tablet & Mobile` (`24/78`)

---

## Mandatory Clarification Rule
If any required file (`LoginPage.tsx`, `LoginPage.module.scss`, or the hero illustration component/asset) is missing from the context below, **STOP and ask me for it before generating code rather than assuming**.

---

## Task
Update the `/login` page layout to match the ApproveIt design doc more closely:

1. **Left panel illustration positioning:** Move the 3 stacked floating card illustrations higher up and slightly to the right so they sit vertically centered beside the headline/bullet list, instead of stacked below the text. Remove the oversized colored circles behind them and use subtle, soft rounded-rectangle background glow/shapes.
2. **Left panel spacing & hierarchy:** Align the `ApproveIt` logo, headline (**"Approvals that never get lost"**), subtitle, and the three feature bullets tightly together on the left side of the panel with balanced padding and left-aligned margins.
3. **Split-pane proportions:** Make the left brand panel slightly wider (**~55–60% width**) or tighten the right panel spacing so the **"Welcome back"** login card sits centered in the right half without excessive empty space between the two panels.
4. **Visual polish:** Keep the exact form fields (`Email address *`, `Password *`), password show/hide toggle, and full-width **"Sign in →"** button, and ensure the left-panel background gradient is subtle and cohesive with the card illustrations.

---

## Exact Design Tokens & Visual Guardrails
- **Font:** `Inter, system-ui, sans-serif`
- **Brand & Surface Tokens:**
  - `--bg-base: #F6F7FC` · `--bg-surface: #FFFFFF` · `--border: #E3E6F0`
  - `--primary-50: #F3F5FF` · `--primary-100: #E6EAFF` · `--primary-200: #D0D7FF` · `--primary-400: #97A5F7` · `--primary-500: #7D8DF2` · `--primary-600: #5D6FE0`
  - `--text-primary: #1E2340` · `--text-secondary: #5A6280` · `--primary-ink: #141A47`
- **Exact Left-Panel Copy:**
  - Wordmark: `ApproveIt`
  - Headline: `Approvals that never get lost`
  - Subtitle: `Leave, work from home and expense requests, routed to the right people with clear deadlines.`
  - 3 Feature bullets:
    1. `Raise a request in a minute`
    2. `See exactly who approves next`
    3. `Every action stays on the record`
- **Exact Right-Panel Copy & Controls:**
  - Heading: `Welcome back` · Subtitle: `Sign in to continue`
  - `Email address *` (leading mail icon)
  - `Password *` (trailing show/hide eye toggle)
  - Full-width primary button: `Sign in →` (stays **disabled** until email format and non-empty password are valid)
  - Footer link: `New here? Create an account`
  - **No skeleton loaders** on the Login form; inline red error banner above fields on `401`.
- **Responsive Breakpoints (Do Not Regress):**
  - Desktop (`> 1024px`): 2-column split (~`55–60%` left / `40–45%` right) with the 3 floating cards positioned vertically centered beside the headline & bullets.
  - Tablet (`768–1024px`): brand panel collapses to compact top header; centered form card.
  - Mobile (`< 768px` / `375px`): compact top brand header; full-width form; `44×44px` min tap targets; zero horizontal overflow.

---

## Constraints & Output Format
- Use **React + TypeScript + SCSS Modules** (CSS custom properties only — no extra UI/styling libraries).
- Do **not** alter auth logic, API calls, `tokenHelper`, or validation behavior.
- Output **complete, copy-paste-ready code** for every modified file with **zero `// TODO` or omitted placeholders**.

---

--- PASTE `LoginPage.tsx` AND `LoginPage.module.scss` BELOW ---



============

All 4 points confirmed — please also deliver the files in 2–3 batches so nothing gets truncated.

1. GET /users picker response shape & picker=all:
- Always return the standard paginated envelope { items: [{ id, fullName, email, role }], page, size, totalItems, totalPages } for picker=managers and picker=delegates (UI can pass size=100 when loading dropdowns).
- picker=all is allowed for ADMIN and HR ONLY (403 for EMPLOYEE/MANAGER), and returns minimal fields { id, fullName, email, role } (no leave balances) for All Requests / Audit filter dropdowns.
- For picker=delegates: Yes, include mgr2 as long as mgr2.role === caller.role and mgr2._id !== caller.id (circular delegation is checked against overlapping delegation dates on POST /delegations, not managerId).

2. PUT /users/{id} field rules & response envelope:
- Yes: return 200 { user: UserDTO }.
- role must be one of ['EMPLOYEE', 'MANAGER', 'HR', 'ADMIN']; leaveTotal must be an integer >= 0 and >= user.leaveUsed.
- If changing role away from 'MANAGER' or 'HR' while other users still have managerId pointing to them: BLOCK with 400 and fieldErrors: { role: 'Reassign direct reports before changing this role' }.

3. Manager-change request envelopes & ManagerRequestDTO:
- Yes: POST /manager-change-requests returns 201 { managerRequest: ManagerRequestDTO }.
- Yes: POST /manager-change-requests/{id}/decision returns 200 { managerRequest: ManagerRequestDTO }.
- Yes: GET /manager-change-requests returns { items: ManagerRequestDTO[], page, size, totalItems, totalPages } for both EMPLOYEE (own) and ADMIN (all).
- Yes: populate employee, currentManager (or null), requestedManager, and decidedBy (or null) as { id, fullName, email, role } alongside id, reason, status, comment, decidedAt, createdAt, updatedAt.

4. Same manager check:
- Yes: if requestedManagerId equals user.managerId, return 400 with fieldErrors: { requestedManagerId: 'You already report to this manager' }.

Remember: server/ uses ESM ("type": "module") with .js imports, standalone MongoDB (NO transactions/startSession — use atomic conditional findOneAndUpdate + compensating rollback), and plain JS validators (NO zod). Proceed with Batch 1 now!

==========================

All 4 points confirmed — please deliver the files in 2–3 batches so nothing gets truncated.

1. POST /requests/preview step labels, canSubmit & balanceAfter:
- Reporting Manager step: label: 'Reporting Manager', approverName: manager.fullName (or 'Not assigned' if no manager), approverRole: null.
- HR step: label: 'HR', approverName: 'HR Team', approverRole: 'HR'.
- Yes: return HTTP 200 with canSubmit: false (instead of 400) when hasManager is false (or HR has no other HR user) or when LEAVE workingDays > available, so the UI can show the blocked state / warning cleanly without firing an error toast.
- Yes: balanceAfter = Math.max(0, available - workingDays) for LEAVE, and null for WFH / EXPENSE.

2. Initial Audit Entry & Approver Notification on POST /requests:
- Yes: call recordAudit({ event: 'SUBMITTED', category: 'DECISION', requestId, requestNumber, actorId: requesterId, details: { type, summary, toStep: 1 } }).
- Yes: send ACTION_REQUIRED notification — if approverId is set, notify approverId AND any active delegate covering today (removedAt: null, startDate <= today <= endDate); if approverRole === 'HR', notify all HR users excluding requesterId.

3. toRequestDto exact fields:
- Yes: { id, number, type, requester, category, startDate, endDate, days, amount, expenseDate, reason, status, steps, currentStep, approver, approverRole, dueAt, stepStartedAt, version, createdAt, updatedAt }.
- Use populated actor summaries ({ id, fullName, email, role } | null) for requester, approver, and step approver/actedBy/onBehalfOf when present.

4. GET /requests date range filters (from, to):
- Yes: filter against createdAt using inclusive UTC day bounds (from + 'T00:00:00.000Z' to to + 'T23:59:59.999Z').

Reminder: server/ uses ESM ("type": "module") with .js imports, standalone MongoDB (NO transactions/startSession — use atomic conditional findOneAndUpdate + compensating rollback for leavePending and Request.create), and plain JS validators (NO zod). Proceed with Batch 1 now!


=============
Here are the exact API shapes and asset paths (matched to Prompt 07 backend):

1. GET /requests/form-options:
- leaveCategories: string[] (e.g. ["Casual", "Annual", "Sick"])
- expenseCategories: string[] (e.g. ["Travel", "Meals", "Accommodation", "Office supplies", "Other"])
- holidays: { date: string; name: string }[]   // date format: "YYYY-MM-DD"
- blockedRanges: { number: number; type: string; startDate: string; endDate: string; status: string }[]

2. POST /requests/preview & POST /requests:
- POST /requests/preview body: { type: 'LEAVE' | 'WFH' | 'EXPENSE', startDate?: string, endDate?: string, amount?: number }
- POST /requests/preview response (HTTP 200 even when canSubmit is false):
  {
    workingDays: number,
    steps: {
      order: number,
      label: string,                // 'Reporting Manager' or 'HR'
      approverName: string,         // manager.fullName / 'Not assigned' / 'HR Team'
      approverRole: 'HR' | null,
      timeoutMinutes: number,
      conditionApplied: string | null
    }[],
    hasManager: boolean,
    canSubmit: boolean,
    balanceAfter: number | null     // number for LEAVE, null for WFH / EXPENSE
  }
- POST /requests body: { type, category?, startDate?, endDate?, amount?, expenseDate?, reason }
  (note: reason holds the description for EXPENSE, max 250 chars; Submit stays disabled until valid)
- POST /requests response: 201 { request: RequestDTO }

3. GET /requests & RequestDTO:
- Query params: page, size, sort, search, status, type, from, to (YYYY-MM-DD inclusive UTC bounds on createdAt)
- Response envelope: { items: RequestDTO[], page, size, totalItems, totalPages }
- Exact RequestDTO fields:
  { id, number, type, requester, category, startDate, endDate, days, amount, expenseDate, reason, status, steps, currentStep, approver, approverRole, dueAt, stepStartedAt, version, createdAt, updatedAt }
  - Display request number as #${request.number} (e.g. #2041).
  - requester, approver, and step approver/actedBy/onBehalfOf are { id, fullName, email, role } | null.
  - Note: working days field is `days` (not workingDays), and request number is `number` (not requestNumber/displayId).

4. Assets:
- ill-no-manager.svg and ill-success.svg already exist in client/src/assets/illustrations/.
- Import them via standard Vite ES imports (e.g. import illNoManager from '../../../assets/illustrations/ill-no-manager.svg'). Do NOT inline them or move them to client/public/.

Reminder: No checkboxes in MyRequests table, page sizes [10, 20, 50], strict TypeScript (no any), SCSS Modules with CSS custom properties, and please deliver in 2–3 batches so nothing gets truncated. Proceed!