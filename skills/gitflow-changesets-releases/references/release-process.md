# Release Process

Full steps for releasing from `develop`: create release branch, version bump, tests, merge to main, tag, back-merge.

## Step 1: Create Release Branch

```bash
git checkout develop
git pull origin develop
git checkout -b release/v1.1.0
```

Naming: `release/v1.1.0` (minor), `release/v1.0.1` (patch), `release/v2.0.0` (major).

## Step 2: Version Bump and Changelog

```bash
pnpm changeset:version
```

Reads changesets, updates `package.json`, generates/updates `CHANGELOG.md`, deletes consumed changeset files.

## Step 3: Review Changes

```bash
cat package.json | grep version
cat CHANGELOG.md
```

## Step 4: Commit Version Bump

```bash
git add -u && git add .changeset/ CHANGELOG.md
git commit -m "chore: release v1.1.0"
```

## Step 5: Run Tests on Release Branch

```bash
pnpm build
pnpm test
```

Fix any failures (commit fixes on release branch) before merging to `main`.

## Step 6: Deploy to Staging (Optional)

Deploy `release/v1.1.0` to staging for QA.

## Step 7: Fix Bugs on Release Branch (If Needed)

```bash
git commit -am "fix(scope): fix bug found in QA"
pnpm changeset
# Select patch bump
pnpm changeset:version
git add . && git commit -m "chore: bump version for bug fix"
```

## Step 8: Merge to Main

```bash
git checkout main
git pull origin main
git merge --no-ff release/v1.1.0 -m "Merge release/v1.1.0 into main"
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin main v1.1.0
```

## Step 9: Back-Merge to Develop

```bash
git checkout develop
git pull origin develop
git merge --no-ff release/v1.1.0 -m "Back-merge release/v1.1.0 into develop"
git push origin develop
```

## Step 10: Push Release Branch

```bash
git push origin release/v1.1.0
```

## Step 11: Delete Release Branch (Optional)

```bash
git branch -d release/v1.1.0
git push origin --delete release/v1.1.0
```
