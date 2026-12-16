# Gitflow + Changesets Releases

**Agent Skill for Gitflow + Changesets:** branching (`main` / `develop` / `feat` / `release` / `hotfix`), conventional commits, **manual changeset creation** (recommended), and release/hotfix workflows with testing.

Use this skill when working with Gitflow-style branching, [Changesets](https://github.com/changesets/changesets) for versioning, conventional commits, or release and hotfix processes.

**⭐ Recommended:** Create changesets manually instead of using interactive prompts for better reliability and control.

**Reference:** This skill follows the [Agent Skills](https://agentskills.io) format. See the [skills-ref](https://github.com/agentskills/agentskills/tree/main/skills-ref) reference library for the spec and tooling.

---

## Branch model

| Branch       | Purpose             | Created from | Merged to              |
|-------------|---------------------|--------------|-------------------------|
| `main`      | Production          | —            | `release/*`, `hotfix/*` |
| `develop`   | Integration         | `main`       | `feat/*`, `fix/*`       |
| `feat/*`    | New features        | `develop`    | `develop`               |
| `fix/*`     | Bug fixes           | `develop`    | `develop`               |
| `release/*` | Release preparation | `develop`    | `main`, `develop`       |
| `hotfix/*`  | Critical prod fixes | `main`       | `main`, `develop`       |

---

## Quick workflows

- **Feature:** Branch from `develop` → conventional commits → `pnpm build && pnpm test` → **manual changeset** → PR to `develop`.
- **Release:** From `develop`, create `release/vX.Y.Z` → `pnpm changeset:version` → tests → merge to `main` → tag → back-merge to `develop`.
- **Hotfix:** From `main`, create `hotfix/*` → fix → **manual changeset** (patch) → version → tests → merge to `main` → tag → back-merge to `develop`.

Run tests **before** opening a PR and **before** merging release/hotfix to `main`.

### Manual changeset creation (Recommended)

Create changeset files manually for better control and reliability:

```bash
# Create file
cat > .changeset/feature-name.md << 'EOF'
---
"package-name": patch|minor|major
---

Summary for CHANGELOG
EOF

# Commit
git add .changeset/ && git commit -m "chore: add changeset"
```

---

## Version bumps

| Change type       | Bump    | Example        |
|-------------------|---------|----------------|
| Breaking changes  | `major` | 1.0.0 → 2.0.0  |
| New features      | `minor` | 1.0.0 → 1.1.0  |
| Bug fixes         | `patch` | 1.0.0 → 1.0.1  |

---

## Contents

| File / folder | Description |
|---------------|-------------|
| [**SKILL.md**](SKILL.md) | Full agent skill: branch model, feature/release/hotfix commands, testing, and references. |
| [**references/**](references/) | Detailed guides and troubleshooting. |

### Reference docs

- [initial-setup.md](references/initial-setup.md) — First-time setup: Changesets, config, creating `develop`.
- [feature-development.md](references/feature-development.md) — Feature flow, commit types, merge options.
- [release-process.md](references/release-process.md) — Release steps, staging, fixing bugs on release branch.
- [hotfix-process.md](references/hotfix-process.md) — Hotfix flow end-to-end.
- [conventional-commits.md](references/conventional-commits.md) — Format, types, rules, examples.
- [changesets-testing.md](references/changesets-testing.md) — Changeset prompts, file format, when/how to run tests.
- [best-practices.md](references/best-practices.md) — Branch, commit, changeset, and release guidelines.
- [troubleshooting.md](references/troubleshooting.md) — Changeset not found, version not updating, CHANGELOG, merge conflicts, wrong bump, tag exists.
