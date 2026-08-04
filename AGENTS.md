<!-- sdd-generated-metadata
doc_kind: agent-entry
generated_from: agents@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# AGENTS.md — kitchenSink (Cisco Webex Android SDK sample)

> You are the agent entry point — read first. Next: router [`SPEC_INDEX.md`](ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ai-docs/ARCHITECTURE.md). Load this + `SPEC_INDEX.md` first; pull module/standing docs on demand.
> Context-efficiency: link to canonical docs — don't duplicate them; keep this file compact.

> Cross-tool context file. Auto-loaded by AI coding agents. Draft — generated in **assess-only** mode; code remains the source of truth. Confirmations marked `[NEEDS HUMAN INPUT]` are not yet human-verified.

## Repo Overview
**kitchenSink** is the Cisco Webex Android SDK *Kitchen Sink* sample app: a developer-facing demo that exercises the Cisco Webex Android SDK (`com.ciscowebex:webexsdk`) API by feature — authentication, calling, messaging, spaces/teams, search, webhooks, and push — so developers can copy working call patterns into their own apps (`README.md`, `app/build.gradle`).

**What it is:**
- An Android application (`applicationId com.cisco.sdk_android`, namespace `com.ciscowebex.androidsdk.kitchensink`) that demonstrates Webex SDK usage (`app/build.gradle`).
- A single Gradle module `:app` with feature packages under `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/` (`settings.gradle`).
- Built in four flavors (`full`, `meeting`, `wxc`, `message`) mapping to four SDK variants (`app/build.gradle`).

**What it is NOT:**
- ❌ The Webex SDK itself — it *consumes* the SDK as a Maven dependency; it does not implement it.
- ❌ A backend service — it owns no server, datastore, or network API of its own.
- ❌ A published library — it is a sample app, not distributed to a registry.

## Tech Stack
- Kotlin 2.1.20, JDK 17, Android (compileSdk 34, minSdk 28), Gradle 8.9 + Android Gradle Plugin 8.7.3 (`buildSrc/.../Dependencies.kt`, `build.gradle`, `gradle/wrapper/gradle-wrapper.properties`).
- Koin (DI), RxJava2, AndroidX (AppCompat, ConstraintLayout, RecyclerView, ViewPager2, data binding), Material, Glide, Gson, OkHttp, Firebase (Messaging/Analytics/Crashlytics), Nimbus JOSE JWT (`app/build.gradle`).
- Tests: JUnit 4 (`app/src/test`, currently only a placeholder), AndroidX Test / Espresso for instrumented tests (`app/build.gradle`).

## Architecture
```
LoginActivity ──> Koin loadKoinModules(loginType) ──> feature ViewModels
   (auth)                                              │
                                                       ▼
   feature UI (calling / messaging / search / …) ──> WebexRepository ──> Cisco Webex Android SDK
                                                       ▲                        │
   Firebase FCM push ─────────────────────────────────┘                  Webex cloud service
```
→ Full repo architecture & component responsibilities: **[ARCHITECTURE.md](./ai-docs/ARCHITECTURE.md)**

## Module / Package Structure
```
app/src/main/java/com/ciscowebex/androidsdk/kitchensink/
├── (root)      # app core: KitchenSinkApp, WebexRepository, WebexViewModel, Koin wiring
├── auth/       # OAuth (WebView) / JWT / Access-Token / UC login flows
├── calling/    # call UI, dialer, closed captions, CUCM call, lock screen
├── messaging/  # spaces, teams, memberships, message composer, read status
├── person/     # people lookup via the SDK
├── search/     # people/space search
├── webhooks/   # webhook CRUD via the SDK
├── extras/     # miscellaneous SDK feature demos
├── firebase/   # FCM push handling + CUCM PushREST
├── cucm/       # Unified CM (CUCM) login/SSO
├── setup/      # call/media default setup
└── utils/      # SharedPrefUtils, CallObjectStorage, Constants, permission helpers
```
→ Per-module docs and the spec router: **[ai-docs/SPEC_INDEX.md](./ai-docs/SPEC_INDEX.md)**

## Critical Rules
1. **Code is the source of truth.** Never invent an SDK API, path, event, flag, or constant — read the real file (this repo is assess-only draft; specs are hints, not authority).
2. **Ask before coding.** Present a plan / Spec Summary; wait for confirmation.
3. **Never commit real credentials.** `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`, and FedRAMP client values are read from `local.properties`; `SCOPE` from `gradle.properties`. Keep them out of source and logs (`app/build.gradle`).
4. **Route SDK calls through `WebexRepository`/feature repositories.** UI talks to ViewModels; ViewModels/Repositories call the SDK — do not call the SDK directly from Activities.

## Essential Commands
| Role | Command |
|---|---|
| Install (resolve deps) | `./gradlew :app:dependencies` |
| Build | `./gradlew :app:assembleFullDebug` |
| Unit test | `./gradlew :app:testFullDebugUnitTest` |
| Lint/format | `[NEEDS HUMAN INPUT]` — no committed lint/format gate found |
→ Full command surface, toolchain, and registries: **[GETTING_STARTED.md](./ai-docs/GETTING_STARTED.md)** · test tiers & coverage gate: **[TEST_INDEX.md](./ai-docs/TEST_INDEX.md)**

## Common Gotchas
1. **Wrong flavor pulls the wrong SDK.** Each flavor (`full`/`meeting`/`wxc`/`message`) resolves a different `com.ciscowebex:webexsdk*` artifact; only one may be active at a time (`app/build.gradle`).
2. **Missing `local.properties` values disable login.** Auth constants default to empty strings; OAuth/JWT/token login fails silently if unset (`app/build.gradle`).
3. **Koin modules are login-type dependent.** `KitchenSinkApp.loadKoinModules(type)` loads different module lists for JWT / AccessToken / OAuth; injecting a ViewModel before modules load throws (`KitchenSinkApp.kt`).
4. **`CallObjectStorage` is in-memory only.** Live `Call` objects are cached in a synchronized list; they do not survive process death (`utils/CallObjectStorage.kt`).

## Pre-Commit Checklist
- [ ] Build passes for the touched flavor; instrumented flows sanity-checked
- [ ] Spec/docs updated in the same change (spec-currency) for any module with a canonical spec
- [ ] No hardcoded secrets; auth constants stay in `local.properties`
- [ ] SDK calls routed through the module's repository/ViewModel, not the Activity

---
**SDD coverage:** this repo's per-module coverage state lives in `.sdd/manifest.json` (mirror in
`ai-docs/SPEC_INDEX.md`). This is an assess-only draft; treat every generated spec as a hint and
cross-check code. Later fidelity/coverage/validation stages are host-owned.
