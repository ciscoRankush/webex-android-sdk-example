<!-- sdd-generated-metadata
doc_kind: agent-entry
generated_from: agents@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->

# AGENTS.md — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> You are the agent entry point — read first. Next: router [`SPEC_INDEX.md`](ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ai-docs/ARCHITECTURE.md). Load this + `SPEC_INDEX.md` first; pull module/standing docs on demand.
> Context-efficiency: link to canonical docs — don't duplicate them; keep this file under ~200 lines.

> Cross-tool context file. Auto-loaded by AI coding agents. A module's high-level design lives in the manifest-routed module spec, source-local as `<module-path>/ai-docs/<module-name>-spec.md`.
> **Assess-only onboarding:** this doc set was generated in assess-only mode. Generated content is draft/non-authoritative and code remains the source of truth. Items resolved by an automated run (no human present) are marked as non-human-verified assumptions and, where a human decision is still required, `[NEEDS HUMAN INPUT]`.

## Repo Overview
**kitchenSink** is an Android sample application (the "Kitchen Sink" demo) that showcases the Cisco Webex Android SDK (`com.ciscowebex:webexsdk`) capabilities — authentication, calling, messaging, people, search, webhooks, and push — as copy-paste reference code for developers. Evidence: `README.md`, `app/build.gradle`, `settings.gradle`.

**What it is:**
- A demonstration/sample app that calls Webex SDK APIs "by sequence" so developers can copy usage patterns (`README.md`).
- A single-module Android/Gradle app (`:app`) with four SDK build flavors: `full`, `meeting`, `wxc`, `message` (`app/build.gradle`).

**What it is NOT:**
- ❌ The Webex Android SDK itself — the SDK is an external dependency resolved from `devhub.cisco.com/artifactory/webexsdk` (`build.gradle`, `app/build.gradle`).
- ❌ A production client — credentials/scopes are supplied through `local.properties`/`gradle.properties` and default to empty (`app/build.gradle`, `README.md`).

## Tech Stack
- Kotlin 2.1.20, JDK/JVM 17, Android Gradle Plugin 8.7.3, compileSdk 34, minSdk 28 (`buildSrc/.../Versions.kt`, `build.gradle`).
- Koin (DI), RxJava2, AndroidX (Lifecycle/AppCompat/RecyclerView/ViewPager2), Firebase (Messaging/Analytics/Crashlytics), Glide, Gson, OkHttp (`app/build.gradle`).
- Tests: JUnit4 (unit), AndroidX Test + Espresso (instrumented) (`app/build.gradle`).

## Architecture
```
Android UI (Activities/Fragments/ViewModels)
      │  observes LiveData / calls
      ▼
Feature Repositories (auth, calling, messaging, person, search, webhooks, extras)
      │            ▲ events via WebexRepository observers
      ▼            │
WebexRepository (app-wide SDK facade) ──► Cisco Webex Android SDK (external)
```
→ Full repo architecture & component responsibilities: **[ARCHITECTURE.md](./ai-docs/ARCHITECTURE.md)**

## Module / Package Structure
```
app/src/main/java/com/ciscowebex/androidsdk/kitchensink/
├── (core)        # KitchenSinkApp, WebexRepository, WebexViewModel, Koin modules
├── auth/         # Login flows (JWT, OAuth, access-token)
├── calling/      # Call control, closed captions, calendar meetings
├── messaging/    # Spaces, teams, memberships, message composer
├── person/       # People CRUD
├── search/       # Space filter + call history
├── webhooks/     # Webhook CRUD
├── extras/       # Token utilities + crash/diagnostic triggers
└── firebase/     # FCM push handling
```
→ Per-module docs and the spec router: **[ai-docs/SPEC_INDEX.md](./ai-docs/SPEC_INDEX.md)**

## Critical Rules
1. **Code is the source of truth.** Every module here is `Untracked` in `.sdd/manifest.json`; never invent an SDK API, path, event, flag, or constant — read the real file and the SDK.
2. **Ask before coding.** Present a plan / Spec Summary; wait for confirmation.
3. **Never commit secrets.** `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`, and `SCOPE` come from `local.properties`/`gradle.properties` and must stay out of source and logs (`app/build.gradle`, `README.md`).
4. **One WebexSDK flavor at a time.** Only one of the `full`/`meeting`/`wxc`/`message` SDK dependencies is active per build (`app/build.gradle`).

## Essential Commands
| Role | Command |
|---|---|
| Install | (Gradle resolves on build; ensure access to `devhub.cisco.com/artifactory/webexsdk`) |
| Build | `./gradlew assembleFullDebug` |
| Unit test | `./gradlew testFullDebugUnitTest` |
| Lint/format | `./gradlew lintFullDebug` |
→ Full command surface, toolchain, and registries: **[GETTING_STARTED.md](./ai-docs/GETTING_STARTED.md)** · test tiers & coverage gate: **[TEST_INDEX.md](./ai-docs/TEST_INDEX.md)**

## Common Gotchas
1. A missing/empty `local.properties` leaves `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI` empty, so OAuth login silently cannot authorize (`app/build.gradle` defaults them to `""`).
2. Firebase requires `google-services` config; `KitchenSinkApp` calls `FirebaseApp.initializeApp` at startup and push handling depends on FCM being configured (`KitchenSinkApp.kt`, `firebase/KitchenSinkFCMService.kt`).
3. Koin modules are loaded lazily by login type; calling a feature view model before `loadKoinModules(type)` runs will fail DI resolution (`KitchenSinkApp.kt`).

## Pre-Commit Checklist
- [ ] Unit/instrumented tests pass for the touched flavor
- [ ] Spec/docs updated in the same change (spec-currency)
- [ ] No hardcoded secrets; credentials remain in `local.properties`
- [ ] Affected module spec under `<module>/ai-docs/` updated when SDK usage changes

---
**SDD coverage:** this repo's per-module coverage state lives in `.sdd/manifest.json` (mirror in
`ai-docs/SPEC_INDEX.md`). All modules are currently `Untracked` (assess-only baseline) — treat code as authoritative and cross-check before relying on any generated spec.
