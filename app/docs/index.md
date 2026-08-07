---
type: Module Spec
title: 'app module specification'
description: Responsibilities, boundaries, design, invariants, and verification for the Kitchen Sink app module.
tags: [module, specification]
---
<!-- sdd-generated-metadata
doc_kind: module-spec
generated_from: module-spec@0.3.0
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# app

This source-local document at `app/docs/index.md` owns the stable specification
for the **app** module — the Kitchen Sink Cisco Webex Android SDK sample
application. Ground every claim in repository evidence and link to the
[repository architecture](../../docs/architecture.md) instead of repeating
broader facts.

Related context: [documentation index](../../docs/index.md) ·
[documentation agent instructions](../../docs/AGENTS.md)

## Metadata

| Field         | Value                                                        |
| ------------- | ------------------------------------------------------------ |
| Owner         | KitchenSink maintainers                                      |
| Source path   | `app`                                                        |
| Resource kind | Android application module                                   |
| Status        | Draft                                                        |
| Last verified | 2026-08-07 at `HEAD` (a0f5876)                               |
| Module id     | `app`                                                        |
| Parent spec   | —                                                            |
| Doc kind      | Module spec                                                  |
| Coverage score | Pending coverage assessment                                 |

## Applicability

Sections preceded by an `Include if` comment are conditional. This profile was
resolved in assess-only mode from source evidence; unverified conditions are
recorded rather than guessed.

| Condition ID                         | Status     | Evidence or reason | Owned section                 |
| ------------------------------------ | ---------- | ------------------ | ----------------------------- |
| `module.has_tiers`                   | N/A        | Repo does not tier modules | Tier |
| `module.has_ui`                      | Applicable | Many Activities in `app/src/main/AndroidManifest.xml` | UI use-case flow |
| `module.crosses_service_boundaries`  | Applicable | Calls Webex SDK service and Firebase over the network | Cross-boundary use-case flow |
| `module.holds_client_state`          | Applicable | `WebexRepository` holds call/auth state | Client state model |
| `module.enforces_domain_rules`       | N/A        | Domain rules owned by the SDK/service, not the sample app | Business rules and invariants |
| `module.is_concurrent_async`         | Applicable | SDK observer callbacks + RxJava + `LiveData` | Concurrency and reactive flow |
| `module.owns_persistence`            | N/A        | Only `SharedPreferences` settings; no owned datastore | Data, schema, and migration |
| `module.stateful_transitions`        | Applicable | Login-type and call lifecycle transitions | State machine |
| `module.exposes_wire_protocol`       | N/A        | No app-defined wire protocol (SDK owns transport) | Protocol and wire format |
| `module.ui_multi_screen`             | Applicable | Multi-screen Activity flow (login → home → features) | UI flow |
| `module.large_data_model`            | N/A        | No large app-owned data model | Data model |
| `module.returns_caller_errors`       | Applicable | Auth/call failures surfaced via `LiveData` | Caller-visible failure modes |
| `module.module_specific_conventions` | Unresolved | `[NEEDS HUMAN INPUT]` — conventions beyond repo-wide rules not confirmed | Module-specific rules |
| `module.published_package`           | N/A        | Not published as a package | Export stability |
| `module.embedded_in_host`            | N/A        | Standalone application | Host integration and theming |
| `module.has_design_tradeoff`         | Unresolved | `[NEEDS HUMAN INPUT]` — non-obvious trade-off not confirmed | Key design trade-off |
| `module.has_submodules`              | N/A        | Single flat module; feature packages are not separate SDD modules | Sub-modules |

## Evidence register

| Evidence         | What it establishes |
| ---------------- | ------------------- |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/KitchenSinkApp.kt` | Application bootstrap: Firebase init, Koin start, per-login-type module loading |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/WebexRepository.kt` | SDK facade: observers, event enums, `LiveData` streams, call state |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/WebexModule.kt` | Koin `webexModule`: `WebexRepository`, `RingerManager`, `WebexViewModel`, crash-enabled `Webex` |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/LoginActivity.kt` | Login-type selection (OAuth/JWT/AccessToken) and module loading |
| `app/src/main/AndroidManifest.xml` | Activities, services, provider, permissions, launcher |
| `app/build.gradle` | Flavors, dependencies, build-time credential config |
| `buildSrc/src/main/java/com/ciscowebex/androidsdk/build/{Versions,Dependencies}.kt` | Toolchain and dependency versions |

## Purpose and boundary

- Responsibility: demonstrate the Cisco Webex Android SDK by exercising sign-in, calling, messaging, spaces/teams, calendar meetings, search, webhooks, CUCM login, and closed captions with example code.
- In scope: UI screens, Koin wiring, the `WebexRepository` SDK facade, background services, and build configuration for four SDK flavors.
- Out of scope: the Webex SDK's own behavior (owned externally), server/identity-provider behavior, and Firebase backend behavior.
- Consumers: developers reading the sample; the end user running the app.

## Structure and key files

| Path     | Responsibility                     |
| -------- | ---------------------------------- |
| `app/src/main/java/.../KitchenSinkApp.kt` | `Application`: Firebase + Koin bootstrap; per-login-type module load/unload |
| `app/src/main/java/.../WebexRepository.kt` | Central SDK facade; observer registration and event fan-out; call/auth state |
| `app/src/main/java/.../WebexModule.kt` | Koin `webexModule`; builds crash-enabled `Webex` |
| `app/src/main/java/.../auth/` | Login flows: `LoginActivity`, `OAuthWebLoginActivity`, `JWTLoginActivity`, `AccessTokenLoginActivity` |
| `app/src/main/java/.../calling/` | Call UI and services (`CallActivity`, `DialerActivity`, captions, calendar meetings) |
| `app/src/main/java/.../messaging/` | Spaces, teams, memberships, composer, search |
| `app/src/main/java/.../cucm/` | CUCM (Unified Communications) login |
| `app/src/main/java/.../firebase/` | `KitchenSinkFCMService` push handling |
| `app/src/main/java/.../utils/` | `SharedPrefUtils`, `CallObjectStorage`, `Constants`, dialogs |
| `app/src/main/AndroidManifest.xml` | Activity/service/provider registration and permissions |

## Public surface

The module is an application; its surface is user-facing screens and Android
components rather than an exported API.

| Surface  | Consumer   | Compatibility commitment | Source   |
| -------- | ---------- | ------------------------ | -------- |
| `.auth.LoginActivity` (launcher) | End user | Sample; no stability promise | `app/src/main/AndroidManifest.xml` |
| Feature Activities (`CallActivity`, `MessagingActivity`, `SearchActivity`, `WebhooksActivity`, …) | End user | Sample | `app/src/main/AndroidManifest.xml` |
| `CallManagementService` (foregroundServiceType `phoneCall`) | Android OS | Sample | `app/src/main/AndroidManifest.xml` |
| `KitchenSinkForegroundService` (foregroundServiceType `specialUse`) | Android OS | Sample | `app/src/main/AndroidManifest.xml` |
| `KitchenSinkFCMService` | Firebase Messaging | Consumes `MESSAGING_EVENT` | `app/src/main/AndroidManifest.xml` |
| `FileProvider` (`${applicationId}.provider`) | Other apps | `@xml/file_paths` | `app/src/main/AndroidManifest.xml` |

## Dependencies

| Dependency            | Why it is required | Failure behavior                    |
| --------------------- | ------------------ | ----------------------------------- |
| Webex Android SDK (`com.ciscowebex:webexsdk` 3.16.3) | All Webex behavior | Build fails if unresolved; runtime auth/call errors surface via `LiveData` |
| Koin 2.2.3 | Dependency injection | Missing binding → runtime DI error |
| Firebase (BoM 26.1.0) | Push, analytics, crash reporting | Degraded push/telemetry without valid `google-services.json` |
| RxJava 2 / RxAndroid / RxKotlin | Reactive flows | Compile/runtime dependency |
| AndroidX / Material / Glide / Gson / OkHttp / Nimbus JOSE JWT | UI, images, JSON, HTTP, JWT | See `buildSrc/.../Dependencies.kt` |

## Requirements

| ID        | WHAT                                           | WHY                            | Source evidence | Test or example evidence            | Assumptions or gaps | Confidence                        |
| --------- | ---------------------------------------------- | ------------------------------ | --------------- | ----------------------------------- | ------------------- | --------------------------------- |
| `MOD-001` | The app offers OAuth, JWT, and Access Token sign-in and routes to the matching login activity | Demonstrate every SDK auth path | `auth/LoginActivity.kt` | none found | UI test coverage is a gap | Present |
| `MOD-002` | Dependency graph is loaded per login type at sign-in and unloaded on logout | Keep SDK/DI state consistent with the chosen auth mode | `KitchenSinkApp.loadKoinModules`/`unloadKoinModules` | none found | — | Present |
| `MOD-003` | All SDK access is centralized in `WebexRepository`, which registers observers and streams events as `LiveData` | Single facade so screens depend on app state, not the SDK directly | `WebexRepository.kt` | none found | — | Present |
| `MOD-004` | Incoming calls register an observer and are fanned out to per-type listeners | Support multiple call listeners without duplicate SDK registration | `WebexRepository.registerIncomingCallListener`, `setCallObserver` | none found | Concurrency correctness not test-verified | Present |
| `MOD-005` | Auth failures post `LOGIN_FAILED` / `RE_LOGIN_REQUIRED` to all registered auth `LiveData` | Let every screen react to session loss | `WebexRepository.onLoginFailed`/`onReLoginRequired` | none found | — | Present |
| `MOD-006` | The app builds in four SDK flavors (`full`, `meeting`, `wxc`, `message`) with one SDK dependency active per flavor | Demonstrate each SDK packaging | `app/build.gradle` (`productFlavors`, `*Implementation`) | none found | — | Present |
| `MOD-007` | FedRAMP environments are gated and the toggle is locked when restrictions apply | Prevent misconfigured environment selection | `auth/LoginActivity.kt` (`AppConfiguration.containsFedRampRestrictions`) | none found | FedRAMP behavior not fully traced | Weak |

## Design overview

The `app` module is a thin, observer-driven client over the Webex SDK.
`KitchenSinkApp` starts Koin and Firebase and, at login, loads a fixed list of
feature Koin modules keyed by `LoginType`. `WebexRepository` is constructed as a
Koin singleton wrapping a crash-enabled `Webex` instance (`WebexModule.kt`); it
sets itself as the SDK's `delegate` and `authDelegate` in `init`. Screens obtain
a `WebexViewModel`/repository through Koin and observe `LiveData` for SDK events.

The central trade-off is the fan-out design in `WebexRepository`: it registers a
single SDK observer per call (`WxCallObserver`) and re-dispatches every callback
to a list of app-registered `CallObserver`s keyed by call id, so multiple UI
components can watch the same call. State (`currentCallId`, mute/video flags,
UC login status) is held as plain fields plus nullable `MutableLiveData`.

## Data flow and sequence coverage

Transport is in-process SDK calls plus SDK observer callbacks; UI updates flow
through `LiveData`. The module has several distinct operation groups (sign-in,
call lifecycle, messaging/space events); representative diagrams follow.

| Operation group | Entry and outcome | Diagram or evidence | Failure and recovery coverage |
| --------------- | ----------------- | ------------------- | ----------------------------- |
| Sign-in | User picks login type → matching login activity → authenticated session | Sequence below | `LOGIN_FAILED`/`RE_LOGIN_REQUIRED` posted to auth `LiveData` |
| Call lifecycle | Incoming/outgoing call → observer fan-out → UI updates | Sequence below | `onDisconnected` removes call from storage |
| Async events (message/space/membership/calendar) | SDK observer → `LiveData` post → screen refresh | `WebexRepository.set*Observer` | Event-specific; no retry in app |

```mermaid
sequenceDiagram
  actor User
  participant LA as LoginActivity
  participant App as KitchenSinkApp
  participant Repo as WebexRepository
  participant SDK as Webex SDK
  User->>LA: select login type
  LA->>App: loadKoinModules(type)
  App->>Repo: (Koin singleton constructed)
  Repo->>SDK: webex.delegate = this / authDelegate = this
  LA->>LA: startActivity(<Type>LoginActivity)
  SDK-->>Repo: onLoginFailed() (on failure)
  Repo-->>LA: authLiveData.postValue(LOGIN_FAILED)
```

```mermaid
sequenceDiagram
  participant SDK as Webex SDK
  participant Repo as WebexRepository
  participant Obs as App CallObserver(s)
  SDK->>Repo: onIncomingCall(call)
  Repo->>Repo: CallObjectStorage.addCallObject + registerCallObserver
  SDK-->>Repo: WxCallObserver.onConnected/onMediaChanged/...
  Repo->>Obs: fan-out to _callObservers[callId]
  SDK-->>Repo: onDisconnected(event)
  Repo->>Repo: CallObjectStorage.removeCallObject
```

## Class and component relationships

```mermaid
classDiagram
  KitchenSinkApp --> WebexRepository : loads via Koin
  WebexModule --> WebexRepository : provides
  WebexModule --> WebexViewModel : provides
  WebexRepository --> Webex : wraps
  WebexRepository ..|> WebexUCLoginDelegate
  WebexRepository ..|> WebexAuthDelegate
  WebexRepository *-- WxCallObserver : inner class
  WebexViewModel --> WebexRepository : uses
```

## Use cases and flows

| Use case | Actor or caller | Primary steps and outcome     | Failure or boundary behavior | Evidence                  |
| -------- | --------------- | ----------------------------- | ---------------------------- | ------------------------- |
| `UC-001` Sign in | End user | Choose OAuth/JWT/Access Token → load modules → open login activity → authenticated | Failure posts `LOGIN_FAILED` | `auth/LoginActivity.kt`, `WebexRepository.onLoginFailed` |
| `UC-002` Receive incoming call | Webex service | SDK `onIncomingCall` → store call → register observer → notify listeners | `onDisconnected` clears stored call | `WebexRepository.registerIncomingCallListener` |
| `UC-003` Observe space/message events | End user | Set observer → SDK event → `LiveData` post → UI updates | Event-specific | `WebexRepository.setSpaceObserver`/`setMessageObserver` |
| `UC-004` CUCM login | End user | UC login flow via `WebexUCLoginDelegate` callbacks | `onUCLoginFailed` posts failure event | `WebexRepository` UC callbacks, `cucm/UCLoginActivity` |

### UI use-case flow

Login screen (`LoginActivity`) presents three sign-in buttons plus a FedRAMP
toggle. Selecting OAuth prompts for an email (`showDialogForInputEmail`) before
starting `OAuthWebLoginActivity`; JWT and Access Token start their activities
directly. Loading/empty/error states beyond the login-failure text view are
`[NEEDS HUMAN INPUT]`. Accessibility behavior is `[NEEDS HUMAN INPUT]`.

### Cross-boundary use-case flow

All Webex operations cross into the SDK, which in turn calls Webex cloud
services over the network. The app does not manage transport, ordering, retry,
or timeouts directly; it consumes SDK `CompletionHandler` results and observer
callbacks. FCM push crosses the Firebase boundary into `KitchenSinkFCMService`.
Exact ordering/retry guarantees are owned by the SDK — `[NEEDS HUMAN INPUT]` for
app-level expectations.

## Client state model

| State or slice | Owner      | Initial state | Transition triggers | Reset or persistence boundary |
| -------------- | ---------- | ------------- | ------------------- | ----------------------------- |
| Active call (`currentCallId`, mute/video/share flags) | `WebexRepository` | null / defaults | SDK call observer callbacks | `clearCallData()` |
| UC login (`isUCServerLoggedIn`, `ucServerConnectionStatus`) | `WebexRepository` | `false` / `Idle` | `WebexUCLoginDelegate` callbacks | Reset on logout |
| Event streams (`_callingLiveData`, `_messageEventLiveData`, …) | `WebexRepository` | null | Observer registration / SDK events | Nulled in `clearCallData`/`clearSpaceData` |
| Login type / email / FedRAMP toggle | `SharedPrefUtils` | unset | User selection | Persisted in `SharedPreferences` |
| `isKoinModulesLoaded`, `inForeground` | `KitchenSinkApp` (companion) | `false` | Module load; lifecycle events | Process lifetime |

## Concurrency and reactive flow

- Execution model: SDK observer callbacks (arbitrary threads) + RxJava 2 streams + Android `LiveData`; UI updates via `postValue`.
- Ordering guarantees: not defined at app level; owned by the SDK. `[NEEDS HUMAN INPUT]`.
- Idempotency and retry: incoming-call listeners keyed by type (`_incomingCallListeners`); SDK observer registered once per call. No app-level retry.
- Shared-state protection: `setCallObserver` is `@Synchronized`; `_callObservers`/`_incomingCallListeners` are mutated under app control.
- Blocking restrictions: do not block callback threads; marshal to `LiveData`.

## State machine

Login-type selection and call lifecycle are the two non-trivial state flows.

```mermaid
stateDiagram-v2
  [*] --> ChooseLoginType
  ChooseLoginType --> OAuth: OAuth (email prompt)
  ChooseLoginType --> JWT: JWT
  ChooseLoginType --> AccessToken: Access Token
  OAuth --> Authenticated: success
  JWT --> Authenticated: success
  AccessToken --> Authenticated: success
  OAuth --> LoginFailed: onLoginFailed
  JWT --> LoginFailed: onLoginFailed
  AccessToken --> LoginFailed: onLoginFailed
  Authenticated --> ReLoginRequired: onReLoginRequired
  ReLoginRequired --> ChooseLoginType
```

## UI flow

| Screen or state | Entry condition | User action | Next state | Loading, empty, error, and accessibility behavior |
| --------------- | --------------- | ----------- | ---------- | ------------------------------------------------- |
| `LoginActivity` (launcher) | App start | Tap OAuth / JWT / Access Token; toggle FedRAMP | Matching login activity | OAuth first shows `showDialogForInputEmail`; login failure shown via a text view; other loading/empty states and accessibility are `[NEEDS HUMAN INPUT]` |
| `OAuthWebLoginActivity` / `JWTLoginActivity` / `AccessTokenLoginActivity` | Login type selected | Complete sign-in | Authenticated home | Auth failure posts `LOGIN_FAILED`; recovery returns to `LoginActivity`; accessibility `[NEEDS HUMAN INPUT]` |
| Authenticated home / feature screens (Call, Messaging, Search, Webhooks, …) | Successful sign-in | Navigate to a feature Activity | Feature screen | Session loss posts `RE_LOGIN_REQUIRED` and returns to login; per-screen loading/empty/error states are `[NEEDS HUMAN INPUT]` |

## Caller-visible failure modes

| Condition   | Signal or result | Caller behavior | Retry or recovery | Evidence |
| ----------- | ---------------- | --------------- | ----------------- | -------- |
| Login failed | `LOGIN_FAILED` on auth `LiveData` | Screen shows failure, returns to login | User retries login | `WebexRepository.onLoginFailed` |
| Session expired | `RE_LOGIN_REQUIRED` on auth `LiveData` | Prompt re-login | User re-authenticates | `WebexRepository.onReLoginRequired` |
| UC login failed | `UCCallEvent.OnUCLoginFailed` with reason | UC screen shows reason | User retries | `WebexRepository.onUCLoginFailed` |
| Stop-share failed | `_stopShareLiveData` posts `false` | UI reflects failure | Retry stop-share | `WebexRepository.stopShare` |
| Call disconnected | `WxCallObserver.onDisconnected` | Call removed from storage | Start a new call | `WebexRepository.WxCallObserver.onDisconnected` |

## Pitfalls and constraints

- Only one WebexSDK flavor dependency may be active per build variant (`app/build.gradle`); mixing them breaks the build.
- `WebexRepository` sets itself as the SDK `delegate`/`authDelegate` in `init`; constructing more than one instance would reassign delegates. Keep it a Koin singleton.
- Observer registration must go through `setCallObserver` (synchronized) to avoid duplicate SDK registration and lost callbacks.
- Credentials are compiled from `local.properties`; empty defaults mean an unconfigured build silently has blank credentials.

## Module-specific rules

<!-- Unresolved profile value: module.module_specific_conventions -->

- `[NEEDS HUMAN INPUT]` — whether the app module has conventions beyond the repo-wide [`RULES.md`](../../docs/RULES.md) has not been confirmed in assess-only mode.

## Key design trade-off

<!-- Unresolved profile value: module.has_design_tradeoff -->

| Chosen trade-off | Preserved invariant or benefit | Cost or limitation | Decision evidence |
| ---------------- | ------------------------------ | ------------------ | ----------------- |
| `[NEEDS HUMAN INPUT]` | `[NEEDS HUMAN INPUT]` | `[NEEDS HUMAN INPUT]` | Not confirmed in assess-only mode |

## Verification

| Requirement or invariant | Test level | Positive evidence | Negative or boundary evidence | Gap |
| ------------------------ | ---------- | ----------------- | ----------------------------- | --- |
| `MOD-001`..`MOD-007` | Unit | none found (`app/src/test` has only `ExampleUnitTest`) | none found | No behavioral unit/UI tests for auth, call fan-out, or flavor wiring |

The current test suite is a placeholder (`app/src/test/.../ExampleUnitTest.kt`)
plus an instrumented scaffold in `app/src/androidTest`. Behavior above is
verified from source, not tests; adding characterization tests for sign-in and
call fan-out is the highest-value coverage gap.
