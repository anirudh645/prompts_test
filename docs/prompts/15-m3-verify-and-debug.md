# Prompt 15 — Milestone 3 Verify & Debug Prompt

> **Type:** Verify & Debug | **Milestone:** M3 | **Covers:** `FR-14`–`FR-23`, `M3.1`–`M3.4`

---

## Instructions for the AI
Review the pasted code, test results, and error logs below against **every checklist item**. Output:
1. A Pass / Fail / Blocked table (citing exact file & line for failures).
2. Root-cause diagnosis for every failure or console/network/build warning.
3. **Minimal, targeted copy-paste fixes** without breaking M1/M2 or untouched boilerplate.

If any needed file or log is missing, **STOP and ask me for that exact snippet rather than guessing**.

---

## 1. Visual Checklist (Matched to Design Document Slides)
- **`45/78` & `77/78` (Inbox):** `Waiting | Delegated | Decided` tabs w/ counts, SLA rings (`40px`), `J`/`K` + `Enter` selection announced, mobile cards.
- **`40/78`, `42/78`, `54/78`, `76/78` (Request Detail):** `RoleAwareActionBar` matrix exact, `RequesterContextCard` (for approvers only), `ApprovalStepper` (`32px` nodes, `46px` SLA ring w/ `32px` avatar), `AuditTimeline` (`All | Decisions | System`, 4-line clamp + `Show more`, NO Comments tab).
- **`43/78`, `44/78`, `55/78` (Dialogs & Sent Back):** Approve (`300` optional), Send Back & Reject (`300` required, quick chips, **Submit disabled when empty — `Q6-B`**), Withdraw, Cancel Leave (balance diff), Sent Back edit & resubmit banner.
- **`21/78`, `56/78`, `57/78` (Delegated & ConflictNotice):** Purple `"Acting on behalf of..."` banner, `ConflictNotice` modal showing actor, time, `~~previous~~ → current` step, `StatusBadge`, `View latest` refresh button.
- **`58/78` & `59/78` (Delegations):** `Active & scheduled | Past` tabs, `Active`/`Scheduled` badges (NOT `Approved`/`Pending`), `DelegationTimeline` Gantt w/ `Today` marker, circular error banner.

## 2. Acceptance Criteria Pass / Fail Checklist
- [ ] Request travels multi-step workflow (`Manager → HR → Approved`) and deducts leave balance **exactly once** on final approval.
- [ ] Reject / Send back without a comment blocked client AND server; final statuses cannot be acted on (`409`).
- [ ] Sent back → owner edits & resubmits → restarts Step 1 using **latest** workflow; earlier approvals cleared.
- [ ] Approved Leave cancelled before `startDate` → `CANCELLED` + balance restored atomically; cancel on/after `startDate` → `409`.
- [ ] **Two simultaneous approves** on the same request (two browser tabs or `Promise.all` Supertest) → **exactly one `200`, one `409`** with `conflict` metadata; `ConflictNotice` renders & refreshes; balance changed **once**.
- [ ] Delegate acts during active window → `AuditTimeline` records `"on behalf of {delegator}"`; removing delegation (`204`) revokes access immediately.
- [ ] Self-delegation, past dates, overlapping duplicate, cross-role delegation (`MANAGER → HR` or `HR → MANAGER`), Admin delegation (`403`), and overlapping circular delegation are all rejected.
- [ ] **1-minute timeout test (`C2`):** Step 1 times out automatically **without opening app** → advances to Step 2 using Step 2's timeout; when the **final step** times out → request is **automatically APPROVED** and Leave balance is deducted once inside a transaction (never fires twice on the same step).
- [ ] Request visibility (`C3-A`): Owner, current/past approver, active delegate, every `HR`, and every `ADMIN` can view; unrelated Employees/Managers get `403`.
- [ ] HR user cannot approve their own request (`403`).
- [ ] Jest coverage `>= 75%` on **both** client and server.

## 3. Edge Cases & Debugging Checks
- Verify `POST /requests/:id/actions` checks **`version` BEFORE authorization** so slower approver receives `409`, not `403`.
- Verify MongoDB replica set (`rs0`) supports multi-document transactions cleanly (no `Transaction numbers are only allowed on a replica set member` error).
- Verify `escalationJob` timer does NOT keep Jest process hanging open after tests finish.

---

--- PASTE RELEVANT CODE & ERROR LOGS BELOW ---
