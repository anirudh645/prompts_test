# Prompt 04 — Milestone 1 Verify & Debug Prompt

> **Type:** Verify & Debug | **Milestone:** M1 | **Covers:** `FR-01`–`FR-04`, `M1.1`–`M1.4`

---

## Instructions for the AI
Review the pasted code, test results, and error logs below against **every checklist item**. Output:
1. A Pass / Fail / Blocked table for every check (citing exact file & line where issues occur).
2. Root-cause diagnosis for every failure or console/network/build warning.
3. **Minimal, targeted copy-paste fixes** without breaking passing files or altering untouched boilerplate (`.github/`, `Dockerfile`, `nginx.conf`, `default.conf`, `bypass`).

If any needed file or log is missing to diagnose an issue, **STOP and ask me for that exact snippet rather than guessing**.

---

## 1. Visual Checklist (Matched to Design Document Slides)
- **`22/78` & `24/78` (Login):** Split layout on desktop (`Approvals that never get lost`, 3 feature bullets, `Welcome back`, `Email address *`, `Password *` w/ eye toggle, full-width `Sign in →`, `Create an account`). Compact header on `768px` & `375px`. Inline red error banner above fields on `401`. No skeleton on Login form.
- **`25/78` & `26/78` (Register):** `Create your account`, subtitle `New accounts start as Employee...`, 4 fields + password strength 4-segment bar + 4 live rules + confirm password check icon + async email spinner + disabled `Create account` until valid.
- **`27/78` & `28/78` (App Shell):** `64px` sticky top bar, role-specific nav links (**Admin has NO `My Requests` / `+ New Request`**), `RoleBadge`, avatar user menu with `Sign out`, `<1024px` hamburger drawer (`Esc` closes, focus trapped), `<768px` bottom tab bar (`44×44px` tap targets).
- **`30/78` (System Pages):** `/unauthorized`, `404`, `500`, Offline banner, `/health` (`UP` badge).
- **`13/78` & `21/78` (Toasts):** Max 3 visible, `5s` auto-dismiss, hover pauses, `Esc` dismisses top.

## 2. Acceptance Criteria Pass / Fail Checklist
- [ ] Starting client & server shows working NavBar and `/health` displays server & DB status `UP`.
- [ ] Calling any protected endpoint without a token returns `401` and displays a toast via the centralized error handler.
- [ ] `tokenHelper.ts` is the **only** file touching `sessionStorage` (`getToken`, `setToken`, `clearToken`).
- [ ] Registering with `{ role: 'ADMIN', managerId: '...' }` in payload still creates `EMPLOYEE` with `managerId: null`, `leaveTotal: 0`.
- [ ] Weak password (`< 8` chars, missing upper/lower/number/symbol) fails on **both** client and server.
- [ ] Async email availability check shows a loading indicator and blocks duplicate registration.
- [ ] Password hashing uses Node.js built-in **`crypto.scrypt`** (random salt + `timingSafeEqual`) — **NO `bcrypt`/`bcryptjs`** anywhere in `server/package.json` or imports.
- [ ] No API response anywhere contains `passwordHash` or `__v`.
- [ ] After login, refreshing the page keeps the user signed in via `/auth/me`.
- [ ] Logout calls `POST /auth/logout` (`204`), clears token, resets Redux state, redirects to `/login`.
- [ ] Employee visiting `/admin/users` redirects to `/unauthorized`; calling an Admin API with Employee JWT returns `403`.
- [ ] `/api-docs` Swagger UI renders and executes `/health` and `/auth/*`.
- [ ] Zero console errors/warnings; zero TypeScript `any` in domain types; Jest coverage `>= 75%` on **both** client and server.

## 3. Edge Cases & Debugging Checks
- Expired JWT during active session → clears token, redirects `/login`, shows `401` toast once (no infinite loop).
- Rapid double-click on Login/Register → button shows loading spinner and prevents duplicate requests.
- `375px`, `768px`, `1280px` Chrome DevTools checks → zero horizontal overflow.
- Check CORS headers match `CLIENT_ORIGIN` and Vite `VITE_API_BASE_URL`.
- Check standalone MongoDB URI (`mongodb://127.0.0.1:27017/approveit`) connects cleanly (no `replicaSet=rs0` required).

---

--- PASTE RELEVANT CODE & ERROR LOGS BELOW ---
