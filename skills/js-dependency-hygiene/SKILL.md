---
name: js-dependency-hygiene
description: >-
  Audit, classify, and safely clean up unused, misplaced, or redundant
  JavaScript/TypeScript dependencies across Web, Node.js, React Native, and
  monorepo projects (`pnpm`, `npm`, `yarn`). Use when (1) finding unused
  packages in `package.json`, (2) auditing `dependencies` vs `devDependencies`
  placement, (3) verifying false positives from `knip` or static import scans
  (native autolinking, Babel/ESLint/Metro/Jest configs, XML/Storyboard themes),
  (4) pruning stale `pnpm-workspace.yaml` policy entries (`allowBuilds`,
  `trustPolicyExclude`, `overrides`), or (5) cleaning lockfiles and native pods
  after removing packages. DO NOT USE for version upgrades (use
  `react-native-upgrade-workflow` for RN upgrades) or dead application source
  code refactoring unrelated to dependencies.
---

# JavaScript / TypeScript Dependency Hygiene Workflow

Safe, evidence-based workflow for finding and removing unused or misplaced
dependencies without breaking indirect runtime, native, or build-time tooling.

## Core Principles

1. **Never delete blindly from automated scanners:** Tools like `knip` or
   `depcheck` miss native autolinking, Android XML themes, iOS storyboards,
   Babel plugins, Metro transformers, CLI plugins, and peer dependencies.
2. **Prove zero usage before removal:** Cross-check every candidate against
   source code, config files, scripts, CI pipelines, and (for React Native)
   `ios/` + `android/` native resources.
3. **Clean policies alongside packages:** Removing a package often makes
   `pnpm-workspace.yaml` entries (`trustPolicyExclude`, `allowBuilds`,
   `overrides`) and native pods (`ios/Podfile.lock`) obsolete.
4. **Verify after removal:** Always run frozen install, type-check, lint, tests,
   and native pod sync (if applicable) before committing.

---

## Step-by-Step Procedure

### Step 1 — Start Clean & Run Automated Discovery

1. Start from a clean branch (e.g., `chore/cleanup-unused-deps`).
2. Run a read-only dependency scan (prefer `knip` over legacy `depcheck`):
   ```bash
   pnpm dlx knip --include dependencies,unlisted
   ```
   *(If `knip` is unavailable offline or misconfigures a custom RN repo, run a
   direct reference scan across `src/`, tests, root entry files, config files,
   `scripts/`, CI configs, `ios/`, and `android/`.)*

### Step 2 — Classify Every Candidate (Prevent False Positives)

Group flagged packages into **3 buckets** before touching `package.json`:

#### Bucket A — Safe to Remove (Confirmed Unused)
- Template leftovers (e.g., `@react-native/new-app-screen`).
- Unused UI/navigation libraries with zero imports (e.g., `@react-navigation/bottom-tabs` in a drawer+stack app).
- Legacy config/plugin packages replaced by modern equivalents (e.g., `@react-native/eslint-config`, `@eslint/eslintrc`, separate `@typescript-eslint/parser` + `eslint-plugin` when unified `typescript-eslint` flat config is used).
- Tooling with no backing artifacts (e.g., `patch-package` / `postinstall-postinstall` when no `patches/` directory or `postinstall` script exists).
- Build/asset packages left in `dependencies` with zero script/code references (e.g., `sharp` left over from one-off icon/splash generation).

#### Bucket B — Keep (Indirect / Implicit Usage — Common False Positives)
Always cross-check before removing:
- **Babel / Metro / Bundler:** `@babel/core`, `@babel/preset-env`, `@babel/runtime`, `babel-plugin-module-resolver` (referenced as `'module-resolver'` in `babel.config.js`), `react-native-worklets` (`'react-native-worklets/plugin'`), `react-native-svg-transformer`, Vite/Webpack/PostCSS plugins.
- **Native autolinking & peers (React Native):** `react-native-screens` (peer of `@react-navigation/native-stack`), `react-native-safe-area-context`, `react-native-gesture-handler`, `@react-native-community/cli`, `@react-native/community-cli-plugin`.
- **Native XML / Storyboard / Manifest references:** Check `android/app/src/main/res/values/styles.xml`, `AndroidManifest.xml`, `ios/<App>/Info.plist`, and `*.storyboard`! Example: `react-native-bootsplash` may have zero JS `import`s yet still provide `parent="Theme.BootSplash"` in Android `styles.xml`.
- **TypeScript & CLI scripts:** `@types/*`, `@changesets/cli`, `prettier`, `eslint` plugins referenced in `eslint.config.*` or `package.json` scripts.

#### Bucket C — Misplaced (`dependencies` vs `devDependencies`)
- Move build-only, codegen, test, and lint packages out of `dependencies` into
  `devDependencies` when they are not imported by runtime code.
- **Exception:** In React Native, keep native-linked packages in `dependencies`
  so autolinking discovers them reliably.

### Step 3 — Remove Confirmed Packages & Prune Policies

1. Remove only **Bucket A** packages in one clean command:
   ```bash
   pnpm remove <pkg1> <pkg2> ...
   ```
2. Audit `pnpm-workspace.yaml` (if using pnpm):
   - Remove obsolete entries from `trustPolicyExclude` (e.g., legacy packages
     only pulled by a removed devDependency like `@react-native/eslint-config`).
   - Remove obsolete entries from `allowBuilds` (keep entries still required
     transitively by remaining packages — verify with `pnpm why <pkg>`).
   - Remove obsolete `overrides` that no longer match any installed package.
3. Optional lockfile refresh (recommended when audit noise remains):
   ```bash
   rm -f pnpm-lock.yaml && pnpm install
   ```
   Re-check `trustPolicyExclude` after refresh; transitive bumps often eliminate
   remaining legacy exceptions.

### Step 4 — Sync Native Dependencies (React Native Only)

If any removed package had native iOS/Android code:
```bash
cd ios && bundle exec pod install
```
Confirm the removed pod disappears from `ios/Podfile.lock` and autolinking stays
clean.

### Step 5 — Verify Before Commit

Run the full verification gate:

```bash
pnpm install --frozen-lockfile
pnpm exec tsc --noEmit
pnpm exec eslint .
pnpm exec jest --runInBand
pnpm audit
```

*(If `vendor/` Ruby gems trigger ESLint errors, scope with
`--ignore-pattern 'vendor/**'` and note it explicitly.)*

Commit only the affected dependency/lockfile/policy files atomically (e.g.,
`chore(deps): remove unused dependencies and tighten workspace policies`).
