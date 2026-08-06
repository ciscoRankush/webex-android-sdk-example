<!-- sdd-generated-metadata
doc_kind: agent-entry
generated_from: agents@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# AGENTS.md — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> You are the agent entry point — read first. Next: router [`SPEC_INDEX.md`](ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ai-docs/ARCHITECTURE.md). Load this + `SPEC_INDEX.md` first; pull module/standing docs on demand.
> Context-efficiency: link to canonical docs — don't duplicate them; keep this file under ~200 lines.

> Cross-tool context file. Auto-loaded by AI coding agents. Draft artifact from an assess-only
> onboarding: code remains the source of truth; unresolved confirmations are marked
> `[NEEDS HUMAN INPUT]`.

## Repo Overview
**kitchenSink** is a sample ("Kitchen Sink") Android application that demonstrates how to call and use the Cisco Webex Android SDK — authentication, calling/meetings, messaging, spaces/teams, and webhooks — as reference code developers can copy (`README.md`, `app/src/main/`).

**What it is:**
- A single-module Android demo app (`app/`) with a minimum of Android 9 / API 28 (`app/build.gradle` delegates `minSdk` to `Versions.minSdk`, declared `const val minSdk = 28` in `buildSrc/src/main/java/com/ciscowebex/androidsdk/build/Dependencies.kt`).
- A working harness exercising `com.ciscowebex:webexsdk*` 3.16.3 across four build flavors (`full`, `meeting`, `wxc`, `message`) (`app/build.gradle`).
**What it is NOT:**
- ❌ The Webex SDK itself (it is a consumer of that SDK, pulled from `devhub.cisco.com`).
- ❌ A published/reusable library — it is an application (`applicationId "com.cisco.sdk_android"`).
- ❌ An owner of a backend/datastore — all domain data comes from Webex services via the SDK.

## Tech Stack
- Kotlin (Android), Gradle 8.9, Android Gradle Plugin 8.7.3 (`gradle/wrapper/gradle-wrapper.properties`, `build.gradle`).
- Koin (DI), RxJava/RxAndroid, AndroidX + Material + data-binding, Firebase (FCM/Analytics/Crashlytics), Glide, OkHttp.
- Tests: JUnit 4 (JVM unit) + AndroidX Test/Espresso (instrumented) (`app/build.gradle`).

## Architecture
```
Activities/Fragments (UI, data-binding)
        │  observe LiveData
        ▼
WebexViewModel (BaseViewModel) ──► Webex SDK (direct: phone.dial, connectPhoneServices, setAdvancedSetting, authenticator.deauthorize)
        │   └──► WebexRepository ──► Webex SDK (observers/state; auth, phone, messages, spaces, calendarMeetings)
        ▲                                   │  observers / CompletionHandler
   Koin DI (per login type)                 ▼
                                     Webex cloud services + Firebase (FCM)
```
→ Full repo architecture & component responsibilities: **[ARCHITECTURE.md](./ai-docs/ARCHITECTURE.md)**

## Module / Package Structure
```
app/                                  # the single Android application module
  src/main/java/.../kitchensink/
    KitchenSinkApp.kt                  # Application; Koin bootstrap per login type
    WebexRepository.kt                 # SDK facade + in-memory call/space/message state (LiveData)
    WebexViewModel.kt                  # UI-facing view model over the repository
    auth/ calling/ messaging/ search/ webhooks/ cucm/ extras/ firebase/ utils/  # feature UI packages
buildSrc/                              # Gradle build logic (Versions/Dependencies)
```
→ Per-module docs and the spec router: **[ai-docs/SPEC_INDEX.md](./ai-docs/SPEC_INDEX.md)**

## Critical Rules
1. **Code is the source of truth.** Never invent an API, path, event, flag, or constant — read the real file. This is an assess-only draft.
2. **Ask before coding.** Present a plan / Spec Summary; wait for confirmation.
3. **Never commit secrets (one known violation exists — do not add more).** `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL` come from `local.properties`; `SCOPE` from `gradle.properties`. Keep them out of source and logs (`app/build.gradle`). ⚠️ Existing exception: `Constants.Keys.PushRestEncryptionKey` in `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/utils/Constants.kt` is a hardcoded 256-bit AES key (per its own source comment) committed to source — this rule is currently NOT satisfied there. Treat it as a known gap to externalize, not a pattern to copy.
4. **Only one Webex SDK flavor at a time.** `fullImplementation`/`meetingImplementation`/`wxcImplementation`/`messageImplementation` are mutually exclusive (`app/build.gradle`).

## Essential Commands
| Role | Command |
|---|---|
| Install | `./gradlew` (wrapper self-provisions Gradle 8.9) |
| Build | `./gradlew build` |
| Unit test | `./gradlew testFullDebugUnitTest` |
| Lint/format | none — no lint/format task (ktlint/spotless/detekt) is configured in `build.gradle`/`app/build.gradle`, and the manifest `commands` define no lint role |
→ Full command surface, toolchain, and registries: **[GETTING_STARTED.md](./ai-docs/GETTING_STARTED.md)** · test tiers & coverage gate: **[TEST_INDEX.md](./ai-docs/TEST_INDEX.md)**

## Common Gotchas
1. Missing `local.properties` keys silently fall back to empty strings (`""`) — auth then fails at runtime, not build time (`app/build.gradle`).
2. Firebase requires a valid `google-services.json`; the `com.google.gms.google-services` plugin fails the build without it (`app/build.gradle`).
3. Selecting more than one `*Implementation` Webex SDK flavor causes native-lib/class conflicts — build one flavor variant only.

## Pre-Commit Checklist
- [ ] Tests pass (`./gradlew testFullDebugUnitTest`)
- [ ] Spec/docs updated in the same change (spec-currency)
- [ ] No hardcoded secrets; `local.properties`/`gradle.properties` values not committed
- [ ] Only one Webex SDK flavor dependency is active for the built variant

## External Source Access
| Provider class | Source / host pattern | Preferred access | If unavailable |
|---|---|---|---|
| Artifact registry | `devhub.cisco.com/artifactory/webexsdk/` | maven (build) | STOP and ask — SDK resolution fails |
| Push/analytics | Firebase (Google Services) | google-services.json | STOP and ask — build fails without config |

---
**SDD coverage:** this repo's per-module coverage state lives in `.sdd/manifest.json` (mirror in
`ai-docs/SPEC_INDEX.md`). Use that state to decide whether the spec is authoritative or code must be cross-checked.
