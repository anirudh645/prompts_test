# Prompt 21 — Final Milestone 5 & Pre-Evaluation Verify & Debug Prompt

> **Type:** Verify & Debug (Final Gate) | **Milestone:** M5 & All M1–M4 | **Covers:** All `FR-01`–`FR-30`, All ACs

---

## Instructions for the AI
Perform a final end-to-end readiness review against the pasted code, Jest coverage summaries, Swagger spec, screenshots/DevTools logs, and manual rehearsal notes below. Output:
1. A strict Pass / Fail / Risk table covering every item below.
2. Root-cause fix steps for any remaining issue (minimal surgical edits only — never break working modules or untouched boilerplate `.github/`, `Dockerfile`, `nginx.conf`, `default.conf`, `bypass`).
3. A final **Viva Readiness Check** confirming key design decisions can be demonstrated live.

If any test log, coverage summary, or file is missing, **STOP and ask me for it before concluding PASS**.

---

## 1. Visual Alignment Audit (All 72 Unique Design Document Slides)
- [ ] Design tokens match Slide 06–09 (periwinkle `#97A5F7`, surfaces `#F6F7FC`/`#FFFFFF`, `Inter`, 4px scale, exact status colors).
- [ ] Auth pages (`22–26/78`), App Shell (`27–29/78`), System Error pages (`30/78`).
- [ ] Dashboards (`31–35/78`) for all 4 roles (Employee, Manager incl. recent team requests, HR, Admin w/ shortcuts strip).
- [ ] My Requests (`36–37/78`), New Request + Overlap Calendar + Live Path Preview (`38–39/78`, `75/78`), Request Detail + Dialogs + Sent Back + No Manager (`40–44/78`, `54–57/78`, `76/78`).
- [ ] Approval Inbox (`45–46/78`, `53/78`), Delegations + Gantt Timeline (`58–59/78`).
- [ ] Admin Workflows (`60/78`), WorkflowBuilder (`61–63/78`, `74/78`), Users + Tree Picker (`64–65/78`), Manager Requests (`66–67/78`).
- [ ] HR/Admin All Requests (`68/78`) & Audit Explorer (`69/78`), Global Loading/Empty/Error (`70–71/78`).

## 2. Full Requirements & API Audit (All 37 Endpoints)
- [ ] All **33 required endpoints** from Project PDF + **4 approved Decisions PDF endpoints** (`GET /auth/email-available`, `GET /requests/form-options`, `POST /requests/preview`, `POST /notifications/read-all`) exist, match exact paths/methods/status codes, and are documented in `/api-docs` Swagger UI.
- [ ] Zero `fetch`/`axios` calls outside `baseApi`; zero direct `sessionStorage` access outside `tokenHelper.ts`; zero `bcrypt`/`bcryptjs` (uses built-in `crypto.scrypt`).
- [ ] Zero hardcoded business rules or mock data in UI; zero `passwordHash` or `__v` leaked in responses.
- [ ] Zero TypeScript `any` in domain types; zero class components; zero React console errors/warnings.
- [ ] Every list view uses unified `FilterBar` + `Pagination` (`[10, 20, 50]`), debounced search, resets cleanly on unmount.
- [ ] Every form & dialog follows **`Q6-B`** (submit disabled until valid, incl. Reject & Send Back; errors on blur + server `fieldErrors` mapped).
- [ ] Chrome DevTools at **`375px`**, **`768px`**, **`1280px`** shows zero overflow, broken layouts, or tap targets `< 44×44px`.

## 3. Testing, Demo Data & Git Hygiene Check
- [ ] Client Jest coverage (`npm run test:coverage`): statements/branches/functions/lines **`>= 75%`**.
- [ ] Server Jest coverage (`npm run test:coverage`): statements/branches/functions/lines **`>= 75%`**.
- [ ] Coverage summaries included in root `README.md` alongside MongoDB `rs0` replica-set setup instructions.
- [ ] Demo accounts seeded and verified with password `Test@1234`: `admin@approveit.test`, `hr@approveit.test`, **`hr2@approveit.test`**, `manager1@approveit.test`, `manager2@approveit.test`, `employee1`–`4@approveit.test`.
- [ ] At least one workflow step configured with **1-minute escalation timeout** for live evaluation rehearsal.
- [ ] Live rehearsal passes: Register→Login→Refresh→Logout · No-Manager→Request Manager→Admin Approve · Raise Leave/WFH/Expense→Preview Updates · Multi-step Approve→Balance Deducted Once · Send Back→Edit & Resubmit→Restarts Step 1 · Cancel Future Leave→Balance Restored · Simultaneous Approve→`200` + `409 ConflictNotice` · Same-Role Delegation `"on behalf of"` + Remove · 1-min Timeout advances to next step / auto-approves on final step · Bell 30 s update + Mark Read.
- [ ] Git hygiene: `.env` files NOT committed; `.gitignore` proper; feature branches + meaningful commits; untouched boilerplate preserved.

---

--- PASTE RELEVANT CODE & ERROR LOGS BELOW ---
