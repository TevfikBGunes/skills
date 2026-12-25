---
name: plan-driven-delivery
description: Structure, track, and verify multi-step software engineering work using a gitignored `.plans/` workspace with `MASTER-PLAN.md`, optional `RELEASE-TRACKER.md`, numbered sub-plans `.plans/NNN-<slug>/` (`plan.md`, `implementation-notes.md`, `verification-checklist.md`, optional `decisions-adr.md`), `Draft` pre-approval gates, and `.plans/reports/`. Use when starting a new project roadmap, feature, phase, architectural change, migration, multi-environment rollout, or multi-step bug fix that needs baseline verification, binding constraints, chronological implementation notes, explicit acceptance gates, and environment release tracking.
---

# Plan-Driven Delivery (`.plans/`)

Manage non-trivial engineering work through a structured, gitignored `.plans/` workspace at the repository root. Every plan separates **what is binding before coding** (`plan.md`), **what actually happened chronologically** (`implementation-notes.md`), and **what is objectively verified** (`verification-checklist.md`).

All plan documents, headings, reports, and status notes MUST be written in **English**.

---

## 1. Directory & Git Hygiene Rules

1. **Always use `.plans/`** at the repository root — never commit working plans or local reports to Git.
2. **Enforce `.gitignore`:** Before creating `.plans/`, ensure `.plans/` is listed in the repository's `.gitignore`. If missing, append `.plans/` to `.gitignore` first.
3. **Standard workspace layout:**
   ```text
   .plans/
   ├── MASTER-PLAN.md                    # Optional top-level roadmap & sub-plan index (for multi-phase projects)
   ├── RELEASE-TRACKER.md                # Optional environment rollout & release matrix (for multi-environment projects)
   ├── decisions-adr.md                  # Optional project-wide Architecture Decision Records (ADR-001, ...)
   ├── reports/                          # Dated audits, benchmarks, spikes & research (YYYY-MM-DD-<topic>.md)
   ├── releases/                         # Dated production release bundles (YYYY-MM-DD-<slug>/), never consuming NNN plan numbers
   ├── 001-<kebab-case-slug>/
   │   ├── plan.md
   │   ├── implementation-notes.md
   │   ├── verification-checklist.md
   │   └── decisions-adr.md              # Optional
   └── 002-<kebab-case-slug>/
       └── ...
   ```
4. **Naming convention (hyphens only):** Never use underscores (`_`) as word separators in file or folder names under `.plans/` — always use hyphens (`-`) (e.g. `MASTER-PLAN.md`, `RELEASE-TRACKER.md`, `001-auth-migration/`, `2026-12-10-ci-audit.md`).
5. **Numbering convention:** Scan existing folders under `.plans/` and allocate the next zero-padded 3-digit prefix (`001`, `002`, `003`, ...).
6. **Never store real secrets:** Do not write production tokens, passwords, private keys, or PII into any file under `.plans/` or `.plans/reports/`.

---

## 2. Master Plan vs. Sub-Plans

Use a **two-tier hierarchy** whenever a project spans multiple phases, modules, or milestones:

- **Master Plan (`.plans/MASTER-PLAN.md`):**
  - Owns the overall product vision, architecture invariants, phase roadmap, cross-cutting constraints, and a live **Sub-Plan Index** table (`ID | Slug | Phase | Status | Depends On`).
  - Does **not** duplicate file-level implementation details; it links down to each `NNN-<slug>/plan.md`.
  - Updated whenever a new sub-plan is drafted, promoted, blocked, or completed.
- **Sub-Plans (`.plans/NNN-<slug>/`):**
  - Each sub-plan represents one cohesive, verifiable delivery slice (e.g. a sprint, module, or migration).
  - Its `plan.md` metadata table references the owning phase/milestone in `MASTER-PLAN.md` and lists prerequisite sub-plan IDs.
  - Sub-plans can be prepared ahead of time as **`Draft`** without blocking active work on another sub-plan.

---

## 3. Draft Plan Mechanism (`Draft` → `In Progress` → `Completed`)

A **Draft** plan is an explicit pre-approval design artifact:

1. **How to create a Draft:**
   - Allocate the next `NNN-<slug>/` folder and scaffold all three mandatory files (`plan.md`, `implementation-notes.md`, `verification-checklist.md`).
   - Set `Status` to **`Draft`** in `plan.md`.
   - Record design rationale, assumptions, and **Open Decisions** in `implementation-notes.md` under `## Draft Phase`.
   - Leave every acceptance box unchecked (`- [ ]`) in `verification-checklist.md`.
   - Register the new row as `Draft` in `.plans/MASTER-PLAN.md` (if present).
2. **Binding rule while `Status: Draft`:**
   - **No production code changes** may be made under a `Draft` plan.
   - Research, baseline verification, and `.plans/reports/` spikes are allowed and encouraged.
3. **Promotion to `In Progress`:**
   - Only after the user explicitly approves scope and open decisions, flip `Status` to `In Progress` in both `plan.md` and `MASTER-PLAN.md`, and log the approval date in `implementation-notes.md`.

### Allowed Status Transitions

| Status | Meaning |
| :--- | :--- |
| `Draft` | Scoped and documented; awaiting user approval. No production edits yet. |
| `In Progress` | Approved and actively being implemented and verified. |
| `Blocked` | Paused on an explicit external dependency or unresolved decision (documented in `plan.md` and `implementation-notes.md`). |
| `Completed` | All required acceptance gates in `verification-checklist.md` are checked `[x]` with observed evidence. |

---

## 4. Mandatory File Trio & Reports

Every `.plans/NNN-<slug>/` folder MUST contain these three files (see [references/templates.md](references/templates.md) for exact templates):

| File | Purpose | When to Update |
| :--- | :--- | :--- |
| **`plan.md`** | Metadata table (`Status`, `Phase`, `Started`, `Branch`, `Depends On`, `Related ADRs`), Objective, Verified Baseline, Binding Constraints, External Dependencies & Deferred Items, In Scope, Out of Scope. | Create in `Draft`; update `Status` on transitions (`Draft` → `In Progress` → `Blocked` → `Completed`). |
| **`implementation-notes.md`** | Chronological engineering log (`## Draft Phase`, then `## YYYY-MM-DD` with `### Implementation`, `### Fixes & Verification`). Records real decisions, deviations, exact commands run, and observed outputs. | Update continuously as decisions are made and milestones are verified. |
| **`verification-checklist.md`** | Categorized `- [x]` / `- [ ]` acceptance gates covering build, lint/format, automated tests, security/hygiene, and runtime/manual verification. | Check off items **only** after running and observing the actual verification command or test. |

### `.plans/reports/` (Research, Audits & Benchmarks)
- Store standalone investigations, disk/performance benchmarks, security audits, or dependency evaluations under `.plans/reports/YYYY-MM-DD-<topic>.md`.
- Link relevant reports from `MASTER-PLAN.md` or a sub-plan's **Verified Baseline** section instead of bloating `plan.md` with raw tables or command dumps.

### Release Tracker (`.plans/RELEASE-TRACKER.md`) & Release Bundles (`.plans/releases/`)
- **Optional** top-level ledger for multi-environment repositories (e.g. `develop` → `staging` → `production`) or multi-component releases (e.g. backend + mobile). Skip it for single-environment libraries or simple CLIs.
- **Separation of concerns:** `MASTER-PLAN.md` tracks *delivery progress* (`Draft` → `Completed`); `RELEASE-TRACKER.md` tracks *environment rollout state* (`Live`, `Pending`, `Blocked`, `N/A`), active branch/commit pointers, issue/PR links, DB/SQL migrations, config/infrastructure prerequisites, promotion queues, post-deploy verification evidence, and rollback references.
- **Dated release bundles (`.plans/releases/YYYY-MM-DD-<slug>/`):** Do **not** allocate sequential `NNN` development plan numbers for production releases. Accumulate ready plans in `RELEASE-TRACKER.md`, and when release scope freezes, create a dated bundle under `.plans/releases/YYYY-MM-DD-<slug>/` (or `YYYY-MM-DD-vX.Y.Z/` for SemVer repos) containing the release checklist, SQL scripts, and issue/PBI handoff notes; record the PR/release number inside the bundle's metadata once created.
- **When to update:** Update whenever a sub-plan is merged or promoted to an environment, a DB/config prerequisite is applied, a release build is verified live, or a rollback occurs. Never store real secrets or tokens.

### Architecture Decision Records (`decisions-adr.md`)
- **Project-wide ADRs (`.plans/decisions-adr.md`):** Record lasting architectural decisions that govern the entire repository (language/stack, licensing, Git/release model, security boundaries). Sub-plans reference them via `../decisions-adr.md#adr-001`.
- **Sub-plan ADRs (`.plans/NNN-<slug>/decisions-adr.md`):** Optional; use when a specific sub-plan introduces significant local architectural trade-offs.
- **Tactical vs. Architectural:** Record small implementation adjustments and debugging findings in `implementation-notes.md`; reserve `decisions-adr.md` for durable decisions that are costly to reverse.

### Optional Supporting Files Inside a Sub-Plan
- **`screen-spec.md`** — UI/TUI layout, state transitions, and keyboard/interaction contracts.
- **Disposable verification scripts** (e.g. `verify-local.sh`) — Only with synthetic/ephemeral fixtures; never hardcoded secrets.

---

## 5. Lifecycle Workflow

1. **Bootstrap `.plans/`:** Ensure `.plans/` (and `.plans/reports/`) exists and `.plans/` is in `.gitignore`.
2. **Create or update `MASTER-PLAN.md`:** For multi-phase repositories, establish or update the Sub-Plan Index.
3. **Verify baseline first:** Inspect real repository state (code, config, tests, build) before writing `plan.md`. Record only verified facts under **Verified Baseline**.
4. **Create Draft trio:** Scaffold `plan.md` (`Status: Draft`), `implementation-notes.md` (`## Draft Phase`), and `verification-checklist.md` (unchecked).
5. **Confirm scope & decisions:** Surface open decisions and constraints; wait for approval before moving to `In Progress`.
6. **Execute & log chronologically:** Implement in clean increments and record actual changes, root causes, and exact verification commands in `implementation-notes.md` under `## YYYY-MM-DD`.
7. **Close acceptance gates:** Mark `- [x]` in `verification-checklist.md` strictly from observed evidence. Mark `Completed` in both `plan.md` and `MASTER-PLAN.md` only when all required gates pass.
8. **Track environment rollout (multi-environment repos):** Update `.plans/RELEASE-TRACKER.md` as changes promote across branches/environments (`develop` → `staging` → `production`), checking off DB/SQL and config/infra prerequisites and recording post-deploy verification evidence.
