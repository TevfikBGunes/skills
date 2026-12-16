# Changesets and Testing

Changeset workflow (create, format, version) and when/how to run tests.

## Creating a Changeset

### Method 1: Manual Creation (Recommended)

Create the changeset file directly for better control and reliability:

If the interactive prompt hangs or you prefer manual control, create the changeset file directly:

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

Optimize header and hero responsive design for better mobile experience

- Reduce header height across all breakpoints for improved viewport usage
- Add min-[375px] breakpoint for smoother logo scaling on small devices
- Optimize spacing and gaps for better visual hierarchy
- Improve navigation link readability with font-medium styling
- Adjust hero section margins for better mobile layout flow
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

```bash
pnpm build
pnpm test
```

Build is required so Playwright runs against the built site. Tests: Playwright E2E and responsive/visual snapshots from `src/test/` (uses `preview` server).

### Where Tests Live

- Test files: `src/test/` (e.g. `index.spec.ts`, `responsive.spec.ts`)
- Snapshots: `src/test/__snapshots__/`
- Config: `playwright.config.ts` (testDir: `./src/test`, webServer: `pnpm run preview`)

### If Tests Fail

1. Fix the code or update snapshots if the change is intentional.
2. Re-run `pnpm build && pnpm test` until green.
3. Commit fixes before creating/committing the changeset or merging.
