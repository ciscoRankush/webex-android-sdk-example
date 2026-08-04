<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: getting-started@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# Getting Started — kitchenSink (Cisco Webex Android SDK sample)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc to get a build/test loop running.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Draft — assess-only. Commands read from real build config.

## Prerequisites

### Toolchain
| Tool | Version | Where it's pinned |
|---|---|---|
| JDK | 17 | `buildSrc/src/main/java/com/ciscowebex/androidsdk/build/Dependencies.kt` (`jvmVersion`) |
| Kotlin | 2.1.20 | `buildSrc/.../Dependencies.kt` (`Versions.kotlin`) |
| Gradle | 8.9 | `gradle/wrapper/gradle-wrapper.properties` |
| Android Gradle Plugin | 8.7.3 | `build.gradle` |
| Android compileSdk / minSdk | 34 / 28 | `buildSrc/.../Dependencies.kt` |
| Android NDK | 27.2.12479018 | `buildSrc/.../Dependencies.kt` |
| Android SDK + build tools | (matching compileSdk 34) | `[NEEDS HUMAN INPUT]` — install via Android Studio / sdkmanager |

### Access
- Read access to the Cisco Webex Artifactory Maven registry (`https://devhub.cisco.com/artifactory/webexsdk/`) and outbound egress to it and Maven Central / Google (`build.gradle`).
- A Webex developer app registration providing `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI` (and optional FedRAMP variants / `WEBHOOK_URL`).
- A Firebase project `google-services.json` for push/analytics/crashlytics (`app/build.gradle` applies `google-services`).

## Clone & Install
```bash
git clone <repo-url>
cd kitchenSink
./gradlew :app:dependencies   # resolve dependencies
```

## Build / Run / Test
| Role | Command |
|---|---|
| Install | `./gradlew :app:dependencies` |
| Build (debug, full flavor) | `./gradlew :app:assembleFullDebug` |
| Package (release, full flavor) | `./gradlew :app:assembleFullRelease` |
| Run (local) | Install the APK on a device/emulator, e.g. `./gradlew :app:installFullDebug` |
| Unit test | `./gradlew :app:testFullDebugUnitTest` |
| Integration test | N/A — no integration tier defined |
| Coverage check | N/A — `enableCodeCoverage=OFF` (`gradle.properties`); no gate |
| Lint / format | `[NEEDS HUMAN INPUT]` — no committed lint/format gate found |

Flavors: `full`, `meeting`, `wxc`, `message` — substitute the flavor name (e.g. `assembleMeetingDebug`) to build against the matching SDK variant (`app/build.gradle`).

## First-Run Verification
- Launch the app; `auth/LoginActivity` is the launcher. Complete an OAuth/JWT/Access-Token login. A successful login initializes the `Webex` SDK and routes to `HomeActivity` (`auth/LoginActivity.kt`, `auth/LoginRepository.kt`).

## Configuration & Secrets
- Required in `local.properties` (never committed): `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`, and FedRAMP variants `FEDRAMP_CLIENT_ID`, `FEDRAMP_CLIENT_SECRET`, `FEDRAMP_REDIRECT_URI` (`app/build.gradle`).
- Required in `gradle.properties`: `SCOPE` (Webex OAuth scopes). Obtain credential values from your Webex developer app — never hardcode (see `SECURITY.md`).
- `google-services.json` at the app module root for Firebase.

### Artifact Registries
| Registry | Host | Settings file | Auth env-var names (values NOT stored) |
|---|---|---|---|
| webex-artifactory | devhub.cisco.com | `build.gradle` (`maven { url ... }`) | `ARTIFACTORY_USER`, `ARTIFACTORY_TOKEN` (`[NEEDS HUMAN INPUT]` — confirm exact variable names) |
| maven-central / google | repo.maven.apache.org / dl.google.com | `build.gradle` | public, no auth |

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Conventions: `RULES.md` (+ `patterns/`, `rules/` — not yet populated in this assess-only pass).
