# app — SPEC

> Start here → root [`AGENTS.md`](../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec: orientation, requirements, design, flows, state, UI, and tests.
> Context-efficiency: link to canonical docs — don't duplicate them. Load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `app` |
| Source path(s) | `app/` |
| Parent spec | — |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-06T00:00:00Z |
| Validation status | not-run |

Coverage score is `Pending coverage assessment`: this is a first assess-only onboarding pass; coverage
has not been measured. Manifest coverage state for `app/` is `Partial` (see `.sdd/manifest.json`).

## Evidence Rules
Every requirement below cites concrete source evidence using `file path`. This is a demo app whose
behavior largely delegates to the external Webex SDK; WHY is grounded in code/README, not commit
history. Unresolved items are recorded as `[NEEDS HUMAN INPUT]` rather than invented.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Project README (integration/usage guide) | overview | reference-only | Native project doc retained at `README.md`; summarized in Overview/Stack, not migrated |
| Real Kotlin/Android source | overview / architecture / API | used | Placed by meaning into the sections below |

No prior SDD/AI-agent/design specs existed, so no migration was performed (spec-source-policy not
triggered).

## Overview
`app/` is the entire Kitchen Sink application — a single Gradle module (`settings.gradle`
`include ':app'`) that demonstrates the Cisco Webex Android SDK by exercising its APIs by sequence so a
developer can copy the code (`README.md`). It is structured as a thin MVVM shell over the SDK: many
Activities/Fragments render UI, a shared `WebexViewModel` exposes SDK operations and results as
`LiveData`, and `WebexRepository` holds the single `Webex` instance and implements the SDK's delegate/
observer interfaces (`WebexViewModel.kt`, `WebexRepository.kt`).

Wiring is done with Koin using a **module per feature area**. `KitchenSinkApp.onCreate` initializes
Firebase and starts Koin; on login the app loads the set of feature modules selected by the chosen
`LoginType`, and unloads them on logout (`KitchenSinkApp.kt`, `WebexModule.kt`). Feature areas live in
sub-packages: `auth/`, `calling/` (incl. `calendarMeeting`, `captions`), `messaging/` (spaces, teams,
composer, search), `search/`, `person/`, `webhooks/`, `extras/`, `firebase/`, and `utils/`.

A maintainer should start at `KitchenSinkApp` (bootstrap + module loading), then `auth/LoginActivity`
(entry/login), then the relevant feature `...Module` + its ViewModel. The app targets four Webex SDK
variants through Gradle product flavors (`full`/`meeting`/`wxc`/`message`, `app/build.gradle`).

## Purpose / Responsibility
Owns a runnable sample Android client that shows how to call and use Webex SDK APIs across auth,
calling/meetings, messaging, search, people, and webhooks. It does NOT own the SDK, any backend, or any
persistent domain data.

## Stack
Kotlin 2.1.20 on Android (compileSdk 34, minSdk 28), Android Gradle Plugin 8.7.3, JDK 17
(`buildSrc/src/main/java/com/ciscowebex/androidsdk/build/Versions.kt`, `app/build.gradle`). Koin 2.2.3
DI, RxJava2, AndroidX (AppCompat, ConstraintLayout, RecyclerView, ViewPager2, DataBinding, Media),
Firebase (Crashlytics/Analytics/Messaging via BoM 26.1.0), Glide, Gson, OkHttp. Tests: JUnit 4
(`app/src/test`) and AndroidX Test/Espresso (`app/src/androidTest`).

## Folder / Package Structure
```
app/
├── build.gradle                         # flavors, dependencies, BuildConfig credential wiring
└── src/main/
    ├── AndroidManifest.xml              # activity/service graph, permissions
    └── java/com/ciscowebex/androidsdk/kitchensink/
        ├── KitchenSinkApp.kt            # Application; startKoin; load/unload modules by LoginType
        ├── WebexModule.kt               # webexModule (Webex instance, RingerManager, WebexViewModel)
        ├── WebexRepository.kt           # holds Webex; implements SDK delegate/observer callbacks
        ├── WebexViewModel.kt            # shared VM exposing SDK ops as LiveData
        ├── auth/                        # OAuth/JWT/AccessToken login activities + loginModule
        ├── calling/                     # calls, dialer, calendar meetings, captions + callModule
        ├── messaging/                   # spaces, teams, composer, search + messagingModule
        ├── search/  person/  webhooks/  extras/   # feature areas + their Koin modules
        ├── cucm/                        # CUCM (UC) login
        ├── firebase/                    # FCM service + token registration
        └── utils/                       # SharedPrefUtils, Constants, PermissionsHelper, etc.
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `app/build.gradle` | Product flavors, per-flavor SDK dependency, `BuildConfig` credential fields |
| `buildSrc/src/main/java/com/ciscowebex/androidsdk/build/Versions.kt` | Pinned toolchain/library versions |
| `app/src/main/java/.../KitchenSinkApp.kt` | Koin bootstrap; per-`LoginType` module load/unload |
| `app/src/main/java/.../WebexRepository.kt` | The single Webex instance + SDK event enums/callbacks |
| `app/src/main/AndroidManifest.xml` | Exported components, services, permissions, providers |
| `gradle.properties` | `SCOPE`, `enableCodeCoverage=OFF`, ABI filters |

## Public Surface
Internal Surface plus Android platform surfaces — this module is an app, not a library. It exposes no
network API, no SDK exports, and no CLI. Consumed detail is indexed in `../../ai-docs/CONTRACTS.md`.

| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `app.launcher` | Android | Activity `auth.LoginActivity` (MAIN/LAUNCHER, exported) | App entry / login | Stable app entry | `AndroidManifest.xml` | `../../ai-docs/CONTRACTS.md` |
| `app.callReject` | Android | Service `.CallRejectService` (exported) | Call-rejection intents | Exported IPC | `AndroidManifest.xml` | `../../ai-docs/CONTRACTS.md` |
| `app.fcm` | Android | Service `.firebase.KitchenSinkFCMService` | Receive push | Firebase Messaging contract | `AndroidManifest.xml` | `../../ai-docs/CONTRACTS.md` |
| `app.fileProvider` | Android | `FileProvider` authority `${applicationId}.provider` | Share files | Grant-uri permissions | `AndroidManifest.xml` | `../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Renaming an exported Activity/Service or the FileProvider authority is a breaking IPC/deep-link change.

## Requires (dependencies)
- External: `com.ciscowebex:webexsdk*` 3.16.3 (one flavor at a time), resolved from the Cisco devhub
  Maven registry (`app/build.gradle`, `build.gradle`); Webex cloud + identity provider (network
  required, no fallback — core).
- Platform/libs: Firebase (BoM 26.1.0), Koin 2.2.3, RxJava2, AndroidX UI libs (`Dependencies.kt`).
- Config: build-time credentials from `local.properties`; `SCOPE` from `gradle.properties`.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `APP-R-001` | The app initializes Firebase and starts Koin on process start. | SDK access and DI must be available before any feature runs. | `KitchenSinkApp.kt` (`onCreate` → `FirebaseApp.initializeApp`, `startKoin`) | None found | — | PRESENT |
| `APP-R-002` | Feature Koin modules are loaded according to the selected `LoginType` and unloaded on logout. | Features must be wired for the active session and torn down on logout. | `KitchenSinkApp.kt` (`loadKoinModules`, `unloadKoinModules`) | None found | — | PRESENT |
| `APP-R-003` | The app supports three end-user login flows — OAuth, JWT, AccessToken — chosen at `LoginActivity`. | Demonstrate each Webex authenticator. | `auth/LoginActivity.kt` (`LoginType`, button handlers) | None found | — | PRESENT |
| `APP-R-004` | A single `Webex` instance is created with crash reporting enabled and shared via `webexModule`. | One SDK entry point for all features; capture crashes. | `WebexModule.kt` (`buildCrashEnabledWebex`, `single { WebexRepository(get()) }`) | None found | — | PRESENT |
| `APP-R-005` | SDK results and events are surfaced to the UI as `LiveData` streams from `WebexViewModel`. | Decouple UI from SDK callback threading. | `WebexViewModel.kt` (`MutableLiveData` fields), `WebexRepository.kt` (observer enums) | None found | — | PRESENT |
| `APP-R-006` | Exactly one WebexSDK flavor is linked per build variant (`full`/`meeting`/`wxc`/`message`). | The SDK variants are mutually exclusive at link time. | `app/build.gradle` (`productFlavors`, `fullImplementation` etc.) | None found | Comment in build file: "only one WebexSDK should be used" | PRESENT |
| `APP-R-007` | Credentials are injected from `local.properties` into `BuildConfig` and default to empty. | Keep secrets out of source control. | `app/build.gradle` (`CLIENT_ID`…`WEBHOOK_URL`, `buildConfigField`) | None found | — | PRESENT |
| `APP-R-008` | FedRAMP restrictions switch auth configuration when present. | Support FedRAMP-restricted environments. | `auth/LoginActivity.kt` (`AppConfiguration.containsFedRampRestrictions()`) | None found | Exact FedRAMP behavior not fully traced | WEAK |
| `APP-R-009` | Incoming push arrives via `KitchenSinkFCMService`; foreground/call work runs in declared foreground services. | Deliver notifications and keep calls alive per Android FGS rules. | `AndroidManifest.xml` (`KitchenSinkFCMService`, `KitchenSinkForegroundService`, `CallManagementService`) | None found | — | PRESENT |

## Design Overview
The app is intentionally logic-light: it is a catalog of SDK usage examples. The design centralizes SDK
access in `WebexRepository` (which implements `WebexUCLoginDelegate`, `WebexAuthDelegate`, and the
various SDK observers) so that Activities never touch the `Webex` object directly — they go through
`WebexViewModel`, which translates imperative SDK callbacks into observable `LiveData`
(`WebexViewModel.kt`, `WebexRepository.kt`). This keeps threading and lifecycle concerns in one place.

The second structural pillar is Koin module-per-feature. Rather than one large graph, each feature
contributes a `...Module` (`callModule`, `messagingModule`, `loginModule`, …) and `KitchenSinkApp`
composes the set to load based on `LoginType` (`KitchenSinkApp.kt`, `calling/CallModule.kt`). This makes
each demo feature self-contained and lets the session's module set be loaded/unloaded as a unit.

## Data Flow
Data moves in-process (method calls + observer callbacks); the only external transport is owned by the
Webex SDK (to Webex cloud) and Firebase (push). No app-owned network transport.
```mermaid
flowchart LR
  User -->|tap| Activity
  Activity -->|call| WebexViewModel
  WebexViewModel -->|call| WebexRepository
  WebexRepository -->|SDK API| WebexSDK
  WebexSDK -->|observer callback| WebexRepository
  WebexRepository -->|postValue| WebexViewModel
  WebexViewModel -->|LiveData observe| Activity
  FCM[[Firebase push]] --> KitchenSinkFCMService --> WebexRepository
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| App start + login | Startup & login | `alt` login-success vs SDK auth failure (failure reason → UI) |
| SDK operation (e.g. dial/message) | Feature operation | `alt` completion success vs SDK failure enum surfaced |

```mermaid
sequenceDiagram
  participant U as User
  participant App as KitchenSinkApp
  participant LA as LoginActivity
  participant VM as WebexViewModel
  participant Repo as WebexRepository
  participant SDK as Webex SDK
  U->>App: launch
  App->>App: FirebaseApp.initializeApp; startKoin
  U->>LA: choose LoginType (OAuth/JWT/AccessToken)
  LA->>App: loadKoinModules(type)
  LA->>VM: initiate login
  VM->>Repo: authenticate()
  Repo->>SDK: authenticator flow
  alt success
    SDK-->>Repo: authorized
    Repo-->>VM: postValue(auth ok)
    VM-->>LA: LiveData -> navigate to Home
  else failure
    SDK-->>Repo: failure reason (UCLoginFailureReason/WebexError)
    Repo-->>VM: postValue(error)
    VM-->>LA: LiveData -> show error
  end
```

```mermaid
sequenceDiagram
  participant A as Feature Activity
  participant VM as WebexViewModel
  participant Repo as WebexRepository
  participant SDK as Webex SDK
  A->>VM: request operation (e.g. dial / send message)
  VM->>Repo: operation(args, CompletionHandler)
  Repo->>SDK: SDK API call
  alt completed
    SDK-->>Repo: CompletionHandler.onComplete(result)
    Repo-->>VM: postValue(result)
    VM-->>A: LiveData update
  else failed
    SDK-->>Repo: onError / event enum (e.g. CallEvent.DialFailed)
    Repo-->>VM: postValue(error event)
    VM-->>A: LiveData update (error state)
  end
```

## Class / Component Relationships
```mermaid
classDiagram
  class KitchenSinkApp
  class WebexRepository
  class WebexViewModel
  class Webex
  KitchenSinkApp --> WebexRepository : Koin single
  KitchenSinkApp --> WebexViewModel : Koin viewModel
  WebexViewModel --> WebexRepository : uses
  WebexRepository --> Webex : holds
  WebexRepository ..|> WebexUCLoginDelegate
  WebexRepository ..|> WebexAuthDelegate
```
`KitchenSinkApp` bootstraps and owns the Koin graph; `WebexRepository` is a Koin singleton wrapping the
`Webex` instance and implementing SDK delegates; `WebexViewModel` (and feature ViewModels like
`CallViewModel`) depend on the repository (`WebexModule.kt`, `calling/CallModule.kt`).

## Use Cases
- **UC-1 Log in:** User opens app → chooses OAuth/JWT/AccessToken at `LoginActivity` → modules load →
  SDK authenticates → navigate into feature UI. Evidence: `auth/LoginActivity.kt`, `KitchenSinkApp.kt`.
- **UC-2 Place/receive a call:** User enters a call flow (`calling/`) → `WebexViewModel` drives the SDK
  `Call` → in-call UI in `CallActivity` with foreground service. Evidence: `AndroidManifest.xml`
  (`CallActivity`, `CallManagementService`), `WebexRepository.CallEvent`.
- **UC-3 Receive push:** Firebase delivers a message to `KitchenSinkFCMService` → routed to the
  repository/feature. Evidence: `AndroidManifest.xml`, `firebase/`.
<!-- has_ui: UI flow per use case is documented under UI Flow below. -->
<!-- crosses_service_boundaries: cross-service flow (app -> Webex cloud / Firebase) shown in Sequence Diagram(s) and Data Flow. -->

## State Model
<!-- holds_client_state = true -->
Client state is session/UI-scoped, not persisted domain data:
- Process singletons/flags in `KitchenSinkApp`: `instance`, `inForeground`, `isUCSSOLogin`,
  `isKoinModulesLoaded` (`KitchenSinkApp.kt`).
- Observable UI state: many `MutableLiveData`/`LiveData` fields in `WebexViewModel` (call, auth, UC,
  share, membership streams) (`WebexViewModel.kt`).
- Durable preferences: login type, email, FedRAMP toggle via `utils/SharedPrefUtils` (SharedPreferences).
Transitions are triggered by user actions, SDK observer callbacks, and Koin module load/unload.

## Concurrency & Reactive Flow
<!-- is_concurrent_async = true -->
- SDK operations are asynchronous via `CompletionHandler` and observer callbacks; results are marshalled
  onto `LiveData` for main-thread UI observation (`WebexViewModel.kt`, `WebexRepository.kt`).
- RxJava2/RxAndroid/RxKotlin are available for async composition in feature code (`Dependencies.kt`).
- Do not block the main thread on SDK calls. Call/foreground work runs under declared foreground
  services (`CallManagementService` phoneCall, `KitchenSinkForegroundService` specialUse —
  `AndroidManifest.xml`).
- Ordering/idempotency guarantees for SDK events are owned by the SDK; the app treats callbacks as
  best-effort UI updates.

## State Machine
<!-- stateful_transitions = true -->
Two non-trivial state areas exist in the app shell:

Login/session state (`KitchenSinkApp.kt`, `auth/LoginActivity.kt`):
```mermaid
stateDiagram-v2
  [*] --> LoggedOut
  LoggedOut --> LoggingIn: choose LoginType + loadKoinModules
  LoggingIn --> LoggedIn: SDK auth success
  LoggingIn --> LoggedOut: auth failure (reason surfaced)
  LoggedIn --> LoggedOut: logout (unloadKoinModules)
```
Call lifecycle is driven by SDK `CallEvent`s (e.g. `DialCompleted`/`DialFailed`, `AnswerCompleted`,
`InCorrectPassword`) surfaced through `WebexRepository`/`WebexViewModel`; the app renders the resulting
in-call UI in `CallActivity`. Exact call-state transitions are owned by the Webex SDK; the app observes
them (`WebexRepository.kt` `CallEvent`).

## UI Flow
<!-- ui_multi_screen = true -->
Multi-screen navigation is declared in `AndroidManifest.xml`:
- Entry: `auth.LoginActivity` (launcher) → on success → `HomeActivity` (feature hub).
- Auth screens: `JWTLoginActivity`, `AccessTokenLoginActivity`, `OAuthWebLoginActivity`, `cucm.UCLoginActivity`.
- Calling: `DialerActivity` → `CallActivity` (+ `LockScreenActivity`, `captions.ClosedCaptionsActivity`, `CucmCallActivity`).
- Messaging: `MessagingActivity`, `spaces.detail.SpaceDetailActivity`, `teams.detail.TeamDetailActivity`, `composer.MessageComposerActivity`, `search.MessagingSearchActivity`.
- Other: `SearchActivity`, `webhooks.WebhooksActivity`, `setup.SetupActivity`/`SetupCameraActivity`, `extras.ExtrasActivity`.
Empty/loading/error UI states are driven by the `LiveData` streams in `WebexViewModel`; specific
per-screen empty/error states are `[NEEDS HUMAN INPUT]` (not fully traced in assess-only mode).

## Error Handling & Failure Modes
<!-- returns_caller_errors = true -->
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Login/auth failure | `UCLoginFailureReason`, `UCSSOFailureReason`, `WebexError` (`WebexRepository.kt`) | Show error via LiveData; user retries login |
| Call operation failure | `WebexRepository.CallEvent.*` (e.g. `DialFailed`, `AnswerFailed`, `InCorrectPassword`) | UI shows the specific failure; user retries/corrects |
| Missing credentials | Empty `BuildConfig` fields (`app/build.gradle`) | Login cannot complete; configure `local.properties` |
| Push/service init issue | Logged via `android.util.Log`; Crashlytics captures crashes | Non-fatal; app continues where possible |

## Pitfalls
- Resolving a ViewModel before `loadKoinModules` runs (pre-login) throws — modules load on login only.
- Linking more than one WebexSDK flavor breaks the build/runtime — keep one flavor per variant.
- Testing OAuth while FedRAMP restrictions are active yields misleading behavior (config is swapped).
- Foreground-service types (specialUse/phoneCall) and runtime permissions are required on newer Android;
  missing permissions silently break calling.

## Module Do's / Don'ts
<!-- module_specific_conventions = true -->
- DO: add a new feature as its own Koin `...Module` and register it in `KitchenSinkApp.loadKoinModules`.
- DO: route all SDK access through `WebexRepository`/`WebexViewModel`, exposing results as `LiveData`.
- DON'T: instantiate `Webex` outside `webexModule` or call the SDK directly from an Activity.
- DON'T: hardcode credentials/scopes — read them from `local.properties`/`gradle.properties`.

## Key Design Trade-off
<!-- has_design_tradeoff profile value is null (unresolved) -->
[NEEDS HUMAN INPUT] — Whether a specific non-obvious design trade-off must be documented for this demo
app was not resolvable from code alone (profile value unresolved in assess-only mode). A likely
candidate is the single-shared-`WebexViewModel` approach vs per-feature ViewModels; confirm with the
repo owner before recording it as an authoritative trade-off.

## Test-Case Strategy (module)
Only placeholder tests exist today: `app/src/test` holds `ExampleUnitTest` (`addition_isCorrect`) and
`app/src/androidTest` holds an instrumented scaffold. New behavior should add unit tests (JUnit 4) for
repository/VM logic and Espresso instrumented tests for critical UI flows (login, dial), each with a
positive and a negative case. No coverage gate is enforced (`enableCodeCoverage=OFF`, `gradle.properties`).

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `APP-R-001`..`APP-R-009` | None found | No behavioral tests; only placeholder unit/instrumented tests |
| Login flow (`APP-R-003`) | None found | Add Espresso test for OAuth/JWT/AccessToken selection |
| Module load/unload (`APP-R-002`) | None found | Add unit test around `loadKoinModules`/`unloadKoinModules` |

## Traceability
- Repo architecture: `../../ai-docs/ARCHITECTURE.md` · Registry: `../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
