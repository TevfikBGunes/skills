# Plan-Driven Delivery Templates

Use these English templates when scaffolding a new `.plans/NNN-<kebab-slug>/` folder.

---

## `plan.md`

```markdown
# NNN - <Short Plan Title>

## Plan Metadata

| Field | Value |
| :--- | :--- |
| **Status** | `Draft` *(Draft / In Progress / Blocked / Completed)* |
| **Phase / Slice** | `<e.g. Phase 1 - Sprint 1>` |
| **Started** | `YYYY-MM-DD` |
| **Branch** | `<e.g. feat/setup-and-update>` |
| **Related Plans / ADRs** | `<e.g. None / 001 / ADR-001>` |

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

- Plan created to cover <short summary>.
- Open decisions resolved before coding: <list key decisions or "None">.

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

## `decisions-adr.md` *(Optional)*

```markdown
# NNN - Architecture Decision Records

## ADR-001: <Decision Title>

- **Status:** Accepted *(Proposed / Accepted / Superseded)*
- **Date:** `YYYY-MM-DD`
- **Context:** <Why this decision is needed.>
- **Decision:** <What was chosen.>
- **Consequences:** <Trade-offs, benefits, and follow-up obligations.>
```
