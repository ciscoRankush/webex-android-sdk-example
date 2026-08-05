<!-- sdd-generated-metadata
doc_kind: agent-entry
generated_from: agents@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# AGENTS.md — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> You are the agent entry point — read first. Next: router [`SPEC_INDEX.md`](ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ai-docs/ARCHITECTURE.md). Load this + `SPEC_INDEX.md` first; pull module/standing docs on demand.
> Context-efficiency: link to canonical docs — don't duplicate them; keep this file under ~200 lines.

> Cross-tool context file. Auto-loaded by AI coding agents. A module's high-level design lives in its
> manifest-routed spec, source-local as `<module-path>/ai-docs/<module-name>-spec.md`.

## Repo Overview
**kitchenSink** is a Cisco Webex Android SDK "Kitchen Sink" demo app: a developer sample that exercises
the Webex Android SDK feature-by-feature (auth, calling, messaging, people, search, webhooks, CUCM/UC,
diagnostics) so developers can copy working integration code.

**What it is:**
- A single-module Android application (`:app`) that consumes `com.ciscowebex:webexsdk` and demonstrates its APIs.
- Organized by capability packages, each wired through Koin dependency injection.
**What it is NOT:**
- ❌ It is NOT the Webex Android SDK itself (that is the external dependency it calls).
- ❌ It does NOT own server-side data or expose a network API/event bus of its own; Webex is the backend.

## Tech Stack
- Kotlin 2.1.20, Android (compileSdk 34, minSdk 28), JVM 17, Gradle 8.9, Android Gradle Plugin 8.7.3.
- Koin (DI), RxJava2, AndroidX + data-binding, Firebase (FCM + Crashlytics), Glide. Tests: JUnit4 (sample) + Espresso/AndroidX Test.

## Architecture
```
UI Activity/Fragment → ViewModel (Koin) → Repository → Webex SDK (Phone/Spaces/Messages/People/Webhooks/Auth) → Webex cloud
                                   ↑ WebexRepository fans SDK observer callbacks back to ViewModels via LiveData
```
→ Full repo architecture & component responsibilities: **[ARCHITECTURE.md](./ai-docs/ARCHITECTURE.md)**

## Module / Package Structure
```
app/src/main/java/com/ciscowebex/androidsdk/kitchensink/
├── (core)        # KitchenSinkApp, WebexRepository, WebexViewModel, Koin wiring, Home + services
├── auth/         # OAuth / JWT / AccessToken login + FedRAMP gating
├── calling/      # calls, media, closed captions, calendar meetings
├── messaging/    # spaces, teams, memberships, message composer
├── person/       # people CRUD;  search/ # space search + call history
├── webhooks/     # webhook CRUD;  extras/ # token + crash diagnostics
├── cucm/         # Cisco CUCM/UC login;  setup/ # media setup;  firebase/ # FCM push
```
→ Per-module docs and the spec router: **[ai-docs/SPEC_INDEX.md](./ai-docs/SPEC_INDEX.md)**

## Critical Rules
1. **Code is the source of truth.** Never invent an SDK API, path, event, flag, or constant — read the real file. The Webex SDK surface is external; verify names against imports.
2. **Ask before coding.** Present a plan / Spec Summary; wait for confirmation.
3. **Never hardcode credentials.** `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL` come from `local.properties`; `SCOPE` from `gradle.properties`. Never commit real values (`README.md`, `app/build.gradle`).
4. **Respect the flavor split.** Exactly one Webex SDK flavor (`full`/`meeting`/`wxc`/`message`) is active per build; don't assume calling APIs exist in the `message` flavor (`app/build.gradle`).
5. **Route SDK callbacks through `WebexRepository`.** UI registers observers via the repository's fan-out, not directly on the SDK, so multiple screens can observe one call (`WebexRepository.kt`).

## Essential Commands
| Role | Command |
|---|---|
| Install | `./gradlew dependencies` (resolves via Gradle; no separate install step) |
| Build | `./gradlew build` |
| Unit test | `./gradlew test` |
| Lint/format | `./gradlew lint` |
→ Full command surface, toolchain, and registries: **[GETTING_STARTED.md](./ai-docs/GETTING_STARTED.md)** · test tiers & coverage gate: **[TEST_INDEX.md](./ai-docs/TEST_INDEX.md)**

## Common Gotchas
1. Build fails or auth silently no-ops when `local.properties` lacks `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI` — the defaults are empty strings (`app/build.gradle`), so login cannot complete.
2. Only one SDK flavor is wired per build; running a `message`-flavor build then invoking calling code will not resolve the calling SDK APIs (`app/build.gradle` `productFlavors`).
3. `extras/` deliberately triggers native/Java crashes and reflects into SDK internals for diagnostics — do not treat those code paths as normal behavior (`ExtrasRepository.kt`).

## Pre-Commit Checklist
- [ ] Tests pass (`./gradlew test`); build is green (`./gradlew build`)
- [ ] Spec/docs updated in the same change (spec-currency)
- [ ] No hardcoded secrets; `local.properties`/`gradle.properties` values are not committed
- [ ] SDK observer registration/removal is balanced (no leaked `CallObserver`)

---
**SDD coverage:** this repo's per-module coverage state lives in `.sdd/manifest.json` (mirror in
`ai-docs/SPEC_INDEX.md`). Use that state to decide whether the spec is authoritative or code must be cross-checked.
