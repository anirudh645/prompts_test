# Prompt — Bonus (`B-1`): Dark Theme Toggle with CSS Custom Properties & Persistence

> **Target Feature:** Brownie / Optional Enhancement `B-1` — Dark Mode
> **Reference Design Slides:** `Colour Tokens · Brand & Neutral` (`06/78`), `Colour Tokens · Status, Roles & Elevation` (`07/78`), `Atoms Dark-Mode Check` (`11/78`), `Login · Dark` (`23/78`), `Dashboard · Employee · Dark` (`32/78`), `Request Detail · Dark` (`41/78`), `Approval Inbox · Dark` (`46/78`), `WorkflowBuilder · Dark` (`62/78`), `Brownie · Dark Mode` (`73/78`).

---

## Mandatory Clarification Rule
If any required file (`_tokens.scss`, `NavBar.tsx`, `LoginPage.tsx`, `index.html`, or any `.module.scss` file with hardcoded colors) is missing from the context below, **STOP and ask me for it before generating code rather than assuming**.

---

## Objective
Implement a smooth, accessible, persisted **Light / Dark theme toggle** across the entire ApproveIt frontend using **CSS custom properties** (`:root` + `[data-theme="dark"]`), matching the ApproveIt design document dark-mode screens.

---

## Exact Design Tokens (Copied Verbatim from Slide `06` & Slide `23`)

### Semantic Surface & Brand Tokens (`client/src/styles/_tokens.scss`)
| CSS Variable | Light (`:root`) | Dark (`[data-theme="dark"]`) | Applied To |
|---|---|---|---|
| `--bg-base` | `#F6F7FC` | `#12141F` | App / page background |
| `--bg-surface` | `#FFFFFF` | `#1B1E2E` | Cards, panels, top nav, drawer |
| `--bg-elevated` | `#FFFFFF` | `#242842` | Dropdowns, dialogs, toasts |
| `--bg-sunken` | `#EEF0F8` | `#161927` | Table headers, wells, segmented track |
| `--border` | `#E3E6F0` | `#2E3350` | Cards, inputs, dividers |
| `--text-primary` | `#1E2340` | `#ECEFFF` | Headings, body |
| `--text-secondary` | `#5A6280` | `#A9B0CC` | Descriptions |
| `--text-tertiary` | `#6B738D` | `#8E96B4` | Helper, placeholder |
| `--primary` | `#97A5F7` | `#A5B1FF` | Primary action fill |
| `--primary-ink` | `#141A47` | `#10143A` | Text on primary fill |
| `--focus` | `#5D6FE0` | `#A5B1FF` | Focus ring |

*(Contrast verified on Slide `06`: Dark `text-primary` on `bg-surface` = `14.4:1` AAA; Dark `primary` on `bg-surface` = `8.1:1` AAA.)*

### Dark-Mode Low-Opacity Tints (Derived Accessible Equivalents — Keeps Status Dots Identical!)
Per Design Doc Slides `32/78` & `73/78`: *"Status colours keep their meaning; fills become low-opacity tints."*
- **Request Status Pills (`[data-theme="dark"]` — keep exact dot colors from light mode!):**
  - Pending: `bg: rgba(245, 185, 74, 0.16)`, `fg: #FFD584`, `dot: #F5B94A`
  - Approved: `bg: rgba(95, 203, 147, 0.16)`, `fg: #8BE6B7`, `dot: #5FCB93`
  - Rejected: `bg: rgba(242, 128, 142, 0.16)`, `fg: #FFA8B3`, `dot: #F2808E`
  - Sent Back: `bg: rgba(181, 150, 245, 0.18)`, `fg: #D4C2FF`, `dot: #B596F5`
  - Withdrawn: `bg: rgba(154, 165, 180, 0.16)`, `fg: #CBD5E1`, `dot: #9AA5B4`
  - Cancelled: `bg: rgba(143, 180, 211, 0.16)`, `fg: #B8D7F0`, `dot: #8FB4D3`
  - Escalated: `bg: rgba(247, 162, 107, 0.18)`, `fg: #FFC39B`, `dot: #F7A26B`
- **Role Badges (`[data-theme="dark"]`):**
  - Employee: `bg: rgba(125, 173, 255, 0.16)`, `fg: #A8CCFF`
  - Manager: `bg: rgba(181, 150, 245, 0.18)`, `fg: #D4C2FF`
  - HR: `bg: rgba(244, 138, 189, 0.16)`, `fg: #FFB3D6`
  - Admin: `bg: rgba(245, 185, 74, 0.16)`, `fg: #FFD584`
- **Feedback Banners (`[data-theme="dark"]`):**
  - Success: `bg: rgba(95, 203, 147, 0.14)`, `fg: #8BE6B7`, `border: rgba(95, 203, 147, 0.35)`
  - Error: `bg: rgba(242, 128, 142, 0.14)`, `fg: #FFA8B3`, `border: rgba(242, 128, 142, 0.35)`
  - Warning: `bg: rgba(245, 185, 74, 0.14)`, `fg: #FFD584`, `border: rgba(245, 185, 74, 0.35)`
  - Info: `bg: rgba(143, 180, 211, 0.14)`, `fg: #B8D7F0`, `border: rgba(143, 180, 211, 0.35)`
- **Dark Elevation Shadows:**
  - `--shadow-0: none;`
  - `--shadow-1: 0 1px 2px rgba(0, 0, 0, 0.35);`
  - `--shadow-2: 0 4px 14px rgba(0, 0, 0, 0.45);`
  - `--shadow-3: 0 10px 28px rgba(0, 0, 0, 0.55);`
  - `--shadow-4: 0 20px 48px rgba(0, 0, 0, 0.65);`
- **Soft Primary Highlights (active nav pill, selected row, preview strip):**
  - `--primary-50: rgba(165, 177, 255, 0.08);`
  - `--primary-100: rgba(165, 177, 255, 0.16);`
  - `--primary-200: rgba(165, 177, 255, 0.28);`
  - `--primary-700: #C3CCFF;` (links / active pill text on dark surface)
- **Chart / Skeleton / Browser Color Scheme:**
  - Set `color-scheme: light;` on `:root` and `color-scheme: dark;` on `[data-theme="dark"]` so native scrollbars, date pickers, and selects match automatically!
  - Skeleton shimmer uses subtle dark tint (`#242842` → `#2E3350`).

---

## Exact Behaviour & Files to Create / Modify

1. **`client/src/utils/themeHelper.ts`** *(keep separate from `tokenHelper.ts` — do NOT touch auth/JWT storage!)*:
   - `type Theme = 'light' | 'dark'`
   - Storage key: `'approveit-theme'` in `localStorage` (theme preference persists across browser sessions).
   - `getInitialTheme()`: returns stored valid preference if present; otherwise falls back to `window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light'`.
   - `applyTheme(theme: Theme)`: sets `document.documentElement.setAttribute('data-theme', theme)`.
   - `saveTheme(theme: Theme)`: writes to `localStorage` safely (wrap in `try/catch` for restricted storage).

2. **`client/src/hooks/useTheme.ts`**:
   - Manages current `theme` state, calls `applyTheme` + `saveTheme` on toggle, and listens to `prefers-color-scheme` changes **only when the user has not explicitly saved a preference** (cleans up listener on unmount).

3. **Zero-Flash Boot (`client/index.html`)**:
   - Add a tiny inline `<script>` in `<head>` that reads `localStorage.getItem('approveit-theme')` (or `matchMedia`) and sets `document.documentElement.setAttribute('data-theme', ...)` **before React mounts**, preventing a bright white flash on refresh!

4. **`client/src/components/atoms/ThemeToggle/ThemeToggle.tsx` + `ThemeToggle.module.scss`**:
   - Pill toggle with sun/moon icons from existing `client/src/assets/icons/` (matching Slide `73/78`).
   - Accessible: `<button type="button" aria-label="Switch to dark theme"` / `"Switch to light theme"` and `aria-pressed={theme === 'dark'}`, min `44×44px` tap target, clear `3px` focus ring.

5. **Placement (`NavBar.tsx` + `LoginPage.tsx` / `RegisterPage.tsx`)**:
   - **Authenticated pages:** place `<ThemeToggle />` in the sticky top bar **right next to the Notification Bell** (per Slide `73/78`) — and also accessible on tablet/mobile header.
   - **Public auth pages (`/login`, `/register`):** place subtle `<ThemeToggle />` in the top-right corner so users can toggle dark mode on Login (`23/78`) too.
   - **Brand logo swap:** render `logo-full-dark.svg` when `theme === 'dark'`, `logo-full.svg` when `theme === 'light'` (both already exist in `client/src/assets/brand/`).

6. **Hardcoded Color Audit (Across `.module.scss` files)**:
   - Replace any hardcoded `#FFFFFF`, `#FFF`, `#F6F7FC`, `#EEF0F8`, `#E3E6F0`, `#1E2340`, `#5A6280`, status pill hexes, role badge hexes, and feedback banner hexes with semantic CSS custom properties from `_tokens.scss`.
   - Update `LoginPage` / `RegisterPage` left hero panel to use deep indigo-navy surface gradient in dark mode (matching Slide `23/78`).

7. **Reduced Motion & Smoothness**:
   - Keep transitions subtle (`140ms` fade for surfaces/borders, `80ms` instant under `@media (prefers-reduced-motion: reduce)`).

8. **Unit Tests (`ThemeToggle.test.tsx`, `useTheme.test.ts`)**:
   - Defaults to system preference when no saved preference exists.
   - Toggle switches `data-theme` between `light` and `dark`, persists choice to `localStorage`, and updates `aria-label` / `aria-pressed`.
   - Saved preference takes precedence over system `matchMedia`.
   - Zero console warnings; listener cleaned up on unmount.

---

## Constraints & Output Format
- **Zero extra libraries** — React + TypeScript + SCSS Modules + CSS custom properties only.
- **Do NOT** modify backend files, API calls, `tokenHelper.ts`, auth logic, validation rules, or component layout dimensions.
- Ensure every interactive element still passes `>= 4.5:1` contrast and `44×44px` tap targets at `375px`, `768px`, and `1280px`.
- Output **complete, copy-paste-ready code** per file with **zero `// TODO` or omitted placeholders**.

---

--- PASTE `_tokens.scss`, `index.html`, `NavBar.tsx`, `NavBar.module.scss`, `LoginPage.tsx`, `LoginPage.module.scss` (AND ANY `.module.scss` WITH HARDCODED COLORS) BELOW ---
