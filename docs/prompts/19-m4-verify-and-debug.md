# Prompt 19 — Milestone 4 Verify & Debug Prompt

> **Type:** Verify & Debug | **Milestone:** M4 | **Covers:** `FR-24`–`FR-28`, `M4.1`–`M4.4`

---

## Instructions for the AI
Review the pasted code, test results, and error logs below against **every checklist item**. Output:
1. A Pass / Fail / Blocked table (citing exact file & line for failures).
2. Root-cause diagnosis for every failure or console/network/build warning.
3. **Minimal, targeted copy-paste fixes** without breaking M1–M3 or untouched boilerplate.

If any needed file or log is missing, **STOP and ask me for that exact snippet rather than guessing**.

---

## 1. Visual Checklist (Matched to Design Document Slides)
- **`31/78`, `33/78`, `34/78`, `35/78` (Dashboards):** Employee (4 KPIs, recent requests, balance meter, latest stepper, manager request card); Manager (4 KPIs, waiting list, recent team requests, team week grid, active delegation banner); HR/Admin (4 KPIs, type donut, status mix bar, longest waiting, Admin-only dashed shortcut strip hidden from HR).
- **`68/78` (All Requests):** Multi-filter `FilterBar` + removable chips, `SLARing`, `#2041` IDs, NO checkboxes, pagination, mobile cards.
- **`69/78` (Audit Explorer):** Split table + right `History · #number` panel (`All | Decisions | System`), clickable request IDs.
- **`15/78` & `29/78` (NotificationBell):** Unread count badge (`9+` cap), `All | Unread` tabs, `Mark all read`, `TODAY | EARLIER`, `View all notifications` → `/notifications`.
- **`13/78` & `21/78` (Toasts):** Queue max 3 visible, `5s` auto-dismiss, hover pauses, `Esc` dismisses top.

## 2. Acceptance Criteria Pass / Fail Checklist
- [ ] Dashboard numbers match live DB counts for all 4 roles (no hardcoded values).
- [ ] Quick actions navigate to the exact expected routes.
- [ ] HR & Admin can find any request using combined filters (type + status + employee + date range) and open its full history.
- [ ] Employee & Manager calling `/requests/all` or `/audit` are redirected to `/unauthorized` (and server returns `403`).
- [ ] Redux DevTools shows all slices (`auth`, `requests`, `inbox`, `workflows`, `delegations`, `toasts`) and RTK Query cache actions.
- [ ] Refreshing page rehydrates signed-in user cleanly.
- [ ] Notification bell updates after an approval/rejection/escalation, persists `readAt` across refresh, and `Mark all read` sets count to `0`.
- [ ] `NotificationBell` stops polling after logout (no `401` polling loop!).
- [ ] Jest coverage `>= 75%` on **both** client and server.

## 3. Edge Cases & Debugging Checks
- `GET /requests/all` is not shadowed by `GET /requests/:id` in Express.
- Audit records with `requestId: null` (e.g. `USER_UPDATED`, `DELEGATED`) render cleanly (`—` in Request column) without crashing side panel selection.
- Zero `avgDecisionTimeHours` (brand new DB) displays `—` instead of `NaN h`.

---

--- PASTE RELEVANT CODE & ERROR LOGS BELOW ---
