<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: architecture@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# ARCHITECTURE — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md). This is the system architecture; per-module detail lives in each manifest-routed module spec, source-local as `app/ai-docs/app-spec.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; this loads on demand, not upfront.

## Design Overview
kitchenSink is a single-module Android application whose purpose is to demonstrate the Cisco Webex Android SDK end to end. The app is deliberately thin: it owns no backend and no persistent domain data. Instead it wires UI screens to the SDK and surfaces the results, so developers can copy working call/message/meeting/auth flows.

The design centers on an observer-plus-state repository, not a strict single-gateway facade. `WebexRepository` (`app/src/main/java/com/ciscowebex/androidsdk/kitchensink/WebexRepository.kt`) wraps a `Webex` SDK object, registers the SDK's observers (space, membership, message, calendar-meeting, call), holds in-memory call/space/message state, and republishes events as Android `LiveData`. `WebexViewModel` sits between the UI and the SDK but is **also a direct SDK caller**: it is Koin-constructed with its own `Webex` instance and invokes `webex.phone.*` (dial, connect phone services, advanced settings, preview/bandwidth) and `webex.authenticator?.deauthorize` directly, delegating call-state, observer registration, and virtual-background operations to `WebexRepository` (`WebexViewModel.kt`). Dependency injection is handled by Koin, and the set of modules that gets loaded depends on the chosen login type (`KitchenSinkApp.loadKoinModules`).

Because the SDK ships in mutually exclusive flavors (`full`, `meeting`, `wxc`, `message`), the build defines matching product flavors and per-flavor SDK dependencies; only one flavor's SDK is compiled into a given variant (`app/build.gradle`).

## Component Inventory & Responsibilities
| Component | Responsibility (one line) | Docs |
|---|---|---|
| `app/` | The whole Android demo app: auth, calling/meetings, messaging, spaces/teams, webhooks, and SDK settings UI | `app/ai-docs/app-spec.md` |

Within `app/`, the notable internal collaborators (documented in the module spec) are `KitchenSinkApp` (Application + Koin bootstrap), `WebexRepository` (SDK facade + in-memory state), `WebexViewModel` (UI-facing view model), and the feature UI packages `auth/`, `calling/`, `messaging/`, `search/`, `webhooks/`, `cucm/`, `extras/`, `firebase/`, `utils/`.

## Component Interaction
```mermaid
flowchart TD
  UI[Activities / Fragments\n(data-binding)] -->|observe LiveData| VM[WebexViewModel]
  VM -->|direct: phone.dial / connectPhoneServices / setAdvancedSetting / authenticator.deauthorize| SDK[Webex SDK\nauth/phone/messages/spaces/calendarMeetings]
  VM -->|delegate: state / observers / virtual backgrounds| REPO[WebexRepository]
  REPO -->|calls| SDK
  SDK -->|observers / CompletionHandler| REPO
  KOIN[Koin DI] -.provides.-> VM
  KOIN -.provides.-> REPO
  FCM[Firebase Cloud Messaging] -->|push| SVC[KitchenSinkFCMService]
  SVC --> REPO
```
The launcher `LoginActivity` (`app/src/main/AndroidManifest.xml`) selects a login type and asks `KitchenSinkApp` to load the matching Koin modules; screens then obtain `WebexViewModel` via Koin and observe its `LiveData`. Inbound call notifications arrive through `KitchenSinkFCMService` and are routed into the repository's incoming-call listeners.

## Execution & Flow
**App Start & Login Flow:** `KitchenSinkApp.onCreate` initializes Firebase and starts Koin → `LoginActivity` (LAUNCHER) reads the saved login type and loads the corresponding Koin modules (`JWT`/`AccessToken`/`OAuth`) → the matching login Activity authenticates via the SDK's `Authenticator` → on success the app proceeds to `HomeActivity` and registers SDK observers through `WebexRepository`. Evidence: `KitchenSinkApp.kt`, `auth/LoginActivity.kt`, `WebexModule.kt`.

## Dependencies
| Dependency | Type (internal / external / peer) | How used | Failure / version handling |
|---|---|---|---|
| `com.ciscowebex:webexsdk*` 3.16.3 | external | Core Webex functionality (auth, calling, messaging, meetings) | One flavor per variant; pinned to 3.16.3 from `devhub.cisco.com` (`app/build.gradle`) |
| Firebase (FCM/Analytics/Crashlytics) | external | Push notifications, analytics, crash reporting | Requires `google-services.json`; build fails without it |
| Koin | external | Dependency injection, per-login-type module loading | Pinned via `buildSrc` `Dependencies` |
| RxJava / RxAndroid / RxKotlin | external | Async composition around SDK callbacks | Pinned via `buildSrc` |
| AndroidX + Material + data-binding | external | UI toolkit | Pinned via `buildSrc` |

### State Model
<!-- repo.holds_client_state = true -->
The app holds transient, in-memory client state; it persists nothing durable except lightweight preferences. `WebexRepository` (`WebexRepository.kt`) holds the active call/space/message state: `currentCallId`/`oldCallId`, mute/video/share flags (`isSendingAudio`, `isLocalVideoMuted`, `isRemoteScreenShareON`, …), the `participantMuteMap`, UC-login connection status, and a set of `MutableLiveData` streams republishing SDK events. `clearCallData()` resets the call fields (`isAddedCall`, `currentCallId`, `oldCallId`, `incomingCallJoinedCallId`, the media toggles) and nulls the call `LiveData` streams at end-of-call. `clearSpaceData()` is narrower: it only nulls `spaceEventListener` and does **not** reset `isSpaceCallStarted` or `spaceCallId` — those two fields are changed solely inside the `SpaceObserver` callbacks (`SpaceCallStarted` sets them, `SpaceCallEnded` clears them, `WebexRepository.kt`), so after `clearSpaceData()` they retain whatever the last space-call event left them at until a further observer event updates them. Login-type and toggle preferences are stored via `utils/SharedPrefUtils`.

## Cross-Cutting Concerns
- **Security:** Authentication uses the Webex SDK `Authenticator` in three modes — OAuth (web), JWT, and Access-Token (`auth/LoginActivity.kt`). OAuth `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI` and `WEBHOOK_URL` are injected from `local.properties` into `BuildConfig` (`app/build.gradle`); `SCOPE` comes from `gradle.properties`. FedRAMP toggles gate a restricted configuration (`auth/LoginActivity.kt`, `AppConfiguration`). See [`SECURITY.md`](SECURITY.md).
- **Observability:** Firebase Crashlytics + Analytics are enabled at the Gradle plugin level; `Webex.enableCrashReporting(true)` is set at construction (`WebexModule.kt`). Logging uses Orhanobut Logger 2.2.0 and `android.util.Log` with a per-component tag; the SDK log level is configurable (`WebexRepository.LogLevel`).

## Non-Functional Posture
**Performance & Footprint (mobile app):** Minimum Android 9 / API 28 — `app/build.gradle` delegates `minSdk` to `Versions.minSdk`, whose native declaration is `const val minSdk = 28` in `buildSrc/src/main/java/com/ciscowebex/androidsdk/build/Dependencies.kt` (`compileSdk`/`targetSdk` = 34). Ships per-ABI split APKs (`x86`, `x86_64`, `armeabi-v7a`, `arm64-v8a`) plus a universal APK, and enables R8/ProGuard minification on release (`app/build.gradle`). Media/calling performance characteristics are owned by the Webex SDK, not this app.

<!-- repo.owns_datastore = false → Data & Schema section dropped -->
<!-- repo.domain_data_across_components = false → Object / Data Ownership section dropped -->
<!-- repo.caches_data = false → Caching Catalog section dropped -->
<!-- repo.shared_base_libs = false → Shared / Base Libraries section dropped -->
<!-- repo.is_monorepo = false → Package Map section dropped -->
<!-- repo.multi_platform = false → Platform Matrix section dropped -->
<!-- repo.published_package = false → Release & Versioning section dropped -->
<!-- repo.embedded_in_host = false → Host Integration & Theming section dropped -->
<!-- repo.cross_repo_deps_material = false → Cross-Repo Dependency Graph section dropped -->

## Dependency / Interaction Topology
<!-- repo.components_interact = true -->
```mermaid
flowchart LR
  LoginActivity -->|loadKoinModules| KitchenSinkApp
  Activities -->|viewModel()| WebexViewModel
  WebexViewModel -->|direct SDK calls| WebexSDK
  WebexViewModel -->|state/observers/VB| WebexRepository
  WebexRepository -->|delegate/observers| WebexSDK
  KitchenSinkFCMService -->|incoming call / token| WebexRepository
```
| From | To | Kind (call / event) | Purpose |
|---|---|---|---|
| `LoginActivity` | `KitchenSinkApp` | call | Load Koin modules for the chosen login type |
| Activities/Fragments | `WebexViewModel` | call + event | Invoke operations; observe `LiveData` results |
| `WebexViewModel` | Webex SDK | call | Direct SDK calls (`webex.phone.dial`/`connectPhoneServices`/`setAdvancedSetting`, `webex.authenticator.deauthorize`, `Call` ops) |
| `WebexViewModel` | `WebexRepository` | call | Delegate call-state, observer registration, and virtual-background ops |
| `WebexRepository` | Webex SDK | call + event | SDK operations it owns and observer callbacks |
| `KitchenSinkFCMService` | `WebexRepository` | event | Route push-delivered incoming-call notifications |

## Observability Patterns
<!-- repo.observability_convention = true -->
- **Logging:** `android.util.Log` and Orhanobut Logger 2.2.0; each class defines a `tag` (e.g. `WebexRepository.tag = "WebexRepository"`). The SDK's own verbosity is set via `WebexRepository.LogLevel`.
- **Metrics:** Firebase Analytics (`Dependencies.firebaseAnalytics`, `google-services` plugin).
- **Audit:** Crashlytics captures crashes (`Webex.enableCrashReporting(true)` in `WebexModule.kt`); no domain audit trail is owned by the app.

## Infrastructure Matrix
<!-- repo.deploys_to_infra = true -->
| Category | In use | Notes |
|---|---|---|
| Datastores | none owned | Domain data lives in Webex cloud services, accessed via the SDK |
| Messaging / streaming | Firebase Cloud Messaging | Push for incoming calls/notifications (`KitchenSinkFCMService`) |
| Cloud / platform services | Webex cloud (via SDK), Google Firebase | SDK resolved from `devhub.cisco.com`; Firebase via `google-services` |

## Security Architecture
<!-- repo.security_arch_warranted = true -->
Trust boundary is the device-to-Webex-cloud edge. Identity is established through the Webex SDK `Authenticator` in one of three flows (OAuth web, JWT, Access Token), selected in `auth/LoginActivity.kt`. OAuth client credentials and redirect URI are compiled from `local.properties` into `BuildConfig` and are never committed. A FedRAMP mode (`AppConfiguration.containsFedRampRestrictions()`, `SettingsStore.isFedRAMPEmployee()`) constrains configuration for restricted deployments. Transport encryption and token lifecycle are owned by the SDK. Full posture: [`SECURITY.md`](SECURITY.md).

---
→ Per-module orientation and detailed design live in each manifest-routed module spec, source-local as `app/ai-docs/app-spec.md`. Routing: `SPEC_INDEX.md`.

## Architecture Reference Links
| Reference | Location | When to read |
|---|---|---|
| Architecture decisions | `adr/` | To understand why major design choices were made and what alternatives were rejected |
| Repo patterns | `patterns/` | To follow established implementation conventions reflected in this architecture |
| Enforceable rules | `RULES.md` + `rules/` | To understand constraints every architecture-affecting change must obey |

## WS6 References
| WS6 artifact | Relevance to this repo | Link |
|---|---|---|
| N/A | No WS6 platform/enterprise architecture document applies to this sample app | — |
