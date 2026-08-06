<!-- sdd-generated-metadata
doc_kind: agent-entry
generated_from: agents@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# AGENTS.md — kitchenSink (Cisco Webex Android SDK Example)

> You are the agent entry point — read first. Next: router [`SPEC_INDEX.md`](ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ai-docs/ARCHITECTURE.md). Load this + `SPEC_INDEX.md` first; pull module/standing docs on demand.
> Context-efficiency: link to canonical docs — don't duplicate them; keep this file under ~200 lines.

> Cross-tool context file. Auto-loaded by AI coding agents. This is a **draft, assess-only** onboarding
> artifact: code remains the source of truth. Unresolved confirmations are marked `[NEEDS HUMAN INPUT]`.

## Repo Overview
**kitchenSink** is a sample Android application ("Kitchen Sink" demo) that showcases the Cisco Webex
Android SDK by exercising its APIs by sequence, so developers can cut, paste, and adapt the code
(`README.md`). It supports Android 7.0+ and ships four product flavors (`full`, `meeting`, `wxc`,
`message`) selecting which Webex SDK variant is linked (`app/build.gradle`).

**What it is:**
- A reference/demo Android client for the Webex SDK covering auth, calling/meetings, messaging, search, people, and webhooks.
- A single-module Gradle Android app (`settings.gradle` `include ':app'`).
**What it is NOT:**
- ❌ Not the Webex Android SDK itself — it *consumes* `com.ciscowebex:webexsdk*` as an external dependency (`app/build.gradle`).
- ❌ Not a production service or backend — it owns no server, database, or deployable infrastructure.
- ❌ Not a published library — it is an installable APK, not an artifact other apps depend on.

## Tech Stack
- Kotlin 2.1.20, Android (compileSdk 34, minSdk 28), Android Gradle Plugin 8.7.3, JDK 17 (`buildSrc/.../Versions.kt`, `app/build.gradle`).
- Koin 2.2.3 for DI, RxJava2, AndroidX (AppCompat, ConstraintLayout, RecyclerView, ViewPager2, DataBinding), Firebase (Crashlytics/Analytics/Messaging).
- Tests: JUnit 4 unit tests (`app/src/test`), AndroidX Test + Espresso instrumented tests (`app/src/androidTest`).

## Architecture
```
Android UI (Activities/Fragments)  ->  ViewModels (LiveData)  ->  WebexRepository  ->  Webex SDK  ->  Webex cloud
        (per-feature Koin modules loaded on login by LoginType)              ^ Firebase FCM push -> services
```
→ Full repo architecture & component responsibilities: **[ARCHITECTURE.md](./ai-docs/ARCHITECTURE.md)**

## Module / Package Structure
```
app/                                  # the entire demo application (single Gradle module)
  src/main/java/.../kitchensink/
    KitchenSinkApp.kt                  # Application; startKoin; loads feature modules by LoginType
    WebexModule.kt / WebexRepository.kt / WebexViewModel.kt  # SDK access + shared VM
    auth/ calling/ messaging/ search/ person/ webhooks/ extras/ firebase/ utils/  # feature areas
  src/main/AndroidManifest.xml         # activity/service graph, permissions
  src/test/ , src/androidTest/         # unit + instrumented tests
```
→ Per-module docs and the spec router: **[ai-docs/SPEC_INDEX.md](./ai-docs/SPEC_INDEX.md)**

## Critical Rules
1. **Code is the source of truth.** Never invent an SDK API, activity, service, or permission — read the real file. This is a Partial-coverage repo (assess-only onboarding); cross-check code.
2. **Ask before coding.** Present a plan / Spec Summary; wait for confirmation.
3. **Never commit secrets.** `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL` come from `local.properties`; `SCOPE` from `gradle.properties`. Keep the committed defaults empty (`app/build.gradle`).
4. **One WebexSDK flavor at a time.** Use the flavor-scoped dependency (`fullImplementation`, `meetingImplementation`, `wxcImplementation`, `messageImplementation`) — never link two SDK variants together (`app/build.gradle`).
5. **Register feature behavior through a Koin module.** New feature areas follow the module-per-feature convention and are loaded in `KitchenSinkApp.loadKoinModules` (`KitchenSinkApp.kt`).

## Essential Commands
| Role | Command |
|---|---|
| Install | `./gradlew` (Gradle wrapper resolves the toolchain) |
| Build | `./gradlew assembleFullDebug` |
| Unit test | `./gradlew testFullDebugUnitTest` |
| Lint/format | `[NEEDS HUMAN INPUT]` — no committed lint/format gate found |
→ Full command surface, toolchain, and registries: **[GETTING_STARTED.md](./ai-docs/GETTING_STARTED.md)** · test tiers & coverage gate: **[TEST_INDEX.md](./ai-docs/TEST_INDEX.md)**

## Common Gotchas
1. Empty auth constants: without `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI` in `local.properties`, login flows cannot complete — the build defaults them to empty strings (`app/build.gradle`).
2. Koin modules are loaded lazily on login and unloaded on logout (`KitchenSinkApp.loadKoinModules`/`unloadKoinModules`); resolving a ViewModel before modules load throws.
3. FedRAMP mode swaps auth configuration (`auth/LoginActivity.kt` `AppConfiguration.containsFedRampRestrictions()`); testing normal OAuth while FedRAMP restrictions are active gives misleading results.
4. Foreground/call services require the special-use and phoneCall foreground-service types on newer Android (`AndroidManifest.xml`); missing runtime permissions silently break calling.

## Pre-Commit Checklist
- [ ] Unit tests pass (`./gradlew testFullDebugUnitTest`)
- [ ] Spec/docs updated in the same change (spec-currency) — `app/ai-docs/app-spec.md`
- [ ] No hardcoded secrets; auth constants stay empty in committed config
- [ ] Only one WebexSDK flavor is linked; new behavior wired via its Koin module

---
**SDD coverage:** this repo's per-module coverage state lives in `.sdd/manifest.json` (mirror in
`ai-docs/SPEC_INDEX.md`). Use that state to decide whether the spec is authoritative or code must be cross-checked.
