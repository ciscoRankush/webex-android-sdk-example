# kitchensink-core — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them.

## Metadata
| Field | Value |
|---|---|
| Module id | `kitchensink-core` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/` (root files: `KitchenSinkApp.kt`, `WebexRepository.kt`, `WebexViewModel.kt`, `WebexModule.kt`, `BaseViewModel.kt`) |
| Parent spec | — |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-03T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement cites concrete source evidence using `file path`. This is an assess-only draft; code is the source of truth. Unresolved judgment calls are marked `[NEEDS HUMAN INPUT]`.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Application core Kotlin sources | overview / architecture | used | Placed into Overview, Design, Data Flow, Sequence, and Requirements below |
| `README.md` | overview | reference-only | Integration/usage guidance; not an intent spec |

## Overview
This module is the application core of the Kitchen Sink sample. It owns the app lifecycle and the single Cisco Webex SDK integration point. `KitchenSinkApp` (the `Application`) initializes Firebase, starts Koin, observes process lifecycle, and — crucially — loads a login-type-specific set of feature Koin modules on demand (`KitchenSinkApp.kt`).

`WebexRepository` is the hub: it wraps the `Webex` SDK instance, implements the SDK's `WebexUCLoginDelegate` and `WebexAuthDelegate`, and defines the app-wide enums and `LiveData` event types (`CallEvent`, `CallLiveData`, `SpaceEvent`, `MessageEvent`, etc.) that feature modules observe (`WebexRepository.kt`). `WebexViewModel` exposes SDK operations to the UI, bridging SDK completion callbacks (`WebexRepository.kt`, `WebexViewModel.kt`). `BaseViewModel` provides RxJava subscription lifecycle management via `autoDispose()` (`BaseViewModel.kt`).

A maintainer should start at `KitchenSinkApp.loadKoinModules(type)` to understand how features are wired, then `WebexRepository` to see how the app talks to the SDK.

## Purpose / Responsibility
Owns application bootstrap and the single Webex SDK seam: DI wiring, the `Webex` instance, SDK auth/UC delegates, and the shared event/state vocabulary. It does NOT own any single feature's UI or flow — those live in the feature modules.

## Stack
Kotlin 2.1.20, Android `Application`/`ViewModel`, Koin DI, RxJava2, Firebase (`FirebaseApp.initializeApp`). Build target: `:app` module (`app/build.gradle`).

## Folder / Package Structure
```
app/src/main/java/com/ciscowebex/androidsdk/kitchensink/
├── KitchenSinkApp.kt      # Application; Koin start + per-login-type module loading; process lifecycle
├── WebexRepository.kt     # SDK hub; WebexUCLoginDelegate + WebexAuthDelegate; shared enums/LiveData
├── WebexViewModel.kt      # exposes SDK operations to UI
├── WebexModule.kt         # Koin module: WebexRepository, RingerManager, WebexViewModel
├── BaseViewModel.kt       # RxJava CompositeDisposable + autoDispose()
└── (feature packages)     # auth/, calling/, messaging/, … (own specs / Untracked)
```

## Sub-modules
| Sub-module | Responsibility | Manifest coverage state | Spec |
|---|---|---|---|
| `auth/` | Login flows | Partial | `auth/ai-docs/auth-spec.md` |
| `calling/` | Call UI + control | Untracked | `calling/ai-docs/calling-spec.md` |
| `messaging/` | Spaces/teams/messages | Untracked | `messaging/ai-docs/messaging-spec.md` |
| `person/`, `search/`, `webhooks/`, `firebase/`, `cucm/`, `setup/`, `utils/` | see registry | Untracked | No canonical spec yet |

Scope rule: every section below describes the core module only; feature behavior belongs to the sub-module specs and is referenced, not restated.

## Key Files (source of truth)
| File | Holds |
|---|---|
| `KitchenSinkApp.kt` | Koin start; `loadKoinModules(type)` module lists per `LoginType`; `unloadKoinModules()` |
| `WebexRepository.kt` | `webex: Webex`; UC/auth delegates; app-wide enums and `CallLiveData` |
| `WebexModule.kt` | Koin DI registrations; `buildCrashEnabledWebex` |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `kitchensink-core.loadKoinModules` | SDK (internal) | `KitchenSinkApp.loadKoinModules(type: LoginType)` | Load feature DI modules for a login type | internal to app | `KitchenSinkApp.kt` | `../../../../../../../../ai-docs/CONTRACTS.md` |
| `kitchensink-core.webexRepository` | SDK (internal) | `WebexRepository(webex)` | Single SDK access hub | internal to app | `WebexRepository.kt` | `../../../../../../../../ai-docs/CONTRACTS.md` |

Internal Surface — internal use only. The app exposes no external API; the real external contract is the consumed Webex SDK (see root `CONTRACTS.md`).

Compatibility notes:
- Module lists in `loadKoinModules`/`unloadKoinModules` must stay in sync, or unload leaks modules (`KitchenSinkApp.kt`).

## Requires (dependencies)
- Cisco Webex Android SDK (`com.ciscowebex:webexsdk*` 3.16.3) — the `Webex`, authenticators, and feature clients.
- Koin 2.2.3 (DI), RxJava2 (async bridging), Firebase (init at startup).

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `KSC-R-001` | On app create, initialize Firebase and start Koin with Android context. | SDK crash reporting/analytics and DI must be ready before any feature loads. | `KitchenSinkApp.kt` (`onCreate`) | None found | — | PRESENT |
| `KSC-R-002` | Load a feature-module set that depends on the selected login type (JWT/AccessToken/OAuth). | Only the modules relevant to the auth path should be active. | `KitchenSinkApp.kt` (`loadKoinModules`) | None found | — | PRESENT |
| `KSC-R-003` | `unloadKoinModules()` must unload exactly the modules that may have been loaded. | Prevent leaked/duplicate DI definitions across login switches. | `KitchenSinkApp.kt` (`unloadKoinModules`) | None found | Load/unload lists maintained by hand | PRESENT |
| `KSC-R-004` | `WebexRepository` is the single owner of the `Webex` instance and its auth/UC delegates. | Centralizes SDK access; features observe shared event types. | `WebexRepository.kt` | None found | — | PRESENT |
| `KSC-R-005` | SDK crash reporting is enabled when building the `Webex` instance, tolerating failure. | Improve diagnostics without crashing the sample on setup error. | `WebexModule.kt` (`buildCrashEnabledWebex`) | None found | — | PRESENT |
| `KSC-R-006` | ViewModels clear RxJava subscriptions on `onCleared` via `autoDispose()`. | Avoid leaks/callbacks after the ViewModel dies. | `BaseViewModel.kt` | None found | — | PRESENT |

## Design Overview
The core is intentionally a thin composition root. `KitchenSinkApp` defers most wiring to Koin and only loads feature modules once the login type is known, so the app can present a login screen before committing to a feature graph. `WebexRepository` concentrates the SDK dependency behind one class implementing the SDK's delegate interfaces, which lets features subscribe to a shared, typed event vocabulary (`CallLiveData`, `SpaceEvent`, …) rather than each touching the SDK's callback surface directly. RxJava is used to adapt the SDK's `CompletionHandler` callback style into observable streams consumed by ViewModels.

## Data Flow
```mermaid
flowchart LR
  App[KitchenSinkApp onCreate] --> Koin[startKoin]
  Login[LoginType chosen] --> Load[loadKoinModules type]
  Load --> VMs[feature ViewModels]
  VMs --> WR[WebexRepository]
  WR --> SDK[Webex SDK]
  SDK -- delegate callbacks --> WR
  WR -- LiveData events --> VMs
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| App bootstrap + module loading | Startup sequence | `loadModules()` returns false when login type unknown |

This module has one primary operation group (bootstrap/wiring); feature operations are covered in feature specs.

```mermaid
sequenceDiagram
  participant OS as Android
  participant App as KitchenSinkApp
  participant Koin
  participant Login as LoginActivity
  OS->>App: onCreate()
  App->>App: FirebaseApp.initializeApp
  App->>Koin: startKoin { androidContext }
  OS->>Login: launch
  Login->>App: loadKoinModules(loginType)
  alt login type known
    App->>Koin: loadKoinModules(list for type)
    Koin-->>App: modules loaded (isKoinModulesLoaded=true)
  else unknown
    App-->>Login: loadModules() == false
  end
```

## Class / Component Relationships
```mermaid
classDiagram
  class KitchenSinkApp
  class WebexRepository
  class WebexViewModel
  class BaseViewModel
  KitchenSinkApp --> WebexRepository : loads via Koin
  WebexViewModel --> WebexRepository : uses
  WebexViewModel --|> BaseViewModel
  WebexRepository ..|> WebexUCLoginDelegate
  WebexRepository ..|> WebexAuthDelegate
```
`WebexRepository` implements the SDK delegate interfaces; ViewModels extend `BaseViewModel` for disposal and depend on the repository.

## Use Cases
- **UC-1 Cold start:** OS launches app → `KitchenSinkApp.onCreate` inits Firebase + Koin → `LoginActivity` decides login type → modules loaded. Evidence: `KitchenSinkApp.kt`, `auth/LoginActivity.kt`.
- **UC-2 Switch/clear session:** unload feature modules on logout. Evidence: `KitchenSinkApp.unloadKoinModules`.

## State Model
Process-level flags on `KitchenSinkApp.Companion` (`inForeground`, `isKoinModulesLoaded`, `isUCSSOLogin`) reflect lifecycle and DI state; `WebexRepository` holds transient call/session flags (`currentCallId`, `isSendingAudio`, …). These are in-memory only. Evidence: `KitchenSinkApp.kt`, `WebexRepository.kt`.

## Concurrency & Reactive Flow
SDK `CompletionHandler` callbacks are adapted to RxJava `Single`/`Observable` and observed on the main thread; `BaseViewModel.autoDispose()` ties subscriptions to ViewModel lifecycle. Process-lifecycle callbacks (`ON_START`/`ON_STOP`) toggle `inForeground`. Keep SDK callback handling non-blocking. Evidence: `BaseViewModel.kt`, `KitchenSinkApp.kt`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Crash-reporting enable throws | logged, swallowed | Continue building `Webex` (`WebexModule.kt`) |
| Login type unknown at module load | `loadModules()` returns `false` | Caller aborts (e.g. FCM service returns) (`KitchenSinkApp.kt`) |

## Pitfalls
- `loadKoinModules`/`unloadKoinModules` lists are maintained by hand; a mismatch leaks or fails to unload a module (`KitchenSinkApp.kt`).
- `instance` is set in `attachBaseContext`; using `KitchenSinkApp.instance` before that point is unsafe.

## Module Do's / Don'ts
- DO route all SDK access through `WebexRepository`.
- DON'T add a feature module to `loadKoinModules` without also adding it to `unloadKoinModules`.

## Key Design Trade-off
Login-type-driven, lazy Koin module loading trades a small amount of wiring complexity for the ability to show the login UI before committing to a feature graph and to swap graphs on auth changes. It preserves the invariant that only one authenticated `Webex` graph is active at a time. Evidence: `KitchenSinkApp.loadKoinModules`.

## Test-Case Strategy (module)
Composition-root logic (module load/unload correctness) is best covered by instrumented tests; none exist yet.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `KSC-R-002` module loading per login type | None found | Add a test asserting the loaded module set per `LoginType` |
| `KSC-R-003` unload symmetry | None found | Add a test asserting load/unload lists match |

## Traceability
- Repo architecture: `../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
