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

> Cross-tool context file. Auto-loaded by AI coding agents. A module's high-level design lives in the
> manifest-routed module spec (source-local as `<module-path>/ai-docs/<module-name>-spec.md`).

> **Assess-only on-ramp.** These SDD docs were generated in assess-only mode by an unattended run.
> They *surface* what is specced vs. untracked; they gate nothing. **Code is the source of truth.**
> Module-set and history-trust confirmations were auto-accepted (`config-fallback`) and are not yet
> human-verified.

## Repo Overview
**kitchenSink** is a Cisco Webex Android SDK "Kitchen Sink" sample app: a Kotlin/Android reference
implementation that exercises every Webex Android SDK capability (authentication, calling & meetings,
messaging, webhooks, CUCM) so developers can cut, paste, and adapt the calling sequences.

**What it is:**
- A single-module Android application demonstrating `com.ciscowebex:webexsdk` APIs by sequence.
- A consumer of the Webex SDK, Firebase, Koin DI, and RxJava2.

**What it is NOT:**
- ❌ Not the Webex Android SDK itself (it depends on it as an external Maven artifact).
- ❌ Not a published/reusable library — it is a sample app, not distributed to a registry.
- ❌ Does NOT own any backend/datastore; all domain data lives in the Webex cloud, reached via the SDK.

## Tech Stack
- Kotlin 2.1.20, Android (compileSdk/targetSdk 34, minSdk 28), Gradle 8.9 + Android Gradle Plugin 8.7.3, JDK 17.
- Koin (DI), RxJava2, AndroidX (AppCompat, data binding, ViewPager2), Firebase (Messaging/Analytics/Crashlytics).
- Tests: JUnit 4 (`app/src/test`), AndroidJUnit4 + Espresso (`app/src/androidTest`).

## Architecture
```
LoginActivity → HomeActivity ──┬─▶ auth/        (OAuth / JWT / access-token sign-in)
   (Koin DI)                   ├─▶ calling/     (calls, meetings, screen share, captions)
 WebexViewModel  ◀── LiveData ─┼─▶ messaging/   (teams / spaces / people / memberships)
 WebexRepository ◀── observers─┼─▶ webhooks/    (webhook CRUD)
   │ holds shared Webex session├─▶ person / search / cucm / setup / extras
   ▼                           └─▶ Webex Android SDK (com.ciscowebex:webexsdk)
```
→ Full repo architecture & component responsibilities: **[ARCHITECTURE.md](./ai-docs/ARCHITECTURE.md)**

## Module / Package Structure
```
app/src/main/java/com/ciscowebex/androidsdk/kitchensink/   # core: KitchenSinkApp, WebexViewModel/Repository, base classes, services
├── auth/         # sign-in (OAuth web, JWT, access token)
├── calling/      # call/meeting lifecycle, screen share, captions, calendar meetings
├── messaging/    # teams, spaces, people, memberships, message composer
├── webhooks/     # webhook create/read/update/delete
├── person/ search/ cucm/ setup/ extras/  # supporting feature screens (untracked)
└── utils/        # SharedPrefUtils, CallObjectStorage, Constants, helpers
```
→ Per-module docs and the spec router: **[ai-docs/SPEC_INDEX.md](./ai-docs/SPEC_INDEX.md)**

## Critical Rules
1. **Code is the source of truth.** Never invent an SDK API, path, event, flag, or constant — read the real file (these docs are an assess-only on-ramp).
2. **Ask before coding.** Present a plan / Spec Summary; wait for confirmation.
3. **Never commit credentials.** `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL` come from `local.properties`; `SCOPE` from `gradle.properties`. Keep them out of source and logs (`app/build.gradle`).
4. **Pick one SDK flavor.** Only one of `full`/`meeting`/`wxc`/`message` Webex SDK dependency is active per build flavor (`app/build.gradle`).

## Essential Commands
| Role | Command |
|---|---|
| Build | `./gradlew assembleFullDebug` |
| Unit test | `./gradlew testFullDebugUnitTest` |
| Instrumented test | `./gradlew connectedFullDebugAndroidTest` |
| Lint/format | `./gradlew lintFullDebug` |
→ Full command surface, toolchain, and registries: **[GETTING_STARTED.md](./ai-docs/GETTING_STARTED.md)** · test tiers & coverage gate: **[TEST_INDEX.md](./ai-docs/TEST_INDEX.md)**

## Common Gotchas
1. Build fails without a valid Webex SDK artifact: the `devhub.cisco.com` Maven repo (or a local `aars/` file) must resolve `com.ciscowebex:webexsdk:3.16.3` (`build.gradle`, `README.md`).
2. Sign-in silently fails when `local.properties` OAuth values are empty — they default to `""` in `app/build.gradle`.
3. Active `Call` objects are held in a process-global singleton `CallObjectStorage`; leaking or failing to remove them across activities/services causes stale-call bugs (`utils/CallObjectStorage.kt`).
4. Firebase requires a valid `google-services.json`; the Google Services plugin is applied in `app/build.gradle`.

## Pre-Commit Checklist
- [ ] Builds for the `full` flavor; instrumented tests still pass on a device/emulator
- [ ] Spec/docs updated in the same change (spec-currency)
- [ ] No hardcoded secrets; OAuth/JWT/webhook values sourced from `local.properties`
- [ ] Active `Call` objects added to / removed from `CallObjectStorage` correctly

---
**SDD coverage:** this repo's per-module coverage state lives in `.sdd/manifest.json` (mirror in
`ai-docs/SPEC_INDEX.md`). Use that state to decide whether the spec is authoritative or code must be cross-checked.
