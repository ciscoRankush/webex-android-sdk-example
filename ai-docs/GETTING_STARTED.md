<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: getting-started@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# Getting Started — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc to get a build/test loop running.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

## Prerequisites

### Toolchain
| Tool | Version | Where it's pinned |
|---|---|---|
| JDK | 17 | `buildSrc/src/main/java/com/ciscowebex/androidsdk/build/Versions.kt` (`jvmVersion`) |
| Kotlin | 2.1.20 | `buildSrc/.../Versions.kt` |
| Android Gradle Plugin | 8.7.3 | `build.gradle` |
| Gradle | 8.9 | `gradle/wrapper/gradle-wrapper.properties` |
| Android compileSdk / minSdk | 34 / 28 | `buildSrc/.../Versions.kt` |
| Android NDK | 27.2.12479018 | `buildSrc/.../Versions.kt` |

### Access
- Read access to the Cisco Webex SDK Maven registry (`devhub.cisco.com/artifactory/webexsdk`) plus
  Google Maven and Maven Central; outbound egress to those hosts (`build.gradle`).
- A Firebase project (`google-services.json`) for FCM/Crashlytics features.

## Clone & Install
```bash
git clone <repo-url> && cd kitchenSink
./gradlew dependencies   # resolves the toolchain/deps; no separate install step
```

## Build / Run / Test
| Role | Command |
|---|---|
| Install | `./gradlew dependencies` |
| Build (full, with tests) | `./gradlew build` |
| Package (build without tests) | `./gradlew assembleFullDebug` |
| Run (local) | Install a built APK on a device/emulator (Android app; launch `LoginActivity`) |
| Unit test | `./gradlew test` |
| E2E / instrumented | `./gradlew connectedAndroidTest` |
| Lint / format | `./gradlew lint` |

Note: choose the SDK flavor via the assemble task (`assembleFullDebug`, `assembleMeetingDebug`,
`assembleWxcDebug`, `assembleMessageDebug`) — exactly one Webex SDK flavor is active per build
(`app/build.gradle` `productFlavors`).

## First-Run Verification
- `./gradlew assembleFullDebug` produces a debug APK under `app/build/outputs/apk/full/debug/`, and the
  app launches to the login screen (`auth/LoginActivity`, the `LAUNCHER` activity in `AndroidManifest.xml`).

## Configuration & Secrets
- Required config in `local.properties`: `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`
  (and `FEDRAMP_CLIENT_ID`/`FEDRAMP_CLIENT_SECRET`/`FEDRAMP_REDIRECT_URI` for FedRAMP). `SCOPE` lives in
  `gradle.properties`. Obtain values from your Webex developer app — never hardcode or commit them (see
  `SECURITY.md`). `google-services.json` is required for Firebase features.

### Artifact Registries
| Registry | Host | Settings file | Auth env-var names (values NOT stored) |
|---|---|---|---|
| cisco-webexsdk | devhub.cisco.com/artifactory/webexsdk | `build.gradle` | none in-repo (public artifact URL) |
| google-maven | maven.google.com | `build.gradle` | none |
| maven-central | repo.maven.apache.org | `build.gradle` | none |

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Conventions: `RULES.md`.
