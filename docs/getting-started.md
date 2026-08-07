---
type: Getting Started
title: Getting started
description: Local setup, build, run, and test routing for the Kitchen Sink Webex Android SDK sample app.
tags: [onboarding]
---
<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: getting-started@0.3.0
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# Getting started

Onboarding for **kitchenSink**, the Cisco Webex Android SDK Kitchen Sink sample.
The app targets Android 7.0+ devices (the build uses `minSdk` 28; see
`buildSrc/.../build/Versions.kt`).

## Prerequisites

| Tool or access               | Version or requirement                                  |
| ---------------------------- | ------------------------------------------------------- |
| JDK                          | 17 (`Versions.jvmVersion`)                              |
| Android SDK / build tools    | compileSdk 34, NDK 27.2.12479018                        |
| Gradle                       | Uses the bundled Gradle wrapper (`./gradlew`)           |
| Webex SDK registry access    | Network egress to `devhub.cisco.com/artifactory/webexsdk` |
| Webex OAuth credentials      | `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL` |

## Install

```bash
git clone <this-repository-url>
cd kitchenSink
# Dependencies resolve on the first Gradle invocation from the repositories in build.gradle.
```

## Build

```bash
./gradlew assembleFullDebug
```

## Run

Install the built APK on a connected device/emulator (API 28+), or run from
Android Studio selecting the `fullDebug` variant. The launcher activity is
`.auth.LoginActivity` (see `app/src/main/AndroidManifest.xml`).

## Tests

```bash
./gradlew testFullDebugUnitTest
```

Repository-level test router (only tiers that exist are listed):

| Tier         | Command                                    | Test location        | Framework              | External dependencies             |
| ------------ | ------------------------------------------ | -------------------- | ---------------------- | --------------------------------- |
| Unit         | `./gradlew testFullDebugUnitTest`          | `app/src/test`       | JUnit 4                | None                              |
| Integration  | N/A                                        | —                    | —                      | No dedicated integration tier found |
| System / E2E | `./gradlew connectedFullDebugAndroidTest`  | `app/src/androidTest`| AndroidJUnit4 / Espresso | Android device or emulator (API 28+) |

- Coverage or quality gate: `[NEEDS HUMAN INPUT]` — `enableCodeCoverage=OFF` in `gradle.properties`; no enforced repo-specific gate found.
- Enforcement source: none found in committed build config.
- Test environment or QA dependencies: instrumented tests require a device/emulator.

## Configuration and secrets

- Required configuration: create `local.properties` with `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL` (and optional FedRAMP equivalents). Set `SCOPE` in `gradle.properties`.
- Secret source: `local.properties` (git-ignored); never commit credentials.
- Package or artifact access: Webex SDK resolves from the `devhub.cisco.com` Maven registry or a local AAR in `libs/`/`aars/`.
- Firebase: `google-services` plugin is applied; a valid `google-services.json` is required for FCM/Crashlytics.
- Never commit credentials or copy production secrets into a local config.

## First-run verification

1. Run `./gradlew assembleFullDebug`.
2. Install and launch the app; the `LoginActivity` screen should offer OAuth, JWT, and Access Token sign-in.
3. Run `./gradlew testFullDebugUnitTest`.

Expected result: a successful debug build and passing unit tests.

## Next steps

- [Repository architecture](architecture.md)
- [App module spec](../app/docs/index.md)
- [Specification index](specs/)
- [Documentation index](index.md)
