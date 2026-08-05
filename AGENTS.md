<!-- sdd-generated-metadata
doc_kind: agent-entry
generated_from: agents@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# AGENTS.md — kitchenSink (Cisco Webex Android SDK sample)

> You are the agent entry point — read first. Next: router [`SPEC_INDEX.md`](ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ai-docs/ARCHITECTURE.md). Load this + `SPEC_INDEX.md` first; pull module/standing docs on demand.
> Context-efficiency: link to canonical docs — don't duplicate them; keep this file under ~200 lines.

> Cross-tool context file. Auto-loaded by AI coding agents. This is a single-module Android app; the
> module's high-level design lives in the manifest-routed module spec at `app/ai-docs/app-spec.md`.

## Repo Overview
**kitchenSink** is a developer "Kitchen Sink" sample Android application that demonstrates the Cisco
Webex Android SDK API surface feature-by-feature (auth, calling/meetings, messaging, people, search,
webhooks, diagnostics). It is meant to be read, cut, and pasted from.

**What it is:**
- An Android sample app (`applicationId com.cisco.sdk_android`, package `com.ciscowebex.androidsdk.kitchensink`) that exercises the Webex SDK by sequence.
- A Koin-DI shell wiring feature packages around a shared `WebexRepository` / `WebexViewModel`.

**What it is NOT:**
- ❌ The Webex Android SDK itself — the SDK is an external dependency, not built here.
- ❌ A published library — it exports no consumer API surface.
- ❌ A datastore owner — it keeps only Android `SharedPreferences` and in-memory state.

## Tech Stack
- Kotlin 2.1.20 on Java 17; Android Gradle Plugin 8.7.3; minSdk 28, compile/target SDK 34; NDK 27.2.12479018.
- Koin (DI), AndroidX + DataBinding, RxJava2, Firebase (Messaging/Analytics/Crashlytics), Glide, Gson, OkHttp.
- Tests: JUnit4 (unit), AndroidX Test + Espresso (instrumented).

## Architecture
```
LoginActivity (OAuth/JWT/Token) ─▶ Koin loads feature modules ─▶ HomeActivity
        │                                                            │
        ▼                                                            ▼
  WebexViewModel ──────────────▶ WebexRepository ──────────────▶ Webex SDK ─▶ Webex cloud
        │  (LiveData to screens)      │ (delegates, observers)                 + Firebase FCM
        ▼                            ▼
  feature screens (calling, messaging, person, search, webhooks, extras, cucm, setup)
```
→ Full repo architecture & component responsibilities: **[ARCHITECTURE.md](./ai-docs/ARCHITECTURE.md)**

## Module / Package Structure
```
app/src/main/java/com/ciscowebex/androidsdk/kitchensink/
├── KitchenSinkApp.kt        # Application + Koin module loading
├── WebexRepository.kt       # SDK delegates, observers, call/space/message state
├── WebexViewModel.kt        # LiveData surface for screens
├── auth/                    # OAuth/JWT/Access-Token/FedRAMP login
├── calling/                 # calls, meetings, captions, calendar meetings
├── messaging/               # spaces, teams, memberships, composer, search
├── person/  search/  webhooks/  extras/  setup/  cucm/  firebase/  utils/
```
→ Per-module docs and the spec router: **[ai-docs/SPEC_INDEX.md](./ai-docs/SPEC_INDEX.md)**

## Critical Rules
1. **Code is the source of truth.** No prior specs exist; never invent an API, path, event, flag, or constant — read the real file. Coverage state is `Untracked`.
2. **Ask before coding.** Present a plan / Spec Summary; wait for confirmation.
3. **Never commit credentials.** `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI`/`WEBHOOK_URL` come from `local.properties`; `SCOPE` from `gradle.properties`. Keep them out of version control (`app/build.gradle`).
4. **One WebexSDK flavor at a time.** `full`/`meeting`/`wxc`/`message` flavors each pull a different SDK artifact — do not combine (`app/build.gradle`).
5. **Route SDK callbacks through the repository.** New SDK observers/listeners belong in `WebexRepository`, surfaced to UI via `WebexViewModel` LiveData, not wired directly in Activities.

## Essential Commands
| Role | Command |
|---|---|
| Build (debug APK) | `./gradlew assembleFullDebug` |
| Build (all) | `./gradlew build` |
| Unit test | `./gradlew testFullDebugUnitTest` |
| Instrumented test | `./gradlew connectedFullDebugAndroidTest` |
→ Full command surface, toolchain, and registries: **[GETTING_STARTED.md](./ai-docs/GETTING_STARTED.md)** · test tiers & coverage gate: **[TEST_INDEX.md](./ai-docs/TEST_INDEX.md)**

## Common Gotchas
1. `local.properties` must define auth constants or logins fail — the defaults are empty strings (`app/build.gradle`).
2. Build flavor selects the SDK artifact; picking the wrong flavor omits calling/messaging APIs (`app/build.gradle` `productFlavors`).
3. Notifications require `POST_NOTIFICATIONS` runtime permission on Android 13+ (`HomeActivity.kt`).
4. Incoming Webex Calling calls are surfaced from the FCM service, not `HomeActivity`, to avoid double UI (`HomeActivity.kt`).

## Pre-Commit Checklist
- [ ] Tests pass (`testFullDebugUnitTest`); coverage not gated in-build (`enableCodeCoverage=OFF`)
- [ ] Spec/docs updated in the same change (spec-currency) — see `app/ai-docs/app-spec.md`
- [ ] No hardcoded secrets; auth constants stay in `local.properties`
- [ ] New SDK callbacks routed through `WebexRepository` → `WebexViewModel`

---
**SDD coverage:** this repo's per-module coverage state lives in `.sdd/manifest.json` (mirror in
`ai-docs/SPEC_INDEX.md`). Coverage is currently `Untracked` — treat code as authoritative and cross-check.
