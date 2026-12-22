---
name: react-native-upgrade-workflow
description: >-
  Safely audit, plan, and execute React Native, Node.js, pnpm/package-manager,
  native iOS/Android module, and Ruby/CocoaPods/Fastlane upgrades in layered,
  verified phases. Use when (1) checking or applying dependency updates in a
  React Native repository, (2) upgrading React Native with the official Upgrade
  Helper (`rn-diff-purge`), (3) hardening `pnpm-workspace.yaml` supply-chain
  policies (`minimumReleaseAge`, `trustPolicy`, `allowBuilds`), (4) migrating
  deprecated or major RN libraries, or (5) debugging post-upgrade iOS Pods /
  Android Gradle build failures. DO NOT USE for Expo managed-only projects
  without native `ios/` and `android/` directories, non-React-Native web apps,
  or feature development unrelated to upgrades.
---

# React Native Upgrade Workflow

Layered, bottom-up workflow for upgrading React Native apps with minimal blast
radius, supply-chain hardening, atomic commits, and mandatory JS + native build
verification.

## Core Principles

1. **Bottom-up layering:** Upgrade lowest-level runtime first (`Node.js` →
   package manager → safe JS/dev → RN core + native modules → major/deprecated
   → Ruby/tooling). Never mix unrelated layers in one commit.
2. **Read-only discovery first:** Always inspect outdated packages, CVEs, and
   official upgrade diffs before editing any file.
3. **Verify at every layer:** Run the JS gate after every layer and native
   iOS + Android builds after native/RN changes. Never treat `tsc`/`jest` as
   proof of native compilation.
4. **Never bypass security controls:** Never disable TLS/SSL verification or
   bypass corporate proxies for Gradle/SPM; if blocked by network policy, stop
   and report the exact error.

## Phase Order

| Phase | Scope | Verification Gate |
|---|---|---|
| **0** | Clean branch + read-only audit (`outdated`, `audit`, `bundle outdated`) | No file edits |
| **1a** | **Node.js LTS** (`.node-version`, `.nvmrc`, CI `UseNode`) | Active Node verified + JS gate |
| **1b** | **Package manager** (`pnpm` + `pnpm-workspace.yaml` supply-chain rules) | `--frozen-lockfile` + JS gate |
| **2** | **Safe JS & dev** (patch/minor + direct CVE fixes, no `--latest` major jumps) | `--frozen-lockfile` + JS gate |
| **3** | **RN core + native modules** (official Upgrade Helper diff + `pod install`) | `React-Core-prebuilt` check + JS gate |
| **4** | **Major / deprecated packages** (one logical group per commit) | `pod install` (if native) + JS gate |
| **5** | **Native build verification** (iOS Simulator + Android Debug) | `xcodebuild` + `./gradlew assemble*Debug` |
| **6** | **Ruby / Fastlane / CocoaPods**, final `audit`, `.changeset` | `fastlane`/`pod --version` + `changeset status` |
| **7** | **Integration** (PR or approved `--no-ff` merge to `develop`) | Clean working tree |

### Standard JS Verification Gate

Run after every phase (adapt to repository scripts):

```bash
pnpm install --frozen-lockfile
pnpm exec tsc --noEmit
pnpm exec eslint .
pnpm exec jest --runInBand
```

If the repo has a version-alignment check (e.g., `pnpm version:check`), include
it. If `vendor/` (Ruby gems) is linted by mistake, report the limitation
transparently and scope ESLint appropriately.

---

## Phase-by-Phase Procedures

### Phase 0 — Read-Only Discovery

1. Start from a clean base branch (`develop` in Gitflow) and record its base SHA.
2. Create a short-lived branch (e.g., `chore/dependency-updates`).
3. Inspect without modifying files:
   ```bash
   node -v && pnpm -v && xcodebuild -version
   pnpm outdated
   pnpm audit --audit-level=moderate
   bundle outdated
   ```
4. Check official latest dist-tags (`pnpm view pnpm dist-tags`,
   `pnpm view react-native dist-tags`) and classify packages into layers.

### Phase 1a — Node.js LTS (Runtime First)

Always upgrade Node.js **before** package updates so native addons (`sharp`,
`unrs-resolver`, etc.) and tooling run on the target ABI from the start.

1. Update `.node-version`, `.nvmrc`, CI Node setup, and `engines.node` (if needed).
2. Install the target LTS locally (`mise install node@<N>` / `nvm install`).
3. **Trap to avoid:** Non-interactive shells may inherit an old Node in `PATH`.
   Always verify with `mise exec -- node -v` (or a fresh shell) before claiming
   verification under the new Node version.
4. Run `--frozen-lockfile` + JS gate and commit atomically.

### Phase 1b — `pnpm` & Supply-Chain Hardening

1. Update `packageManager`, `engines.pnpm`, and CI `pnpmVersion` / cache key.
2. Configure `pnpm-workspace.yaml` supply-chain protections (pnpm 10+/12+):
   - `minimumReleaseAge`: Leave default (`1440` min / 1 day) or set `4320` (3 days).
   - `trustPolicy: no-downgrade`: Block provenance downgrades. Use exact-version
     `trustPolicyExclude` only for verified legacy pre-provenance packages.
   - `blockExoticSubdeps: true`: Block transitive Git/tarball URLs.
   - `autoDedupe: true` and `lockfile: { includeResolutionSettings: true }`.
   - `allowBuilds`: Explicitly allow only required build scripts; set unknown or
     unneeded new scripts (e.g., prebuilt `@parcel/watcher`) to `false`.
3. Run `pnpm install`, then `pnpm install --frozen-lockfile` + JS gate, and commit.

### Phase 2 — Safe JS & Dev Packages

1. Update non-native runtime packages and dev tools within semver ranges using
   `pnpm update <pkg1> <pkg2> ...` (without `--latest`). Prioritize direct CVE
   fixes (e.g., `sharp`).
2. Run the JS gate, resolve any tightened TypeScript types, and commit.

### Phase 3 — React Native Core + Native Modules

1. **Inspect the official Upgrade Helper diff first:**
   Fetch `https://raw.githubusercontent.com/react-native-community/rn-diff-purge/diffs/diffs/<from>..<to>.diff`
   (or check `https://react-native-community.github.io/upgrade-helper/`).
2. Apply Android/iOS template changes **while preserving project customizations**
   (flavors, `ENVFILES`, `HERMES_CLI_PATH`, `SceneDelegate`, `Info.plist` keys).
3. Update together in one pass to avoid duplicate `pod install` / native builds:
   - `react-native`, all `@react-native/*` (including `@react-native/community-cli-plugin`),
     `react`, `react-test-renderer`, `@types/react*`, `@react-native-community/cli`
   - Tightly coupled pairs (`react-native-reanimated` + `react-native-worklets`)
   - Native-module libraries (`screens`, `gesture-handler`, `safe-area-context`,
     `bootsplash`, `svg`, `video`, `async-storage`, `netinfo`, etc.)
4. **Semver `0.0.x` trap:** `^0.0.x` locks the patch version in semver; `pnpm update`
   will not advance it. Upgrade `0.0.x` packages explicitly (`pnpm add pkg@^0.0.y`)
   if desired.
5. **Template alignment rule:** Hold back major upgrades of `typescript`, `@babel/*`,
   and `eslint` if the target React Native template does not adopt them yet.
6. Run `cd ios && bundle exec pod install`, then **verify `React-Core-prebuilt`**:
   ```bash
   rg "React-Core-prebuilt \(" ios/Podfile.lock
   ```
   If `Podfile.lock` still pins the old RN version (which causes `ReactCodegen`
   missing-header failures such as `React/RCTArrayBuffer.h not found`), run:
   ```bash
   rm -rf ios/Pods/React-Core-prebuilt
   cd ios && bundle exec pod update React-Core-prebuilt
   ```
7. Run the JS gate, fix removed RN APIs/props, and commit.

### Phase 4 — Major & Deprecated Packages

1. Check `pnpm audit deprecations` and migration guides before upgrading major
   packages (e.g., replacing deprecated replay packages with native plugins,
   updating renamed provider props, removing dropped config options).
2. Re-run `bundle exec pod install` whenever native/SPM dependencies change.
3. Verify with the JS gate and commit each logical group separately.

### Phase 5 — Native Build Verification (iOS + Android)

1. **iOS Simulator build (no signing/upload):**
   ```bash
   xcodebuild -workspace ios/<App>.xcworkspace \
     -scheme <DevScheme> \
     -configuration <DebugConfig> \
     -sdk iphonesimulator \
     -destination 'generic/platform=iOS Simulator' \
     build
   ```
   - Fix removed superclass `override`s (e.g., `sourceURL(for bridge:)` in RN 0.89).
   - If SwiftPM dependencies were resolved, commit
     `ios/<App>.xcworkspace/xcshareddata/swiftpm/Package.resolved`.
2. **Android Debug build (no signing/upload):**
   ```bash
   ENVFILE=.env.development android/gradlew -p android assembleDevelopmentDebug
   ```
3. Commit any native fixes separately (`fix(ios): ...` / `fix(android): ...`).

### Phase 6 & 7 — Ruby Tooling, Audit, Changeset & Merge

1. Update Ruby gems conservatively:
   `bundle update --conservative fastlane cocoapods` and verify versions.
2. **Refresh lockfile & triage remaining `pnpm audit` findings:**
   - Before adding permanent `overrides` to `pnpm-workspace.yaml`, regenerate
     `pnpm-lock.yaml` cleanly under active supply-chain policies to pull
     patched same-major transitive versions:
     ```bash
     rm -f pnpm-lock.yaml && pnpm install
     ```
     *(Prefer `rm -f pnpm-lock.yaml && pnpm install` over `pnpm clean --lockfile`
     on macOS external volumes where `node_modules/.pnpm` removal can fail with
     `Directory not empty`.)*
   - Re-check `trustPolicyExclude` and remove entries that are no longer
     needed after the lockfile refresh (verify with `pnpm install --frozen-lockfile`).
   - For remaining advisories, inspect `pnpm audit --prod --json` to separate
     mobile runtime packages from dev/build-time CLI tools. Do not force risky
     major-version `overrides`; instead identify the exact pinning upstream
     package for tracking/contribution (or document unreachable build-time
     GHSAs in `auditConfig.ignoreGhsas` if CI requires zero findings).
3. If the repo uses Changesets, add a manual `.changeset/<name>.md` and verify
   with `pnpm exec changeset status --since=develop` (do not hand-edit
   `CHANGELOG.md`).
4. Merge into `develop` via PR or user-approved local `git merge --no-ff`.
