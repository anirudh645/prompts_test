# Prompt 10 — Milestone 2 Verify & Debug Prompt

> **Type:** Verify & Debug | **Milestone:** M2 | **Covers:** `FR-05`–`FR-14`, `M2.1`–`M2.4`

---

## Instructions for the AI
Review the pasted code, test results, and error logs below against **every checklist item**. Output:
1. A Pass / Fail / Blocked table (citing exact file & line for failures).
2. Root-cause diagnosis for every failure or console/network/build warning.
3. **Minimal, targeted copy-paste fixes** without breaking M1 or untouched boilerplate files.

If any needed file or log is missing, **STOP and ask me for that exact snippet rather than guessing**.

---

## 1. Visual Checklist (Matched to Design Document Slides)
- **`60/78` (Workflows List):** 3 cards (`Leave`, `WFH`, `Expense`), `Active` pill, chain preview, `in progress` count, `Edit`.
- **`61/78`, `63/78`, `74/78` (WorkflowBuilder):** Dotted pipeline canvas, `Raised`→steps→`Approved`, `+` insert connectors, skip condition pill, inline expanded editor (`min | hours`), `Path summary` + `Checks` sidebar, unsaved guard modal.
- **`64/78` & `65/78` (Users & Tree Picker):** `420px` slide-over drawer, pending manager-request banner, `ManagerTreePicker` disables self (`This user`) & descendants (`Would loop`) with explicit explanation.
- **`66/78` & `67/78` (Manager Requests):** `Pending | Decided` tabs, `NOW → REQUESTED`, warning banner about in-progress requests, Reject dialog button **disabled when comment empty (`Q6-B`)**.
- **`36/78` & `37/78` (My Requests):** NO checkboxes, debounced `FilterBar`, sortable `STATUS`, running `#2041` IDs, mobile card list + filter sheet, `Pagination` (`[10, 20, 50]`).
- **`38/78`, `39/78`, `44/78`, `75/78` (New Request):** Dynamic `Leave | WFH | Expense`, `DateRangeCalendar` w/ holiday dot & red overlap hatch, `LeaveBalanceMeter`, live `ApprovalPathPreview` (`250ms` debounce), mobile accordion, no-manager blocked card + `RequestAManagerDialog`.

## 2. Acceptance Criteria Pass / Fail Checklist
- [ ] Admin updates a workflow condition (e.g. `amount > 1000`); a newly raised expense immediately follows the new chain with zero code change; older in-progress requests keep their snapshotted chain.
- [ ] Rejecting all-conditional workflows or empty-step workflows fails on client AND server.
- [ ] Seed script is idempotent, creates editable 2026 starter holidays (incl. `2026-12-25`), categories, 3 workflows, and all demo accounts including **`hr2@approveit.test`**.
- [ ] Reporting-line loop (`A → B → C → A`) and self-reporting (`A → A`) are rejected client + server.
- [ ] Non-Admin calling `PUT /users/:id` or `/workflows` returns `403`.
- [ ] `Dec 21–25, 2026` counts as **`4 working days`** (Christmas skipped).
- [ ] Overlapping Leave/WFH, excess leave, 0 working days, future expense date, and `reason > 250` chars are rejected with matching inline field errors.
- [ ] Employee without a manager sees the blocked state and can submit **only one** pending manager-change request; approving notifies BOTH employee and requested manager and records audit entry.
- [ ] `HR` user raising their own request succeeds (no manager required) and routes to other HR users.
- [ ] Withdrawing a `PENDING` Leave decrements `leavePending` atomically.
- [ ] All search inputs use `useDebounce`; lists auto-refresh via RTK Query tag invalidation with zero console warnings.
- [ ] Jest coverage `>= 75%` on **both** client and server.

## 3. Edge Cases & Debugging Checks
- Re-running `npm run seed` must NOT reset the `requestNumber` counter below existing requests.
- Timezone check: `'2026-12-25'` never shifts to Dec 24 in IST/UTC conversions.
- Navigating away rapidly during `POST /requests/preview` causes zero AbortError/memory-leak warnings.

---

--- PASTE RELEVANT CODE & ERROR LOGS BELOW ---
