<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: getting-started@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Getting Started — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc to get a build/test loop running.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

## Prerequisites

### Toolchain
| Tool | Version | Where it's pinned |
|---|---|---|
| Gradle | 8.9 | `gradle/wrapper/gradle-wrapper.properties` (use `./gradlew`) |
| Android Gradle Plugin | 8.7.3 | `build.gradle` (buildscript classpath) |
| JDK | 17 | `Versions.jvmVersion = JavaVersion.VERSION_17` / `jvmTarget = "17"` in `buildSrc/.../Dependencies.kt` |
| Android SDK | compileSdk/minSdk from `buildSrc` `Versions` | `app/build.gradle` |

### Access
- Read access to the Webex artifact registry `devhub.cisco.com/artifactory/webexsdk/` (SDK resolution).
- Outbound egress to Google Maven and Maven Central.
- A valid Firebase `google-services.json` for the app module (FCM/Analytics/Crashlytics).

## Clone & Install
Clone this repository from your organization's Git host, then `cd` into the repository root
(the project directory containing `settings.gradle` and `gradlew`). From that directory:
```bash
./gradlew help   # wrapper self-provisions Gradle 8.9
```

## Build / Run / Test
| Role | Command |
|---|---|
| Install | `./gradlew` (wrapper) |
| Build (full, with tests) | `./gradlew build` |
| Package (build without tests) | `./gradlew assembleFullDebug` |
| Run (local) | install a variant APK on a device/emulator (e.g. `./gradlew installFullDebug`) |
| Unit test | `./gradlew testFullDebugUnitTest` |
| Integration test | none — the manifest defines only unit (`testFullDebugUnitTest`) and instrumented/E2E (`connectedFullDebugAndroidTest`) tiers; no separate integration-test tier exists |
| Coverage check | none — `enableCodeCoverage=OFF` (`gradle.properties`) |
| Lint / format | none — no lint/format task (ktlint/spotless/detekt) is configured in `build.gradle`/`app/build.gradle` |

> Replace the `Full` flavor with `Meeting`, `Wxc`, or `Message` to build the other SDK-flavor variants
> (`app/build.gradle` `productFlavors`). Build one flavor at a time.

## First-Run Verification
- `./gradlew testFullDebugUnitTest` runs the sample unit test green, and `./gradlew assembleFullDebug` produces per-ABI APKs — confirming toolchain, SDK resolution, and Firebase config are in place.

## Configuration & Secrets
- Required in `local.properties` (never committed): `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `FEDRAMP_CLIENT_ID`, `FEDRAMP_CLIENT_SECRET`, `FEDRAMP_REDIRECT_URI`, `WEBHOOK_URL`.
- Required in `gradle.properties`: `SCOPE` (OAuth scopes).
- Firebase: place `google-services.json` in `app/`. Obtain secrets from your team's secret store — never hardcode (see `SECURITY.md`).

### Artifact Registries
| Registry | Host | Settings file | Auth env-var names (values NOT stored) |
|---|---|---|---|
| webex-artifactory | devhub.cisco.com | `build.gradle` | none required (public read for the SDK repo) |
| google-maven | dl.google.com | `build.gradle` | none |
| maven-central | repo.maven.apache.org | `build.gradle` | none |

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Conventions: `patterns/` + `rules/` (and `RULES.md`).
