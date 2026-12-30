# Changelog

All notable changes to this project are documented here. This project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Pre-1.0, the public
API may change between minor versions; every break is listed under its release.

## [0.5.2](https://github.com/micschr0/gradle-test-shard-plugin/compare/v0.5.1...v0.5.2) (2026-12-30)


### 📚 Documentation

* use Shardwise 0.5.1 in the installation guide ([#67](https://github.com/micschr0/gradle-test-shard-plugin/issues/67)) ([3b714ac](https://github.com/micschr0/gradle-test-shard-plugin/commit/3b714ac84724d8c52803acab78a2aa63c94caafb))

## [0.5.1](https://github.com/micschr0/gradle-test-shard-plugin/compare/v0.5.0...v0.5.1) (2026-12-27)


### 🐛 Bug Fixes

* **renovate:** request workflows permission for app token ([#61](https://github.com/micschr0/gradle-test-shard-plugin/issues/61)) ([387d51a](https://github.com/micschr0/gradle-test-shard-plugin/commit/387d51a34ba07b161830bed37fd0fafd340a7dc4))

## [0.5.0](https://github.com/micschr0/gradle-test-shard-plugin/compare/v0.4.5...v0.5.0) (2026-12-21)

### ⚠ BREAKING CHANGES

* **compatibility floor:** Shardwise 0.5.0 raises the Compatibility Floor to Gradle 9.9.4 and Java 25 LTS. The plugin is compiled against the Gradle 9.9.4 wrapper API and targets Java 25 bytecode; Gradle versions before 9.9.4 and Java versions before 25 are no longer supported.
* raise compatibility floor to Gradle 9.9.4 and Java 25 ([#59](https://github.com/micschr0/gradle-test-shard-plugin/issues/59))

### Migration

1. Update the Gradle wrapper to 9.9.4.
2. Run Gradle on JDK 25 (set `JAVA_HOME` or your CI Java version to 25).
3. Bump `id("de.micschro.shardwise")` to version `0.5.0`.

The plugin ID, `shardwise {}` DSL, weights format, and public API are unchanged. See [Migrating to 0.5.0](https://github.com/micschr0/gradle-test-shard-plugin/blob/main/docs/migration-0.5.md) for the full guide.

### End of life

**0.4.x is end-of-life immediately after 0.5.0.** No further fixes, security updates, or backports will ship for 0.4.x. Versions 0.4.4 and 0.4.5 remain published as a frozen fallback for builds that cannot move to Gradle 9.9.4 and Java 25.

### 📚 Documentation

* document 0.5.0 breaking change, migration, ADR and 0.4.x EOL ([1bb46e4](https://github.com/micschr0/gradle-test-shard-plugin/commit/1bb46e48548fcdbdddfd176becbb55af8f9b2d30))


### 📦 Build

* **deps:** upgrade manual tools and plugins to latest stable ([#57](https://github.com/micschr0/gradle-test-shard-plugin/issues/57)) ([70673fb](https://github.com/micschr0/gradle-test-shard-plugin/commit/70673fbee094fbaec4959300042505fb77a9c623))
* raise compatibility floor to Gradle 9.9.4 and Java 25 ([#59](https://github.com/micschr0/gradle-test-shard-plugin/issues/59)) ([ed5e7e5](https://github.com/micschr0/gradle-test-shard-plugin/commit/ed5e7e5161ae3348ccbc23b63aaa3c04b210a917))

## [0.4.5](https://github.com/micschr0/gradle-test-shard-plugin/compare/v0.4.4...v0.4.5) (2026-12-21)


### 🔧 CI

* **deps:** bump actions/attest-build-provenance to v4.2.2 ([#50](https://github.com/micschr0/gradle-test-shard-plugin/issues/50)) ([cab771d](https://github.com/micschr0/gradle-test-shard-plugin/commit/cab771d7cf66a9e35d61b7d8d42c1950c05657cc))
* **deps:** bump actions/cache to v6.1.0 ([#54](https://github.com/micschr0/gradle-test-shard-plugin/issues/54)) ([4fb36ce](https://github.com/micschr0/gradle-test-shard-plugin/commit/4fb36ce855447400f27590b4b361304140e43591))
* **deps:** bump actions/download-artifact to v8.0.2 ([#55](https://github.com/micschr0/gradle-test-shard-plugin/issues/55)) ([b0055fe](https://github.com/micschr0/gradle-test-shard-plugin/commit/b0055fe194f77969303ce25fcd04236849fb0728))
* **deps:** bump actions/upload-artifact to v7.0.2 ([#56](https://github.com/micschr0/gradle-test-shard-plugin/issues/56)) ([4ff5b46](https://github.com/micschr0/gradle-test-shard-plugin/commit/4ff5b4601e2dd86c42f680a4c47e029b1d77826f))
* **deps:** sweep non-major GitHub Actions updates ([#52](https://github.com/micschr0/gradle-test-shard-plugin/issues/52)) ([505977a](https://github.com/micschr0/gradle-test-shard-plugin/commit/505977ab3c144da3196293029c1359df10950d9e))
* **deps:** update create-github-app-token to v3.5.0 ([#51](https://github.com/micschr0/gradle-test-shard-plugin/issues/51)) ([66a1a71](https://github.com/micschr0/gradle-test-shard-plugin/commit/66a1a71b17a0a7ec72e69df56782f635d7c41cb1))
* **deps:** update github/codeql-action to v4.39.7 ([#49](https://github.com/micschr0/gradle-test-shard-plugin/issues/49)) ([0850032](https://github.com/micschr0/gradle-test-shard-plugin/commit/0850032fd1cdc9ab1284fe6876b0a759fef3b1a9))

## [0.4.4](https://github.com/micschr0/gradle-test-shard-plugin/compare/v0.4.3...v0.4.4) (2026-08-11)


### 🐛 Bug Fixes

* **deps:** update dependency dev.gradleplugins:gradle-api to v8.11.1 ([#31](https://github.com/micschr0/gradle-test-shard-plugin/issues/31)) ([ad1904d](https://github.com/micschr0/gradle-test-shard-plugin/commit/ad1904d36eb10ee23f23032115b87ad9c5e351f9))
* **deps:** update junit-framework monorepo to v6.1.3 ([#37](https://github.com/micschr0/gradle-test-shard-plugin/issues/37)) ([b8662c2](https://github.com/micschr0/gradle-test-shard-plugin/commit/b8662c200461afa1b167e2b07920280df7822f65))
* **release:** collect Sigstore bundles from their real output dir ([#34](https://github.com/micschr0/gradle-test-shard-plugin/issues/34)) ([8f75274](https://github.com/micschr0/gradle-test-shard-plugin/commit/8f7527467b1bece00a5613c2d83d7f39add2068e))
* **release:** guard on assets, not release existence ([#33](https://github.com/micschr0/gradle-test-shard-plugin/issues/33)) ([2ccfcfd](https://github.com/micschr0/gradle-test-shard-plugin/commit/2ccfcfd105fde0b95be7f2ca149de5fe09064000))
* **renovate:** grant issues:write so PRs and dashboard work ([#32](https://github.com/micschr0/gradle-test-shard-plugin/issues/32)) ([8f8643a](https://github.com/micschr0/gradle-test-shard-plugin/commit/8f8643a991f1b09f6e34d6cd4c6c89e782de94df))


### 🔧 CI

* keep README install version in sync via release-please ([#29](https://github.com/micschr0/gradle-test-shard-plugin/issues/29)) ([4cd99fe](https://github.com/micschr0/gradle-test-shard-plugin/commit/4cd99fe4b6d8def64df9fc5589913f9919bc5ada))


### 📦 Build

* **renovate:** drop top-level schedule ([#35](https://github.com/micschr0/gradle-test-shard-plugin/issues/35)) ([56ab625](https://github.com/micschr0/gradle-test-shard-plugin/commit/56ab62581db84cc2cb9c670cad080d299e719f5e))

## [0.4.3](https://github.com/micschr0/gradle-test-shard-plugin/compare/v0.4.2...v0.4.3) (2026-07-23)


### 🐛 Bug Fixes

* **deps:** update dependency net.jqwik:jqwik to v1.10.1 ([#25](https://github.com/micschr0/gradle-test-shard-plugin/issues/25)) ([54e1095](https://github.com/micschr0/gradle-test-shard-plugin/commit/54e1095c66ed422f93793f9b8774980bd7c6c4d7))
* **deps:** update dependency org.junit.jupiter:junit-jupiter to v5.14.4 ([#26](https://github.com/micschr0/gradle-test-shard-plugin/issues/26)) ([0671bf4](https://github.com/micschr0/gradle-test-shard-plugin/commit/0671bf43e32f8d1eb4dd6ecc2dba9533465fff48))
* **deps:** update dependency org.junit.jupiter:junit-jupiter to v6 ([#27](https://github.com/micschr0/gradle-test-shard-plugin/issues/27)) ([4c07de7](https://github.com/micschr0/gradle-test-shard-plugin/commit/4c07de7a756daada359d9762cbb531dfea8f28b4))


### 🔧 CI

* fix renovate app-token permission input name ([#28](https://github.com/micschr0/gradle-test-shard-plugin/issues/28)) ([76dfe79](https://github.com/micschr0/gradle-test-shard-plugin/commit/76dfe79ffa943f545a737d0f146c6bc8cc448668))
* fix renovate pipeline and correct the gradle-api pin policy ([#21](https://github.com/micschr0/gradle-test-shard-plugin/issues/21)) ([f04e821](https://github.com/micschr0/gradle-test-shard-plugin/commit/f04e821787e7f7154c28979591f1b47e8bb9daf5))


### 📦 Build

* **renovate:** enable GHA automerge, drop stale gitAuthor/configMigration ([#23](https://github.com/micschr0/gradle-test-shard-plugin/issues/23)) ([e058d43](https://github.com/micschr0/gradle-test-shard-plugin/commit/e058d4379ba2b9ab83d34dbbf3b6e082be15d63e))

## [0.4.2](https://github.com/micschr0/gradle-test-shard-plugin/compare/v0.4.1...v0.4.2) (2026-07-23)


### 🔧 CI

* automate releases with release-please ([#17](https://github.com/micschr0/gradle-test-shard-plugin/issues/17)) ([0977d33](https://github.com/micschr0/gradle-test-shard-plugin/commit/0977d33a42f65bbf99b519874add4ba817492047))
* drop the unused JVM setup from the e2e job ([#13](https://github.com/micschr0/gradle-test-shard-plugin/issues/13)) ([70afd64](https://github.com/micschr0/gradle-test-shard-plugin/commit/70afd64f4268e05adde80ef1abc486ca782e26d7))
* sign release jars and gate on bundle presence ([#15](https://github.com/micschr0/gradle-test-shard-plugin/issues/15)) ([1f0c0f7](https://github.com/micschr0/gradle-test-shard-plugin/commit/1f0c0f7131c5631a47fd8045eea83d42c74ba46c))
* stop linting markdown list-style and blank-lines ([#19](https://github.com/micschr0/gradle-test-shard-plugin/issues/19)) ([2e49684](https://github.com/micschr0/gradle-test-shard-plugin/commit/2e49684f7afae0f1009ba54af94385f3f43f5760))


### 📦 Build

* drop removed kotlin.incremental.useClasspathSnapshot property ([#16](https://github.com/micschr0/gradle-test-shard-plugin/issues/16)) ([057a706](https://github.com/micschr0/gradle-test-shard-plugin/commit/057a7064b14bcf977370344e61aa285d7be67591))

## [0.4.1] — 2026-07-22

**Breaking changes:** none.

### 📚 Documentation

- Rebuild the README: new logo and visual identity, problem-first structure,
  tightened prose across every `docs/` page
- Document the `test-weights.properties` format and its `:` → `/` key rule
- Move the shard dashboard and coverage guarantee into the reference pages
- Fix stale samples and install snippets (`shardwiseAnalyze` output, wall-time
  chart, `0.3.0` → `0.4.1`)
- Correct `how-it-works.md`: only one CI variable set without the other fails
  the build; both unset stays a no-op

### ⚙️ Miscellaneous Tasks

- Drop per-file SPDX headers; the root `LICENSE` remains authoritative

### 🔒 Security

- Publish SLSA build provenance attestations for release jars
- Reproducible jars: strip timestamps and fix entry order

### 🔧 CI

- Attach signed jars and their Sigstore bundles to each GitHub Release
- Guard releases against tag/version drift and re-publish of an existing tag
- Skip the build/test/e2e suite on documentation-only changes
- Drop the unused JDK and Gradle-cache setup from the e2e job

### 🧪 Testing

- Fail `check` on version drift between the root and the e2e consumer

## [0.4.0] — 2026-07-22

**Breaking changes:** none.

### 📚 Documentation

- Declare configuration-cache compatibility on the plugin portal metadata
- Sharpen the plugin description and tags for portal discoverability

### 🔧 CI

- Publish a GitHub Release with changelog notes after each portal publish
- Restore Scorecard push/schedule triggers now that the repository is public

## [0.3.0] — 2026-07-21

**Breaking changes:** none.

### 🚀 Features

- Add `planOnly` mode: skip tests and log the per-module plan
- Add `shardwiseAnalyze` task: distribution statistics for the weights file

### 📚 Documentation

- Configuration reference: plan-only + analyzer sections

### 🧪 Testing

- Plan-only + analyzer functional coverage

## [0.2.0] — 2026-07-19

**Breaking changes:** none.

### 🚀 Features

- Add Shardwise test-sharding plugin
- E2e test pipeline + scenario suite
- Plugin hardening (CC + lifecycle)
- Plan dashboard
- Add generateTestWeights task

### 💼 Other

- Add DevSecOps tooling
- Bump Kotlin 2.4.10 + JUnit 6.1.2
- Version catalog, kover, Renovate

### 🚜 Refactor

- Split ShardBuildService
- Ponytail cleanup + ktlint

### 📚 Documentation

- Overhaul documentation set
- SDD retrospective + audit lessons
- Add OSS files

### 🧪 Testing

- Property + mutation + env test suite

### ⚙️ Miscellaneous Tasks

- Hardened CI/CD with OSSF Scorecard
- Docs lint workflow
- Prepare public release
