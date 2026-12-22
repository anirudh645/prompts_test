# Prompt 02 — Milestone 1 Backend: Health, Auth, JWT & RBAC Middleware

> **Type:** Build (Backend) | **Milestone:** M1.1, M1.2, M1.3, M1.4 | **FRs:** `FR-01`–`FR-04`

---

## Mandatory Clarification Rule
If any required detail, schema, or edge case is missing from the context below, **STOP and ask me before generating code rather than assuming**.

---

## Tech Stack & Dependencies from Prompt 01
- Node.js 24 LTS, Express, **ESM JavaScript (`"type": "module"`, `import`/`export` with explicit `.js` relative imports)**, Mongoose (standalone MongoDB 8.x — no replica set), **Node.js built-in `crypto` (NO `bcrypt`/`bcryptjs`)**, `jsonwebtoken`, **plain JS validator functions (NO `zod`)**, `swagger-jsdoc`, Jest (ESM) + Supertest.
- Existing modules from Prompt 01:
  - `server/src/config/env.js` (`PORT`, `MONGO_URI`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `CLIENT_ORIGIN`)
  - `server/src/config/db.js` (`connectDB`, `disconnectDB`, `getDbStatus`)
  - `server/src/utils/AppError.js`
  - `server/src/utils/asyncHandler.js`
  - `server/src/middleware/errorHandler.js`
  - `server/src/app.js` (mounts `/api/v1` routers and `/api-docs`)
- Response Error Envelope: `{ message, code?, fieldErrors? }`

---

## Exact Data Model — `users` Collection
`server/src/models/User.js`
| Field | Type | Rules |
|---|---|---|
| `fullName` | `String` | required, trimmed, min 2, max 100 |
| `email` | `String` | required, unique, lowercase, trimmed, valid email format |
| `passwordHash` | `String` | required, `select: false` — **NEVER returned in any API response** |
| `role` | `String` | enum `['EMPLOYEE', 'MANAGER', 'HR', 'ADMIN']`, default `'EMPLOYEE'` |
| `managerId` | `ObjectId \| null` | ref `'User'`, default `null` |
| `leaveTotal` | `Number` | default `0`, min `0` |
| `leaveUsed` | `Number` | default `0`, min `0` |
| `leavePending` | `Number` | default `0`, min `0` |
| `createdAt` / `updatedAt` | `Date` | Mongoose `timestamps: true` |

**Response Mapper (`server/src/utils/mappers.js` → `toUserDto(user)`):**
Returns ONLY: `{ id, fullName, email, role, managerId, leaveTotal, leaveUsed, leavePending, leaveAvailable: Math.max(0, leaveTotal - leaveUsed - leavePending), createdAt, updatedAt }` — explicitly strips `passwordHash` and `__v`.

---

## Exact Confirmed Validation Rules
- **Register (`POST /auth/register`):**
  - `fullName`: required, trimmed, 2–100 chars
  - `email`: required, valid email, unique (returns `409` or `400` with `fieldErrors: { email: 'Email is already registered' }`)
  - `password`: required, **min 8 chars**, must contain **uppercase letter, lowercase letter, number, AND symbol**
  - **SECURITY RULE:** **Server MUST ignore any `role`, `managerId`, `leaveTotal`, `leaveUsed`, or `leavePending` sent in the request body.** Every registered user is created with `role: 'EMPLOYEE'`, `managerId: null`, `leaveTotal: 0`.
- **Login (`POST /auth/login`):**
  - `email`: required, valid email
  - `password`: required
  - Invalid email or wrong password returns `401` with `{ message: 'Invalid email or password. Check the details and try again.' }` (do not reveal which field failed).
- **Email Availability (`GET /auth/email-available?email=...`):**
  - Returns `200` `{ available: boolean }` (false if email exists case-insensitively). If missing/invalid email query, return `400` with `fieldErrors: { email }`.

---

## Exact API Contracts (Base `/api/v1`)
| Method & Path | Access | Status | Response |
|---|---|---|---|
| `GET /health` | Public | `200` (or `503` if DB down) | `{ status: 'UP' \| 'DEGRADED', db: 'UP' \| 'DOWN', timestamp }` |
| `POST /auth/register` | Public | `201` | `{ user: UserDTO }` (password hashed via Node built-in **`crypto.scrypt`** with random 16-byte salt stored as `saltHex:derivedKeyHex`, verified via **`crypto.timingSafeEqual`**; **NO `bcrypt`/`bcryptjs`**; never logged or returned) |
| `GET /auth/email-available` | Public | `200` | `{ available: boolean }` |
| `POST /auth/login` | Public | `200` | `{ token: string, user: UserDTO }` (JWT payload: `{ sub: user.id, role: user.role }`) |
| `POST /auth/logout` | Auth | `204` | Empty body |
| `GET /auth/me` | Auth | `200` | `{ user: UserDTO }` |

---

## Middleware to Build (Layering: Routes → Controllers → Services → Models)
1. `server/src/middleware/auth.js`:
   - `authenticate`: reads `Authorization: Bearer <token>`, verifies JWT, loads fresh user from DB (so role changes take effect immediately), attaches `req.user` (`{ id, fullName, email, role, managerId }`). Missing/invalid/expired token → `401`.
   - `authorize(...allowedRoles)`: checks `allowedRoles.includes(req.user.role)`. If not allowed → `403` `{ message: 'You do not have permission to perform this action', code: 'FORBIDDEN' }`.
2. `server/src/middleware/validate.js`:
   - `validate(validatorFn, target = 'body')`: runs a plain JS validator returning `{ value, fieldErrors }` (**NO `zod`/external validation libraries**); on failure returns `400` `{ message: 'Validation failed', code: 'VALIDATION_ERROR', fieldErrors }` mapped cleanly to field keys.

---

## Exact Files to Create or Modify
1. `server/src/models/User.js`
2. `server/src/utils/password.js` (`hashPassword(plain)` using `crypto.randomBytes(16)` + `crypto.scrypt`, `verifyPassword(plain, stored)` using `crypto.scrypt` + `crypto.timingSafeEqual`; **NO `bcrypt`/`bcryptjs`**)
3. `server/src/utils/mappers.js`
3. `server/src/middleware/auth.js`
4. `server/src/middleware/validate.js`
5. `server/src/validators/authValidators.js`
6. `server/src/services/healthService.js`
7. `server/src/services/authService.js`
8. `server/src/controllers/healthController.js`
9. `server/src/controllers/authController.js`
10. `server/src/routes/healthRoutes.js` (with Swagger `@openapi` JSDoc)
11. `server/src/routes/authRoutes.js` (with Swagger `@openapi` JSDoc)
12. `server/src/app.js` (mount `/health` and `/auth` under `/api/v1`)
13. Tests: `server/tests/auth.test.js`, `server/tests/health.test.js`, `server/tests/authMiddleware.test.js` (cover: register ignores `role`/`managerId`, weak password rejected, duplicate email rejected, email-available check, login valid/invalid, `/auth/me` with/without/expired token, `403` role check, logout `204`, `passwordHash` never leaked, health UP).

---

## Output Format Instructions
- Output **complete, copy-paste-ready code** per file with zero `// TODO` or omitted placeholders.
- Ensure Swagger JSDoc comments cover every endpoint above so `/api-docs` is immediately interactive.
- Keep business logic strictly inside `services/`, not `routes/` or `controllers/`.
