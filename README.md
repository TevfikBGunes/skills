# Personal Agent Skills

Reusable AI coding agent skills maintained under `/Volumes/TBG/personal/agent-skills`.

## Included Skills

- **[`plan-driven-delivery`](skills/plan-driven-delivery/SKILL.md)** — Numbered `.plans/NNN-<slug>/` workflow with `plan.md`, `implementation-notes.md`, `verification-checklist.md`, and optional `decisions-adr.md` (always gitignored, 100% English).
- **[`gitflow-changesets-releases`](skills/gitflow-changesets-releases/SKILL.md)** — Repository-agnostic Gitflow (`develop` + `main`) and Changesets workflow for branching, conventional commits, versioning, and releases.

## Global Installation

```bash
pnpm dlx skills add /Volumes/TBG/personal/agent-skills -g -y
```
