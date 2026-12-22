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
