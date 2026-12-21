# Installing Shardwise and sharding tests in CI

Install the Shardwise Gradle plugin and configure your CI pipeline to run test modules across parallel nodes, each module on exactly one node, with no silent gaps.

- [Prerequisites](#prerequisites)
- [Step 1 — Apply the plugin](#step-1--apply-the-plugin)
- [Step 2 — Configure sharded tasks](#step-2--configure-sharded-tasks)
- [Step 3 — Wire your CI provider](#step-3--wire-your-ci-provider)
- [Step 4 — Verify the shard assignment](#step-4--verify-the-shard-assignment)
- [Disabling and uninstalling](#disabling-and-uninstalling)
- [Upgrading](#upgrading)

## Prerequisites

- Gradle 9.9.4 or later
- Java 25 or later on the JVM that runs Gradle
- The `shardwise` plugin declaration must live in the **root project** only (never in a module's `build.gradle.kts`)

Shardwise 0.5.0 raised the Compatibility Floor to Gradle 9.9.4 and Java 25.
For the upgrade steps, see [Migrating to 0.5.0](migration-0.5.md).

## Step 1 — Apply the plugin

Add the plugin to the root project's `build.gradle.kts`:

*Pre-1.0: breaking changes may occur without a major version bump. See [CHANGELOG](../CHANGELOG.md) for details and [Migrating to 0.5.0](migration-0.5.md) for the 0.5.0 breaking change.*

```kotlin
// build.gradle.kts (root project only)
plugins {
    id("de.micschro.shardwise") version "0.4.5"
}
```

## Step 2 — Configure sharded tasks

The `shardwise {}` extension controls which `Test` tasks to shard and which weights file to use. Add this to the root project:

```kotlin
import de.micschro.shardwise.PlanDetail

shardwise {
    // Which Test tasks to shard (default: setOf("test"))
    taskNames.set(setOf("test", "integrationTest"))
    // Optional: committed per-module timings, modulePath=millis per line
    weightsFile.set(layout.projectDirectory.file("test-weights.properties"))
    // Optional: weight for modules absent from the file (default 10)
    defaultWeight.set(10)
    // Optional: how much plan detail to log (default FULL)
    planDetail.set(PlanDetail.SUMMARY)
}
```

The plugin reads `CI_NODE_INDEX` and `CI_NODE_TOTAL` (1-based) from the environment. With both unset (local runs), nothing is skipped. When either is set, both must be valid: a non-numeric value or an out-of-range index fails the build immediately. Test tasks outside `taskNames` are never skipped, and the root project's own test tasks shard like any module (weights key: `.`).

## Step 3 — Wire your CI provider

Every provider maps its own parallelism variables to `CI_NODE_INDEX` and `CI_NODE_TOTAL`. GitLab CI sets both automatically; other providers need an explicit mapping.

Find your provider below, then jump to its section for a copy-paste config
block. The plugin always wants a **1-based** index; where the native index is
0-based, add 1.

| Provider | Native index → `CI_NODE_INDEX` | Native total → `CI_NODE_TOTAL` |
|----------|-------------------------------|-------------------------------|
| [GitLab CI](#gitlab-ci) | `CI_NODE_INDEX` (1-based, automatic) | `CI_NODE_TOTAL` (automatic) |
| [GitHub Actions](#github-actions) | `matrix.shard` (you define) | you define |
| [CircleCI](#circleci) | `CIRCLE_NODE_INDEX` + 1 | `parallelism:` (set as env) |
| [Buildkite](#buildkite) | `BUILDKITE_PARALLEL_JOB` + 1 | `BUILDKITE_PARALLEL_JOB_COUNT` |
| [Bitbucket](#bitbucket-pipelines) | `BITBUCKET_PARALLEL_STEP` + 1 | `BITBUCKET_PARALLEL_STEP_COUNT` |
| [Azure DevOps](#other-providers) | `System.JobPositionInPhase` (1-based) | `System.TotalJobsInPhase` |
| [Jenkins](#other-providers) | build parameter (you define) | you define |
| [Travis CI](#other-providers) | build-matrix var (you define) | you define |

### GitLab CI

GitLab sets both variables automatically with `parallel:`:

```yaml
# .gitlab-ci.yml
test-backend:
  stage: test
  parallel: 3
  script:
    - ./gradlew test
  artifacts:
    when: always
    reports:
      junit:
        - "**/build/test-results/test/TEST-*.xml"
```

### GitHub Actions

Map the matrix index and total manually:

```yaml
# .github/workflows/test.yml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix: { shard: [1, 2, 3] }
    env:
      CI_NODE_INDEX: ${{ matrix.shard }}
      CI_NODE_TOTAL: 3
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: "25" }
      - run: ./gradlew test
```

### CircleCI

CircleCI uses `parallelism:` for total nodes and `CIRCLE_NODE_INDEX` (0-based) for the index. Add 1 to convert:

```yaml
# .circleci/config.yml
version: 2.1
jobs:
  test:
    parallelism: 3
    environment:
      CI_NODE_TOTAL: "3"
    steps:
      - run: CI_NODE_INDEX=$((CIRCLE_NODE_INDEX + 1)) ./gradlew test
```

### Buildkite

Buildkite uses `parallelism:` for total nodes and `BUILDKITE_PARALLEL_JOB` (0-based) for the index. Add 1 to convert. Escape every `$` as `$$` — Buildkite interpolates single `$` at pipeline-upload time, so runtime expansion needs the doubled form:

```yaml
# .buildkite/pipeline.yml
steps:
  - label: ":test: Test shard"
    parallelism: 3
    command: >-
      CI_NODE_INDEX=$$((BUILDKITE_PARALLEL_JOB + 1))
      CI_NODE_TOTAL=$$BUILDKITE_PARALLEL_JOB_COUNT
      ./gradlew test
```

### Bitbucket Pipelines

Bitbucket uses `BITBUCKET_PARALLEL_STEP` (0-based) and `BITBUCKET_PARALLEL_STEP_COUNT`:

```yaml
# bitbucket-pipelines.yml
image: gradle:9.9.4-jdk25
pipelines:
  default:
    - parallel:
        steps:
          - step:
              name: "Test shard"
              script:
                - export CI_NODE_TOTAL=$BITBUCKET_PARALLEL_STEP_COUNT
                - export CI_NODE_INDEX=$((BITBUCKET_PARALLEL_STEP + 1))
                - ./gradlew test
```

### Other providers

These CI services do not set `CI_NODE_INDEX` or `CI_NODE_TOTAL` automatically. Map their native variables:

**Azure DevOps.** Use `System.JobPositionInPhase` (1-based) and `System.TotalJobsInPhase`:

```yaml
# azure-pipelines.yml
jobs:
  - job: test
    strategy:
      parallel: 3
    steps:
      - bash: CI_NODE_INDEX=$(System.JobPositionInPhase) CI_NODE_TOTAL=$(System.TotalJobsInPhase) ./gradlew test
```

**Jenkins.** Set variables from a parameterized build:

```groovy
// Jenkinsfile
pipeline {
    agent any
    parameters {
        choice(name: 'SHARD', choices: ['1', '2', '3'])
    }
    environment {
        CI_NODE_INDEX = "${params.SHARD}"
        CI_NODE_TOTAL = '3'
    }
    stages {
        stage('Test') {
            steps { sh './gradlew test' }
        }
    }
}
```

**Travis CI.** Use a build matrix:

```yaml
# .travis.yml
env:
  jobs:
    - SHARD=1
    - SHARD=2
    - SHARD=3
script: CI_NODE_INDEX=$SHARD CI_NODE_TOTAL=3 ./gradlew test
```

**Generic pattern.** For any CI that sets an index via environment variable:

```bash
CI_NODE_INDEX=$YOUR_CI_INDEX CI_NODE_TOTAL=$YOUR_CI_TOTAL ./gradlew test
```

## Step 4 — Verify the shard assignment

Run tests on a CI shard or simulate one locally:

```bash
# Simulate shard 2 of 3
CI_NODE_INDEX=2 CI_NODE_TOTAL=3 ./gradlew test --info
```

Look for the `onlyIf` skip line. The plugin attaches `onlyIf("Shardwise node ${n}/${t}")` to each sharded task, so a task on the wrong shard prints the reason `Shardwise node N/M` (the actual node and total). A task on the right shard runs and prints no suffix on success (`> Task :foo:test`); the standard outcomes are `SKIPPED`, `UP-TO-DATE`, `FROM-CACHE`, `NO-SOURCE`, and `FAILED`.

To assert in a script, capture task names per shard and verify the three lists cover the full module set:

```bash
# One task name per line, per shard
for i in 1 2 3; do
  echo "=== Shard $i ==="
  CI_NODE_INDEX=$i CI_NODE_TOTAL=3 ./gradlew test --info 2>&1 | \
    grep -E '^(> Task|Skipping task)' | \
    grep -oE ":['a-zA-Z0-9:_-]+:test" | sort -u
done

# The union of all three lists equals the full module set: every module
# appears in exactly one shard. A name in zero shards means the weights
# file excluded it (regenerate); a name in two shards is a determinism bug.
```

Every shard must skip some modules and run others. No module should be skipped on every shard or run on multiple shards.

## Disabling and uninstalling

- **Disable temporarily.** Leave `CI_NODE_INDEX` and `CI_NODE_TOTAL` unset, or set `CI_NODE_TOTAL=1`. Without the sharding variables the plugin is a no-op and every test task runs, which is also why local builds never shard.
- **Uninstall.** Remove the `id("de.micschro.shardwise")` line from the root `plugins {}` block and delete the `shardwise {}` extension block. No other build files reference the plugin; module builds stay untouched.

## Upgrading

Shardwise is pre-1.0 and does not promise SemVer compatibility. Before bumping the version, read the [CHANGELOG](../CHANGELOG.md), the authoritative record of breaking changes.

Upgrading from 0.4.x to 0.5.0 is a breaking change: 0.5.0 requires Gradle 9.9.4 and Java 25. Follow [Migrating to 0.5.0](migration-0.5.md). 0.4.x is end-of-life immediately after 0.5.0; 0.4.4 and 0.4.5 remain published as a frozen fallback without further fixes.
