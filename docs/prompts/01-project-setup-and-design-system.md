# Prompt 01 — Project Setup & Design System Foundation

> **Type:** Setup / Foundation | **Milestone:** M1.1 & M1.2 foundation | **Run First**

---

## Mandatory Clarification Rule
If any required detail, schema, dependency version, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Existing Boilerplate Structure (DO NOT Overwrite Infra or Assets)
You are extending an existing monorepo:
```
<repo-root>/
├── .github/                  # LEAVE UNTOUCHED
├── bypass                    # LEAVE UNTOUCHED
├── default.conf              # LEAVE UNTOUCHED
├── Dockerfile                # LEAVE UNTOUCHED
├── nginx.conf                # LEAVE UNTOUCHED
├── .gitignore
├── README.md
├── client/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   │   ├── avatars/      # EXISTING — use as-is
│   │   │   ├── backgrounds/  # EXISTING — use as-is (bg-auth-pattern, bg-dashboard-header)
│   │   │   ├── brand/        # EXISTING — logo-full.svg, logo-mark.svg, logo-full-dark.svg, logo-mono.svg
│   │   │   ├── icons/        # EXISTING — 103 Lucide SVGs (24px grid, 1.5px stroke, currentColor)
│   │   │   └── illustrations/# EXISTING — 12 SVGs (ill-auth-hero, ill-empty-*, ill-error-*, ill-offline, ill-unauthorized, ill-no-manager, ill-success, ill-conflict)
│   │   ├── App.tsx
│   │   ├── index.css
│   │   ├── main.tsx
│   │   └── vite-env.d.ts
│   ├── .env / .env.example
│   ├── .oxlintrc.json        # KEEP INTACT
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json / tsconfig.app.json / tsconfig.node.json
│   └── vite.config.ts
└── server/
    ├── .env / .env.example
    ├── index.js
    └── package.json
```

## Tech Stack
- **Client:** React 19, TypeScript 5.x (strict, **no `any` for domain data**, functional components + hooks only), Vite, React Router v7 (or v6), Redux Toolkit + RTK Query, SCSS with CSS custom properties, Jest + React Testing Library (`>= 75%` coverage target).
- **Server:** Node.js 24 LTS (26 LTS ok), Express, **ESM JavaScript (`"type": "module"`, matching actual boilerplate — use `import`/`export` with explicit `.js` relative imports)**, MongoDB 8.x + Mongoose (**standalone MongoDB — NO replica set `rs0` / NO multi-document transactions**), `swagger-ui-express`, `swagger-jsdoc`, `jsonwebtoken`, Jest + Supertest (`>= 75%` coverage target). **NO `zod`, `helmet`, `express-rate-limit`, `cors`, `dotenv`, `nodemon`, or `bcrypt`/`bcryptjs`!** Use Node 24 built-ins (`--env-file=.env`, `--watch`, `crypto.scrypt`) and a tiny inline CORS/security-header middleware.

---

## Visual Design System Tokens (Copied Verbatim from Design Document)

### Brand Palette — Soft Periwinkle
- `--primary-50: #F3F5FF;` (Tinted backgrounds)
- `--primary-100: #E6EAFF;` (Soft fills, selected rows)
- `--primary-200: #D0D7FF;` (Borders on soft fills)
- `--primary-300: #B4BFFB;` (Pastel button, progress)
- `--primary-400: #97A5F7;` (Primary action light)
- `--primary-500: #7D8DF2;` (Hover, charts, rings)
- `--primary-600: #5D6FE0;` (Focus ring, links)
- `--primary-700: #4553B8;` (Text on pastel, links)
- `--primary-800: #343F8C;` (Headings on pastel)

### Neutral Scale — Cool-Tinted
`--gray-0: #FFFFFF` · `--gray-25: #FAFBFD` · `--gray-50: #F4F6FA` · `--gray-100: #EAEDF4` · `--gray-200: #DDE1EB` · `--gray-300: #C5CBD9` · `--gray-400: #9AA3B5` · `--gray-500: #6B738D` · `--gray-600: #4F5870` · `--gray-700: #383F55` · `--gray-800: #262B3D` · `--gray-900: #181C2B`

### Semantic Surface Tokens (`:root` light, `[data-theme="dark"]` prepared for future use)
| Token | Light | Dark | Usage |
|---|---|---|---|
| `--bg-base` | `#F6F7FC` | `#12141F` | App / page background |
| `--bg-surface` | `#FFFFFF` | `#1B1E2E` | Cards, panels, nav |
| `--bg-elevated` | `#FFFFFF` | `#242842` | Dropdowns, dialogs, toasts |
| `--bg-sunken` | `#EEF0F8` | `#161927` | Table headers, wells |
| `--border` | `#E3E6F0` | `#2E3350` | Cards, inputs, dividers |
| `--text-primary` | `#1E2340` | `#ECEFFF` | Headings, body |
| `--text-secondary` | `#5A6280` | `#A9B0CC` | Descriptions |
| `--text-tertiary` | `#6B738D` | `#8E96B4` | Helper, placeholder |
| `--primary` | `#97A5F7` | `#A5B1FF` | Primary action fill |
| `--primary-ink` | `#141A47` | `#10143A` | Text on primary fill |
| `--focus` | `#5D6FE0` | `#A5B1FF` | Focus ring |

### Request Status Tokens (Light Exact Hexes)
- Pending: `bg #FFF1D6`, `fg #7A4F00`, `dot #F5B94A`
- Approved: `bg #DDF5E7`, `fg #145C3B`, `dot #5FCB93`
- Rejected: `bg #FFE0E3`, `fg #9A2536`, `dot #F2808E`
- Sent Back: `bg #EDE3FF`, `fg #52349C`, `dot #B596F5`
- Withdrawn: `bg #ECEFF3`, `fg #434C5C`, `dot #9AA5B4`
- Cancelled: `bg #E3EDF5`, `fg #2F4F68`, `dot #8FB4D3`
- Escalated: `bg #FFE6D5`, `fg #8E4311`, `dot #F7A26B`

### Derived Accessible Tokens (Approved via Q11-A — unprinted in slides)
- Role badge tints (light, WCAG AA contrast >= 4.5:1):
  - Employee: `bg #E6F0FF`, `fg #1D4E89`
  - Manager: `bg #EDE7FF`, `fg #4A3594`
  - HR: `bg #FCE7F3`, `fg #8D2B5B`
  - Admin: `bg #FEF3C7`, `fg #78480A`
- Feedback banners (light):
  - Success: `bg #DDF5E7`, `fg #145C3B`, `border #A7E3C3`
  - Error: `bg #FFE0E3`, `fg #9A2536`, `border #F5B4BC`
  - Warning: `bg #FFF1D6`, `fg #7A4F00`, `border #F7D89B`
  - Info: `bg #E3EDF5`, `fg #2F4F68`, `border #B9D3E6`
- Shadows (Elevation `0`–`4`, cool-tinted):
  - `--shadow-0: none;`
  - `--shadow-1: 0 1px 2px rgba(24, 28, 43, 0.05), 0 1px 3px rgba(24, 28, 43, 0.04);`
  - `--shadow-2: 0 4px 12px rgba(24, 28, 43, 0.08);`
  - `--shadow-3: 0 10px 24px rgba(24, 28, 43, 0.12);`
  - `--shadow-4: 0 20px 44px rgba(24, 28, 43, 0.18);`
- Grid gutters: Mobile `16px`, Tablet `20px`, Desktop `24px`.

### Typography (`Inter, system-ui, sans-serif`)
- Display: `40px / 48px`, `700`
- H1: `30px / 38px`, `700`
- H2: `24px / 32px`, `700`
- H3: `20px / 28px`, `600`
- Title: `16px / 24px`, `600`
- Body-L: `16px / 26px`, `400`
- Body: `14px / 22px`, `400`
- Small: `12px / 18px`, `400`
- Label: `11px / 14px`, `600`, uppercase, `letter-spacing: 0.8px`

### Spacing (`4px` base), Radius, Dimensions & Motion
- Spacing: `2xs: 4px`, `xs: 8px`, `sm: 12px`, `md: 16px`, `lg: 24px`, `xl: 32px`, `2xl: 48px`, `3xl: 64px`
- Radii: `sm: 6px`, `md: 10px`, `lg: 12px`, `xl: 16px`, `2xl: 20px`, `full: 99px`
- Breakpoints: Mobile `< 768px` (4 col, 16px margin), Tablet `768–1024px` (8 col, 24px margin), Desktop `> 1024px` (12 col, 32px margin, max `1200px`)
- Dimensions: Top bar `64px`, Min tap target `44×44px`, Form field `42px`, Card padding `20px`, Table row `52px`, Drawer `420px`
- Easings: `--ease-standard: cubic-bezier(0.2,0,0,1)`, `--ease-decelerate: cubic-bezier(0,0,0,1)`, `--ease-accelerate: cubic-bezier(0.3,0,1,1)`, `--ease-emphasis: cubic-bezier(0.3,0,0.1,1)`
- Durations: `instant 80ms`, `fast 140ms`, `base 220ms`, `slow 320ms`, `page 450ms`, `shimmer 1.4s`
- Reduced motion: `@media (prefers-reduced-motion: reduce)` turns transitions into `80ms` fades and stops shimmer.

### Consistent API Envelopes (Server & Client Shared Contract)
- Paginated List Response: `{ items: T[], page: number, size: number, totalItems: number, totalPages: number }`
- Error Response: `{ message: string, code?: string, fieldErrors?: Record<string, string>, conflict?: { actorName: string, actedAt: string, previousStep: string, currentStep: string, currentStatus: string } }`

---

## Exact Files to Create or Modify

### Server
1. `server/.env.example` — `PORT=5000`, `MONGO_URI=mongodb://127.0.0.1:27017/approveit`, `JWT_SECRET=change-me-in-production`, `JWT_EXPIRES_IN=8h`, `CLIENT_ORIGIN=http://localhost:5173`, `NODE_ENV=development`
2. `server/src/config/env.js` — loads and validates required env vars (no hardcoded secrets)
3. `server/src/config/db.js` — Mongoose connection helper (`connectDB`, `disconnectDB`, `getDbStatus`)
4. `server/src/config/swagger.js` — `swagger-ui-express` + `swagger-jsdoc` base OpenAPI 3.0 config at `/api-docs`
5. `server/src/utils/AppError.js` — custom error class (`statusCode`, `message`, `code`, `fieldErrors`, `conflict`)
6. `server/src/utils/pagination.js` — `parsePagination(query)` (`page` defaults to `1` [1-indexed], `size` defaults to `10` [max cap `100`, UI options `[10, 20, 50]`], `sort` defaults to `'-createdAt'` with endpoint allowlist) + `buildPaginatedResponse(items, page, size, totalItems)`
7. `server/src/utils/asyncHandler.js` — Express async route wrapper
8. `server/src/middleware/errorHandler.js` — global error handler + `notFoundHandler` producing the exact Error Response envelope
9. `server/src/app.js` — Express app setup (JSON parser, tiny custom CORS middleware matching `CLIENT_ORIGIN` + `X-Content-Type-Options: nosniff` header, `/api-docs`, `/api/v1` router mount, error handlers — **NO `cors` or `helmet` packages**)
10. `server/index.js` — starts DB connection and HTTP server (keeps existing ESM boilerplate pattern)
11. `server/jest.config.js` — ESM Jest config (`transform: {}`, `coverageThreshold` 75%, ignores `node_modules`)
12. `server/package.json` — keep `"type": "module"`; add scripts (`"start": "node --env-file=.env index.js"`, `"dev": "node --watch --env-file=.env index.js"`, `"test": "node --experimental-vm-modules node_modules/jest/bin/jest.js"`, `"test:coverage": "node --experimental-vm-modules node_modules/jest/bin/jest.js --coverage"`) and **minimal** dependencies (`express`, `mongoose`, `swagger-ui-express`, `swagger-jsdoc`, `jsonwebtoken`; dev: `jest`, `supertest`) — **NO `zod`, `helmet`, `cors`, `dotenv`, `express-rate-limit`, `nodemon`, or `bcrypt`/`bcryptjs`**!

### Client
1. `client/.env.example` — `VITE_API_BASE_URL=http://localhost:5000/api/v1`
2. `client/index.html` — Google Fonts `Inter` (400/500/600/700) + title `ApproveIt` + favicon link
3. `client/src/styles/_tokens.scss` — all CSS custom properties listed above + dark prep + reduced motion
4. `client/src/styles/_mixins.scss` — responsive breakpoint mixins (`mobile`, `tablet`, `desktop`), focus ring (`3px solid var(--focus)` + `2px` offset), visually-hidden helper
5. `client/src/styles/global.scss` — CSS reset, typography defaults, `box-sizing`, skip link
6. `client/src/types/common.ts` — `PaginatedResponse<T>`, `ApiError`, `Role` enum (`EMPLOYEE | MANAGER | HR | ADMIN`), `RequestType` enum (`LEAVE | WFH | EXPENSE`), `RequestStatus` enum (`PENDING | SENT_BACK | APPROVED | REJECTED | WITHDRAWN | CANCELLED`)
7. `client/src/components/atoms/Button/Button.tsx` + `Button.module.scss` (variants: `primary`, `secondary`, `ghost`, `danger`, `success`; sizes: `sm`, `md`, `lg`; states: `default`, `hover`, `focus`, `loading` spinner, `disabled`; min `44×44px` tap target)
8. `client/src/components/atoms/StatusBadge/StatusBadge.tsx` + `StatusBadge.module.scss` (accepts `status: RequestStatus | 'ESCALATED'` — keeping `RequestStatus` strictly to the 6 stored statuses; 2 sizes, dot + label)
9. `client/src/components/atoms/RoleBadge/RoleBadge.tsx` + `RoleBadge.module.scss`
10. `client/src/components/atoms/RequestTypeBadge/RequestTypeBadge.tsx` + `RequestTypeBadge.module.scss`
11. `client/src/components/atoms/Avatar/Avatar.tsx` + `Avatar.module.scss` (initials fallback, 6 deterministic pastel hash colors, optional `onLeave` amber dot)
12. `client/src/components/atoms/LoadingSpinner/LoadingSpinner.tsx` + `LoadingSpinner.module.scss`
13. `client/src/components/atoms/Skeleton/Skeleton.tsx` + `Skeleton.module.scss` (`1.4s` shimmer, stops on reduced motion)
14. `client/src/components/atoms/Input/Input.tsx` + `Input.module.scss` (`42px` height, leading/trailing icon slot, error state + helper `aria-describedby`, disabled lock icon)
15. `client/src/components/atoms/Icon/Icon.tsx` — thin helper rendering SVGs from `client/src/assets/icons/` (with accessible label support)
16. `client/jest.config.ts`, `client/src/setupTests.ts` — Jest + ts-jest + RTL + SCSS module mock setup for Vite
17. `client/package.json` — add `sass`, `@reduxjs/toolkit`, `react-redux`, `react-router-dom`, Jest + RTL + `@testing-library/jest-dom` + `jest-environment-jsdom` + `ts-jest` + `identity-obj-proxy`
18. Basic tests: `server/tests/pagination.test.js`, `server/tests/errorHandler.test.js`, `client/src/components/atoms/Button/Button.test.tsx`, `client/src/components/atoms/StatusBadge/StatusBadge.test.tsx`

---

## Output Format Instructions
- Output **complete, copy-paste-ready code** for every file above — **zero `// TODO` comments or omitted placeholders**.
- Print the exact relative file path above each code block.
- Include exact `npm install` commands to run in `server/` and `client/` (standard standalone MongoDB — no replica-set commands needed).
- Note any assumptions explicitly before coding — or STOP and ask if anything is unclear.
