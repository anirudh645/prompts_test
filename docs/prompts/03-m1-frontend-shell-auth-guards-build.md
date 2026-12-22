# Prompt 03 — Milestone 1 Frontend: App Shell, Token Helper, RTK Query, Auth Pages & Error Pages

> **Type:** Build (Frontend) | **Milestone:** M1.1–M1.4 + early Toast/Password/EmailCheck | **FRs:** `FR-01`–`FR-04`, `FR-28`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Tech Stack & Dependencies from Prompts 01 & 02
- React 19, TypeScript 5.x (strict, no `any` for domain data), Vite, React Router, Redux Toolkit + RTK Query, SCSS + CSS custom properties from `client/src/styles/_tokens.scss`, Jest + RTL.
- Existing boilerplate assets in `client/src/assets/`:
  - `brand/logo-full.svg`, `brand/logo-mark.svg`, `brand/logo-full-dark.svg`
  - `illustrations/ill-auth-hero.svg`, `ill-unauthorized.svg`, `ill-error-404.svg`, `ill-error-500.svg`, `ill-offline.svg`
  - `icons/` (Lucide SVGs)
- Existing primitives from Prompt 01: `Button`, `Input`, `RoleBadge`, `Avatar`, `LoadingSpinner`, `Skeleton`, `StatusBadge`, `Icon`.
- Backend endpoints from Prompt 02 (`VITE_API_BASE_URL`, e.g. `http://localhost:5000/api/v1`):
  - `GET /health` → `{ status, db, timestamp }`
  - `POST /auth/register` → `201 { user }` (body: `{ fullName, email, password }`)
  - `GET /auth/email-available?email=` → `200 { available }`
  - `POST /auth/login` → `200 { token, user }`
  - `POST /auth/logout` → `204`
  - `GET /auth/me` → `200 { user }`
- Error envelope: `{ message, code?, fieldErrors? }`

---

## Exact Visual Specs (Copied from Design Document)

### Login (`/login`) — Screens `22/78`, `24/78`
- **Desktop:** Split 2-column layout.
  - **Left brand panel:** Soft periwinkle pastel gradient, `ApproveIt` logo + wordmark, Display heading **`Approvals that never get lost`**, subtitle `Leave, work from home and expense requests, routed to the right people with clear deadlines.`, 3 feature rows (`Raise a request in a minute`, `See exactly who approves next`, `Every action stays on the record`), decorative `ill-auth-hero.svg`.
  - **Right card:** H2 **`Welcome back`**, subtitle `Sign in to continue`, `Email address *` (mail icon), `Password *` (show/hide eye toggle), full-width primary button **`Sign in →`**, footer `New here? Create an account` (links to `/register`).
- **Tablet (`768px`) / Mobile (`375px`):** Brand panel collapses to compact top pastel header; form card becomes centered (tablet) / full width (mobile).
- **Error state:** Inline red feedback banner above fields: **`Invalid email or password. Check the details and try again.`**
- **Never show skeletons on Login form.**
- **Submit button rule (`Q6-B`):** Stays **disabled** until email (valid format) and password (non-empty) are valid.

### Register (`/register`) — Screens `25/78`, `26/78`
- Same split brand layout.
- Right card: H2 **`Create your account`**, subtitle `New accounts start as Employee. An Admin assigns your manager and role.`
- Fields:
  - `Full name *` (user icon, min 2 chars)
  - `Email address *` (mail icon, debounced async availability check via `GET /auth/email-available` with inline loading spinner while checking; shows `Email is already registered` if unavailable)
  - `Password *` (lock icon, show/hide eye toggle, **4-segment strength bar** + 4 live rule checks: `8+ characters`, `Upper and lower case`, `A number`, `A symbol`)
  - `Confirm password *` (lock icon, green checkmark when matching; error `Passwords do not match`)
- Full-width primary button **`Create account`** (`user-plus` icon) — **disabled until entire form is valid & email confirmed available**.
- Footer: `Already registered? Sign in` (links to `/login`).

### App Shell & Top Nav (`64px` sticky) — Screens `15/78`, `27/78`, `28/78`
- **Desktop (`> 1024px`) role-based links (exact!):**
  - `EMPLOYEE`: `Dashboard` (`/dashboard`), `My Requests` (`/requests`), `+ New Request` (`/requests/new`)
  - `MANAGER`: `Dashboard`, `Inbox` (`/inbox`), `My Requests`, `Delegations` (`/delegations`)
  - `HR`: `Dashboard`, `Inbox`, `My Requests`, `Delegations`, `All Requests` (`/requests/all`), `Audit` (`/audit`)
  - `ADMIN`: `Dashboard`, `Workflows` (`/admin/workflows`), `Users` (`/admin/users`), `Manager Requests` (`/admin/manager-requests`), `All Requests`, `Audit` — **NO `My Requests` / `+ New Request` for Admin!**
- Right side: Bell placeholder (wired fully in M4), `RoleBadge`, Avatar button opening **User Menu** dropdown (`fullName`, `email`, `RoleBadge`, **`Sign out`** button).
- Active link uses `--primary-100` pill + `--primary-700` text.
- Content container: `max-width: 1200px`, `32px` desktop side padding (`24px` tablet, `16px` mobile), `24px` section gap.
- **Tablet (`768–1024px`) / Mobile (`< 768px`):** Links move into slide-in hamburger drawer (`320ms` standard curve, `35%` scrim, focus trap, `Esc` closes, user footer + sign out). Below `768px`, sticky **bottom tab bar** (min `44×44px` tap targets) for role's primary destinations.

### System Pages — Screen `30/78`
Keep top bar visible when signed in.
- **`/unauthorized`:** `ill-unauthorized.svg`, **`You do not have access`**, `This page is for a different role. Go back to your dashboard or contact an Admin.`, buttons `Go to dashboard` (primary) + `Sign in as another user`.
- **`*` (404):** `ill-error-404.svg`, **`Page not found`**, `The page may have moved, or the link is incorrect.`, buttons `Back to dashboard` + `Go back`.
- **500 ErrorBoundary:** `ill-error-500.svg`, **`Something went wrong`**, `The server could not complete the request. Nothing was changed.`, buttons `Try again` + `Check system status` (`/health`).
- **Offline banner/view:** `ill-offline.svg`, **`You appear to be offline`**, `Check the connection. Changes will not be sent until it returns.`, `Retry`.
- **`/health`:** Shows server status and DB status as clear badges (`UP` green / `DOWN` red), calling `GET /health`.

### Toast System (Early M1 requirement for 401/global errors) — Screens `13/78`, `21/78`
- Queue: **max 3 visible** bottom-right (`elevation 3`), `+N waiting` badge when > 3, newest at bottom.
- Variants: `success`, `error`, `warning`, `info`; `5s` auto-dismiss progress bar (**pauses on hover**; static under reduced motion); dismiss `×`; `Esc` dismisses top toast.
- A11y: `role="status"` (polite) for success/info; `role="alert"` for errors.

---

## Mandatory Security & Token Helper Architecture
- **`client/src/utils/tokenHelper.ts`:** The **ONLY** file in the entire frontend allowed to touch `sessionStorage`! Exports:
  - `getToken(): string | null`
  - `setToken(token: string): void`
  - `clearToken(): void`
- `baseApi` calls `getToken()` in `prepareHeaders` to attach `Authorization: Bearer <token>`.
- On `401` from any protected endpoint: calls `clearToken()`, resets auth state, shows error toast, redirects to `/login`.
- Session rehydration on app load: if `getToken()` returns a token, call `GET /auth/me`; show loading screen until resolved.

---

## Exact Files to Create or Modify
1. `client/src/utils/tokenHelper.ts`
2. `client/src/utils/validation.ts` (centralized validation messages + `email`, `password` strength checker)
3. `client/src/hooks/useDebounce.ts` (with proper timeout cleanup on unmount)
4. `client/src/features/toasts/toastSlice.ts`, `client/src/components/organisms/ToastContainer/ToastContainer.tsx` + `.module.scss`, `client/src/services/toastService.ts`
5. `client/src/services/api.ts` (RTK Query `baseApi`, auto JWT header, centralized error handler + `401` logout/toast)
6. `client/src/features/auth/authTypes.ts`, `authSlice.ts`, `authApi.ts` (`injectEndpoints` for register, emailAvailable, login, logout, me)
7. `client/src/app/store.ts` (`configureStore`, Redux DevTools enabled in dev), `client/src/app/hooks.ts` (`useAppDispatch`, `useAppSelector`)
8. `client/src/hooks/useAuth.ts`
9. `client/src/components/atoms/PasswordInput/PasswordInput.tsx` + `.module.scss` (show/hide toggle + optional 4-segment meter + 4 rules)
10. `client/src/components/molecules/FormField/FormField.tsx` + `.module.scss`
11. `client/src/components/organisms/AppShell/AppShell.tsx` + `.module.scss`, `NavBar.tsx`, `MobileDrawer.tsx`, `BottomTabBar.tsx`
12. `client/src/routes/ProtectedRoute.tsx`, `RoleRoute.tsx`, `AppRoutes.tsx` (lazy-load all pages with `React.lazy` + `Suspense`; placeholder pages for `/dashboard`, `/requests`, `/requests/new`, `/inbox`, `/delegations`, `/requests/all`, `/audit`, `/admin/workflows`, `/admin/users`, `/admin/manager-requests`)
13. Pages: `LoginPage.tsx`, `RegisterPage.tsx`, `HealthPage.tsx`, `UnauthorizedPage.tsx`, `NotFoundPage.tsx`, `ServerErrorBoundary.tsx`, `OfflineBanner.tsx` (with `.module.scss`)
14. `client/src/App.tsx`, `client/src/main.tsx` (Provider, BrowserRouter, session rehydration, ErrorBoundary, ToastContainer)
15. Tests: `tokenHelper.test.ts`, `LoginForm.test.tsx`, `RegisterForm.test.tsx`, `ProtectedRoute.test.tsx`, `RoleRoute.test.tsx`, `NavBar.test.tsx`, `ToastContainer.test.tsx`

---

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
- Ensure no component calls `fetch` or `axios` directly — everything goes through `baseApi`.
- Keep all forms strictly adhering to `Q6-B` (Submit disabled until valid; errors on blur + server errors mapped to matching fields).
