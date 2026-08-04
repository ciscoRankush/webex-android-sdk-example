# kitchensink (core session hub) — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them. Load specs on demand per `SPEC_INDEX.md`.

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
Every requirement cites concrete `file path` evidence. This is an assess-only on-ramp: where a claim is
not backed by a test, code is the source of truth and the gap is noted.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Repo source code (core files) | overview / architecture | used | Orientation, session hub, and DI wiring below. |
| `README.md` | overview | reference-only | Integration/usage; no design content migrated. |

## Overview
This is the core of the Kitchen Sink app — the code directly under the `kitchensink/` package, above the
feature packages. It bootstraps the application, wires dependency injection with Koin, and owns the
single shared Webex SDK session that every feature screen depends on.

`KitchenSinkApp` (the `Application`) starts Koin, initializes Firebase, observes the process lifecycle,
and loads/unloads the DI module graph on login/logout. `WebexViewModel` (backed by `WebexRepository`) is
the session hub: it holds the `Webex` instance, registers the SDK's call/message/space/membership/
calendar/auth observers, and republishes results as `LiveData` for the UI. `HomeActivity` is the router
users land on after sign-in; it launches each feature activity. Shared base classes (`BaseViewModel`,
`BaseActivity`) and `utils/` helpers live here too.

Maintainers should start at `KitchenSinkApp.kt` (DI + lifecycle) and `WebexViewModel.kt` (the surface
every feature observes).

## Purpose / Responsibility
Owns app bootstrap, dependency injection, and the shared Webex session/observer hub. It does NOT own any
single feature's screens (those live in the feature packages) and does NOT own persistence.

## Stack
Kotlin 2.1.20 on Android; Koin DI; RxJava2 bridged to AndroidX `LiveData`/`ViewModel`; Firebase. Build via
Gradle `:app` (`app/build.gradle`).

## Folder / Package Structure
```
kitchensink/
├── KitchenSinkApp.kt          # Application: Koin start, Firebase init, module load/unload, lifecycle
├── WebexViewModel.kt          # Session hub ViewModel: Webex instance + LiveData streams
├── WebexRepository.kt         # SDK delegate/observer impl; fans events to the ViewModel
├── WebexModule.kt / *Module   # Koin module definitions (mainAppModule, webexModule, JWT/OAuth/AccessToken)
├── BaseViewModel.kt           # Rx CompositeDisposable + autoDispose()
├── BaseActivity.kt            # Shared activity base
├── HomeActivity.kt            # Post-login router to feature activities
├── CallRejectService.kt / CallManagementService.kt / KitchenSinkForegroundService.kt  # services
├── firebase/                  # FCM service + token registration
└── utils/                     # SharedPrefUtils, CallObjectStorage, Constants, helpers
```

## Sub-modules
| Sub-module | Responsibility | Manifest coverage state | Spec |
|---|---|---|---|
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/` | Sign-in flows | Partial | `auth/ai-docs/auth-spec.md` |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/` | Calls & meetings | Partial | `calling/ai-docs/calling-spec.md` |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/` | Teams/spaces/people | Partial | `messaging/ai-docs/messaging-spec.md` |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/webhooks/` | Webhook CRUD | Partial | `webhooks/ai-docs/webhooks-spec.md` |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/person/` | Person screens | Untracked | No canonical spec (Untracked) |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/search/` | Search screens | Untracked | No canonical spec (Untracked) |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/cucm/` | CUCM login | Untracked | No canonical spec (Untracked) |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/setup/` | Setup screens | Untracked | No canonical spec (Untracked) |
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/extras/` | Extras/diagnostics | Untracked | No canonical spec (Untracked) |

Scope rule: every section below describes THIS core module only. Feature behavior is recorded in the
sub-module specs and referenced here, never duplicated.

## Key Files (source of truth)
| File | Holds |
|---|---|
| `KitchenSinkApp.kt` | The exact Koin module list loaded per login type; lifecycle hooks |
| `WebexViewModel.kt` | The app-wide LiveData surface and SDK operation wrappers |
| `WebexRepository.kt` | SDK observer/delegate implementations and event enums |
| `utils/CallObjectStorage.kt` | Process-global registry of active `Call` objects |

## Public Surface
Internal Surface — internal use only. The core module exposes no external contract; it provides the
in-process session hub other modules call.
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `kitchensink.session.viewmodel` | SDK (in-process) | `WebexViewModel` LiveData + operation methods | Shared Webex session for feature screens | internal; changes ripple to all features | `WebexViewModel.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `kitchensink.di.modules` | SDK (in-process) | Koin module list in `loadKoinModules` | Assemble/tear down the feature graph | internal | `KitchenSinkApp.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Changing the `WebexViewModel` surface or the Koin module list affects every feature package.

## Requires (dependencies)
Webex Android SDK (`Webex`, `Phone`, `Authenticator`); Firebase (`FirebaseApp`, `FirebaseMessaging`);
Koin runtime; RxJava2. Availability: SDK artifact must resolve and a login must succeed before the
session hub is usable.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `KITCHENSINK-R-001` | On startup, initialize Firebase and start Koin before any feature loads | Features resolve DI dependencies and push works | `KitchenSinkApp.kt` (`onCreate`) | None found | — | PRESENT |
| `KITCHENSINK-R-002` | Load the feature Koin module graph for the chosen login type, and unload it on logout | Prevent stale DI state across sessions | `KitchenSinkApp.kt` (`loadKoinModules`, `unloadKoinModules`) | None found | — | PRESENT |
| `KITCHENSINK-R-003` | Maintain a single shared `Webex`/`WebexRepository` session that fans SDK events to `LiveData` | Feature screens share one authenticated session and observer stream | `WebexViewModel.kt`, `WebexRepository.kt` | None found | media events use a direct observer interface to avoid LiveData coalescing (see `calling/CallObserverInterface.kt`) | PRESENT |
| `KITCHENSINK-R-004` | Track process foreground/background state | Drive notification/foreground-service behavior | `KitchenSinkApp.kt` (`inForeground`, lifecycle events) | None found | — | PRESENT |

## Design Overview
The core follows a thin MVVM pattern with a shared session. Koin provides ViewModels and the `Webex`
instance; `WebexRepository` adapts the SDK's many observer/delegate callbacks into repository-level
`LiveData`/enums, and `WebexViewModel` exposes those plus operation wrappers. This keeps each feature
screen small: it observes the hub and calls SDK operations without re-establishing a session. RxJava2 is
used to sequence async SDK calls onto the main thread, with `BaseViewModel.autoDispose()` guaranteeing
disposal on `onCleared()`.

## Data Flow
```mermaid
flowchart LR
  KS[KitchenSinkApp] -->|Koin load| VM[WebexViewModel]
  VM --> Repo[WebexRepository]
  Repo -->|register observers| SDK[Webex SDK]
  SDK -->|callbacks| Repo
  Repo -->|LiveData| VM
  VM -->|LiveData| UI[Feature screens]
  UI -->|operations| VM
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| App start & DI load | Startup diagram | DI/init failure surfaces at login (no session) |

This module has one primary operation group (session bootstrap); feature operation groups live in the
feature specs.
```mermaid
sequenceDiagram
  participant User
  participant App as KitchenSinkApp
  participant Koin
  participant VM as WebexViewModel
  participant SDK as Webex SDK
  User->>App: launch
  App->>App: FirebaseApp.initializeApp / startKoin
  User->>App: choose login type
  App->>Koin: loadKoinModules(type)
  Koin->>VM: provide WebexViewModel(Webex, WebexRepository)
  VM->>SDK: register observers
  Note over VM,SDK: on logout → unloadKoinModules(...)
```

## Class / Component Relationships
```mermaid
classDiagram
  class KitchenSinkApp
  class WebexViewModel
  class WebexRepository
  class BaseViewModel
  BaseViewModel <|-- WebexViewModel
  WebexViewModel --> WebexRepository
  WebexRepository --> Webex
  KitchenSinkApp --> WebexViewModel : Koin
```
`WebexViewModel` extends `BaseViewModel` (Rx disposal), composes `WebexRepository`, which wraps the SDK
`Webex` object and implements its delegate interfaces.

## Use Cases
- **UC-1 Sign in and load the app:** user picks a login type → app loads Koin modules → session hub is
  ready → `HomeActivity` opens. Evidence: `KitchenSinkApp.kt`, `HomeActivity.kt`, `auth/LoginActivity.kt`.
- **UC-2 Observe a live SDK event:** SDK raises a call/message event → `WebexRepository` observer → LiveData
  → feature screen updates. Evidence: `WebexRepository.kt`, `WebexViewModel.kt`.

## State Model
App-level state is minimal and process-global on `KitchenSinkApp`: `inForeground`, `isUCSSOLogin`,
`isKoinModulesLoaded`. Session state is held by `WebexViewModel` `LiveData` fields. Evidence:
`KitchenSinkApp.kt`, `WebexViewModel.kt`.

## Concurrency & Reactive Flow
SDK callbacks are bridged to the main thread with RxJava2 and disposed via `BaseViewModel.autoDispose()`.
High-frequency media events bypass `LiveData.postValue` (which can coalesce) via the direct
`CallObserverInterface`. The shared `CallObjectStorage` is `synchronized`. Evidence: `BaseViewModel.kt`,
`calling/CallObserverInterface.kt`, `utils/CallObjectStorage.kt`.

## UI Flow
- **Screens (core-owned):** `HomeActivity` is the post-login router — a menu/grid that launches each
  feature activity; the core also owns notification-driven entry via its foreground/FCM services. Feature
  screens themselves live in the feature packages. Evidence: `HomeActivity.kt`,
  `KitchenSinkForegroundService.kt`, `firebase/`.
- **User actions:** after sign-in the user lands on `HomeActivity` and taps into a feature (Call,
  Messaging, Webhooks, etc.); logout tears down the session and Koin graph.
- **State-driven UI:** `HomeActivity` requires a ready session hub (`WebexViewModel`); when
  `isKoinModulesLoaded == false` the app reloads modules from the saved login type before routing
  (`KitchenSinkApp.kt`).
- **Empty/loading/error:** a failed/absent session sends the user back to sign-in; SDK operation errors
  surface on the individual feature screens via their `LiveData` error streams, not in the core router.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| SDK operation fails | `WebexError` delivered to a `LiveData` error stream | UI shows the message; user retries |
| DI not loaded | `isKoinModulesLoaded == false` | App reloads modules from saved login type |
| Firebase init/token failure | logged; push degraded | non-fatal; app continues |

## Pitfalls
- The Koin module list is duplicated across `loadKoinModules`/`unloadKoinModules`; adding a module in one
  place but not the other leaves stale DI state (`KitchenSinkApp.kt`).
- `CallObjectStorage` is process-global; forgetting to remove a finished `Call` leaks it across screens.

## Key Design Trade-off
- A single shared `WebexViewModel`/session hub is favored over per-screen sessions: it keeps feature code
  tiny and guarantees one authenticated session, at the cost of a large central class that many features
  couple to. Evidence: `WebexViewModel.kt`.

## Test-Case Strategy (module)
Instrumented Espresso tests cover the post-login router (`HomeActivityTest` drives `HomeActivity` →
feature activities). Unit coverage of the session hub is minimal. Prefer adding characterization UI tests
before refactoring `WebexViewModel`.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `KITCHENSINK-R-001` | None found | no test asserting init order |
| `KITCHENSINK-R-002` | None found | no test for load/unload symmetry |
| `KITCHENSINK-R-003` | `app/src/androidTest/.../HomeActivityTest.kt` (indirect) | no direct observer-fanout test |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
