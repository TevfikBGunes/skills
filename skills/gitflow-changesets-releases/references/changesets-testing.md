# Changesets and Testing

Changeset workflow (create, format, version) and when/how to run tests.

## Creating a Changeset

### Method 1: Manual Creation (Recommended)

Create the changeset file directly for better control and reliability (and to avoid interactive prompt hangs):

1. Create a new file in `.changeset/` with a descriptive kebab-case name:
   ```bash
   touch .changeset/descriptive-feature-name.md
   ```

2. Add the changeset content (see format below)

3. Commit the changeset:
   ```bash
   git add .changeset/descriptive-feature-name.md
   git commit -m "chore: add changeset"
   ```

**Advantages:**
- More reliable (no hanging prompts)
- Precise control over file naming and content
- Easier to review and version control
- Better for CI/CD and automated workflows
- Faster workflow

### Method 2: Interactive (Alternative)

```bash
pnpm changeset
```

Prompts: (1) Packages → root package (from package.json `name`), (2) Bump → `minor` / `patch` / `major`, (3) Summary (for CHANGELOG). Creates `.changeset/[random-name].md`.

**Note:** May hang on some systems. Use manual creation if you experience issues.

## Changeset File Format

### Basic Structure

```markdown
---
"<package-name>": patch|minor|major
---

Summary for CHANGELOG (e.g. add feature X, fix Y)
```

### Examples

**Patch (Bug fix):**
```markdown
---
"my-app": patch
---

Fix mobile menu button click handler for iOS devices
```

**Minor (New feature):**
```markdown
---
"my-app": minor
---

Add dark mode toggle with system preference detection
```

**Patch with detailed description:**
```markdown
---
"my-app": patch
---

Improve request retry handling and error diagnostics

- Retry transient 502/503 responses with exponential backoff
- Include request correlation ID in structured error logs
- Add timeout guard to prevent hanging client requests
```

### Tips

- Use clear, user-facing language in the summary
- Start with an imperative verb (Add, Fix, Update, etc.)
- Include bullet points for multiple changes
- Reference the package name from `package.json`

## Version Bumping

```bash
pnpm changeset:version
```

Reads changesets, determines bump, updates `package.json`, generates/updates `CHANGELOG.md`, deletes consumed changeset files.

## Checking Changeset Status

```bash
pnpm changeset:check
```

Shows which packages have pending changesets.

---

## Testing

### When to Test

| Stage           | When                                           | Command                     |
|-----------------|------------------------------------------------|-----------------------------|
| Feature branch  | After commits, before changeset and opening PR | `pnpm build && pnpm test` |
| Release branch  | After version bump, before merging to `main`   | `pnpm build && pnpm test` |
| Hotfix branch   | After fix and version bump, before merge       | `pnpm build && pnpm test` |

### How to Run Tests

Run the repository's configured build, lint, and test commands (for example, in a Node/pnpm repository):

```bash
pnpm build
pnpm test
```

Adjust the commands to match your package manager (`npm`, `yarn`, `pnpm`, `bun`) and test suite (unit, integration, or E2E tests as configured in the repository).

### If Tests Fail

1. Fix the code or update test expectations if the behavior change is intentional.
2. Re-run the full build and test suite until green.
3. Commit fixes before creating/committing the changeset or merging.
