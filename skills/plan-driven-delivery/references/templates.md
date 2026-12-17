# Plan-Driven Delivery Templates

Use these English templates when scaffolding `.plans/MASTER-PLAN.md`, `.plans/RELEASE-TRACKER.md`, a new `.plans/NNN-<kebab-slug>/` sub-plan, or a `.plans/reports/YYYY-MM-DD-<topic>.md` report. Always use hyphens (`-`) instead of underscores (`_`) in filenames.

---

## `.plans/MASTER-PLAN.md`

```markdown
# <Project Name> — Master Plan

## Overview

| Field | Value |
| :--- | :--- |
| **Repository** | `<org/repo>` |
| **Status** | `Active` |
| **Last Updated** | `YYYY-MM-DD` |
| **Primary Architecture** | `<e.g. Rust Cargo Workspace (core + cli + tui -> v2 GPUI)>` |

## 1. Vision & Scope

<High-level goals, target platforms, and product boundaries.>

## 2. Architecture Invariants

- <Cross-cutting rules that apply to every sub-plan.>

## 3. Sub-Plan Index

| ID | Sub-Plan | Phase | Status | Depends On |
| :--- | :--- | :--- | :--- | :--- |
| `001` | [001-<slug>](001-<slug>/plan.md) | Phase 1 | `Draft` | - |
| `002` | [002-<slug>](002-<slug>/plan.md) | Phase 1 | `Draft` | `001` |

## 4. Reports & Spikes

- Link dated audits or benchmarks stored in `.plans/reports/YYYY-MM-DD-<topic>.md`.
```

---

## `plan.md` (Sub-Plan)

```markdown
# NNN - <Short Plan Title>

## Plan Metadata

| Field | Value |
| :--- | :--- |
| **Status** | `Draft` *(Draft / In Progress / Blocked / Completed)* |
| **Master Plan** | [MASTER-PLAN.md](../MASTER-PLAN.md) |
| **Phase / Slice** | `<e.g. Phase 1 - Sprint 1>` |
| **Started** | `YYYY-MM-DD` |
| **Branch** | `<e.g. feat/setup-and-update>` |
| **Depends On** | `<e.g. None / 001>` |
| **Related ADRs / Reports** | `<e.g. None / ../reports/YYYY-MM-DD-topic.md>` |

## 1. Objective

<Concise 2-4 sentence statement of the outcome this plan delivers and why it exists.>

## 2. Verified Baseline

- <Fact verified directly from the repository, build, or runtime before changes.>
- <Existing files, crates, schemas, or tests this plan builds on.>

## 3. Binding Constraints

- <Non-negotiable technical, API, security, compatibility, or architectural guardrails.>
- <e.g. No secrets/tokens logged or committed; preserve existing CLI flags and JSON schema.>

## 4. External Dependencies & Deferred Items

- <External blockers or intentionally deferred work, with the plan number or milestone that owns it.>

## 5. In Scope

1. <Concrete deliverable 1 with exact module/file area.>
2. <Concrete deliverable 2.>

## 6. Out of Scope

- <Explicitly excluded items to prevent scope creep.>
```

---

## `implementation-notes.md`

```markdown
# NNN - Implementation Notes

## Draft Phase

- Plan created as `Draft` to cover <short summary>.
- Open decisions to confirm before moving to `In Progress`:
  - <Decision 1>
- No production code modified while in `Draft`.

## YYYY-MM-DD

### Implementation

- <Concrete change made, referencing exact files/modules.>
- <Notable deviation from initial plan and rationale.>

### Fixes & Verification

- `<exact build/lint/test command>`: passed (0 errors, 0 warnings).
- <Runtime / manual verification observed result.>
```

---

## `verification-checklist.md`

```markdown
# NNN - Verification Checklist

## Build, Lint & Automated Tests

- [ ] Formatting check passes (`cargo fmt --all -- --check` / project formatter).
- [ ] Linter passes with zero warnings (`cargo clippy --workspace --all-targets -- -D warnings` / project linter).
- [ ] Unit and integration tests pass.

## Functional Acceptance

- [ ] <Specific deliverable 1 verified end-to-end.>
- [ ] <Specific deliverable 2 verified end-to-end.>

## Security & Hygiene

- [ ] No secrets, tokens, or personal paths introduced into tracked files.
- [ ] `.plans/` remains untracked (`git status` clean of plan artifacts).
- [ ] `git diff --check` reports no whitespace/conflict issues.
```

---

## `.plans/reports/YYYY-MM-DD-<topic>.md` *(Optional)*

```markdown
# Report: <Topic>

- **Date:** `YYYY-MM-DD`
- **Related Plan:** `<MASTER-PLAN / 001>`
- **Scope:** <What was measured, audited, or researched.>

## Findings

- <Observed metric, benchmark, or audit finding.>

## Recommendations

- <Actionable input feeding into `plan.md` or `decisions-adr.md`.>
```

---

## `decisions-adr.md` *(Project-Wide `.plans/decisions-adr.md` or Sub-Plan `.plans/NNN-<slug>/decisions-adr.md`)*

```markdown
# <Project or NNN> - Architecture Decision Records

## ADR-001: <Decision Title>

- **Status:** Accepted *(Proposed / Accepted / Superseded)*
- **Date:** `YYYY-MM-DD`
- **Context:** <Why this decision is needed.>
- **Decision:** <What was chosen.>
- **Consequences:** <Trade-offs, benefits, and follow-up obligations.>
```

---

## `.plans/RELEASE-TRACKER.md` *(Optional — Multi-Environment Projects)*

```markdown
# <Project Name> — Environment & Release Tracker

> **Last Updated:** `YYYY-MM-DD`
> **Active Branch / Commit References:**
> - `<repo-or-component>` — `develop`: `<short-sha>` | `staging`: `<short-sha>` | `main` (Prod): `<short-sha>`

---

## 1. Environment Status Matrix

> **Legend:** `✅` Live & verified · `⏳` Pending · `🚫` Blocked · `—` N/A

### 1.1. `<Component / Repository Name>`

| Plan | Branch / Topic | Ticket / PR | `develop` | `staging` | `main` (Prod) | DB / SQL | Config / Infra | Summary |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `001` | `feat/<slug>` | `#123` | ✅ | ✅ | ⏳ | ⏳ *(1 script)* | ⏳ *(<setting>)* | <Concise outcome> |
| `—` | `fix/<slug>` | `#124` | ✅ | ✅ | ✅ | — | — | <Concise outcome> |

---

## 2. Promotion Queues

### 2.1. `develop` → `staging`

- **Pre-Flight Prerequisites:**
  - [ ] DB/SQL migrations applied (`<path-to-idempotent-sql>`).
  - [ ] Config / environment variables / reverse-proxy rules verified (no secret values logged here).
  - [ ] CI build & automated tests green (`<build-id-or-link>`).
- **Post-Deploy Verification:**
  - [ ] Health endpoint verified (`GET /healthz` → `200 OK`).
  - [ ] Key smoke / runtime / device acceptance checks passed.

### 2.2. `staging` → `production`

- **Pre-Flight Prerequisites:**
  - [ ] All staging acceptance gates signed off.
  - [ ] Production DB backup / idempotent migration script ready.
  - [ ] Change window / release approval confirmed.
- **Post-Deploy Verification:**
  - [ ] Production health & critical path smoke tests passed.
  - [ ] Error monitoring / logs clean after rollout.

---

## 3. Release History & Verification Log

| Date | Environment | Release / Build | Commit(s) | Plans Included | Verification Evidence | Rollback Ref |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `YYYY-MM-DD` | `staging` | `v0.2.0 / #1042` | `<sha>` | `001`, `002` | `GET /healthz` 200; smoke pass | `<prev-sha>` |

---

## 4. Rollback & Recovery Notes

- **Application rollback:** Redeploy previous verified artifact (`<prev-build>`) or revert to `<prev-sha>`.
- **Database rollback:** <Backward-compatible schema note or compensating script reference.>
```
