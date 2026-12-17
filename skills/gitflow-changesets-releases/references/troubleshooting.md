# Troubleshooting

## Interactive Changeset Hangs

**Problem:** `pnpm changeset` command hangs or doesn't show prompts.

**Solution:** Create changeset file manually:

```bash
# Create file with descriptive name
touch .changeset/fix-mobile-menu.md

# Add content (use your package name from package.json)
cat > .changeset/fix-mobile-menu.md << 'EOF'
---
"your-package-name": patch
---

Fix mobile menu button click handler for iOS devices
EOF

# Commit
git add .changeset/fix-mobile-menu.md
git commit -m "chore: add changeset"
```

**Format Template:**
```markdown
---
"package-name": patch|minor|major
---

Summary line for CHANGELOG

- Optional bullet point 1
- Optional bullet point 2
```

## Changeset Not Found

**Problem:** `pnpm changeset:version` says no changesets found.

**Solution:**

```bash
ls -la .changeset/
pnpm changeset
```

## Version Not Updating

**Problem:** Version stays the same after `pnpm changeset:version`.

**Solution:** Check that changeset files are in `.changeset/`, format is correct (frontmatter), and files are committed.

## CHANGELOG Not Generating

**Problem:** CHANGELOG.md not created or updated.

**Solution:** Verify changeset files exist and have frontmatter; run `pnpm changeset:version` again.

## Merge Conflicts

**Solution:**

```bash
git status
# Edit conflicted files
git add .
git commit -m "fix: resolve merge conflicts"
```

## Wrong Version Bump

**Solution:** Check changeset files for correct bump type; manually edit `package.json` if needed; create new changeset with correct bump type.

## Tag Already Exists

**Solution:**

```bash
git tag -d v1.1.0
git push origin :refs/tags/v1.1.0
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin v1.1.0
```
