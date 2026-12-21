# Migrating to Shardwise 0.5.0

Shardwise 0.5.0 raises the Compatibility Floor to Gradle 9.9.4 and Java 25 LTS.
This is a breaking change: the plugin is compiled against the Gradle 9.9.4 API
and targets Java 25 bytecode, so builds on older Gradle or Java versions cannot
use 0.5.0. The plugin ID, `shardwise {}` DSL, weights format, and public API are
unchanged.

## Contents

- [Requirements](#requirements)
- [Migration steps](#migration-steps)
- [What changes for consumers](#what-changes-for-consumers)
- [0.4.x is end-of-life after 0.5.0](#04x-is-end-of-life-after-050)
- [Related](#related)

## Requirements

| Item | 0.4.x | 0.5.0 |
|------|-------|-------|
| Gradle | 8.11 or later | 9.9.4 or later |
| Java (the JVM running Gradle) | 17 or later | 25 or later |
| Plugin bytecode target | Java 17 | Java 25 |
| Compile API | external `gradle-api` 8.11 artifact | Gradle 9.9.4 wrapper API (`gradleApi()`) |

## Migration steps

1. **Install JDK 25** and run Gradle with it. Set `JAVA_HOME` to a JDK 25
   installation (or `org.gradle.java.home` in `gradle.properties`). In CI, use
   `actions/setup-java` with `java-version: "25"` or the
   `gradle:9.9.4-jdk25` container image.
2. **Update the Gradle wrapper to 9.9.4** in the root project, then verify the
   version:

   ```bash
   ./gradlew wrapper --gradle-version 9.9.4 --distribution-type bin
   ./gradlew --version
   ```

   `./gradlew --version` should report Gradle 9.9.4 and a JVM 25.
3. **Bump the plugin version** in the root `build.gradle.kts`:

   ```kotlin
   plugins {
     id("de.micschro.shardwise") version "0.5.0"
   }
   ```

4. **Verify the sharded build**:

   ```bash
   ./gradlew test --no-build-cache
   ./gradlew generateTestWeights
   CI_NODE_INDEX=1 CI_NODE_TOTAL=3 ./gradlew test
   ```

No changes to `shardwise {}`, `test-weights.properties`, task names, or CI node
variables are required.

## What changes for consumers

- **Java 25 runtime for Gradle.** 0.5.0 ships Java 25 bytecode (class-file
  major version 69). The JVM that runs Gradle must be Java 25 or later. Your
  build can still use other Java toolchains to compile or test your own
  modules.
- **Gradle 9.9.4 minimum.** The plugin is compiled against the wrapper's Gradle
  9.9.4 API and uses no newer API.
- **Same plugin behavior.** Skipping, planning, weights parsing, plan-only
  mode, the analyzer, and configuration-cache support do not change.
  `api/gradle-test-shard-plugin.api` is unchanged.

## 0.4.x is end-of-life after 0.5.0

**0.4.x is end-of-life immediately after 0.5.0.** It receives no further fixes,
security updates, or backports.

Versions **0.4.4 and 0.4.5 remain published as a frozen fallback** for builds
that cannot move to Gradle 9.9.4 and Java 25. They keep their original
Compatibility Floor (Gradle 8.11+, Java 17+), but no new changes will be
shipped on top of them.

If you stay on 0.4.x, pin a concrete version such as `0.4.5` so a future release
does not pull you onto 0.5.0 unexpectedly.

## Related

- [Compatibility Floor ADR](adr/0001-raise-compatibility-floor.md)
- [Installation guide](install.md)
- [CHANGELOG](../CHANGELOG.md)
