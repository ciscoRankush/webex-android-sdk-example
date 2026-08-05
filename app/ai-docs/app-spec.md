# app (Kitchen Sink) — SPEC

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
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-05T00:00:00Z |
| Validation status | not-run |

Coverage score is `Pending coverage assessment`; the first coverage review (host-deferred) will replace it
with a measured percentage, assessment date, and short evidence summary.

## Evidence Rules
Every requirement cites concrete source evidence by `file path`. This spec was generated in an automated
assess-only run with no human confirmation; unresolved judgment calls are marked `[NEEDS HUMAN INPUT]`
rather than invented. Test evidence is preferred for WHY; commit history was not mined (single release
commit visible in this checkout).

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Repository source under `app/src/main/` | overview / architecture / API | used | Routed into the sections below by meaning |
| `README.md` | overview | reference-only | Integration/usage notes summarized in Overview and Getting Started; file retained, not superseded |
| No prior SDD/design specs | none | none | No migration; code is the source of truth |

## Overview
`app/` is the entire Kitchen Sink Android application — a single Gradle module (`:app`) that demonstrates
the Cisco Webex Android SDK. Its job is orientation-by-example: each SDK capability (auth, calling,
meetings, messaging, people, search, webhooks, diagnostics) has one or more Activities that call the SDK
and show the result.

Structurally the module is a thin UI shell over a shared state layer. `KitchenSinkApp` starts Koin and,
after the user chooses a login type, loads a fixed set of feature modules. `WebexRepository` owns the
single `Webex` SDK instance and registers every SDK delegate/observer, converting callbacks into
`MutableLiveData`. `WebexViewModel` exposes that state to Activities via LiveData. A maintainer should
start at `KitchenSinkApp.kt` (DI wiring) → `LoginActivity.kt` (entry) → `HomeActivity.kt` (hub) →
`WebexRepository.kt` (SDK integration point).

The app owns no datastore and no domain rules; those live in the SDK/service. It keeps only in-memory call
state and a few Android `SharedPreferences` values (login type, virtual-background-added flag).

## Purpose / Responsibility
Owns the demonstration and wiring of Webex SDK features in an Android app: authentication, call/meeting
control, messaging, people/search, webhooks, and diagnostics. It does NOT own Webex business logic,
transport, or any persisted domain data.

## Stack
Kotlin 2.1.20 on Java 17; Android (minSdk 28, compile/target 34), AGP 8.7.3, NDK 27.2.12479018. Koin DI,
AndroidX + DataBinding, RxJava2, Firebase (Messaging/Analytics/Crashlytics), Glide, Gson, OkHttp. Tests:
JUnit4 (`app/src/test`), AndroidX Test + Espresso (`app/src/androidTest`). Build wiring: `app/build.gradle`,
`buildSrc/.../build/Dependencies.kt`.

## Folder / Package Structure
```
app/src/main/java/com/ciscowebex/androidsdk/kitchensink/
├── KitchenSinkApp.kt        # Application; starts Koin, loads feature modules by login type
├── WebexRepository.kt       # Owns Webex SDK instance; registers all delegates/observers → LiveData
├── WebexViewModel.kt        # LiveData surface consumed by Activities
├── HomeActivity.kt          # Hub screen; sets observers, routes to features
├── BaseActivity.kt          # Shared Activity base (injects WebexViewModel)
├── auth/                    # LoginActivity + OAuth/JWT/AccessToken/FedRAMP login screens
├── calling/                 # CallActivity, DialerActivity, captions, calendarMeeting, lock-screen
├── messaging/               # spaces, teams, memberships, composer, search
├── person/                  # people lookup / profile
├── search/                  # search + people search
├── webhooks/                # webhook management screens
├── cucm/                    # UCLoginActivity (CUCM/UC, SSO + non-SSO)
├── extras/  setup/          # diagnostics, feature toggles, camera/setup
├── firebase/                # KitchenSinkFCMService, token registration
└── utils/                   # SharedPrefUtils, CallObjectStorage, Constants, helpers
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `KitchenSinkApp.kt` | Koin start + the exact feature-module set loaded per login type |
| `WebexRepository.kt` | The single SDK integration point: enums, LiveData, observers, call registry |
| `WebexViewModel.kt` | The LiveData API screens observe |
| `app/build.gradle` | Flavors (SDK artifact selection), auth `BuildConfig` fields, ABI splits |
| `gradle.properties` | `SCOPE`, feature/test toggles (`enableCodeCoverage`, `enableSDKTests`) |
| `AndroidManifest.xml` | All Activities/Services, permissions, FileProvider, FCM meta-data |
| `utils/Constants.kt` | Intent/bundle keys and callback constants used across screens |

## Public Surface
Internal Surface — internal use only. This module publishes no library API, network API, event stream, or
CLI to other code. Its consumer boundary is the Android UI plus OS-facing components declared in the
manifest.

| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `app.entry.login` | UI | `auth.LoginActivity` (LAUNCHER) | App entry; choose OAuth/JWT/AccessToken | internal | `auth/LoginActivity.kt` | `../../ai-docs/CONTRACTS.md` |
| `app.service.fcm` | Android service | `firebase.KitchenSinkFCMService` (`com.google.firebase.MESSAGING_EVENT`) | Receive push for incoming calls/messages | internal | `AndroidManifest.xml` | `../../ai-docs/CONTRACTS.md` |
| `app.service.foreground` | Android service | `KitchenSinkForegroundService` (specialUse) | Keep app alive during background call handling | internal | `AndroidManifest.xml` | `../../ai-docs/CONTRACTS.md` |
| `app.service.call` | Android service | `CallManagementService` (phoneCall) | Foreground service for active calls | internal | `AndroidManifest.xml` | `../../ai-docs/CONTRACTS.md` |

## Requires (dependencies)
- Cisco Webex Android SDK `com.ciscowebex:webexsdk[-meeting|-wxc|-message]:3.16.3` (one flavor per build),
  from `devhub.cisco.com/artifactory/webexsdk` — the core capability provider.
- Firebase (Messaging/Analytics/Crashlytics) via firebase-bom 26.1.0; needs `google-services.json`.
- Koin 2.2.3 (DI), RxJava2 2.2.11, AndroidX/Material/DataBinding, Glide 4.12.0, Gson 2.8.6, OkHttp 4.10.0.
- Build-time auth credentials from `local.properties`; `SCOPE` from `gradle.properties`.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `APP-R-001` | Koin feature modules are loaded only after a login type is selected, and the module set depends on the type (JWT/AccessToken/OAuth) | Feature screens inject `WebexViewModel`/feature VMs that require the module graph | `KitchenSinkApp.kt` (`loadKoinModules`) | None found | — | PRESENT |
| `APP-R-002` | All SDK observer/delegate callbacks are registered in `WebexRepository` and surfaced to UI via LiveData | Single integration point keeps Activities SDK-agnostic and testable | `WebexRepository.kt` (`setSpaceObserver`, `setMessageObserver`, `WxCallObserver`, auth/UC delegates) | None found | — | PRESENT |
| `APP-R-003` | Auth credentials are injected from `local.properties` into `BuildConfig`; empty by default | Never commit secrets; sample must build without them | `app/build.gradle` (`buildConfigField`) | None found | — | PRESENT |
| `APP-R-004` | Exactly one Webex SDK flavor artifact is used per build (`full`/`meeting`/`wxc`/`message`) | Combining SDK variants is unsupported | `app/build.gradle` (`productFlavors`, `*Implementation`) | None found | — | PRESENT |
| `APP-R-005` | Incoming call objects are stored in `CallObjectStorage` and removed on disconnect | Screens resolve a `Call` by id across Activity boundaries | `WebexRepository.kt` (`registerIncomingCallListener`, `onDisconnected`) | None found | — | PRESENT |
| `APP-R-006` | On Android 13+ the app requests `POST_NOTIFICATIONS` before showing call/message notifications | Runtime permission is required for notifications | `HomeActivity.kt` (`onCreate`, `onRequestPermissionsResult`) | None found | — | PRESENT |
| `APP-R-007` | Webex Calling incoming calls are surfaced from the FCM service, not `HomeActivity`, to avoid duplicate UI | Prevents double answer/decline prompts | `HomeActivity.kt` (`incomingListenerLiveData` guard) | None found | — | PRESENT |

## Design Overview
The module separates three concerns: (1) **composition** — `KitchenSinkApp` + Koin modules build the object
graph and select it by login type; (2) **integration** — `WebexRepository` is the single owner of the
`Webex` SDK object and the only place SDK delegates/observers are registered, translating them into
`MutableLiveData`; (3) **presentation** — feature Activities extend `BaseActivity`, inject
`WebexViewModel`, call actions, and observe LiveData for results. This keeps every screen SDK-agnostic and
makes an SDK version bump a single-layer change. Fan-out of call events uses a per-callId observer list
(`WxCallObserver`) so multiple UI components can watch the same call.

## Data Flow
Screens call `WebexViewModel` (in-process) → `WebexRepository` (in-process) → Webex SDK (which uses its
own network transport to the Webex cloud). SDK callbacks return on SDK threads and are posted to LiveData;
Android delivers LiveData updates on the main thread to observing Activities. Push arrives out-of-band via
FCM.
```mermaid
flowchart LR
  UI[Feature Activity] -->|call action| VM[WebexViewModel]
  VM -->|delegate| Repo[WebexRepository]
  Repo -->|SDK API| SDK[Webex SDK]
  SDK -->|network| Cloud[(Webex cloud)]
  SDK -.observer callback.-> Repo
  Repo -.LiveData.postValue.-> VM
  VM -.observe main thread.-> UI
  FCM[[FCM push]] --> FCMSvc[KitchenSinkFCMService] --> Repo
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Login + module load | Login flow | Login failure via `onLoginFailed` / re-login via `onReLoginRequired` |
| Outgoing/incoming call | Call flow | Dial/answer failure events; permission re-request; disconnect cleanup |
| Messaging observe/list | Messaging flow | (shares message-observer path; errors surfaced via SDK result) |

```mermaid
sequenceDiagram
  actor User
  participant Login as LoginActivity
  participant App as KitchenSinkApp
  participant Repo as WebexRepository
  participant SDK as Webex SDK
  User->>Login: pick OAuth/JWT/AccessToken
  Login->>App: loadKoinModules(type)
  App->>App: load feature modules
  Login->>SDK: authenticate
  alt success
    SDK-->>Repo: authenticated
    Login->>HomeActivity: open hub
  else failure
    SDK-->>Repo: onLoginFailed / onReLoginRequired
    Repo-->>Login: authLiveData(LOGIN_FAILED / RE_LOGIN_REQUIRED)
  end
```

```mermaid
sequenceDiagram
  actor User
  participant UI as CallActivity
  participant VM as WebexViewModel
  participant Repo as WebexRepository
  participant SDK as Webex SDK
  User->>UI: dial / answer
  UI->>VM: dial()/answer()
  VM->>Repo: (delegate)
  Repo->>SDK: phone.dial()/call.answer()
  alt permissions missing
    UI-->>User: request permissions; retryPendingDialIfAny()
  end
  SDK-->>Repo: WxCallObserver.onRinging/onConnected
  Repo-->>VM: callingLiveData(event)
  VM-->>UI: update controls
  SDK-->>Repo: onDisconnected
  Repo->>Repo: CallObjectStorage.removeCallObject(callId); clearCallData()
```

## Class / Component Relationships
```mermaid
classDiagram
  class KitchenSinkApp
  class WebexRepository
  class WebexViewModel
  class BaseActivity
  class Webex
  KitchenSinkApp --> WebexRepository : provides (Koin)
  WebexRepository --> Webex : owns
  WebexViewModel --> WebexRepository : delegates
  BaseActivity --> WebexViewModel : injects
  WebexRepository ..> WxCallObserver : registers per callId
  WebexRepository o-- CallObjectStorage : call registry
```
`WebexRepository` implements `WebexUCLoginDelegate` and `WebexAuthDelegate` and hosts an inner
`WxCallObserver` that fans a single SDK `CallObserver` out to a list of UI observers per call id.

## Use Cases
- **UC-1 Login:** user picks a login type in `LoginActivity` → Koin loads modules → SDK authenticates →
  `HomeActivity` opens. Evidence: `auth/LoginActivity.kt`, `KitchenSinkApp.kt`, `HomeActivity.kt`.
- **UC-2 Place/answer a call:** from `SearchActivity`/`CallActivity`, dial or answer → `WebexViewModel` →
  `WebexRepository` → SDK; call state updates via LiveData. Evidence: `calling/CallActivity.kt`,
  `WebexViewModel.kt`.
- **UC-3 Browse messaging:** `MessagingActivity` tabs (Teams/Spaces/People/Memberships) load via SDK list
  calls; observers post updates. Evidence: `messaging/MessagingActivity.kt`, `WebexRepository.kt`
  (`setMessageObserver`/`setSpaceObserver`).
- **UC-4 Upload/share diagnostics:** from `HomeActivity`, user uploads the SDK diagnostic bundle to the
  Webex backend or shares it. Evidence: `HomeActivity.kt` (`uploadDiagnosticsBundle`).

UI-flow-per-use-case: each use case begins at an Activity screen and shows loading/empty/error states via
Snackbar/AlertDialog (e.g. `HomeActivity` sync Snackbar, feedback upload success/error dialogs).

Cross-service-flow-per-use-case: UC-2, UC-3, and UC-4 cross the network boundary through the Webex SDK to
the Webex cloud; UC-1 additionally contacts the identity provider. Push-initiated incoming calls (UC-2)
enter via FCM before the SDK/observer path.

<!-- State Model (module.holds_client_state = KEEP) -->
## State Model
In-memory only. `WebexRepository` holds call flags (`currentCallId`, `oldCallId`, `isLocalVideoMuted`,
`isRemoteVideoMuted`, `doMuteAll`, `participantMuteMap`), UC login status
(`isUCServerLoggedIn`, `ucServerConnectionStatus`), and a set of `MutableLiveData` streams that screens
observe. `clearCallData()` resets per-call state and nulls the call LiveData on disconnect. Durable state
is limited to `SharedPreferences` (login type, virtual-background-added flag) via `utils/SharedPrefUtils`.
Evidence: `WebexRepository.kt`.

<!-- Concurrency & Reactive Flow (module.is_concurrent_async = KEEP) -->
## Concurrency & Reactive Flow
- SDK callbacks arrive on SDK-managed threads; results are published with `LiveData.postValue`, which is
  thread-safe and delivered on the main thread. Evidence: `WebexRepository.kt`.
- `setCallObserver` is `@Synchronized`; a per-callId `MutableList<CallObserver>` allows multiple UI
  observers on one call, fanned out by `WxCallObserver`. Ordering across events follows SDK delivery order.
- RxJava2 is available for async composition in feature flows (`app/build.gradle`).
- Idempotency: incoming-call listener registers once (`_isIncomingCallListenerSet` guard); duplicate
  observers are de-duplicated before adding. Evidence: `WebexRepository.kt`.
- Do NOT block the main thread in observers; long work must be dispatched off the callback thread.

<!-- State Machine (module.stateful_transitions = KEEP) -->
## State Machine
Call lifecycle as surfaced through `WxCallObserver` / `CallEvent`:
```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Ringing: onRinging / incoming
  Ringing --> Connected: onConnected (answer/dial)
  Ringing --> Idle: onDisconnected (declined/failed)
  Connected --> Connected: onMediaChanged / onCallMembershipChanged
  Connected --> Disconnected: onDisconnected
  Disconnected --> [*]: CallObjectStorage.removeCallObject
```

<!-- UI Flow (module.ui_multi_screen = KEEP) -->
## UI Flow
- **Entry:** `LoginActivity` (LAUNCHER) → on success `HomeActivity`.
- **Hub:** `HomeActivity` tiles route to `SearchActivity` (start call), `MessagingActivity`,
  `UCLoginActivity`, `WebhooksActivity`, `SetupActivity`, `ExtrasActivity`; logout returns to login.
- **Messaging:** `MessagingActivity` uses a ViewPager2 with Teams/Spaces/People/Memberships tabs, drilling
  into detail Activities (space/team detail, composer, members, read status).
- **Calling:** `DialerActivity`/`SearchActivity` → `CallActivity` (with PiP, lock-screen, captions);
  incoming calls may launch `CallActivity` via `getIncomingIntent`.
- Empty/loading/error states shown via Snackbar (initial-spaces-sync) and AlertDialog (feedback, errors).
- Evidence: `HomeActivity.kt`, `messaging/MessagingActivity.kt`, `calling/CallActivity.kt`,
  `AndroidManifest.xml`.

<!-- Error Handling & Failure Modes (module.returns_caller_errors = KEEP) -->
## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Login failed | `WebexAuthDelegate.onLoginFailed` → `authLiveData(LOGIN_FAILED)` | Return to `LoginActivity`; retry login |
| Session expired | `onReLoginRequired` → `authLiveData(RE_LOGIN_REQUIRED)` | Prompt re-authentication |
| Call action error | `CompletionHandler` `result.isSuccessful == false` / `WebexError` | Show error; `CallEvent.DialFailed`/`AnswerFailed` observed |
| Missing call permissions | `AnswerPermissionsRequired` / permission launcher denied | Request permissions; `retryPendingDialIfAny()`/`retryPendingAnswerIfAny()` |
| Diagnostic upload failure | `UploadDiagnosticLogsResult != NoError` | Error dialog with reason (`HomeActivity.kt`) |
| Notification permission denied | `onRequestPermissionsResult` not granted | Toast; notifications suppressed |

## Pitfalls
- **Only one SDK flavor per build.** Combining `webexsdk` with `-meeting`/`-wxc`/`-message` artifacts
  is unsupported; the product flavor selects exactly one via `*Implementation` in `app/build.gradle`.
  Adding a second SDK artifact breaks the build/runtime. Evidence: `app/build.gradle` (`productFlavors`).
- **Webex Calling incoming calls come from FCM, not `HomeActivity`.** Handling the incoming-call event
  in both places produces duplicate answer/decline UI; the `incomingListenerLiveData` guard in
  `HomeActivity` intentionally defers to `KitchenSinkFCMService`. Do not remove the guard. Evidence:
  `HomeActivity.kt`, `firebase/KitchenSinkFCMService`.
- **Per-callId observer state must be cleared on disconnect.** `clearCallData()` /
  `CallObjectStorage.removeCallObject(callId)` reset call flags and remove the stored `Call`; skipping
  this leaks call state and stale `CallObserver` entries across Activities. Evidence: `WebexRepository.kt`.
- **Never block the main thread inside SDK observers.** SDK callbacks arrive on SDK-managed threads and
  are posted via `LiveData.postValue`; doing long work directly in an observer stalls UI delivery.
  Evidence: `WebexRepository.kt`.
- **Auth secrets are build-time only.** `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI`/`WEBHOOK_URL` come
  from `local.properties` into `BuildConfig` and are empty by default; committing them or hardcoding
  fallbacks leaks credentials and is a security regression. Evidence: `app/build.gradle`.
- **Android 13+ requires `POST_NOTIFICATIONS` before call/message notifications.** Posting a
  notification without the runtime grant silently drops it; request the permission first. Evidence:
  `HomeActivity.kt` (`onRequestPermissionsResult`).

<!-- Key Design Trade-off (module.has_design_tradeoff = PENDING) -->
## Key Design Trade-off
[NEEDS HUMAN INPUT] — Whether there is a deliberate, non-obvious design trade-off a consumer must know is a
developer-judgment question (M-7) that could not be resolved from code alone in this automated run. A
candidate to confirm: centralizing all SDK integration in `WebexRepository` trades a large single class for
a single, testable SDK-agnostic boundary. Confirm or replace before promoting this spec.

## Test-Case Strategy (module)
Unit tests live in `app/src/test` (JUnit4); instrumented UI tests in `app/src/androidTest` (Espresso).
As a sample app the current automated test surface is thin; behavior is primarily exercised manually.
Recommended focus: `WebexRepository` observer fan-out and `clearCallData` (positive: event posted to the
right LiveData; negative: no post after clear), and Koin module loading per login type.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `APP-R-001` (module load by login type) | None found | Add unit test for `loadKoinModules` branches |
| `APP-R-002` (observer → LiveData fan-out) | None found | Add test for `WxCallObserver` multi-observer dispatch |
| `APP-R-005` (call registry add/remove) | None found | Add test for `CallObjectStorage` add/remove on disconnect |
| `APP-R-007` (no duplicate incoming-call UI) | None found | Add instrumented test for FCM-vs-Home guard |

## Traceability
- Repo architecture: `../../ai-docs/ARCHITECTURE.md` · Registry: `../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
