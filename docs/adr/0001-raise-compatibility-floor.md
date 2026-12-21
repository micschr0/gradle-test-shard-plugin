# Raise Compatibility Floor to Gradle 9.9.4 and Java 25

- **Status:** Accepted
- **Date:** 2026-12-21
- **Issues:** [#38](https://github.com/micschr0/gradle-test-shard-plugin/issues/38), [#46](https://github.com/micschr0/gradle-test-shard-plugin/issues/46), [#47](https://github.com/micschr0/gradle-test-shard-plugin/issues/47)

## Context

Shardwise's Latest-Stable Baseline dated 2026-12-21 pins every direct build,
test, and CI dependency to its newest stable version, with documented
exceptions. The project still declared a Compatibility Floor of Gradle 8.11 and
Java 17, compiled against the external `dev.gradleplugins:gradle-api` artifact,
and built with older tooling. Gradle 9 no longer publishes a matching
`gradle-api` artifact, so the declared floor no longer matched either the Build
Toolchain or current consumer environments. Keeping the old floor would pin
the project to outdated Gradle and Java versions and leave the compile API
separate from the Gradle version the build actually uses.

## Decision

- **Compatibility Floor:** Gradle 9.9.4 and Java 25 LTS. Older Gradle or Java
  versions are no longer supported.
- **Build Toolchain and bytecode:** the Gradle wrapper is 9.9.4, and the JVM
  toolchain and bytecode target are Java 25 (class-file major version 69).
- **Compile API:** main sources compile against the wrapper's `gradleApi()` via
  `compileOnly`. The external `dev.gradleplugins:gradle-api` artifact and its
  Renovate rules are removed.
- **Kotlin and Gradle:** Kotlin 2.5.0 is validated with Gradle 9.9.4; the full
  `./gradlew check` gate is green. No fallback to Gradle ≤ 9.8.1 was needed.
- **Latest-Stable Baseline:** Kotlin 2.5.0, Detekt 2.0.0-alpha.8 (the only
  allowed prerelease exception), ktlint-gradle 15.0.1, Kover 0.9.11,
  plugin-publish 2.2.1, sigstore 2.4.0, binary-compatibility-validator 0.18.2,
  JUnit BOM 6.1.3, and jqwik 1.10.2. jqwik 1.10.2 is validated against JUnit
  6.1.3; the 1.10.1 fallback was not needed.
- **Test matrix:** functional and E2E tests cover only Gradle 9.9.4 with Java
  25.
- **Public API and behavior:** unchanged. The breaking change is the toolchain
  requirement, not the plugin API or planner behavior.

BCV 0.18.2 pins ASM 9.6, which rejects Java 25 class files. ASM 9.11.1 is
forced only on BCV's private `bcv-rt-jvm-cp*` validation classpath so `apiCheck`
works on Java 25 bytecode.

## Consequences

- **Breaking change in 0.5.0.** Consumers must upgrade to Gradle 9.9.4 and run
  Gradle on Java 25 before adopting 0.5.0. The plugin artifact is Java 25
  bytecode and cannot load on older JVMs. The plugin ID, `shardwise {}` DSL,
  weights format, and public API stay compatible.
- **Migration:** documented in
  [docs/migration-0.5.md](../migration-0.5.md).
- **End of life for 0.4.x:** 0.4.x is end-of-life immediately after 0.5.0. No
  fixes, security updates, or backports will ship for 0.4.x. Versions 0.4.4 and
  0.4.5 remain published as a frozen fallback for builds that cannot move to
  Gradle 9.9.4 and Java 25.
- **Repository maintenance:** CI, functional, and E2E definitions use only the
  new floor, so old-floor scenarios and images are removed.

## Alternatives and risks

- **Keep Gradle 8.11 and Java 17:** avoids the breaking release and keeps
  broader compatibility, but leaves the project off the Latest-Stable Baseline
  and keeps the compile API disconnected from the Gradle version under test.
- **Fallback to Gradle ≤ 9.8.1 with Kotlin 2.5.0:** planned in case Gradle
  9.9.4 and Kotlin 2.5.0 proved incompatible. Empirical validation passed, so
  the fallback was not applied.
- **Fallback to jqwik 1.10.1:** prepared in case jqwik 1.10.2 failed with JUnit
  BOM 6.1.3. The combination passed, so 1.10.2 stays.
- **Risk:** Gradle 9.9.4 and Kotlin 2.5.0 are not in each other's fully
  supported version ranges. The build is green today, but future upgrades need
  re-validation. Detekt 2.0.0-alpha.8 is a prerelease, so its behavior may
  change before a stable 2.x release.
- **Risk:** dropping old-floor test coverage means regressions on older Gradle
  or Java versions will no longer be caught. That is intentional because those
  versions are outside the Compatibility Floor.
