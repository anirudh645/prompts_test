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

=================================================
Ran list Client source files for commit plan

Run these commands **inside the frontend folder (`Client/`)** on the other device (PowerShell-safe, no `&&`). They commit every file cleanly in **M1 → M10** order.

### Setup (if Git isn't initialized inside `Client/` yet)
```powershell
cd C:\React_Node\december_disconnect\Client
git init
git branch -M main
```

---

### M1 — Foundation, Connect screen, AppShell, Settings & Theme
```powershell
git add .gitignore .prettierrc.json eslint.config.js index.html jest.config.cjs package.json package-lock.json tsconfig.json tsconfig.jest.json vite.config.ts ASSUMPTIONS.md DESIGN_GUIDE.md
git add src/main.tsx src/vite-env.d.ts src/App.tsx src/App.test.tsx src/styles src/test src/types/api.ts src/api src/store
git add src/components/ui/Badge.tsx src/components/ui/Badge.module.scss src/components/ui/Button.tsx src/components/ui/Button.module.scss src/components/ui/Icon.tsx src/components/ui/Icon.module.scss src/components/ui/Illustration.tsx
git add src/components/shell/AppShell.tsx src/components/shell/AppShell.module.scss src/components/shell/navConfig.ts src/components/shell/__tests__/AppShell.test.tsx
git add src/features/common/PlaceholderScreen.tsx src/features/connect src/features/settings
# Optional: include if you want Lumi_Assets in the repo
git add public/Lumi_Assets
git commit -m "feat(m1): app foundation, connect screen, shell, settings & theme"
```

### M2 — Tasks, Notes, Version Diff, Conflicts & WindowedList
```powershell
git add src/utils/idempotency.ts src/components/ui/DiffViewer.tsx src/components/ui/DiffViewer.module.scss src/components/ui/WindowedList.tsx src/components/ui/WindowedList.module.scss src/components/ui/__tests__/DiffViewer.test.tsx src/components/ui/__tests__/WindowedList.test.tsx src/features/common/ConflictModal.tsx src/features/common/ConflictModal.module.scss src/features/tasks src/features/notes
git commit -m "feat(m2): tasks, notes, history diff, conflicts & windowed list"
```

### M3 — Calendar & Sandboxed Files
```powershell
git add src/utils/datetime.ts src/utils/__tests__/datetime.test.ts src/features/calendar src/features/files
git commit -m "feat(m3): self-built calendar with DST helpers & sandboxed file browser"
```

### M4 — Streaming Chat, Jobs, Reminders & Uploads
```powershell
git add src/features/chat src/features/jobs
git commit -m "feat(m4): streaming chat with stop/retry, job queue & resumable uploads"
```

### M5 — SafeMarkdown, Models & Usage
```powershell
git add src/components/ui/SafeMarkdown.tsx src/components/ui/__tests__/SafeMarkdown.test.tsx src/features/models src/features/usage
git commit -m "feat(m5): safe markdown, model catalog & exact usage cost tracking"
```

### M6 — Knowledge Base & Cited Answers
```powershell
git add src/features/documents
git commit -m "feat(m6): document indexing, cited answers, contradictions & quality chart"
```

### M7 — Assistants, Runs & Memory
```powershell
git add src/features/assistants/AssistantsScreen.tsx src/features/assistants/AssistantsScreen.module.scss src/features/assistants/__tests__/AssistantsScreen.test.tsx src/features/runs src/features/memory
git commit -m "feat(m7): meeting analyzer, sandboxed presentation, drafts, runs & memory"
```

### M8 — Safety, Approvals, Rules, Audit & Privacy
```powershell
git add src/features/safety
git commit -m "feat(m8): approvals, dry-run mode, rules tester, audit verify & privacy controls"
```

### M9 — Routing, Custom Assistants/Plug-ins/MCP & Workflow Builder
```powershell
git add src/features/assistants/ManageToolsPanel.tsx src/features/assistants/ManageToolsPanel.module.scss src/features/assistants/__tests__/ManageToolsPanel.test.tsx src/features/workflows
git commit -m "feat(m9): unified routing, custom tools/MCP manager & SVG workflow builder"
```

### M10 — Quality Dashboard, Command Palette & README
```powershell
git add src/components/shell/CommandPalette.tsx src/components/shell/__tests__/CommandPalette.test.tsx src/features/quality README.md
git commit -m "feat(m10): quality & forecast screen, command palette & README"
```

---

### Verify & Push
```powershell
git status
git log --oneline
```
*(Should show nothing left untracked except ignored folders like `node_modules/`, `dist/`, `coverage/`.)*

Then push to your repo:
```powershell
git remote add origin https://github.com/anirudh645/test_frontend.git
git push -u origin main
```
*(If `origin` already exists and has older commits you want to check first, run `git remote -v` before adding it.)*
