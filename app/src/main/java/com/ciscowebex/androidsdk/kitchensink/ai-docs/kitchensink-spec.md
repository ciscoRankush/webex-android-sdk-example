# kitchensink (core / app shell) — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them. Load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `kitchensink-core` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/` (top-level files: `KitchenSinkApp.kt`, `WebexRepository.kt`, `WebexViewModel.kt`, `WebexModule.kt`, `HomeActivity.kt`, `BaseActivity.kt`, service classes) |
| Parent spec | — (top-level module) |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-05T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement cites concrete source evidence using `file path`. This is an assess-only Stage-0
draft: unresolved confirmations are marked `[NEEDS HUMAN INPUT]` or recorded as config-fallback
assumptions (not human-verified). Test evidence is thin (sample tests only); WHY is drawn from code and
usage.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Real code (`KitchenSinkApp.kt`, `WebexRepository.kt`, `WebexViewModel.kt`, `WebexModule.kt`) | overview / architecture | used | placed into Overview, Design Overview, Public Surface, Data Flow, Sequence |
| `README.md` (native) | overview | reference-only | integration/usage notes linked from `GETTING_STARTED.md` |

## Overview
The core module is the application shell and the shared integration point with the Webex Android SDK.
`KitchenSinkApp` (the `Application`) initializes Firebase, starts Koin, and loads/unloads the DI object
graph per selected `LoginType`. `WebexRepository` is the single facade over the SDK: it holds the
app's mutable call/media state, registers all SDK observers (spaces, memberships, messages, calendar
meetings, calls, incoming calls, auth/UC delegates), and re-publishes those callbacks to the UI as
`LiveData`. `WebexViewModel` exposes call/media/share/UC operations to the calling and home screens.

A maintainer should start at `KitchenSinkApp.loadKoinModules` (what is wired), then `WebexRepository`
(how SDK events flow), then `WebexViewModel` (what operations the UI can invoke).

## Purpose / Responsibility
Owns app bootstrap, dependency-injection wiring, and the shared Webex SDK facade/observer fan-out; does
NOT own individual capability screens (auth, calling, messaging, etc.) — those are separate modules that
consume this core.

## Stack
Kotlin 2.1.20, Android (compileSdk 34), Koin DI, RxJava2, AndroidX LiveData/Lifecycle, Firebase. Build
target: the `:app` module (`app/build.gradle`).

## Folder / Package Structure
```
app/src/main/java/com/ciscowebex/androidsdk/kitchensink/
├── KitchenSinkApp.kt        # Application: Firebase init, Koin start, per-LoginType module load/unload
├── WebexRepository.kt       # SDK facade: call/media state + observer registration & fan-out
├── WebexViewModel.kt        # call/media/share/UC operations exposed as LiveData
├── WebexModule.kt           # Koin webexModule: WebexRepository, RingerManager, WebexViewModel
├── HomeActivity.kt          # main hub routing to capability screens
├── BaseActivity.kt / BaseViewModel.kt  # shared bases
├── *Service.kt              # CallRejectService, KitchenSinkForegroundService, CallManagementService
├── auth/ calling/ messaging/ person/ search/ webhooks/ extras/ cucm/ setup/ firebase/  # child modules
└── utils/                   # SharedPrefUtils, CallObjectStorage, Constants, helpers
```

## Sub-modules
| Sub-module | Responsibility | Manifest coverage state | Spec |
|---|---|---|---|
| `.../kitchensink/auth/` | OAuth / JWT / AccessToken login + FedRAMP | Partial | `../auth/ai-docs/auth-spec.md` |
| `.../kitchensink/calling/` | Calls, media, captions, calendar meetings | Partial | `../calling/ai-docs/calling-spec.md` |
| `.../kitchensink/messaging/` | Spaces, teams, memberships, composer | Partial | `../messaging/ai-docs/messaging-spec.md` |
| `.../kitchensink/person/` | People CRUD | Untracked | No canonical spec (Untracked) |
| `.../kitchensink/search/` | Space search + call history | Untracked | No canonical spec (Untracked) |
| `.../kitchensink/webhooks/` | Webhook CRUD | Untracked | No canonical spec (Untracked) |
| `.../kitchensink/extras/` | Token + crash diagnostics | Untracked | No canonical spec (Untracked) |
| `.../kitchensink/cucm/` | Cisco CUCM/UC login | Untracked | No canonical spec (Untracked) |
| `.../kitchensink/setup/` | Media setup | Untracked | No canonical spec (Untracked) |
| `.../kitchensink/firebase/` | FCM push | Untracked | No canonical spec (Untracked) |

Scope rule: every section below describes the core module only. Behavior owned by a sub-module is in
that sub-module's spec and referenced here by contract id — never duplicated.

## Key Files (source of truth)
| File | Holds |
|---|---|
| `KitchenSinkApp.kt` | which Koin modules load per `LoginType`; app lifecycle/foreground tracking |
| `WebexRepository.kt` | canonical SDK event enums (`CallEvent`, `SpaceEvent`, `MessageEvent`, …), observer registration, call/media state |
| `WebexViewModel.kt` | operations + `LiveData` the UI subscribes to |
| `utils/CallObjectStorage.kt` | synchronized in-memory registry of active `Call` objects |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `core.webexRepository` | SDK (internal) | `WebexRepository` | SDK facade + observer fan-out | internal; all capability modules depend on it | `WebexRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `core.webexViewModel` | SDK (internal) | `WebexViewModel` | call/media/share/UC operations as `LiveData` | internal | `WebexViewModel.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `core.koinModules` | SDK (internal) | `loadKoinModules(LoginType)` / `unloadKoinModules()` | load/tear-down the per-login object graph | internal | `KitchenSinkApp.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Changing the facade signature requires updating every dependent capability module in the same change.

## Requires (dependencies)
- Webex Android SDK: `Webex`, `Phone`, `Call`/`CallObserver`, `Spaces`, `Messages`, `Memberships`,
  `CalendarMeetings`, `Authenticator`, `WebexUCLoginDelegate`, `WebexAuthDelegate` (`WebexRepository.kt`).
- Firebase (`FirebaseApp.initializeApp` in `KitchenSinkApp.kt`).
- Koin (`startKoin`, `loadKoinModules`, `unloadKoinModules`).

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `CORE-R-001` | On app start, initialize Firebase and start Koin before any capability screen loads. | Capabilities are Koin-injected and push/crash reporting depend on Firebase. | `KitchenSinkApp.onCreate` | None found | — | PRESENT |
| `CORE-R-002` | Load the Koin object graph as a function of the selected `LoginType` (JWT/AccessToken/OAuth), and unload it symmetrically. | The active authenticator differs per login flow; unbalanced load/unload leaks modules. | `KitchenSinkApp.loadKoinModules`/`unloadKoinModules` | None found | assumes `loadModules()` is called after login-type is set | PRESENT |
| `CORE-R-003` | Centralize SDK observer registration in `WebexRepository` and fan a single SDK callback out to multiple UI observers. | Multiple screens observe one call/space; direct SDK registration would conflict. | `WebexRepository.setCallObserver`, `WxCallObserver` | None found | — | PRESENT |
| `CORE-R-004` | Track active `Call` objects in a synchronized in-memory store keyed by call id; remove on disconnect. | Incoming/associated calls must be resolvable by id across screens and cleaned up to avoid leaks. | `utils/CallObjectStorage.kt`, `WxCallObserver.onDisconnected` | None found | — | PRESENT |
| `CORE-R-005` | Reset call/media state (`clearCallData`) at end of call. | Stale call flags corrupt the next call's UI. | `WebexRepository.clearCallData` | None found | — | PRESENT |

## Design Overview
The core follows MVVM + Repository. `WebexModule` (Koin) provides `WebexRepository`, `RingerManager`,
and `WebexViewModel` as singletons/viewmodels. `WebexRepository` implements the SDK's
`WebexUCLoginDelegate` and `WebexAuthDelegate`, so UC-login and auth callbacks (re-login required,
login failed, UC server state) enter here and are re-published via `_ucLiveData`/`_authLiveDataList`.
For calls, `WebexRepository` installs one `WxCallObserver` per call id that iterates a list of
registered `CallObserver`s — the fan-out that lets several UI components observe the same call.

## Data Flow
```mermaid
flowchart LR
  UI[Capability UI] --> VM[WebexViewModel]
  VM --> REPO[WebexRepository]
  REPO -->|CompletionHandler| SDK[Webex SDK]
  SDK -.observer callback.-> REPO
  REPO -.LiveData.-> VM
  VM -.observe.-> UI
```
Transport is in-process Kotlin calls to the SDK plus SDK observer callbacks; results are bridged to the
main thread via `LiveData`.

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| App start + module load | "Startup & login-type module load" | login-type absent → `loadModules` returns false |
| SDK event fan-out | "Call observer fan-out" | disconnect removes the call from storage |

```mermaid
sequenceDiagram
  participant App as KitchenSinkApp
  participant Koin
  participant Login as LoginActivity
  App->>App: onCreate (FirebaseApp.init, startKoin)
  Login->>App: loadKoinModules(LoginType)
  App->>Koin: loadKoinModules([webexModule, loginModule, callModule, ...])
  Note over App: isKoinModulesLoaded = true
```
```mermaid
sequenceDiagram
  participant SDK as Webex SDK
  participant Repo as WebexRepository
  participant Obs as Registered CallObservers
  SDK-->>Repo: WxCallObserver.onConnected/onMediaChanged/...
  Repo->>Obs: forEach observer -> forward event
  SDK-->>Repo: onDisconnected
  Repo->>Repo: CallObjectStorage.removeCallObject(callId)
```

## Class / Component Relationships
```mermaid
classDiagram
  class KitchenSinkApp
  class WebexRepository
  class WebexViewModel
  class WxCallObserver
  class CallObjectStorage
  KitchenSinkApp --> WebexRepository : provides via Koin
  WebexViewModel --> WebexRepository : delegates
  WebexRepository *-- WxCallObserver : inner, per callId
  WebexRepository --> CallObjectStorage : stores active calls
```
`WebexViewModel` proxies many properties (call capability, scaling mode, stream mode, current call id)
straight through to `WebexRepository`, so the repository remains the single state owner.

## Use Cases
- **UC-1 Start app and enter a login flow:** app launches → `KitchenSinkApp.onCreate` inits Firebase +
  Koin → `LoginActivity` selects a `LoginType` and calls `loadKoinModules`. Evidence:
  `KitchenSinkApp.kt`, `auth/LoginActivity.kt`.
- **UC-2 Observe a live call across screens:** a screen calls `WebexRepository.setCallObserver(call, obs)`
  → repository registers a single `WxCallObserver` and forwards events to all observers. Evidence:
  `WebexRepository.setCallObserver`.

## State Model
The core holds in-memory session/call state: mutable flags on `WebexRepository` (`currentCallId`,
`isSendingAudio`, `isLocalVideoMuted`, `doMuteAll`, `callCapability`, video/stream modes), observer maps
(`_callObservers`, `_incomingCallListeners`), and per-event `MutableLiveData`. `CallObjectStorage` holds
the active `Call` set. Triggers: SDK events mutate state and post `LiveData`; `clearCallData()` resets
call state. Evidence: `WebexRepository.kt`, `utils/CallObjectStorage.kt`.

## Concurrency & Reactive Flow
SDK callbacks arrive asynchronously; Repositories bridge them via RxJava and the core posts to
`LiveData` (`postValue`) for main-thread delivery. Shared call state is guarded: `setCallObserver` is
`@Synchronized` and `CallObjectStorage` methods use `synchronized(this)`. Observer add/remove must be
balanced (`removeCallObserver`, `clearCallObservers`) to avoid leaks; the same event may fan out to
multiple observers, so forwarding must be side-effect-safe. Evidence: `WebexRepository.kt`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| SDK auth requires re-login | `WebexAuthDelegate.onReLoginRequired` → `RE_LOGIN_REQUIRED` on auth live data | UI prompts re-login |
| SDK login failed | `onLoginFailed` → `LOGIN_FAILED` | UI shows failure, returns to login |
| UC login failed | `onUCLoginFailed(reason)` → `_ucLiveData` | UI surfaces reason |
| Crash reporting init throws | caught in `buildCrashEnabledWebex` | logged; app continues |

## Pitfalls
- Unbalanced `loadKoinModules`/`unloadKoinModules` leaks the object graph across login-type switches.
- Registering a `CallObserver` directly on the SDK (bypassing `WebexRepository`) breaks the fan-out and
  can drop events for other screens.
- Forgetting `clearCallData()` leaves stale call flags that corrupt the next call's UI.

## Key Design Trade-off
A single `WebexRepository` facade with observer fan-out and reflection-free centralized state is chosen
over per-screen SDK wiring: it preserves consistent event delivery to multiple observers (the invariant)
at the cost of a large, central, mutable class that every capability depends on. `[NEEDS HUMAN INPUT]`
to confirm this is an intentional, documented design choice rather than accretion.

## Test-Case Strategy (module)
The repo ships only a sample unit test; the core has no dedicated tests yet. Recommended: unit-test
`CallObjectStorage` add/remove/get (positive) and remove-of-absent (negative); test that
`loadModules()` returns false when no login-type pref is set.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `CORE-R-002` | None found | no test for module load/unload symmetry |
| `CORE-R-004` | None found | no test for `CallObjectStorage` lifecycle |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
