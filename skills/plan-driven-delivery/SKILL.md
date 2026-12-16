---
name: plan-driven-delivery
description: Structure, track, and verify multi-step software engineering work using numbered, gitignored `.plans/NNN-<slug>/` folders with `plan.md`, `implementation-notes.md`, and `verification-checklist.md` (plus optional `decisions-adr.md`). Use when starting a new feature, phase, architectural change, migration, or multi-step bug fix that needs baseline verification, binding constraints, chronological implementation notes, and explicit acceptance gates.
---

# Plan-Driven Delivery (`.plans/NNN-<slug>/`)

Manage non-trivial engineering work through numbered, self-contained plan folders under `.plans/` at the repository root. Every plan separates **what is binding before coding** (`plan.md`), **what actually happened chronologically** (`implementation-notes.md`), and **what is objectively verified** (`verification-checklist.md`).

All plan documents, headings, and status notes MUST be written in **English**.

---

## 1. Directory & Git Hygiene Rules

1. **Always use `.plans/`** at the repository root — never commit working plans to Git.
2. **Enforce `.gitignore`:** Before creating the first plan in a repository, ensure `.plans/` is listed in the repository's `.gitignore`. If missing, append `.plans/` to `.gitignore` first.
3. **Numbering convention:** Scan existing folders under `.plans/` and allocate the next zero-padded 3-digit prefix:
   - Format: `.plans/NNN-<kebab-case-slug>/` (e.g. `001-foundation-and-setup`, `002-parallel-updater`, `003-alaz-disk-cleaner`).
4. **Never store real secrets:** Do not write production tokens, passwords, private keys, or PII into any file under `.plans/`.

---

## 2. Mandatory File Trio

Every `.plans/NNN-<slug>/` folder MUST contain these three files (see [references/templates.md](references/templates.md) for exact templates):

| File | Purpose | When to Update |
| :--- | :--- | :--- |
| **`plan.md`** | Metadata table (`Status`, `Phase`, `Started`, `Branch`, `Related ADRs`), Objective, Verified Baseline, Binding Constraints, External Dependencies & Deferred Items, In Scope, Out of Scope. | Draft before implementation; update `Status` as work transitions (`Draft` → `In Progress` → `Blocked` → `Completed`). |
| **`implementation-notes.md`** | Chronological engineering log (`## Draft Phase`, then `## YYYY-MM-DD` with `### Implementation`, `### Fixes & Verification`). Records real decisions, deviations from plan, exact commands run, and observed outputs. | Update continuously as decisions are made and milestones are verified. |
| **`verification-checklist.md`** | Categorized `- [x]` / `- [ ]` acceptance gates covering build, lint/format, automated tests, security/hygiene, and runtime/manual verification. | Check off items **only** after running and observing the actual verification command or test. |

### Optional Supporting Files (Only When Needed)
- **`decisions-adr.md`** — Formal Architecture Decision Records (`ADR-001`, `ADR-002`, ...) for major architectural choices.
- **`screen-spec.md`** — UI/TUI layout, state transitions, and keyboard/interaction contracts.
- **Disposable verification scripts** (e.g. `verify-local.sh`) — Only with synthetic/ephemeral test fixtures; never hardcoded secrets.

---

## 3. Lifecycle Workflow

1. **Bootstrap `.plans/`:** Ensure `.plans/` exists and is listed in `.gitignore`.
2. **Verify baseline first:** Inspect the real repository state (existing code, config, tests, build status) before writing `plan.md`. Record only verified facts under **Verified Baseline** — never assumptions.
3. **Draft the trio:** Create `plan.md` (`Status: Draft`), `implementation-notes.md` (`## Draft Phase`), and `verification-checklist.md` (all boxes unchecked `- [ ]`).
4. **Confirm scope & constraints:** Surface open decisions, binding constraints, and out-of-scope items before writing production code.
5. **Execute & log chronologically:** Flip `Status` to `In Progress`, implement in clean increments, and record actual changes, root causes of bugs, and exact verification commands in `implementation-notes.md` under `## YYYY-MM-DD`.
6. **Close acceptance gates:** Mark `- [x]` in `verification-checklist.md` strictly from observed command/test evidence. Only mark `Status: Completed` in `plan.md` when all required gates pass (or explicitly document any remaining external blockers as `Blocked`).
