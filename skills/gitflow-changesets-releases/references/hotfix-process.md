# Hotfix Process

For critical production bugs. Branch from `main`, fix, changeset (patch), version bump, tests, merge to main, tag, back-merge to develop.

## Step 1: Create Hotfix Branch

```bash
git checkout main
git pull origin main
git checkout -b hotfix/critical-bug
```

## Step 2: Fix and Commit

```bash
git commit -am "fix(scope): fix critical bug"
```

## Step 3: Create Changeset

### Option A: Manual (Recommended)

```bash
# Create changeset file (hotfixes are typically patch bumps)
cat > .changeset/fix-critical-bug.md << 'EOF'
---
"your-package-name": patch
---

Fix critical security vulnerability in authentication flow
EOF

git add .changeset/fix-critical-bug.md
git commit -m "chore: add changeset"
```

**Why manual for hotfixes:**
- Faster workflow under pressure
- More control in critical situations
- No risk of hanging prompts
- Clear, descriptive file naming

### Option B: Interactive (Alternative)

```bash
pnpm changeset
# Select patch bump (hotfixes are typically patches)
```

## Step 4: Version Bump

```bash
pnpm changeset:version
git add package.json CHANGELOG.md .changeset/
git commit -m "chore: bump version for hotfix"
```

## Step 5: Run Tests

```bash
pnpm build
pnpm test
```

Fix any failures before merging to `main`.

## Step 6: Merge to Main

```bash
git checkout main
git merge --no-ff hotfix/critical-bug -m "Merge hotfix/critical-bug into main"
git tag -a v1.1.1 -m "Hotfix v1.1.1"
git push origin main v1.1.1
```

## Step 7: Back-Merge to Develop

```bash
git checkout develop
git merge --no-ff hotfix/critical-bug -m "Back-merge hotfix/critical-bug into develop"
git push origin develop
```

## Step 8: Delete Hotfix Branch

```bash
git branch -d hotfix/critical-bug
git push origin --delete hotfix/critical-bug
```
