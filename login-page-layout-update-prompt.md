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


=============
# Fix `/requests/new` Layout & Visual Polish to Match the ApproveIt Design Doc

## Mandatory Clarification Rule
If any component file (`NewRequestPage.tsx`, `RequestForm.tsx`, `ApprovalPathPreview.tsx`, `DateRangeCalendar.tsx`, `SegmentedControl.tsx`, or their `.module.scss` files) is missing below, **STOP and ask me for it before generating code**.

## Constraints
- **Do NOT** change API payloads, RTK Query endpoints, form validation logic, or the disabled-submit rule (`Submit request` stays disabled until the form is valid).
- Use **React + TypeScript + SCSS Modules** with CSS custom properties only (no extra UI/icon/styling libraries; use existing `client/src/assets/icons/` SVGs).
- Preserve full responsiveness at `375px`, `768px`, and `1280px` (`44×44px` min tap targets, zero horizontal overflow).

## Exact Visual Bugs to Fix (From Current Screenshot → Design Doc)

1. **Page Header & Sticky Navbar Clearance:**
   - Ensure the `64px` sticky top bar has solid `background: var(--bg-surface)`, `border-bottom: 1px solid var(--border)`, and proper `z-index` so page content never clips beneath it.
   - Add proper top padding inside the main content container (`max-width: 1200px`, `padding: 24px 32px` desktop, `24px` tablet, `16px` mobile).
   - Render the **missing** page header above the 2-column layout:
     - Breadcrumb: `My Requests / New request` (`12px`, `--text-tertiary`, clickable `My Requests` link)
     - H1: `New request` (`30px / 38px`, bold `700`, `--text-primary`)
     - Subtitle: `Choose a type, fill in the details and review the approval path` (`14px`, `--text-secondary`)

2. **2-Column Grid & Card Styling:**
   - Desktop (`> 1024px`): `grid-template-columns: minmax(0, 1fr) 360px` (preview max-width `420px`), `gap: 24px`, `align-items: start`.
   - Form card: `background: var(--bg-surface)`, `border: 1px solid var(--border)`, `border-radius: 16px`, `padding: 24px`, `box-shadow: var(--shadow-1)`.

3. **Request Type Segmented Switcher (`Leave | WFH | Expense`):**
   - Pill container with `background: var(--bg-sunken)`, `padding: 4px`, `border-radius: 10px`, `display: inline-flex`, `gap: 4px`.
   - Add **leading 16px icons** to each option: `plane` for `Leave`, `house` for `WFH`, `receipt` for `Expense`.
   - Active tab: `background: var(--bg-surface)`, `color: var(--primary-700)`, `font-weight: 600`, `box-shadow: var(--shadow-1)`, `border-radius: 8px`.

4. **Fix Field Grid Rows & Remove Stray Calendar Button:**
   - **Remove the orphaned standalone calendar icon button** currently rendered below the `To *` field. Keep calendar trigger integrated cleanly inside the date input/field.
   - **WFH:** Put `From *` and `To *` **side-by-side** in a 2-column grid (`grid-template-columns: 1fr 1fr; gap: 16px;`, stacking on `< 640px`). Below the dates, show the green pill `{N} working days` (`bg #DDF5E7`, `fg #145C3B`, `border-radius: 99px`, `padding: 4px 10px`, `12px / 600`).
   - **Leave:** Put `Category *`, `From *`, and `To *` in a clean **3-column grid row** (stacking cleanly on tablet/mobile), followed by the green `{N} working days` pill + helper `Weekends and holidays are skipped`, then the `LeaveBalanceMeter` preview card.
   - **Expense:** `Category *` full width, then `Amount (₹) *` and `Expense date *` **side-by-side** in a 2-column row, then `Description *`.
   - All inputs: `height: 42px`, `border-radius: 10px`, `border: 1px solid var(--border)`, `padding: 0 12px`, `font-size: 14px`.

5. **Fix Info Callout Styling (`WFH does not use leave balance.`):**
   - Style with soft info tokens instead of plain gray: `background: #E3EDF5`, `color: #2F4F68`, `border: 1px solid #B9D3E6`, `border-radius: 10px`, `padding: 10px 14px`, `font-size: 13px`, leading `16px` info icon.

6. **Fix `Reason *0 / 250` Label & Counter Collision:**
   - Separate the label and character counter completely!
   - Label `Reason *` (or `Description *` for Expense) sits alone above the textarea (`margin-bottom: 6px`).
   - Place `0 / 250` **bottom-right below/inside the textarea** (`font-size: 12px`, `color: var(--text-tertiary)`, `text-align: right`, `margin-top: 4px`).
   - Textarea: `min-height: 96px`, `border-radius: 10px`, `padding: 10px 12px`, `resize: vertical`.

7. **Right-Align Form Footer Buttons (`Cancel` | `Submit request`):**
   - Put footer actions in a row aligned to the **right** (`display: flex; justify-content: flex-end; gap: 12px; margin-top: 24px;`).
   - `Cancel`: subtle ghost/secondary style (`color: var(--text-secondary)`).
   - `Submit request`: primary button with leading `send` icon (`background: var(--primary)`, `color: var(--primary-ink)`, muted disabled state when invalid).
   - Mobile (`< 768px`): sticky bottom action bar with `Cancel` + `Submit request`.

8. **Fix Right-Side `ApprovalPathPreview` Card (Exact Redlines):**
   - Make card sticky on desktop (`position: sticky; top: 88px;`).
   - Styling: `background: var(--bg-surface)`, `border: 1px solid var(--border)`, `border-radius: 16px`, `padding: 18px 20px`, `box-shadow: var(--shadow-2)`.
   - Header row: Title `This request will go through` (`15px / 600`, `--text-primary`) on left, and `updated just now` (`11px`, `--text-tertiary`, crisp contrast + `12px` refresh icon) on right.
   - Replace the plain `"1"` text badge with **`28px` circular icon nodes** (`border: 2px solid var(--primary-400)` / `--primary-300`, `14px` icon inside: `send` for requester, `user` for manager, `heart-handshake` for HR, green `check` `#5FCB93` for Approved).
   - Vertical connector: `2px` dashed `--primary-300` (`min-height: 16px`), solid green before `Approved`.
   - Conditional steps display an amber pill chip: `Added: days > 3` / `Added: amount > ₹5,000` (`bg #FFE6D5`, `fg #8E4311`, `11px / 600`).
   - Add a **bottom decision-time strip**: `background: var(--primary-50)`, `color: var(--primary-700)`, `border-radius: 10px`, `padding: 10px 12px`, `font-size: 11.5px`, text e.g. `Typical decision time 1–2 working days` (or balance note).
   - Mobile (`< 768px`): collapse into an accordion titled `Approval path · {N} steps`.

## Output Format
Output **complete, copy-paste-ready code** for every modified file with zero `// TODO` or omitted placeholders.

--- PASTE `NewRequestPage.tsx`, `NewRequestPage.module.scss`, `RequestForm.tsx`, `RequestForm.module.scss`, `ApprovalPathPreview.tsx`, `ApprovalPathPreview.module.scss`, `SegmentedControl.tsx` BELOW ---




________&&&&&&&&

$expected = @(
  "cli.py","main.py","serve.py",
  "assistant\__init__.py","assistant\config.py","assistant\config_validation.py",
  "assistant\domain.py","assistant\logging_setup.py","assistant\monitoring.py",
  "assistant\observability.py","assistant\seed_loader.py","assistant\storage.py",
  "assistant\api\__init__.py","assistant\api\app.py","assistant\api\errors.py",
  "assistant\api\handlers.py","assistant\api\middleware.py","assistant\api\schemas.py",
  "assistant\db\__init__.py","assistant\db\migrate.py","assistant\db\models.py",
  "assistant\db\migrations\env.py",
  "assistant\db\migrations\versions\001_m2_initial_schema.py",
  "assistant\db\migrations\versions\002_m3_idempotency_hooks.py",
  "assistant\db\migrations\versions\003_m4_jobs_uploads.py",
  "assistant\db\migrations\versions\004_m5_llm_gateway.py",
  "assistant\db\migrations\versions\005_m6_rag_knowledge.py",
  "assistant\db\migrations\versions\006_m7_workflows_and_memory.py",
  "assistant\db\migrations\versions\007_m8_safety_audit.py",
  "assistant\db\migrations\versions\008_m9_orchestration.py",
  "assistant\llm\__init__.py","assistant\llm\agents.py","assistant\llm\gateway.py","assistant\llm\providers.py",
  "assistant\orchestration\__init__.py","assistant\orchestration\mcp_bridge.py",
  "assistant\orchestration\router.py","assistant\orchestration\workflow_engine.py",
  "assistant\rag\__init__.py","assistant\rag\embeddings_and_chroma.py","assistant\rag\extractors.py",
  "assistant\rag\knowledge_service.py","assistant\rag\rag_agents.py","assistant\rag\rag_repository.py",
  "assistant\repositories\__init__.py","assistant\repositories\converters.py","assistant\repositories\jobs_uploads.py",
  "assistant\repositories\knowledge.py","assistant\repositories\llm_repository.py","assistant\repositories\merge.py",
  "assistant\repositories\store.py","assistant\repositories\workflow_memory_repository.py","assistant\repositories\workflows_memory.py",
  "assistant\safety\__init__.py","assistant\safety\anomaly_monitor.py","assistant\safety\audit_log.py",
  "assistant\safety\data_export_erase.py","assistant\safety\injection_guard.py","assistant\safety\pii_vault.py",
  "assistant\safety\policy_engine.py",
  "assistant\services\__init__.py","assistant\services\cache.py","assistant\services\calendar_service.py",
  "assistant\services\file_inspector.py","assistant\services\file_service.py","assistant\services\hook_service.py",
  "assistant\services\job_service.py","assistant\services\knowledge_service.py","assistant\services\note_service.py",
  "assistant\services\progress.py","assistant\services\sandbox.py","assistant\services\task_service.py",
  "assistant\services\upload_service.py",
  "assistant\workflows\__init__.py","assistant\workflows\email_assistant.py","assistant\workflows\graph_runner.py",
  "assistant\workflows\meeting_analyzer.py","assistant\workflows\memory_manager.py",
  "assistant\workflows\presentation_creator.py","assistant\workflows\rag_client.py"
)
$missing = $expected | Where-Object { -not (Test-Path "src\$_") }
if ($missing) { "MISSING:"; $missing } else { "ALL 80 FILES PRESENT!" }



_______&&&_________

$expected = "cli.py","main.py","serve.py","assistant\__init__.py","assistant\config.py","assistant\config_validation.py","assistant\domain.py","assistant\logging_setup.py","assistant\monitoring.py","assistant\observability.py","assistant\seed_loader.py","assistant\storage.py","assistant\api\__init__.py","assistant\api\app.py","assistant\api\errors.py","assistant\api\handlers.py","assistant\api\middleware.py","assistant\api\schemas.py","assistant\db\__init__.py","assistant\db\migrate.py","assistant\db\models.py","assistant\db\migrations\env.py","assistant\db\migrations\script.py.mako","assistant\db\migrations\versions\001_m2_initial_schema.py","assistant\db\migrations\versions\002_m3_idempotency_hooks.py","assistant\db\migrations\versions\003_m4_jobs_uploads.py","assistant\db\migrations\versions\004_m5_llm_gateway.py","assistant\db\migrations\versions\005_m6_rag_knowledge.py","assistant\db\migrations\versions\006_m7_workflows_and_memory.py","assistant\db\migrations\versions\007_m8_safety_audit.py","assistant\db\migrations\versions\008_m9_orchestration.py","assistant\llm\__init__.py","assistant\llm\agents.py","assistant\llm\gateway.py","assistant\llm\providers.py","assistant\orchestration\__init__.py","assistant\orchestration\mcp_bridge.py","assistant\orchestration\router.py","assistant\orchestration\workflow_engine.py","assistant\rag\__init__.py","assistant\rag\embeddings_and_chroma.py","assistant\rag\extractors.py","assistant\rag\knowledge_service.py","assistant\rag\rag_agents.py","assistant\rag\rag_repository.py","assistant\repositories\__init__.py","assistant\repositories\converters.py","assistant\repositories\jobs_uploads.py","assistant\repositories\knowledge.py","assistant\repositories\llm_repository.py","assistant\repositories\merge.py","assistant\repositories\store.py","assistant\repositories\workflow_memory_repository.py","assistant\repositories\workflows_memory.py","assistant\safety\__init__.py","assistant\safety\anomaly_monitor.py","assistant\safety\audit_log.py","assistant\safety\data_export_erase.py","assistant\safety\injection_guard.py","assistant\safety\pii_vault.py","assistant\safety\policy_engine.py","assistant\services\__init__.py","assistant\services\cache.py","assistant\services\calendar_service.py","assistant\services\file_inspector.py","assistant\services\file_service.py","assistant\services\hook_service.py","assistant\services\job_service.py","assistant\services\knowledge_service.py","assistant\services\note_service.py","assistant\services\progress.py","assistant\services\sandbox.py","assistant\services\task_service.py","assistant\services\upload_service.py","assistant\workflows\__init__.py","assistant\workflows\email_assistant.py","assistant\workflows\graph_runner.py","assistant\workflows\meeting_analyzer.py","assistant\workflows\memory_manager.py","assistant\workflows\presentation_creator.py","assistant\workflows\rag_client.py"; $m = $expected | Where-Object { -not (Test-Path (Join-Path "src" $_)) }; if ($m) { "MISSING:"; $m } else { "ALL 81 FILES PRESENT!" }



______&&&__________

curl.exe -i "<BASE_URL>/v1/messages" `
  -H "Content-Type: application/json" `
  -H "x-portkey-api-key: <KEY>" `
  -H "x-api-key: portkey-managed" `
  -H "anthropic-version: 2023-06-01" `
  -d '{\"model\":\"claude-3-5-sonnet-latest\",\"max_tokens\":16,\"messages\":[{\"role\":\"user\",\"content\":\"hi\"}]}'