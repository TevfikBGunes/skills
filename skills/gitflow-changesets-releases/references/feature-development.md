# Feature Development

Full steps for feature branches: create branch, commit (conventional commits), run tests, create changeset, push, merge.

## Quick sequence

Create branch from `develop` → make changes and commit (conventional commits) → run `pnpm build && pnpm test` → create changeset → commit changeset → push → open PR to `develop`.

## Step 1: Create Feature Branch

```bash
git checkout develop
git pull origin develop
git checkout -b feat/my-new-feature
```

## Step 2: Develop and Commit

Use Conventional Commits. See [conventional-commits.md](conventional-commits.md) for format and types.

```bash
git add .
git commit -m "feat(scope): add new feature"
```

Commit categories: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`.

## Step 3: Run Tests (Before Changeset / PR)

```bash
pnpm build
pnpm test
```

When: After commits, before creating the changeset and before pushing. Fix any failures and commit before proceeding.

## Step 4: Keep Branch Updated

```bash
git fetch origin develop
git rebase origin/develop
```

## Step 5: Create Changeset

### Option A: Manual Creation (Recommended)

```bash
# 1. Create changeset file with descriptive name
touch .changeset/add-dark-mode-feature.md

# 2. Add content
cat > .changeset/add-dark-mode-feature.md << 'EOF'
---
"your-package-name": minor
---

Add dark mode toggle with system preference detection

- Auto-detect system dark mode preference
- Add toggle button in header
- Persist user preference in localStorage
EOF

# OR for simpler changes:
echo '---
"your-package-name": patch
---

Fix mobile menu click handler for iOS devices' > .changeset/fix-mobile-menu.md
```

**Format reference:**
```markdown
---
"package-name": patch|minor|major
---

Clear, user-facing summary for CHANGELOG

- Optional detailed bullet point
- Another detail
```

**Choosing bump type:**
- `patch`: Bug fixes, minor improvements (1.0.0 → 1.0.1)
- `minor`: New features, non-breaking changes (1.0.0 → 1.1.0)
- `major`: Breaking changes (1.0.0 → 2.0.0)

### Option B: Interactive (Alternative)

```bash
pnpm changeset
```

Prompts: (1) Select packages → root package (from package.json `name`), (2) Bump type → `major` / `minor` / `patch`, (3) Summary for CHANGELOG. Creates `.changeset/[random-name].md`.

**Note:** Interactive mode may hang on some systems. Manual creation is more reliable.

## Step 6: Commit Changeset

```bash
git add .changeset/
git commit -m "chore: add changeset"
```

## Step 7: Push and Merge

```bash
git push -u origin feat/my-new-feature
```

**Option A: Local merge (no PR)**

```bash
git checkout develop
git merge --no-ff feat/my-new-feature -m "Merge feat/my-new-feature into develop"
git push origin develop
```

**Option B: Pull request**

Open PR: `feat/my-new-feature` → `develop`. Review and merge (squash merge recommended). Delete feature branch after merge.
