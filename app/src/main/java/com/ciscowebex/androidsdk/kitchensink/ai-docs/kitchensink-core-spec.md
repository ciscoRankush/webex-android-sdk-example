# kitchensink (core) — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `kitchensink-core` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/` (top-level files) |
| Parent spec | — |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-04T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement cites concrete `file path` evidence. Test evidence is preferred for WHY; the committed test surface is minimal (`app/src/test/java/.../ExampleUnitTest.kt`), so most WHY comes from code and usage. This is an assess-only baseline; unresolved judgment calls are marked `[NEEDS HUMAN INPUT]`.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Repository source code | overview / architecture / API | used | Content placed across sections by meaning |
| `README.md` (native) | overview | reference-only | Integration/usage notes summarized in Overview; native doc retained in place |

## Overview
The core of `kitchensink` is the application scaffolding that every feature module depends on. It owns the application lifecycle (`KitchenSinkApp`), the single Webex SDK facade (`WebexRepository`), the shared UI-facing view model (`WebexViewModel`), and the Koin dependency-injection graph that wires feature repositories and view models. A maintainer working anywhere in the app starts here to understand how the `Webex` instance is created, how SDK observers are registered, and how asynchronous SDK events reach the UI.

`WebexRepository` is the hub: it holds the `Webex` object, implements `WebexUCLoginDelegate` and `WebexAuthDelegate`, registers space/membership/message/calendar/call observers, tracks in-flight call objects and observers, and re-publishes SDK events as Android `LiveData`. `WebexViewModel` extends `BaseViewModel` and exposes the repository's event streams plus call-control operations to the UI (`WebexViewModel.kt`).

Dependency injection is provided by Koin. `KitchenSinkApp.onCreate` starts Koin and, once the login type is known, `loadKoinModules(type)` registers the module list (`mainAppModule`, `webexModule`, an auth-specific Webex module, and the feature modules). The Webex instance itself is built per authenticator via `buildCrashEnabledWebex` (`WebexModule.kt`, `JWTWebexModule.kt`).

## Purpose / Responsibility
Owns app bootstrap, the Webex SDK facade/event fan-out, and the DI graph. It does NOT implement feature behavior (calling, messaging, etc.) — those live in the child feature modules and are referenced here by contract id.

## Stack
Kotlin 2.1.20 on JVM 17; AndroidX `Application`/`ViewModel`/`LiveData`/`ProcessLifecycleOwner`; Koin for DI; Firebase for init/crash reporting; the Cisco Webex Android SDK as the capability provider (`buildSrc/.../Versions.kt`, `app/build.gradle`, `KitchenSinkApp.kt`).

## Folder / Package Structure
```
app/src/main/java/com/ciscowebex/androidsdk/kitchensink/
├── KitchenSinkApp.kt        # Application: Firebase + Koin startup, lifecycle, module load/unload
├── WebexRepository.kt       # SDK facade: observers, call tracking, LiveData event streams
├── WebexViewModel.kt        # Shared UI view model over WebexRepository + Webex
├── WebexModule.kt           # Koin: WebexRepository, RingerManager, WebexViewModel
├── JWTWebexModule.kt        # Koin: builds Webex with JWTAuthenticator
├── (AccessToken/OAuth Webex modules, MainAppModule)  # Koin factories for other auth types
├── auth/ · calling/ · messaging/ · person/ · search/ · webhooks/ · extras/ · firebase/  # feature sub-modules
└── utils/                   # SharedPrefUtils, Constants, CallObjectStorage, helpers
```

## Sub-modules
| Sub-module | Responsibility | Manifest coverage state | Spec |
|---|---|---|---|
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/` | Login flows (JWT/OAuth/token) | Untracked | `auth/ai-docs/auth-spec.md` |
| `.../kitchensink/calling/` | Call control, captions, calendar meetings | Untracked | `calling/ai-docs/calling-spec.md` |
| `.../kitchensink/messaging/` | Spaces, teams, memberships, composer | Untracked | `messaging/ai-docs/messaging-spec.md` |
| `.../kitchensink/person/` | People CRUD | Untracked | `person/ai-docs/person-spec.md` |
| `.../kitchensink/search/` | Space filter + call history | Untracked | `search/ai-docs/search-spec.md` |
| `.../kitchensink/webhooks/` | Webhook CRUD | Untracked | `webhooks/ai-docs/webhooks-spec.md` |
| `.../kitchensink/extras/` | Token utilities + crash triggers | Untracked | `extras/ai-docs/extras-spec.md` |
| `.../kitchensink/firebase/` | FCM push handling | Untracked | `firebase/ai-docs/firebase-spec.md` |

Scope rule: every section below describes the core module only. Behavior owned by a sub-module is recorded in that sub-module's spec and referenced by contract id.

## Key Files (source of truth)
| File | Holds |
|---|---|
| `WebexRepository.kt` | The SDK facade, observer registration, call/observer maps, LiveData event streams, UC/auth delegate callbacks |
| `KitchenSinkApp.kt` | App startup, Koin module load/unload per login type, process foreground flags |
| `WebexModule.kt` | `buildCrashEnabledWebex` + core Koin singletons |
| `WebexViewModel.kt` | Shared UI view model surface |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `core.repository` | SDK (internal) | `WebexRepository` methods + LiveData fields | App-wide SDK facade and event source | internal app surface | `WebexRepository.kt` | `../../../../../../../../ai-docs/CONTRACTS.md` |
| `core.viewmodel` | SDK (internal) | `WebexViewModel` | UI bridge to repository/SDK | internal app surface | `WebexViewModel.kt` | `../../../../../../../../ai-docs/CONTRACTS.md` |
| `core.di` | SDK (internal) | Koin `webexModule`/`JWTWebexModule`/… | DI wiring | internal app surface | `WebexModule.kt` | `../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Internal app surface; no external consumer contract. SDK version `3.16.3` is the compatibility anchor.

## Requires (dependencies)
- Cisco Webex Android SDK (`Webex`, `Phone`, `Spaces`, `Memberships`, `Messages`, `CalendarMeetings`, authenticators) — one flavor per build (`app/build.gradle`).
- Koin 2.2.3 (DI); RxJava2; AndroidX Lifecycle; Firebase (init/crash). Version floors in `buildSrc/.../Versions.kt`.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `CORE-R-001` | A single `Webex` instance is created via `buildCrashEnabledWebex` with crash reporting enabled and held by `WebexRepository`. | Centralizes SDK access and crash telemetry for the demo. | `WebexModule.kt`, `WebexRepository.kt` | None found | — | PRESENT |
| `CORE-R-002` | `WebexRepository` registers space/membership/message/calendar observers and re-publishes each SDK event as typed `LiveData`. | Lets UI observe realtime SDK events without touching the SDK directly. | `WebexRepository.kt` (`setSpaceObserver`, `setMembershipObserver`, `setMessageObserver`, `setCalendarMeetingObserver`) | None found | — | PRESENT |
| `CORE-R-003` | Incoming calls are registered once via a single `Phone.IncomingCallListener`, stored in `CallObjectStorage`, and fanned out to all registered per-type listeners. | Prevents duplicate SDK listener registration while supporting multiple UI consumers. | `WebexRepository.kt` (`registerIncomingCallListener`, `setIncomingCallListener`) | None found | — | PRESENT |
| `CORE-R-004` | Koin modules are loaded lazily by login type and unloaded together on logout. | Feature DI must not resolve before an auth context exists. | `KitchenSinkApp.kt` (`loadKoinModules`, `unloadKoinModules`) | None found | — | PRESENT |
| `CORE-R-005` | Call observer registration (`setCallObserver`) is synchronized and reference-counted per call id. | Avoids races on the shared `_callObservers` map across threads. | `WebexRepository.kt` (`@Synchronized setCallObserver`) | None found | — | PRESENT |

## Design Overview
The core follows a facade + observer + DI pattern. `WebexRepository` is the single writer of SDK observer registrations, converting the SDK's callback style into Android `LiveData`/typed events so lifecycle-aware UI can subscribe safely. It also owns a per-call observer registry (`_callObservers`) wrapped by an inner `WxCallObserver` that multiplexes a single SDK `CallObserver` to many app observers — this is why registration is reference-counted and synchronized. `KitchenSinkApp` sequences startup (Firebase → Koin) and defers feature-module loading until the login type is known, keeping DI resolution valid.

## Data Flow
```mermaid
graph TD
    UI[ViewModels/Activities] -->|subscribe| LD[LiveData streams]
    UI -->|operations| WR[WebexRepository]
    WR -->|register observers / calls| SDK[Webex SDK]
    SDK -->|callbacks| WR
    WR -->|postValue| LD
    FCM[KitchenSinkFCMService] -->|processPushNotification| WR
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| App startup + module load | Startup diagram | login-type-unknown path returns without loading modules |
| Incoming call fan-out | Incoming-call diagram | disconnect removes the call from storage |

```mermaid
sequenceDiagram
    participant App as KitchenSinkApp
    participant Koin
    participant Repo as WebexRepository
    App->>App: onCreate (FirebaseApp.initializeApp)
    App->>Koin: startKoin
    App->>App: loadModules() reads login type
    alt login type known
        App->>Koin: loadKoinModules(type)
    else unknown
        App-->>App: return false (no modules loaded)
    end
    Note over Repo: later, on incoming call
    Repo->>Repo: registerIncomingCallListener (once)
    Repo->>Repo: CallObjectStorage.addCallObject + registerCallObserver
    Repo-->>App: fan out to _incomingCallListeners
```

## Class / Component Relationships
```mermaid
classDiagram
    KitchenSinkApp --> WebexRepository : loads via Koin
    WebexRepository --> Webex : holds
    WebexRepository *-- WxCallObserver : inner
    WebexViewModel --> WebexRepository : uses
    WebexViewModel --> Webex : uses
    WebexRepository ..|> WebexUCLoginDelegate
    WebexRepository ..|> WebexAuthDelegate
```
`WebexRepository` composes an inner `WxCallObserver` and implements the SDK's UC-login and auth delegates; `WebexViewModel` depends on both `WebexRepository` and `Webex`.

## Use Cases
- **UC-1 App bootstrap:** process starts → `KitchenSinkApp.onCreate` inits Firebase and Koin → `loadModules()` loads DI per persisted login type. Evidence: `KitchenSinkApp.kt`.
- **UC-2 Observe SDK events:** a feature view model subscribes to `WebexRepository` LiveData → SDK observer fires → event re-published to UI. Evidence: `WebexRepository.kt`, `WebexViewModel.kt`.
- **UC-3 Incoming call routing:** SDK/push signals an incoming call → repository stores + observes it → registered listeners notified. Evidence: `WebexRepository.kt`.

## State Model
- In-memory client state in `WebexRepository`: `currentCallId`/`oldCallId`/`spaceCallId`, media toggles (`isSendingAudio`, `isLocalVideoMuted`, `maxVideoBandwidth`, `scalingMode`, `streamMode`), UC connection status, and the maps `_incomingCallListeners`/`_callObservers`/`participantMuteMap`. Reset via `clearCallData()`/`clearSpaceData()`. Process-level flags live in `KitchenSinkApp` (`inForeground`, `isUCSSOLogin`, `isKoinModulesLoaded`). Evidence: `WebexRepository.kt`, `KitchenSinkApp.kt`.

## Concurrency & Reactive Flow
- SDK callbacks may arrive off the main thread; the repository posts to `MutableLiveData` (`postValue`) for main-thread delivery. `setCallObserver` is `@Synchronized` and reference-counts observers per call id; `onDisconnected` removes the call from `CallObjectStorage`. Consumers must not assume ordering beyond LiveData last-value semantics. Evidence: `WebexRepository.kt`.

## State Machine
```mermaid
stateDiagram-v2
    [*] --> NoModules
    NoModules --> ModulesLoaded : loadKoinModules(type)
    ModulesLoaded --> NoModules : unloadKoinModules()
    ModulesLoaded --> InCall : incoming/outgoing call
    InCall --> ModulesLoaded : onDisconnected / clearCallData
```
Guards: module load requires a known login type; call teardown clears `CallObjectStorage` and call data. Evidence: `KitchenSinkApp.kt`, `WebexRepository.kt`.

## UI Flow
- The core does not own screens directly but launches `LoginActivity` (LAUNCHER) and hosts the shared `WebexViewModel` consumed by feature screens (`HomeActivity`, `CallActivity`, messaging/search activities). Multi-screen navigation is defined in `app/src/main/AndroidManifest.xml`. Detailed per-screen flows live in the feature module specs.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| SDK operation failure (e.g. `stopShare`) | `CompletionHandler` result `isSuccessful=false` → LiveData posts false | UI reflects failure; retry as appropriate |
| Re-login required | `onReLoginRequired` posts `RE_LOGIN_REQUIRED` to all auth LiveData | UI routes to login |
| Login failed | `onLoginFailed` posts `LOGIN_FAILED` | UI shows failure |
| Crash-reporting init failure | `buildCrashEnabledWebex` catches and logs the exception | Webex still returned without crash reporting |

## Pitfalls
- Resolving a feature view model before `loadKoinModules(type)` runs fails DI (`KitchenSinkApp.kt`).
- `WxCallObserver` fans a single SDK observer to many app observers — removing the wrong observer or not clearing on disconnect leaks call state (`WebexRepository.kt` `removeCallObserver`, `clearCallObservers`).
- `KitchenSinkApp.instance` is set in `attachBaseContext`; using `applicationContext()` before that is unsafe.

## Key Design Trade-off
`[NEEDS HUMAN INPUT]` — whether the single-facade `WebexRepository` design (one god-object holding all observers and call state) is a deliberate trade-off vs. per-feature repositories is a developer-judgment call not resolvable from code in this automated assess-only run.

## Test-Case Strategy (module)
Characterize `WebexRepository` event fan-out and call-observer reference counting before modifying them; assert both a positive (observer receives event) and negative (removed observer does not) case. The current committed suite is a placeholder only.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `CORE-R-002` event fan-out | None found | No test for LiveData re-publication |
| `CORE-R-005` synchronized observer registry | None found | No concurrency test |

## Traceability
- Repo architecture: `../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
