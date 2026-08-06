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

The module is structured as a UI layer (many Activities/Fragments using data-binding) sitting on a view-model layer (`WebexViewModel` over `BaseViewModel`). `WebexRepository` owns a `Webex` object, registers the SDK's observers (call, space, membership, message, calendar-meeting), and republishes them as `LiveData` so screens stay reactive. **`WebexRepository` is not a strict single point of SDK access, and `WebexViewModel` is not a pure delegator.** `WebexViewModel` is Koin-constructed with its **own** `Webex` instance (`class WebexViewModel(val webex: Webex, val repository: WebexRepository)`, `WebexViewModel.kt`) and calls many SDK APIs **directly** — e.g. `webex.phone.dial`/`dialPhoneNumber`, `webex.phone.connectPhoneServices`, `webex.phone.setAdvancedSetting`, and `webex.authenticator?.deauthorize` — while delegating other operations (call-state fields, observer registration, virtual backgrounds) to the repository. So on the UI feature path there are **two** direct Webex-SDK callers: `WebexViewModel` (call setup/teardown, phone settings, sign-out) and `WebexRepository` (observer registration, state, and the operations actually routed through it). The repository additionally exposes its `Webex` instance as a public `webex` field, which `firebase/KitchenSinkFCMService` uses to call the SDK directly on the push/FCM path (see Design Overview). Dependency injection is done with Koin, and which Koin modules load depends on the selected login type.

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
Internal Surface — on-device only. `app` is a terminal Android application; it exposes no network API, SDK export, published package, or event stream consumed by other code. Its outward surface is limited to the `exported` Android manifest components that the OS and other on-device apps may start by intent: the launcher Activity, the call-UI Activity, and the call-reject Service (`app/src/main/AndroidManifest.xml`).

| Contract ID | Type | Surface | Intent / action & extras | Purpose / behavior | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|---|
| `app.launcher` | Android Activity (exported) | `auth.LoginActivity` | `action=android.intent.action.MAIN` / `category=android.intent.category.LAUNCHER`; no custom extras | App entry; choose login type | app-internal; no external consumers | `app/src/main/AndroidManifest.xml`, `auth/LoginActivity.kt` | `../../ai-docs/CONTRACTS.md` |
| `app.call-activity` | Android Activity (exported) | `calling.CallActivity` | no intent-filter; explicit-start. Actions `Constants.Action.WEBEX_CALL_ACTION`/`WEBEX_CALL_ACCEPT_ACTION`; extras `Constants.Intent.CALL_ID` (String), `CALLING_ACTIVITY_ID` (int), and outgoing `OUTGOING_CALL_CALLER_ID`/`CALL_TYPE`/`MOVE_MEETING` | Call UI; `singleTask`, lock-screen + picture-in-picture | app-internal; `exported=true` for lock-screen/notification launch | `app/src/main/AndroidManifest.xml`, `calling/CallActivity.kt` | `../../ai-docs/CONTRACTS.md` |
| `app.call-reject-service` | Android Service (exported) | `.CallRejectService` | `action=Constants.Action.WEBEX_CALL_REJECT_ACTION`; extras `Constants.Intent.CALL_ID` (String), `CALLING_ACTIVITY_ID` (int) | Cancels the `WEBEX_CALL` notification and rejects the identified call via `WebexRepository.getCall(callId).reject{…}`; no-op on null/blank id | app-internal; `exported=true` for notification-action reject | `app/src/main/AndroidManifest.xml`, `CallRejectService.kt` | `../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- These components are `exported` for OS/notification/lock-screen integration on the same device, not for consumption by other codebases; entries match `modules[0].contracts.provides` in `.sdd/manifest.json`.
- No outward code contract to maintain; the consumed contract is the Webex SDK API (see `Requires`).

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
The normal feature path uses a three-layer shape: Activities/Fragments (UI, data-binding) → `WebexViewModel` (view model) → `WebexRepository`. `WebexRepository` is the **observer/state hub**, not the sole SDK gateway: it sets itself as the SDK's `WebexUCLoginDelegate`/`WebexAuthDelegate` in `init`, registers observers for spaces/memberships/messages/calendar-meetings/calls, and converts every SDK callback into either a `LiveData` post or a dispatch to registered per-call observers. This isolates SDK callback threading from the UI and lets multiple screens observe the same call.

`WebexViewModel`, however, is **also a direct Webex-SDK collaborator on the UI path**, not merely a repository facade consumer. It is Koin-constructed with its own `Webex` instance and invokes SDK APIs directly: it dials via `webex.phone.dial`/`webex.phone.dialPhoneNumber`, connects/disconnects UC phone services via `webex.phone.connectPhoneServices`/`disconnectPhoneServices`, tunes the media stack via `webex.phone.setAdvancedSetting`/`setVideoStreamMode`/bandwidth setters/`startPreview`, and signs out via `webex.authenticator?.deauthorize` (`WebexViewModel.kt`). `Call`-scoped operations (answer, hangup, mute, share, breakouts, captions) are invoked on `Call` objects the view model fetches (often via `repository.getCall`). The repository-facade role is therefore **partial**: it genuinely owns delegate/observer registration, the in-memory call/space/message state, and a handful of operations delegated to it (e.g. virtual backgrounds via `repository.getVirtualBackgrounds`/`applyVirtualBackground`, observer setup, `clearCallData`), while a large share of imperative SDK calls originate directly from `WebexViewModel`.

**Exception — the push/FCM path is a direct SDK collaborator.** `firebase/KitchenSinkFCMService` (a `FirebaseMessagingService` with no UI/view-model above it) does not go through the facade's method surface. It Koin-injects `WebexRepository` and then reaches through the repository's public `webex` field to call the `Webex` object directly: `repository.webex.phone.processPushNotification` / `buildNotificationPayload` / `decryptCUCMPushMessage` / `setPushTokens`, `repository.webex.parseVoipPayload`, `repository.webex.authenticator?.isAuthorized()`, `repository.webex.initialize`, `repository.webex.getCallIdByNotificationId`, and `repository.webex.startUCServices()` (`firebase/KitchenSinkFCMService.kt`). So the "single place that touches `Webex`" invariant holds only for the UI feature path; the FCM service is a second, out-of-band SDK caller. It does still use the repository's higher-level helpers for call bookkeeping (`setIncomingCallListener`, `setCallObserver`, `removeCallObserver`, `getCall`, `getCallIdByNotificationId`, `listMessages`, `getPerson`, `getSpace`), so it is a *partial* bypass concentrated on push initialization, VoIP-payload parsing, and UC-service startup rather than a full parallel stack. This is why the `webex` field is public on `WebexRepository` (`WebexRepository.kt`).

Call handling is deliberately multiplexed: `WebexRepository` keeps `_callObservers` (a map of callId → list of `CallObserver`) and installs one internal `WxCallObserver` per call that fans events out to all registered observers, plus `_incomingCallListeners` keyed by type. Call objects themselves live in `utils/CallObjectStorage`, added on incoming/registration and removed on disconnect. DI is per-login-type: `KitchenSinkApp.loadKoinModules` loads a different module list for JWT vs AccessToken vs OAuth, so the auth graph matches the chosen flow.

## Data Flow
On the UI feature path, data moves as in-process method calls and asynchronous callbacks/events back (SDK observers → `LiveData` → UI). Requests split across two SDK entry points rather than funneling through one: `WebexViewModel` calls the `Webex` SDK **directly** for call setup/teardown, UC phone-service connect, phone/media advanced settings, preview, and sign-out (`webex.phone.*`, `webex.authenticator?.deauthorize`), and delegates the remainder (observer registration, call-state bookkeeping, virtual backgrounds) to `WebexRepository`, which in turn calls the SDK. Observer/event data returns through `WebexRepository`'s `LiveData` streams regardless of which component issued the request. Network/media transport is owned by the SDK; push arrives via FCM. The push/FCM path is different: `KitchenSinkFCMService` calls the `Webex` SDK **directly** (via `repository.webex.…`) for push processing, VoIP-payload parsing, authenticator/initialize checks, and UC-service startup, and only uses the repository's helper methods for call/observer bookkeeping. It has no view model above it.
```mermaid
flowchart TD
  A[Activity/Fragment] -->|call op| VM[WebexViewModel]
  VM -->|"direct SDK calls: webex.phone.dial / dialPhoneNumber / connectPhoneServices / setAdvancedSetting / authenticator.deauthorize"| SDK[Webex SDK]
  VM -->|"delegate: state, observer setup, virtual backgrounds, getCall"| R[WebexRepository]
  R -->|SDK API| SDK
  SDK -->|observer callback| R
  R -->|postValue| LD[(LiveData)]
  LD -->|observe| A
  FCM[Firebase Cloud Messaging] --> S[KitchenSinkFCMService]
  S -->|"direct SDK calls: repository.webex.phone / parseVoipPayload / authenticator / initialize / startUCServices"| SDK
  S -->|"call bookkeeping helpers: setIncomingCallListener / setCallObserver / getCall"| R
```

## Sequence Diagram(s)
This module is a demo app whose feature screens share one interaction shape: **UI Activity/Fragment → `WebexViewModel` → Webex SDK**, where `WebexViewModel` reaches the SDK **either directly** (via its own `webex` instance / a `Call` object — e.g. dial, answer, hangup, phone/media settings, sign-out) **or by delegating to `WebexRepository`** (observer registration, call-state bookkeeping, virtual backgrounds). Results return via SDK `CompletionHandler` callbacks or via SDK observers republished as `LiveData` through `WebexRepository` (`WebexRepository.kt`, `WebexViewModel.kt`). Two flows differ materially enough to warrant their own diagrams — **login/module-load** (adds the Koin module-load step and delegate callbacks) and **push-delivered incoming call** (adds the FCM transport and per-call observer fan-out). The push flow is also the one architectural exception to the shared shape: `KitchenSinkFCMService` has no UI/view-model above it and calls the `Webex` SDK **directly** (through `repository.webex.…`) for push processing, VoIP-payload parsing, authenticator/initialize, and UC-service startup, using the repository only for call/observer bookkeeping. Every remaining operation group is a lossless instance of the generic request/observe shape, so each is inventoried below with its actors, transport, terminal/state outcome, and failure behavior rather than redundantly re-diagrammed. The generic shape and its failure branch are diagrammed once in **Generic SDK operation** below.

Sequence coverage inventory (complete operation-group set):

| Operation group | Actors | Transport | Order / result path | State / terminal outcome | Failure / recovery coverage | Diagram |
|---|---|---|---|---|---|---|
| Login / module load | User, `LoginActivity`, `KitchenSinkApp`, login-specific Activity (`JWTLoginActivity`/`AccessTokenLoginActivity`/`OAuthWebLoginActivity`), `LoginViewModel`, `WebexViewModel`, `WebexRepository`, SDK | in-process calls + `LoginViewModel` LiveData + auth delegate callbacks | `LoginActivity` reads saved type → `loadKoinModules(type)` → starts matching login Activity and `finish()`es → login Activity (e.g. `JWTLoginActivity`) calls `loginViewModel.loginWithJWT`/`initialize` → observes `loginViewModel.isAuthorized`/`isAuthorizedCached`/`errorData` (+ `webexViewModel.authLiveData`) → on authorized `onLoggedIn()` launches `HomeActivity` | Authenticated session; login Activity launches `HomeActivity` after authorization | `LoginViewModel.errorData`/`isAuthorized=false` → `onLoginFailed`; `WebexRepository.onLoginFailed`/`onReLoginRequired` post to every entry in `_authLiveDataList` (observed via `webexViewModel.authLiveData`); UI shows failure and can retry | **Login sequence** (below) |
| Incoming call (push) — **direct SDK collaborator** | FCM, `KitchenSinkFCMService`, Webex SDK (`webex.phone`/`webex.authenticator`/`webex.parseVoipPayload`/`webex.initialize`/`webex.startUCServices`), `WebexRepository` (call bookkeeping only), `CallObjectStorage`, `CallObserver`(s), `CallActivity`/`CallRejectService` | FCM push → in-process; **`KitchenSinkFCMService` calls the SDK directly via `repository.webex.…`** for push parse/auth/init/UC, then uses repository helpers for listeners/observers; notification actions via PendingIntent | push → `webex.parseVoipPayload` / (`initialize` if not authorized) → `webex.phone.processPushNotification` → SDK `onIncomingCall` (via `repository.setIncomingCallListener`) → store call + register per-call `CallObserver` (`repository.setCallObserver`) → notification with Accept/Reject; CUCM branch calls `webex.startUCServices` + `webex.phone.decryptCUCMPushMessage` | Call stored; observers registered; notification shown | Reject via `CallRejectService` (`WEBEX_CALL_REJECT_ACTION` + `CALL_ID`); `onDisconnected` removes call from storage, cancels notification; FCM's own observer self-removes (`repository.removeCallObserver(callId, this)`); `_callObservers` entry retained until caller prunes it | **Incoming-call sequence** (below) |
| Outgoing calling / meetings (dial, answer, hold/resume, share, captions, breakouts, meeting move) | User, calling Activities (`DialerActivity`, `CallActivity`, captions/lock-screen), `WebexViewModel`, SDK `Phone`/`Call`, `WebexRepository` (observer/state only) | in-process calls + `WxCallObserver` fan-out → `_callingLiveData` | UI op → **`WebexViewModel` calls the SDK directly** (`webex.phone.dial`/`dialPhoneNumber`, then `Call.answer`/`hangup`/`hold`/share on the `Call` object; it registers the observer via `repository.setCallObserver`) → `CompletionHandler` and observer callbacks fanned to registered `CallObserver`s | In-memory call state in `WebexRepository` (`currentCallId`, media toggles, `participantMuteMap`); reset by `clearCallData()` on end | `CallEvent` enum encodes `DialFailed`/`AnswerFailed`/`AnswerPermissionsRequired`/password/captcha branches posted to `_callingLiveData`; `onDisconnected` terminal cleanup as above | Generic SDK operation + State Machine |
| Messaging (send/edit/delete/list, thumbnails, composer) | User, `messaging/`+`composer` screens, `WebexViewModel`, `WebexRepository`, SDK `messages` | in-process calls + `MessageObserver` → `_messageEventLiveData` | UI op → SDK `messages` API (`CompletionHandler`) and observer events → `MessageEvent` LiveData | No durable local state; UI reflects SDK/server truth | `CompletionHandler` error surfaced via `LiveData`/handler result; no local retry queue | Generic SDK operation |
| Spaces / teams | User, spaces/teams screens, `WebexViewModel`, `WebexRepository`, SDK `spaces` | in-process calls + `SpaceObserver` → `spaceEventListener`/`_spaceEventLiveData` | UI op → SDK `spaces` API and observer events (`SpaceCreated/Updated/CallStarted/CallEnded`) | `isSpaceCallStarted`/`spaceCallId` set only in `SpaceCallStarted`/`SpaceCallEnded` callbacks; `clearSpaceData()` nulls `spaceEventListener` only and does **not** reset these two fields | Handler error surfaced via LiveData; space-call start/end toggles state | Generic SDK operation |
| Membership | User, membership screens, `WebexViewModel`, `WebexRepository`, SDK `memberships` | in-process + `MembershipObserver` → `_membershipEventLiveData` | UI op → SDK `memberships` API and `MembershipEvent` events (Created/Updated/Deleted/MessageSeen) | No durable local state | Handler error surfaced via LiveData | Generic SDK operation |
| Calendar meetings | User, `calendarMeeting` screens, `WebexViewModel`, `WebexRepository`, SDK `calendarMeetings` | in-process + `CalendarMeetingObserver` → `_calendarMeetingEventLiveData` | UI op → SDK API and `CalendarMeetingEvent` events (Created/Updated/Deleted) | No durable local state; observer torn down by `removeCalendarMeetingObserver()` | Handler error surfaced via LiveData | Generic SDK operation |
| Search (people / spaces) | User, `SearchActivity`/`MessagingSearchActivity`, `WebexViewModel`, `WebexRepository`, SDK people/space APIs | in-process request/response (`CompletionHandler`) | UI query → SDK lookup → results to UI via handler/LiveData | Transient result list; no durable state | Empty/error result surfaced to UI via handler | Generic SDK operation |
| Webhooks | User, `WebhooksActivity`, `WebexViewModel`, `WebexRepository`, SDK webhooks API | in-process request/response (`CompletionHandler`) | UI CRUD → SDK webhook API → handler result to UI | Server-owned webhook records; no durable local state | Handler error surfaced to UI | Generic SDK operation |
| UC / CUCM login | User, `cucm/UCLoginActivity`, `WebexViewModel` (direct SDK calls), `WebexRepository` (as `WebexUCLoginDelegate`), SDK | in-process + UC delegate callbacks → `_ucLiveData` | `WebexViewModel` calls the SDK directly (`webex.phone.connectPhoneServices`/`disconnectPhoneServices`, `webex.startUCServices`, `webex.setUCDomainServerUrl`, `webex.retryUCSSOLogin`) → SSO/non-SSO view callbacks routed to `WebexRepository` as `WebexUCLoginDelegate` → `onUCLoggedIn`/connection-state change | `isUCServerLoggedIn`, `ucServerConnectionStatus`, `ucServerConnectionFailureReason` | `onUCLoginFailed`/`onUCSSOLoginFailed`/connection-state-change post to `_ucLiveData` with failure reason | Generic SDK operation |
| Extras / setup / diagnostics (SDK settings, virtual backgrounds, log dump) | User, `extras`/`setup` screens, `WebexViewModel`, SDK `phone`, `WebexRepository` (VB + config only) | in-process request/response (`CompletionHandler`) | UI op → **`WebexViewModel` calls `webex.phone.setAdvancedSetting`/bandwidth/stream-mode/preview and `webex.uploadDiagnosticLogs` directly**; virtual-background ops are delegated to `WebexRepository` | Repository config fields (bandwidth, scaling, stream mode, VB limit) | Handler error surfaced to UI | Generic SDK operation |

```mermaid
sequenceDiagram
  actor User
  participant LA as LoginActivity
  participant App as KitchenSinkApp
  participant JLA as Login Activity (e.g. JWTLoginActivity)
  participant LVM as LoginViewModel
  participant WVM as WebexViewModel
  participant R as WebexRepository
  participant SDK as Webex SDK
  participant Home as HomeActivity
  User->>LA: launch, pick login type
  LA->>App: loadKoinModules(type)
  LA->>JLA: startActivity(login Activity) + finish()
  JLA->>LVM: loginWithJWT(token) / initialize()
  LVM->>SDK: authenticate (OAuth/JWT/AccessToken)
  alt success
    SDK-->>LVM: authorized
    LVM-->>JLA: isAuthorized / isAuthorizedCached = true
    JLA->>Home: onLoggedIn() → startActivity(HomeActivity) + finish()
  else failure
    SDK-->>R: onLoginFailed
    R-->>WVM: post LOGIN_FAILED to _authLiveDataList
    WVM-->>JLA: authLiveData → onLoginFailed()
    LVM-->>JLA: errorData / isAuthorized = false → onLoginFailed()
  end
```
```mermaid
sequenceDiagram
  participant FCM as Firebase CM
  participant S as KitchenSinkFCMService
  participant SDK as Webex SDK (webex.phone / authenticator / parseVoipPayload / initialize / startUCServices)
  participant R as WebexRepository (call bookkeeping)
  participant Store as CallObjectStorage
  participant Obs as CallObserver(s)
  FCM->>S: push (incoming call)
  S->>SDK: repository.webex.parseVoipPayload(payload)
  S->>SDK: repository.webex.authenticator?.isAuthorized()
  opt not authorized
    S->>SDK: repository.webex.initialize { ... }
  end
  S->>R: setIncomingCallListener("fcmservice", ...)
  S->>SDK: repository.webex.phone.processPushNotification(msg)
  opt CUCM push-REST branch
    S->>SDK: repository.webex.startUCServices()
    S->>SDK: repository.webex.phone.decryptCUCMPushMessage(...)
  end
  SDK-->>R: onIncomingCall(call)
  R->>Store: addCallObject(call)
  R-->>S: onIncomingCall(call) [listener callback]
  S->>R: setCallObserver(call, observer)
  R->>Obs: register call observer
  Note over S,SDK: KitchenSinkFCMService bypasses the WebexViewModel/facade path and calls the SDK directly; it uses the repository only for listener/observer/call bookkeeping
  Note over R,Store: on onDisconnected → removeCallObject(callId); FCM observer self-removes via repository.removeCallObserver(callId, this); _callObservers[callId] retained until list empties
```
Generic SDK operation (shared shape for messaging, spaces/teams, membership, calendar meetings, search, webhooks, UC login, extras, and non-push calling ops). Each such op differs only in which SDK API and which observer/LiveData pair it uses (see the inventory table); actors, ordering, transport, and the success/failure split are identical:
```mermaid
sequenceDiagram
  actor User
  participant UI as Feature Activity/Fragment
  participant VM as WebexViewModel
  participant R as WebexRepository
  participant SDK as Webex SDK (phone/messages/spaces/memberships/calendarMeetings/webhooks)
  User->>UI: perform operation
  UI->>VM: op(args)
  alt VM calls SDK directly (dial, answer, phone/media settings, deauthorize)
    VM->>SDK: webex.phone.* / call.* / authenticator.deauthorize (CompletionHandler)
    SDK-->>VM: Result.success/error
    VM-->>UI: render result / show error
  else VM delegates to repository (observer setup, state, virtual backgrounds)
    VM->>R: delegate op(args)
    R->>SDK: SDK API call (CompletionHandler)
    alt success (CompletionHandler.isSuccessful)
      SDK-->>R: Result.success(data)
      R-->>VM: post to feature LiveData / return data
      VM-->>UI: render result
    else failure / error
      SDK-->>R: Result.error(message)
      R-->>VM: post error to LiveData / handler
      VM-->>UI: show error (no local retry queue)
    end
  end
  opt async server-driven event
    SDK-->>R: observer onEvent(...)
    R-->>VM: postValue(feature event)
    VM-->>UI: update
  end
```

## Class / Component Relationships
```mermaid
classDiagram
  class KitchenSinkApp
  class WebexViewModel
  class WebexRepository
  class WxCallObserver
  class Webex
  class KitchenSinkFCMService
  WebexViewModel --> WebexRepository : delegates (state, observers, VB, getCall)
  WebexViewModel --> Webex : direct SDK calls (webex.phone.*, authenticator.deauthorize)
  WebexRepository --> Webex : wraps (public webex field)
  WebexRepository ..> WxCallObserver : creates per call
  WebexRepository ..|> WebexUCLoginDelegate
  WebexRepository ..|> WebexAuthDelegate
  KitchenSinkApp ..> WebexViewModel : Koin provides
  KitchenSinkFCMService ..> WebexRepository : Koin injects (call bookkeeping)
  KitchenSinkFCMService --> Webex : direct SDK calls via repository.webex
```
`WebexRepository` is the observer/state hub for the UI path: it implements the SDK's `WebexUCLoginDelegate` and `WebexAuthDelegate`, wraps `Webex`, and creates an inner `WxCallObserver` per active call to fan out `CallObserver` events. `WebexViewModel` (extends `BaseViewModel`) exposes operations and `LiveData` to the UI; Koin constructs both. **`WebexViewModel` is itself a direct Webex-SDK collaborator, not a pure repository delegator:** it is Koin-injected with its own `Webex` instance and calls `webex.phone.dial`/`dialPhoneNumber`/`connectPhoneServices`/`setAdvancedSetting` and `webex.authenticator?.deauthorize` directly, while delegating call-state, observer registration, and virtual-background operations to `WebexRepository` (`WebexViewModel.kt`, `WebexRepository.kt`). **`KitchenSinkFCMService` is a second, direct SDK collaborator:** it is Koin-injected with `WebexRepository` but reaches through its public `webex` field to invoke the `Webex` SDK directly (`webex.phone`, `webex.authenticator`, `webex.parseVoipPayload`, `webex.initialize`, `webex.startUCServices`) on the push path, using the repository only for call/observer bookkeeping (`KitchenSinkFCMService.kt`, `WebexRepository.kt`).

## Use Cases
- **UC-1 Login:** user launches `LoginActivity` → picks OAuth/JWT/AccessToken → `LoginActivity` loads the matching Koin modules, starts the login-specific Activity (`JWTLoginActivity`/`AccessTokenLoginActivity`/`OAuthWebLoginActivity`) and finishes → that Activity drives `LoginViewModel` to authenticate via the SDK and observes authorization events → on success `onLoggedIn()` launches `HomeActivity`. Evidence: `auth/LoginActivity.kt`, `auth/JWTLoginActivity.kt`, `KitchenSinkApp.kt`.
- **UC-2 Receive a call while backgrounded:** FCM push → `KitchenSinkFCMService` calls the Webex SDK directly (`repository.webex.parseVoipPayload`, `repository.webex.phone.processPushNotification`, `repository.webex.authenticator`/`initialize`, and for CUCM `repository.webex.startUCServices`) → SDK fires `onIncomingCall` into the repository's `"fcmservice"` incoming-call listener → call stored and observer registered → call/notification UI shown. Evidence: `AndroidManifest.xml`, `firebase/KitchenSinkFCMService.kt`, `WebexRepository.kt`.
- **UC-3 Observe messaging events:** screen registers → `WebexRepository` message/space/membership observers post `LiveData` → UI updates. Evidence: `WebexRepository.kt`, `messaging/`.

## State Model
<!-- module.holds_client_state = true (M-16) -->
Client state is in-memory and transient, held mainly in `WebexRepository` (`WebexRepository.kt`):
- Call state: `currentCallId`, `oldCallId`, `incomingCallJoinedCallId`, `isAddedCall`, `spaceCallId`, `isSpaceCallStarted`.
- Media toggles: `isSendingAudio`, `isLocalVideoMuted`, `isRemoteVideoMuted`, `isRemoteScreenShareON`, `doMuteAll`, plus render/stream settings (`scalingMode`, `compositedVideoLayout`, `streamMode`, `maxVideoBandwidth`).
- Collections: `participantMuteMap`, `_incomingCallListeners`, `_callObservers`.
- UC-login: `isUCServerLoggedIn`, `ucServerConnectionStatus`, `ucServerConnectionFailureReason`.
- `LiveData` streams republishing SDK events (`_callingLiveData`, `_messageEventLiveData`, `_spaceEventLiveData`, `_membershipEventLiveData`, `_calendarMeetingEventLiveData`, `_ucLiveData`, …).
`clearCallData()` resets the call fields (`isAddedCall`, `currentCallId`, `oldCallId`, `incomingCallJoinedCallId`, media toggles) and nulls the call `LiveData` streams (`WebexRepository.kt`). `clearSpaceData()` only nulls `spaceEventListener`; it does **not** reset `isSpaceCallStarted` or `spaceCallId` — those two fields are set solely inside the `SpaceObserver` callbacks (`SpaceCallStarted` sets them; `SpaceCallEnded` clears them, `WebexRepository.kt` `setSpaceObserver`), so after `clearSpaceData()` they retain whatever the last space-call event left them at. Persistent preferences (login type, toggles, email, FedRAMP) live in `utils/SharedPrefUtils`.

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
Guards/terminal behavior: on `onDisconnected` `WxCallObserver` fans the event to registered observers and then removes only the call object from `CallObjectStorage` via `removeCallObject(_callId)` — it does **not** delete the `_callObservers[callId]` list, so that per-call observer entry is retained until a caller explicitly invokes `removeCallObserver`/`clearCallObservers` (`WebexRepository.kt`, `onDisconnected`). Observer removal is caller-driven, not automatic: `KitchenSinkFCMService` removes only the single observer it registered (calling `repository.removeCallObserver(callId, this)` from its own `onDisconnected`, `KitchenSinkFCMService.kt`), which prunes the map entry only when its list becomes empty. Ringing start/stop is bracketed by `onStartRinging`/`onStopRinging` (`WebexRepository.kt`).

## UI Flow
<!-- module.ui_multi_screen = true (M-10) -->
Navigation is multi-Activity (see `AndroidManifest.xml`): `LoginActivity` (LAUNCHER) → per-type login (`JWTLoginActivity`/`AccessTokenLoginActivity`/`OAuthWebLoginActivity`) → `HomeActivity` → feature Activities: calling (`CallActivity`, `DialerActivity`, `LockScreenActivity`, captions), messaging (`MessagingActivity`, spaces/teams detail, `MessageComposerActivity`), `SearchActivity`, `WebhooksActivity`, `SetupActivity`, `cucm/UCLoginActivity`, `extras/ExtrasActivity`. Screens use data-binding (`buildFeatures.dataBinding true`). Empty/loading/error states are surfaced through the observed `LiveData` (e.g. login-failed text toggling in `LoginActivity`). Accessibility: N/A — this sample defines no explicit accessibility behavior in source beyond the platform defaults; there is no repo-wide accessibility strategy, no `contentDescription`/`importantForAccessibility` convention, and no accessibility-service integration in the read set. Screens rely on standard AndroidX/Material widget accessibility, and per-widget `contentDescription` usage (where present) is incidental, not a documented module-level contract.

## Pitfalls
- Missing `local.properties` keys resolve to empty `BuildConfig` strings, so auth fails silently at runtime rather than at build time (`app/build.gradle`).
- Selecting more than one Webex SDK flavor dependency for a variant causes native/class conflicts — build one flavor variant only (`app/build.gradle`).
- Firebase features require a valid `google-services.json`; without it the `google-services`/Crashlytics plugins fail the build (`build.gradle`, `app/build.gradle`).
- Call observers are NOT auto-removed on disconnect: `WxCallObserver.onDisconnected` removes the call from `CallObjectStorage` but leaves the `_callObservers[callId]` list in place. Each registrant must call `removeCallObserver`/`clearCallObservers` itself (e.g. `KitchenSinkFCMService` removes only its own observer); otherwise stale entries accumulate in `_callObservers` (`WebexRepository.kt`, `KitchenSinkFCMService.kt`).

## Key Design Trade-off
<!-- module.has_design_tradeoff = null (M-7) → PENDING -->
[NEEDS HUMAN INPUT] — Whether any non-obvious design trade-off must be surfaced to consumers (e.g. `WebexRepository` centralizing SDK state for the UI path while exposing a public `webex` field that lets `KitchenSinkFCMService` bypass the facade for the push path, vs. a strictly enforced single facade or per-feature repositories) requires developer judgment and was not resolved in this unattended assess-only run.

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
