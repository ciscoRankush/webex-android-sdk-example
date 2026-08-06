# app — SPEC

> Start here → root [`AGENTS.md`](../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec: orientation, requirements, design, flows, state, UI, and tests.
> Context-efficiency: link to canonical docs — don't duplicate them. Load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `app` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/` |
| Parent spec | — |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-06T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement below cites concrete source evidence using `file path`. This is an assess-only draft
generated on first onboarding; source evidence and gaps are kept separate so a validator can tell
verified behavior from assumptions. No commit-history WHY is asserted. Fields resolved by the
automated config-fallback default (module boundary, coverage baseline) are recorded as
not-human-verified in `.generated/sdd/bootstrap-questionnaire.md`.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Repository source code (`app/src/main`) | overview / architecture | used | Basis for all sections below |
| `README.md` (integration/usage) | overview | reference-only | Standard file; integration steps summarized in Getting Started, not a design spec |
| No prior design/intent/AI specs | none | none | First SDD onboarding; nothing to migrate |

## Overview
`app` is the entire Cisco Webex Android SDK "Kitchen Sink" application. Its job is to show, by example, how to drive the Webex Android SDK: authenticate, place and receive calls, run meetings, exchange messages, manage spaces/teams, and register webhooks. A maintainer should start at `KitchenSinkApp` (the `Application` that bootstraps Koin and Firebase), then `auth/LoginActivity` (the launcher), then `WebexRepository`/`WebexViewModel` which form the SDK access layer.

The module is structured as a UI layer (many Activities/Fragments using data-binding) sitting on a view-model layer (`WebexViewModel` over `BaseViewModel`) that delegates to a single SDK facade (`WebexRepository`). The facade owns the `Webex` object, registers the SDK's observers (call, space, membership, message, calendar-meeting), and republishes them as `LiveData` so screens stay reactive. Dependency injection is done with Koin, and which Koin modules load depends on the selected login type.

Because the app is a demo it deliberately owns no backend, no database, and exposes no public API to other code. All durable domain data comes from Webex services through the SDK; the only local persistence is lightweight preferences (`utils/SharedPrefUtils`).

## Purpose / Responsibility
Owns the demonstration/reference implementation of the Cisco Webex Android SDK: wiring UI to SDK operations for auth, calling/meetings, messaging, spaces/teams, and webhooks. It does NOT own the Webex protocol, media stack, or any server-side domain logic — those belong to the SDK and Webex cloud.

## Stack
Kotlin (Android), built with Gradle 8.9 + Android Gradle Plugin 8.7.3. Koin for DI; RxJava/RxAndroid/RxKotlin for async; AndroidX + Material + data-binding for UI; Firebase (FCM/Analytics/Crashlytics); Glide, OkHttp, Gson, Orhanobut Logger. Depends on `com.ciscowebex:webexsdk*` 3.16.3 (one flavor per build variant). Tests: JUnit 4 (JVM unit) and AndroidX Test/Espresso (instrumented). Evidence: `app/build.gradle`.

## Folder / Package Structure
```
app/
├── build.gradle                       # module build: flavors (full/meeting/wxc/message), deps, BuildConfig
└── src/
    ├── main/
    │   ├── AndroidManifest.xml         # activities, services (FCM, foreground, call mgmt), providers
    │   └── java/com/ciscowebex/androidsdk/kitchensink/
    │       ├── KitchenSinkApp.kt       # Application; Koin + Firebase bootstrap
    │       ├── WebexRepository.kt      # SDK facade + in-memory call/space/message state (LiveData)
    │       ├── WebexViewModel.kt       # UI-facing view model over the repository
    │       ├── WebexModule.kt          # Koin module for Webex/repository/view model
    │       ├── auth/                   # login flows: OAuth, JWT, AccessToken (+ FedRAMP)
    │       ├── calling/                # call UI, dialer, lock screen, captions, calendar meetings
    │       ├── messaging/              # spaces, teams, memberships, composer, search
    │       ├── search/                 # people/space search
    │       ├── webhooks/               # webhook management UI
    │       ├── cucm/                   # CUCM (UC) login
    │       ├── extras/                 # SDK settings/diagnostics
    │       ├── firebase/               # FCM service + token registration
    │       └── utils/                  # SharedPrefUtils, Constants, permissions, call-object storage
    ├── test/                           # JVM unit tests (JUnit 4)
    └── androidTest/                    # instrumented tests (Espresso)
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `app/build.gradle` | Product flavors, SDK-flavor dependencies, `BuildConfig` secret injection from `local.properties` |
| `app/src/main/AndroidManifest.xml` | Full Activity/Service/Provider registry; launcher = `auth/LoginActivity` |
| `KitchenSinkApp.kt` | Koin module set loaded per login type; Firebase init; foreground/background lifecycle |
| `WebexRepository.kt` | SDK facade, observer registration, in-memory call/space/message state, event enums |
| `WebexViewModel.kt` | UI-facing operations and `LiveData` exposed to screens |
| `gradle.properties` | `SCOPE`, ABI filters, `enableCodeCoverage=OFF` |

## Public Surface
Internal Surface — internal use only. `app` is a terminal Android application; it exposes no network API, SDK export, published package, or event stream consumed by other code. Its only external "entry point" is the Android launcher Activity.

| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `app.launcher` | Android intent | `auth.LoginActivity` (MAIN/LAUNCHER) | App entry; choose login type | app-internal; no external consumers | `app/src/main/AndroidManifest.xml` | `../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- No outward contract to maintain; the consumed contract is the Webex SDK API (see `Requires`).

## Requires (dependencies)
- Cisco Webex Android SDK `com.ciscowebex:webexsdk*` 3.16.3 — one flavor per variant (`full`/`meeting`/`wxc`/`message`); provides `Webex`, `Authenticator`, `Phone`, messaging/spaces/calendarMeetings APIs (`app/build.gradle`, `WebexRepository.kt`).
- Firebase Cloud Messaging + Analytics + Crashlytics — push and telemetry; requires `google-services.json` (`app/build.gradle`, `firebase/`).
- Koin (DI), RxJava/RxAndroid/RxKotlin (async), AndroidX/Material/data-binding (UI), Glide, OkHttp — pinned in `buildSrc` `Dependencies`.
- Runtime config from `local.properties`: `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `FEDRAMP_*`, `WEBHOOK_URL`; `SCOPE` from `gradle.properties` (`app/build.gradle`). Missing values fall back to empty strings.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `app-R-001` | Support three login types — OAuth (web), JWT, and Access Token — selectable at launch | Demonstrates the SDK's authentication options for developers | `auth/LoginActivity.kt` (`LoginType`, `buttonClicked`) | None found (`ExampleUnitTest.kt` is a placeholder) | UI-driven; no automated auth test | PRESENT |
| `app-R-002` | Load the Koin module set matching the selected login type before entering the app | Ensures the correct SDK/auth graph is available per flow | `KitchenSinkApp.kt` (`loadKoinModules(type)`) | None found | — | PRESENT |
| `app-R-003` | Wrap the `Webex` object in a repository that registers SDK observers and republishes events as `LiveData` | Keeps UI reactive and decoupled from SDK callback threading | `WebexRepository.kt` (`setSpaceObserver`, `setMessageObserver`, `setCallObserver`, `WxCallObserver`) | None found | — | PRESENT |
| `app-R-004` | Manage active-call state (ids, mute/video/share flags, participants) and reset it on call end | Correct call UI state across the call lifecycle | `WebexRepository.kt` (`currentCallId`, `clearCallData`, `participantMuteMap`) | None found | — | PRESENT |
| `app-R-005` | Route push-delivered incoming calls from FCM into the repository's incoming-call listeners | Enables receiving calls while backgrounded | `AndroidManifest.xml` (`KitchenSinkFCMService`), `WebexRepository.kt` (`setIncomingCallListener`, `registerIncomingCallListener`) | None found | Depends on valid Firebase config | PRESENT |
| `app-R-006` | Inject OAuth secrets and webhook URL from `local.properties` into `BuildConfig`, never from source | Avoids committing credentials | `app/build.gradle` (`buildConfigField`) | None found | Empty-string fallback masks misconfiguration | PRESENT |
| `app-R-007` | Provide messaging, spaces/teams, membership, and calendar-meeting UI backed by SDK observers | Demonstrates the messaging/meeting SDK surface | `messaging/` packages, `WebexRepository.kt` (`setMembershipObserver`, `setCalendarMeetingObserver`) | None found | — | PRESENT |

## Design Overview
The module uses a three-layer shape: Activities/Fragments (UI, data-binding) → `WebexViewModel` (view model) → `WebexRepository` (SDK facade). The facade is the single place that touches the `Webex` object: it sets itself as the SDK's `WebexUCLoginDelegate`/`WebexAuthDelegate` in `init`, registers observers for spaces/memberships/messages/calendar-meetings/calls, and converts every SDK callback into either a `LiveData` post or a dispatch to registered per-call observers. This isolates SDK callback threading from the UI and lets multiple screens observe the same call.

Call handling is deliberately multiplexed: `WebexRepository` keeps `_callObservers` (a map of callId → list of `CallObserver`) and installs one internal `WxCallObserver` per call that fans events out to all registered observers, plus `_incomingCallListeners` keyed by type. Call objects themselves live in `utils/CallObjectStorage`, added on incoming/registration and removed on disconnect. DI is per-login-type: `KitchenSinkApp.loadKoinModules` loads a different module list for JWT vs AccessToken vs OAuth, so the auth graph matches the chosen flow.

## Data Flow
Data moves as in-process method calls (UI → view model → repository → SDK) and asynchronous callbacks/events back (SDK observers → `LiveData` → UI). Network/media transport is owned by the SDK; push arrives via FCM.
```mermaid
flowchart TD
  A[Activity/Fragment] -->|call op| VM[WebexViewModel]
  VM -->|delegate| R[WebexRepository]
  R -->|SDK API| SDK[Webex SDK]
  SDK -->|observer callback| R
  R -->|postValue| LD[(LiveData)]
  LD -->|observe| A
  FCM[Firebase Cloud Messaging] --> S[KitchenSinkFCMService]
  S -->|incoming call| R
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Login / module load | Login sequence | `onLoginFailed`/`onReLoginRequired` post to auth LiveData list |
| Incoming call (push) | Incoming-call sequence | Call removed from storage on `onDisconnected` |

```mermaid
sequenceDiagram
  actor User
  participant LA as LoginActivity
  participant App as KitchenSinkApp
  participant VM as WebexViewModel
  participant R as WebexRepository
  participant SDK as Webex SDK
  User->>LA: launch, pick login type
  LA->>App: loadKoinModules(type)
  LA->>SDK: authenticate (OAuth/JWT/AccessToken)
  alt success
    SDK-->>R: onLoggedIn / delegate callbacks
    R-->>VM: LiveData update
    VM-->>LA: proceed to HomeActivity
  else failure
    SDK-->>R: onLoginFailed
    R-->>VM: post LOGIN_FAILED to _authLiveDataList
    VM-->>LA: show login failed
  end
```
```mermaid
sequenceDiagram
  participant FCM as Firebase CM
  participant S as KitchenSinkFCMService
  participant R as WebexRepository
  participant Store as CallObjectStorage
  participant Obs as CallObserver(s)
  FCM->>S: push (incoming call)
  S->>R: incoming-call notification
  R->>Store: addCallObject(call)
  R->>Obs: onIncomingCall(call)
  Obs-->>R: register call observer
  Note over R,Store: on onDisconnected → removeCallObject(callId)
```

## Class / Component Relationships
```mermaid
classDiagram
  class KitchenSinkApp
  class WebexViewModel
  class WebexRepository
  class WxCallObserver
  class Webex
  WebexViewModel --> WebexRepository : delegates
  WebexRepository --> Webex : wraps
  WebexRepository ..> WxCallObserver : creates per call
  WebexRepository ..|> WebexUCLoginDelegate
  WebexRepository ..|> WebexAuthDelegate
  KitchenSinkApp ..> WebexViewModel : Koin provides
```
`WebexRepository` is the hub: it implements the SDK's `WebexUCLoginDelegate` and `WebexAuthDelegate`, wraps `Webex`, and creates an inner `WxCallObserver` per active call to fan out `CallObserver` events. `WebexViewModel` (extends `BaseViewModel`) exposes operations and `LiveData` to the UI; Koin constructs both.

## Use Cases
- **UC-1 Login:** user launches `LoginActivity` → picks OAuth/JWT/AccessToken → app loads the matching Koin modules and authenticates via the SDK → on success proceeds into the app. Evidence: `auth/LoginActivity.kt`, `KitchenSinkApp.kt`.
- **UC-2 Receive a call while backgrounded:** FCM push → `KitchenSinkFCMService` → `WebexRepository` incoming-call listener → call stored and observers notified → call UI shown. Evidence: `AndroidManifest.xml`, `WebexRepository.kt`.
- **UC-3 Observe messaging events:** screen registers → `WebexRepository` message/space/membership observers post `LiveData` → UI updates. Evidence: `WebexRepository.kt`, `messaging/`.

## State Model
<!-- module.holds_client_state = true (M-16) -->
Client state is in-memory and transient, held mainly in `WebexRepository` (`WebexRepository.kt`):
- Call state: `currentCallId`, `oldCallId`, `incomingCallJoinedCallId`, `isAddedCall`, `spaceCallId`, `isSpaceCallStarted`.
- Media toggles: `isSendingAudio`, `isLocalVideoMuted`, `isRemoteVideoMuted`, `isRemoteScreenShareON`, `doMuteAll`, plus render/stream settings (`scalingMode`, `compositedVideoLayout`, `streamMode`, `maxVideoBandwidth`).
- Collections: `participantMuteMap`, `_incomingCallListeners`, `_callObservers`.
- UC-login: `isUCServerLoggedIn`, `ucServerConnectionStatus`, `ucServerConnectionFailureReason`.
- `LiveData` streams republishing SDK events (`_callingLiveData`, `_messageEventLiveData`, `_spaceEventLiveData`, `_membershipEventLiveData`, `_calendarMeetingEventLiveData`, `_ucLiveData`, …).
`clearCallData()` and `clearSpaceData()` reset call/space state. Persistent preferences (login type, toggles, email, FedRAMP) live in `utils/SharedPrefUtils`.

## Concurrency & Reactive Flow
<!-- module.is_concurrent_async = true (M-4) -->
- SDK callbacks arrive asynchronously; the repository republishes them via `MutableLiveData.postValue` (thread-safe) so UI observation is decoupled from the callback thread (`WebexRepository.kt`).
- `setCallObserver` is `@Synchronized` and maintains a per-callId observer list; one internal `WxCallObserver` is registered per call and fans events to all observers, so registration order and duplicate-registration are guarded (`WebexRepository.kt`).
- RxJava/RxAndroid/RxKotlin are available for composing async work (`app/build.gradle`); SDK operations use `CompletionHandler` callbacks.
- Idempotency: incoming-call listener is registered once (`_isIncomingCallListenerSet`); observers are de-duplicated before adding.

## State Machine
<!-- module.stateful_transitions = true (M-8) -->
The call lifecycle is driven by SDK `CallObserver` callbacks fanned out through `WxCallObserver`:
```mermaid
stateDiagram-v2
  [*] --> Incoming: onIncomingCall (push/registration)
  [*] --> Dialing: outgoing dial
  Incoming --> Ringing: onRinging / onStartRinging
  Dialing --> Ringing: onRinging
  Ringing --> Connected: onConnected
  Connected --> Connected: onMediaChanged / onCallMembershipChanged / hold-resume
  Connected --> Disconnected: onDisconnected
  Incoming --> Disconnected: onDisconnected (rejected/missed)
  Disconnected --> [*]: CallObjectStorage.removeCallObject
```
Guards/terminal behavior: on `onDisconnected` the call object is removed from `CallObjectStorage` and observers are cleared; ringing start/stop is bracketed by `onStartRinging`/`onStopRinging` (`WebexRepository.kt`).

## UI Flow
<!-- module.ui_multi_screen = true (M-10) -->
Navigation is multi-Activity (see `AndroidManifest.xml`): `LoginActivity` (LAUNCHER) → per-type login (`JWTLoginActivity`/`AccessTokenLoginActivity`/`OAuthWebLoginActivity`) → `HomeActivity` → feature Activities: calling (`CallActivity`, `DialerActivity`, `LockScreenActivity`, captions), messaging (`MessagingActivity`, spaces/teams detail, `MessageComposerActivity`), `SearchActivity`, `WebhooksActivity`, `SetupActivity`, `cucm/UCLoginActivity`, `extras/ExtrasActivity`. Screens use data-binding (`buildFeatures.dataBinding true`). Empty/loading/error states are surfaced through the observed `LiveData` (e.g. login-failed text toggling in `LoginActivity`). Accessibility specifics: `[NEEDS HUMAN INPUT]`.

## Pitfalls
- Missing `local.properties` keys resolve to empty `BuildConfig` strings, so auth fails silently at runtime rather than at build time (`app/build.gradle`).
- Selecting more than one Webex SDK flavor dependency for a variant causes native/class conflicts — build one flavor variant only (`app/build.gradle`).
- Firebase features require a valid `google-services.json`; without it the `google-services`/Crashlytics plugins fail the build (`build.gradle`, `app/build.gradle`).
- Call observers must be removed on disconnect; leaking observers in `_callObservers` keeps stale calls referenced (`WebexRepository.removeCallObserver`, `clearCallObservers`).

## Key Design Trade-off
<!-- module.has_design_tradeoff = null (M-7) → PENDING -->
[NEEDS HUMAN INPUT] — Whether any non-obvious design trade-off must be surfaced to consumers (e.g. the single-facade `WebexRepository` centralizing all SDK state vs. per-feature repositories) requires developer judgment and was not resolved in this unattended assess-only run.

## Test-Case Strategy (module)
The repository currently ships one placeholder JVM unit test (`app/src/test/.../ExampleUnitTest.kt`, `assertEquals(4, 2+2)`) and configures instrumented Espresso dependencies (`androidTest*` in `app/build.gradle`) but no substantive instrumented suite is present in the read set. Recommended strategy: unit-test `WebexRepository` state transitions (call add/remove, observer de-dup, `clearCallData`) with a faked `Webex`; instrument the login-type selection and call UI happy/negative paths.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `app-R-001` login types | None found | No auth-flow test |
| `app-R-003` observer republish | None found | No repository unit test with a faked SDK |
| `app-R-004` call state reset | None found | No `clearCallData`/observer-dedup test |
| `app-R-005` incoming call routing | None found | No FCM→repository test |

## Traceability
- Repo architecture: `../../ai-docs/ARCHITECTURE.md` · Registry: `../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
