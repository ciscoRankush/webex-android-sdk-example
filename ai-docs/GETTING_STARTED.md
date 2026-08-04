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
| JDK / JVM | 17 | `buildSrc/src/main/java/com/ciscowebex/androidsdk/build/Versions.kt` |
| Kotlin | 2.1.20 | `buildSrc/.../Versions.kt` |
| Android Gradle Plugin | 8.7.3 | `build.gradle` |
| Android SDK (compileSdk/targetSdk) | 34 (minSdk 28) | `buildSrc/.../Versions.kt` |
| Android NDK | 27.2.12479018 | `buildSrc/.../Versions.kt` |
| CMake | 3.24.0+ | `buildSrc/.../Versions.kt` |

### Access
- Read access to the Cisco Webex SDK Artifactory registry (`devhub.cisco.com/artifactory/webexsdk`) plus outbound egress to Google Maven and Maven Central (`build.gradle`).
- Webex developer credentials (Client ID/Secret, redirect URI) to actually log in and exercise the SDK (`README.md`).
- Firebase `google-services.json` for push/analytics/crash features (`app/build.gradle` applies `com.google.gms.google-services`).

## Clone & Install
```bash
git clone <this-repo-url>
cd kitchenSink
# Gradle resolves dependencies on first build; no separate install step.
./gradlew assembleFullDebug
```

## Build / Run / Test
| Role | Command |
|---|---|
| Install | (Gradle resolves on build) |
| Build (full, with tests) | `./gradlew buildFullDebug` |
| Package (build without tests) | `./gradlew assembleFullDebug` |
| Run (local) | Install the APK on a device/emulator: `./gradlew installFullDebug` |
| Unit test | `./gradlew testFullDebugUnitTest` |
| E2E / instrumented test | `./gradlew connectedFullDebugAndroidTest` |
| Lint / format | `./gradlew lintFullDebug` |
| Clean | `./gradlew clean` |

Flavor note: substitute `Meeting`, `Wxc`, or `Message` for `Full` to build the other SDK flavors (`app/build.gradle` `productFlavors`).

## First-Run Verification
- `./gradlew assembleFullDebug` completes and produces per-ABI + universal debug APKs under `app/build/outputs/apk/full/debug/` (`app/build.gradle` `splits.abi`). Launch on a device and confirm the `LoginActivity` (LAUNCHER) screen appears (`app/src/main/AndroidManifest.xml`).

## Configuration & Secrets
- Update `SCOPE` in `gradle.properties` and set `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL` (and the `FEDRAMP_*` equivalents) in `local.properties` (`README.md`, `app/build.gradle`). These are read into `BuildConfig` and default to empty strings — never hardcode real secrets in source (see `SECURITY.md`).

### Artifact Registries
| Registry | Host | Settings file | Auth env-var names (values NOT stored) |
|---|---|---|---|
| webexsdk-artifactory | `devhub.cisco.com/artifactory/webexsdk` | `build.gradle` | none in committed config (public/anonymous or environment-provided) |
| google-maven | `maven.google.com` | `build.gradle` | none |
| maven-central | `repo.maven.apache.org` | `build.gradle` | none |

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Conventions: `RULES.md`.
