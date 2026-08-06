<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: getting-started@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Getting Started — kitchenSink (Cisco Webex Android SDK Example)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc to get a build/test loop running.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

## Prerequisites

### Toolchain
| Tool | Version | Where it's pinned |
|---|---|---|
| JDK | 17 | `buildSrc/src/main/java/com/ciscowebex/androidsdk/build/Versions.kt` (`jvmVersion = VERSION_17`) |
| Kotlin | 2.1.20 | `buildSrc/.../Versions.kt` (`kotlin`) |
| Android Gradle Plugin | 8.7.3 | `build.gradle` (`com.android.tools.build:gradle:8.7.3`) |
| Android compileSdk | 34 (minSdk 28) | `buildSrc/.../Versions.kt` |
| Android NDK | 27.2.12479018 | `buildSrc/.../Versions.kt` |
| Android SDK / CMake | 3.24.0+ | `buildSrc/.../Versions.kt` (`cmake`) |

### Access
- Read access to the Cisco devhub Maven registry `https://devhub.cisco.com/artifactory/webexsdk/` for the
  `com.ciscowebex:webexsdk*` artifacts (`build.gradle`); outbound egress to that host is required.
- Google Maven + Maven Central for AndroidX/Firebase/Kotlin (`build.gradle`).

## Clone & Install
```bash
git clone <repo-url> && cd kitchenSink
# Gradle wrapper downloads the configured Gradle/toolchain on first run
./gradlew help
```

## Build / Run / Test
| Role | Command |
|---|---|
| Install | `./gradlew` (wrapper resolves toolchain) |
| Build (full, with tests) | `./gradlew buildFullDebug` |
| Package (build without tests) | `./gradlew assembleFullDebug` |
| Run (local) | Install a built APK on a device/emulator (Android 7.0+), e.g. `./gradlew installFullDebug` |
| Unit test | `./gradlew testFullDebugUnitTest` |
| Integration test | N/A — no separate integration tier defined |
| Coverage check | `[NEEDS HUMAN INPUT]` — `enableCodeCoverage=OFF` in `gradle.properties`; no enforced gate found |
| Lint / format | `[NEEDS HUMAN INPUT]` — no committed lint/format config discovered |

> Product flavors: replace `Full` with `Meeting`, `Wxc`, or `Message` to build against a different Webex
> SDK variant (`app/build.gradle` `productFlavors`).

## First-Run Verification
- After `./gradlew assembleFullDebug`, confirm an APK is produced under `app/build/outputs/apk/full/debug/`.
- Launch the app; the `LoginActivity` (MAIN/LAUNCHER) should appear with JWT/OAuth/AccessToken options
  (`auth/LoginActivity.kt`). Successful login requires configured credentials (below).

## Configuration & Secrets
- Set in `local.properties` (never committed): `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`,
  `FEDRAMP_CLIENT_ID`, `FEDRAMP_CLIENT_SECRET`, `FEDRAMP_REDIRECT_URI`, `WEBHOOK_URL`
  (read in `app/build.gradle`, default empty).
- Set `SCOPE` in `gradle.properties` (default provided). Obtain credentials from your Webex developer
  account — never hardcode in source (see `SECURITY.md`).

### Artifact Registries
| Registry | Host | Settings file | Auth env-var names (values NOT stored) |
|---|---|---|---|
| cisco-devhub-webexsdk | devhub.cisco.com | `build.gradle` | none required (public read of the webexsdk repo per `README.md`) |

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Conventions: `patterns/` + `rules/` (and `RULES.md`).
