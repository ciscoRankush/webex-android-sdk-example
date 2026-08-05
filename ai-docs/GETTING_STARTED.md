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
| JDK | 17 | `buildSrc/.../build/Dependencies.kt` (`Versions.jvmVersion`) |
| Kotlin | 2.1.20 | `buildSrc/.../build/Dependencies.kt` (`Versions.kotlin`) |
| Android Gradle Plugin | 8.7.3 | `build.gradle` |
| Android compile/target SDK | 34 (minSdk 28) | `buildSrc/.../build/Dependencies.kt` |
| Android NDK | 27.2.12479018 | `buildSrc/.../build/Dependencies.kt` (`Versions.ndkVersion`) |
| Android SDK + Gradle wrapper | as bundled | `gradlew` / `gradle/wrapper` |

### Access
- Read access to the Cisco Webex SDK Maven registry (`https://devhub.cisco.com/artifactory/webexsdk/`)
  plus Google Maven and Maven Central; outbound egress to those hosts.
- A Firebase project `google-services.json` for push (FCM) features.

## Clone & Install
```bash
git clone <this-repo-url>
cd kitchenSink
# Gradle resolves dependencies on first build; no separate install step.
```

## Build / Run / Test
| Role | Command |
|---|---|
| Build (debug APK) | `./gradlew assembleFullDebug` |
| Build (full, all flavors/types) | `./gradlew build` |
| Package (no tests) | `./gradlew assembleFullRelease` |
| Run (local) | Install the built APK on a device/emulator (Android 7.0+); launch `LoginActivity` |
| Unit test | `./gradlew testFullDebugUnitTest` |
| Instrumented (E2E) test | `./gradlew connectedFullDebugAndroidTest` |
| Clean | `./gradlew clean` |

> Flavor note: substitute the flavor (`Full`/`Meeting`/`Wxc`/`Message`) to match the SDK artifact you want,
> e.g. `assembleMeetingDebug`. Only one WebexSDK flavor is valid per build (`app/build.gradle`).

## First-Run Verification
- After `assembleFullDebug` succeeds, install and launch the app; `LoginActivity` should show OAuth/JWT/
  Access-Token buttons. A successful login opens `HomeActivity` with feature tiles (call, messaging, UC
  login, webhooks, setup, extras).

<!-- Include if: the repo needs local config / env vars / secrets to run -->
## Configuration & Secrets
- Required in `local.properties` (never commit): `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`,
  `WEBHOOK_URL`, and `FEDRAMP_CLIENT_ID`/`FEDRAMP_CLIENT_SECRET`/`FEDRAMP_REDIRECT_URI` for FedRAMP.
- Required in `gradle.properties`: `SCOPE` (OAuth scopes).
- `google-services.json` (Firebase) at the module root for push. See `SECURITY.md`.

### Artifact Registries
| Registry | Host | Settings file | Auth env-var names (values NOT stored) |
|---|---|---|---|
| webexsdk-artifactory | devhub.cisco.com/artifactory/webexsdk | `build.gradle` | none pinned in repo — `[NEEDS HUMAN INPUT]` if auth is required |
| google-maven | maven.google.com | `build.gradle` | none |
| maven-central | repo.maven.apache.org | `build.gradle` | none |

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Module detail: `app/ai-docs/app-spec.md` · Test surface: `TEST_INDEX.md`
