# Initial Setup

Use when setting up Changesets and the develop branch for the first time.

## Step 1: Install Changesets

```bash
pnpm add -D @changesets/cli
```

## Step 2: Initialize Changesets

```bash
pnpm changeset init
```

Creates `.changeset/config.json`.

## Step 3: Configure for Single-Package Repository

Update `.changeset/config.json`:

```json
{
  "$schema": "https://unpkg.com/@changesets/config@3.0.0/schema.json",
  "changelog": "@changesets/cli/changelog",
  "commit": false,
  "fixed": [],
  "linked": [],
  "access": "restricted",
  "baseBranch": "main",
  "updateInternalDependencies": "patch",
  "ignore": []
}
```

## Step 4: Add Scripts to package.json

```json
{
  "scripts": {
    "changeset": "changeset",
    "changeset:version": "changeset version",
    "changeset:check": "changeset status"
  }
}
```

## Step 5: Create Develop Branch

```bash
git checkout main
git checkout -b develop
git push -u origin develop
```

## Step 6: Commit Changesets Setup

```bash
git add .changeset package.json pnpm-lock.yaml  # or your package manager's lockfile
git commit -m "chore: add changesets for version management"
git push origin develop
```
