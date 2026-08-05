<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: architecture@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# ARCHITECTURE — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md). This is the system architecture; per-module detail lives in `app/ai-docs/app-spec.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; this loads on demand, not upfront.

## Design Overview
kitchenSink is a single-module Android application (`:app`) that showcases the Cisco Webex Android SDK.
It is organized as a thin, screen-per-feature UI shell over a shared state layer: `WebexRepository`
(`app/src/main/java/com/ciscowebex/androidsdk/kitchensink/WebexRepository.kt`) owns the SDK object and
registers all SDK delegates/observers (auth, phone/call, space, membership, message, calendar meeting),
translating them into `MutableLiveData`. `WebexViewModel`
(`.../kitchensink/WebexViewModel.kt`) exposes that state to Activities.

Feature packages are wired with Koin. `KitchenSinkApp`
(`.../kitchensink/KitchenSinkApp.kt`) starts Koin and loads a module set selected by login type
(`loadKoinModules`): `mainAppModule`, `webexModule`, `loginModule`, `searchModule`, `callModule`,
`messagingModule`, `personModule`, `searchPeopleModule`, `webhooksModule`, `extrasModule`,
`calendarMeetingsModule`. This keeps each feature (auth, calling, messaging, etc.) independently
navigable from `HomeActivity` while sharing one SDK-backed repository.

The app is deliberately a demonstrator: business logic lives in the SDK, not here. It owns no datastore
and defines no wire protocol; its "architecture" is the composition of feature screens, the Koin object
graph, and the observer/LiveData fan-out from the SDK.

## Component Inventory & Responsibilities
| Component | Responsibility (one line) | Docs |
|---|---|---|
| `app/` (Kitchen Sink) | Single Android module: DI shell, shared repository/viewmodel, and all feature screens | `app/ai-docs/app-spec.md` |

## Component Interaction
```mermaid
graph TD
  Login[LoginActivity - OAuth/JWT/Token] --> Koin[KitchenSinkApp: Koin module load]
  Koin --> Home[HomeActivity]
  Home --> VM[WebexViewModel]
  VM --> Repo[WebexRepository]
  Repo --> SDK[Webex Android SDK]
  SDK --> Cloud[Webex cloud]
  FCM[KitchenSinkFCMService] --> Repo
  Home --> Features[calling / messaging / person / search / webhooks / extras / cucm / setup]
  Features --> VM
```
Main paths: `LoginActivity` authenticates and triggers `KitchenSinkApp.loadKoinModules(type)`, then
`HomeActivity` becomes the hub launching feature Activities. All feature screens read state via
`WebexViewModel`, which delegates to `WebexRepository`; the repository is the single point that talks to
the Webex SDK and receives its callbacks. Incoming calls arrive through the SDK's IncomingCallListener
and, for Webex Calling, via the Firebase messaging service.

## Execution & Flow
**Init & Call Flow (representative):** App launches → `KitchenSinkApp.onCreate` initializes Firebase and
starts Koin → user picks a login type in `LoginActivity` → Koin modules load and `HomeActivity` opens →
`HomeActivity` sets SDK observers via `WebexViewModel` (space/membership/message/calendar) and registers
the incoming-call listener → user enters a feature (e.g. dial from `SearchActivity`/`CallActivity`) →
`WebexViewModel` calls `WebexRepository`, which calls the Webex SDK → SDK callbacks post to LiveData →
screens update. Evidence: `KitchenSinkApp.kt`, `HomeActivity.kt`, `WebexRepository.kt`.

## Dependencies
| Dependency | Type (internal / external / peer) | How used | Failure / version handling |
|---|---|---|---|
| Cisco Webex Android SDK | external | Core capability: auth, phone/calls, spaces, messages, calendar | Pinned 3.16.3; one flavor per build (`full`/`meeting`/`wxc`/`message`) |
| Firebase (Messaging/Analytics/Crashlytics) | external | Push for incoming calls/messages; crash + analytics | firebase-bom 26.1.0; requires `google-services.json` |
| Koin | peer | Dependency injection of feature modules | 2.2.3 |
| RxJava2 (+ rxandroid/rxkotlin) | peer | Async composition in feature flows | 2.2.11 |
| AndroidX + Material + DataBinding | peer | UI framework, view binding | pinned in `Dependencies.kt` |
| Glide / Gson / OkHttp / Logger | peer | Image loading, JSON, HTTP, logging | pinned in `app/build.gradle` |

<!-- Include if: the repo holds client-side state -->
### State Model
- In-memory, not persisted. `WebexRepository` holds call state (`currentCallId`, `isLocalVideoMuted`,
  `participantMuteMap`, UC login status, observer/listener maps) and a set of `MutableLiveData` streams
  (`_callingLiveData`, `_ucLiveData`, `_messageEventLiveData`, `_spaceEventLiveData`, …). `clearCallData()`
  resets per-call state on disconnect. Evidence: `WebexRepository.kt`. Durable preferences (login type,
  virtual-background-added flag) live in `SharedPreferences` via `utils/SharedPrefUtils`.

## Cross-Cutting Concerns
- **Security:** Three login types — OAuth (web), JWT, Access Token — plus FedRAMP and CUCM/UC (SSO and
  non-SSO). Credentials (`CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI`/`WEBHOOK_URL`) are injected from
  `local.properties` as `BuildConfig` fields and must not be committed. `SCOPE` comes from
  `gradle.properties`. Evidence: `app/build.gradle`, `auth/LoginActivity.kt`, `AndroidManifest.xml`.
- **Observability:** Firebase Crashlytics + Analytics; `com.orhanobut:logger` and Android `Log`; SDK
  diagnostic-log upload/share from `HomeActivity` (`uploadDiagnosticLogs`, `shareDiagnosticsBundle`).
  Evidence: `HomeActivity.kt`, `build.gradle` Crashlytics plugin.

## Non-Functional Posture
**Performance & Footprint (mobile):** Targets Android 7.0+ (minSdk 28). Builds per-ABI split APKs
(`x86`, `x86_64`, `armeabi-v7a`, `arm64-v8a`) plus a universal APK, and packages native `libc++_shared.so`
per ABI. Release build enables R8/minify with ProGuard rules. Evidence: `app/build.gradle` `splits`,
`packagingOptions`, `buildTypes.release`.

<!-- ===== Conditional extras — keep a section only when its Include-if condition holds ===== -->

<!-- Include if: components/services call each other or exchange events -->
## Dependency / Interaction Topology
```mermaid
graph LR
  VM[WebexViewModel] -->|calls| Repo[WebexRepository]
  Repo -->|SDK calls| SDK[Webex SDK]
  SDK -->|CallObserver / *Observer callbacks| Repo
  Repo -->|LiveData post| VM
  VM -->|observe| UI[Feature Activities]
  FCM[KitchenSinkFCMService] -->|incoming call/message| Repo
```
| From | To | Kind (call / event) | Purpose |
|---|---|---|---|
| Feature Activities | WebexViewModel | call | Invoke SDK-backed actions (dial, send message, fetch people) |
| WebexViewModel | WebexRepository | call | Delegate to the shared SDK object |
| Webex SDK | WebexRepository | event | Call/space/membership/message/calendar observer callbacks |
| WebexRepository | WebexViewModel | event | LiveData updates fan out to screens |
| KitchenSinkFCMService | WebexRepository | event | Push-delivered incoming calls / message notifications |

<!-- Include if: the repo has a logging/metrics/audit convention worth standardizing -->
## Observability Patterns
- **Logging:** Android `Log` with per-class `tag`; `com.orhanobut:logger` available. SDK console logger
  toggled via `WebexViewModel.enableConsoleLogger`. Never log credentials.
- **Metrics:** Firebase Analytics; SDK service URLs (METRICS/CLIENT_LOGS/KMS) logged for diagnostics
  (`HomeActivity.kt`).
- **Audit / diagnostics:** Crashlytics crash reporting; SDK diagnostic-log bundle can be uploaded to the
  Webex backend or shared out-of-band (`HomeActivity.uploadDiagnosticsBundle` / `shareDiagnosticsBundle`).

<!-- Include if: cross-repo dependencies are material -->
## Cross-Repo Dependency Graph
- **External services:** Webex cloud via the Cisco Webex Android SDK; Firebase Cloud Messaging.
- **Consumed artifacts:** `com.ciscowebex:webexsdk[-meeting|-wxc|-message]:3.16.3`, resolved from
  `https://devhub.cisco.com/artifactory/webexsdk/` (and Google/Maven Central for AndroidX/others).
- **Published by this repo:** none — this is a standalone sample app.
- Evidence: `build.gradle`, `app/build.gradle`.

<!-- Include if: the security architecture warrants its own view -->
## Security Architecture
- **Trust boundary:** the device app authenticates to Webex identity via OAuth/JWT/Access-Token; tokens
  are held by the SDK's authenticator (`OAuthWebViewAuthenticator` / `TokenAuthenticator`), observed in
  `HomeActivity`.
- **Identity flow:** login type persisted via `SharedPrefUtils`; re-login handled through
  `WebexAuthDelegate.onReLoginRequired` / `onLoginFailed` in `WebexRepository`.
- **FedRAMP:** separate client credentials and restriction checks (`AppConfiguration.containsFedRampRestrictions`,
  FedRAMP `BuildConfig` fields).
- **Secrets:** all client secrets sourced from `local.properties` at build time; none are checked in.
- Full detail: `SECURITY.md`.

---
→ Per-module orientation and detailed design live in `app/ai-docs/app-spec.md`. Routing: `SPEC_INDEX.md`.

## Architecture Reference Links
| Reference | Location | When to read |
|---|---|---|
| Repo conventions | `AGENTS.md` Critical Rules | Constraints every change must obey |
| Contracts index | `CONTRACTS.md` | External SDK/service contract dependencies |
| Security posture | `SECURITY.md` | Auth modes and credential handling |

## WS6 References
N/A — no WS6 spec, platform architecture, shared-service architecture, or enterprise-architecture
documents apply to this standalone Cisco Webex Android SDK sample app. It is a self-contained
demonstrator with no upstream WS6 workstream artifacts governing its design. If an authoritative WS6
source is later identified, link it here and summarize only the local implication.

| WS6 artifact | Relevance to this repo | Link |
|---|---|---|
| N/A | No governing WS6 architecture artifact for this sample app | — |
