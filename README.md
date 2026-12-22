# Agent Skills (`tevfikbgunes/skills`)

Reusable AI coding agent skills following the [Agent Skills](https://skills.sh) specification.

## Included Skills

- **[`plan-driven-delivery`](skills/plan-driven-delivery/SKILL.md)** — Numbered `.plans/NNN-<slug>/` workflow with `MASTER-PLAN.md`, optional `RELEASE-TRACKER.md`, `plan.md`, `implementation-notes.md`, `verification-checklist.md`, and optional `decisions-adr.md` (always gitignored, 100% English, hyphenated filenames).
- **[`gitflow-changesets-releases`](skills/gitflow-changesets-releases/SKILL.md)** — Repository-agnostic Gitflow (`develop` + `main`) and Changesets workflow for branching, conventional commits, versioning, and releases.
- **[`react-native-upgrade-workflow`](skills/react-native-upgrade-workflow/SKILL.md)** — Layered, bottom-up React Native upgrade workflow covering Node.js LTS, pnpm supply-chain hardening, official Upgrade Helper (`rn-diff-purge`) diffs, `React-Core-prebuilt` / SPM checks, native iOS & Android build verification, and Ruby/CocoaPods updates.

## Installation

```bash
npx skills add tevfikbgunes/skills
```

Or install globally with `pnpm`:

```bash
pnpm dlx skills add tevfikbgunes/skills -g -y
```
