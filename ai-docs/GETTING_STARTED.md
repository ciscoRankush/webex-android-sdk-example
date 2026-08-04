<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: getting-started@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->
# Getting Started — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc to get a build/test loop running.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

## Prerequisites

### Toolchain
| Tool | Version | Where it's pinned |
|---|---|---|
| JDK | 17 | `buildSrc/src/main/java/com/ciscowebex/androidsdk/build/Dependencies.kt` (`jvmVersion`) |
| Gradle | 8.9 | `gradle/wrapper/gradle-wrapper.properties` |
| Android Gradle Plugin | 8.7.3 | `build.gradle` |
| Kotlin | 2.1.20 | `buildSrc/.../Dependencies.kt` |
| Android SDK (compile/target) | 34 (minSdk 28) | `buildSrc/.../Dependencies.kt` |
| Android NDK | 27.2.12479018 | `buildSrc/.../Dependencies.kt` |

### Access
- Read access to the Cisco Webex SDK Maven registry at `https://devhub.cisco.com/artifactory/webexsdk/`
  (or a local `aars/` copy of `WebexSDK.aar`), plus outbound egress to that host and Google/Maven Central
  (`build.gradle`). A `google-services.json` for Firebase is required to build.

## Clone & Install
```bash
git clone <this-repo-url> && cd kitchenSink
# Dependencies resolve on first Gradle invocation; no separate install step.
./gradlew help
```

## Build / Run / Test
| Role | Command |
|---|---|
| Build (full flavor, debug) | `./gradlew assembleFullDebug` |
| Package (release APK splits) | `./gradlew assembleFullRelease` |
| Run (local) | Install `app-full-debug` on a device/emulator from Android Studio, or `./gradlew installFullDebug` |
| Unit test | `./gradlew testFullDebugUnitTest` |
| Integration (instrumented) test | `./gradlew connectedFullDebugAndroidTest` |
| Lint / format | `./gradlew lintFullDebug` |
| Clean | `./gradlew clean` |

> Flavors: `full`, `meeting`, `wxc`, `message` (dimension `sdktype`). Swap `Full` in the task name for
> the flavor you need (`app/build.gradle`).

## First-Run Verification
- `./gradlew assembleFullDebug` produces an APK under `app/build/outputs/apk/full/debug/`. Launch it; the
  app opens `LoginActivity` with OAuth/JWT/Access-Token buttons (`auth/LoginActivity.kt`).

## Configuration & Secrets
- Add to `local.properties` (never commit): `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`,
  `FEDRAMP_CLIENT_ID`, `FEDRAMP_CLIENT_SECRET`, `FEDRAMP_REDIRECT_URI`, `WEBHOOK_URL`.
- Set `SCOPE` in `gradle.properties`.
- Place `google-services.json` in `app/`. Obtain all values from your Webex/Firebase developer accounts —
  never hardcode (see `SECURITY.md`). Evidence: `app/build.gradle`, `README.md`.

### Artifact Registries
| Registry | Host | Settings file | Auth env-var names (values NOT stored) |
|---|---|---|---|
| `cisco-devhub` | `devhub.cisco.com` | `build.gradle` (`allprojects.repositories`) | none required for read (public artifactory path) |

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Conventions & constraints: `RULES.md`.
