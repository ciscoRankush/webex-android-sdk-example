<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: architecture@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# ARCHITECTURE — kitchenSink (Cisco Webex Android SDK sample)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md). This is the system architecture; per-module detail lives in each manifest-routed module spec, source-local as `<module-path>/ai-docs/<module-name>-spec.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; this loads on demand, not upfront.

> Draft — generated in assess-only mode from code. Code is the source of truth.

## Design Overview
kitchenSink is a single-module Android application whose entire purpose is to demonstrate the Cisco Webex Android SDK. The design is deliberately thin: the UI (Activities/Fragments + data binding) drives Android `ViewModel`s, which delegate to per-feature `Repository` classes, which in turn call the Webex SDK. The central seam is `WebexRepository`, which owns the `Webex` SDK instance and implements the SDK's `WebexUCLoginDelegate` and `WebexAuthDelegate` callbacks (`app/src/main/java/com/ciscowebex/androidsdk/kitchensink/WebexRepository.kt`).

Wiring is done with Koin dependency injection. `KitchenSinkApp` (the `Application`) starts Koin and, after the user picks a login type, loads a login-type-specific list of feature modules via `loadKoinModules(type)` (`app/src/main/java/com/ciscowebex/androidsdk/kitchensink/KitchenSinkApp.kt`). This is why the app has one core module plus a set of feature packages rather than layered services: each feature package is an independent demonstration of one SDK capability area, sharing only the SDK instance and a few utilities.

Because it is a client sample, the app owns no server-side domain data. Its only local persistence is Android `SharedPreferences` for app preferences (`utils/SharedPrefUtils`) and an in-memory cache of live `Call` objects (`utils/CallObjectStorage.kt`). All durable domain data (spaces, messages, people, calls) is owned by the Webex cloud service and reached through the SDK.

## Component Inventory & Responsibilities
| Component | Responsibility (one line) | Docs |
|---|---|---|
| `kitchensink/` (root) | App core: `KitchenSinkApp`, `WebexRepository` (SDK hub), `WebexViewModel`, Koin wiring | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| `auth/` | OAuth (WebView) / JWT / Access-Token / UC login flows | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/ai-docs/auth-spec.md` |
| `calling/` | Call UI, dialer, closed captions, CUCM call, lock screen | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/ai-docs/calling-spec.md` |
| `messaging/` | Spaces, teams, memberships, message composer, read status | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/ai-docs/messaging-spec.md` |
| `person/` | People lookup via the SDK | No canonical spec (Untracked) |
| `search/` | People/space search | No canonical spec (Untracked) |
| `webhooks/` | Webhook CRUD via the SDK | No canonical spec (Untracked) |
| `firebase/` | FCM push handling + CUCM PushREST | No canonical spec (Untracked) |
| `cucm/` | Unified CM (CUCM) login/SSO | No canonical spec (Untracked) |
| `setup/` | Call/media default setup | No canonical spec (Untracked) |
| `extras/` | Miscellaneous SDK feature demos | No canonical spec (Untracked) |
| `utils/` | Shared helpers (prefs, call storage, constants, permissions) | No canonical spec (Untracked) |

## Component Interaction
```mermaid
graph TD
  UI[Feature Activities / Fragments] --> VM[Feature ViewModels]
  VM --> Repo[Feature Repositories]
  Repo --> WR[WebexRepository ]
  WR --> SDK[Cisco Webex Android SDK]
  SDK --> Cloud[(Webex cloud service)]
  FCM[KitchenSinkFCMService] --> WR
  App[KitchenSinkApp / Koin] -. injects .-> VM
  App -. injects .-> Repo
```
Narrative: `KitchenSinkApp` starts Koin and injects ViewModels/Repositories. UI enters through an Activity (launcher is `auth/LoginActivity`), which routes to a login-type Activity and loads the matching Koin modules. Feature ViewModels call feature Repositories; most delegate to `WebexRepository`, which holds the single `Webex` instance. Inbound push arrives at `firebase/KitchenSinkFCMService`, which calls back into `WebexRepository` and the SDK's `phone.processPushNotification` (`firebase/KitchenSinkFCMService.kt`).

## Execution & Flow
Representative init & call flow (grounded in code):
1. `LoginActivity` reads the saved login type and calls `KitchenSinkApp.loadKoinModules(type)` (`auth/LoginActivity.kt`).
2. The user authenticates via the chosen authenticator; `LoginRepository` calls `authenticator.authorize(...)` and `webex.initialize(...)` (`auth/LoginRepository.kt`).
3. Authenticated feature screens obtain a ViewModel (Koin), which uses a Repository to call the SDK (e.g. `SpacesRepository.fetchSpacesList` → `webex.spaces.list(...)`, `messaging/spaces/SpacesRepository.kt`).
4. Incoming calls may arrive via FCM: `KitchenSinkFCMService.onMessageReceived` → `processFCMMessage` → `webex.phone.processPushNotification` → local notification (`firebase/KitchenSinkFCMService.kt`).

## Dependencies
| Dependency | Type (internal / external / peer) | How used | Failure / version handling |
|---|---|---|---|
| Cisco Webex Android SDK (`com.ciscowebex:webexsdk*` 3.16.3) | external | Core capability — all Webex operations | Pinned per flavor; one variant active at a time (`app/build.gradle`) |
| Firebase (Messaging/Analytics/Crashlytics) | external | Push delivery + crash/analytics | Firebase BOM 26.1.0; `google-services.json` required (`app/build.gradle`) |
| Koin 2.2.3 | external | Dependency injection / module loading | Modules loaded per login type (`KitchenSinkApp.kt`) |
| RxJava2 | external | Async bridging of SDK completion callbacks | `.autoDispose()` in `BaseViewModel` clears subscriptions |
| Glide / Gson / OkHttp / Nimbus JOSE JWT | external | Image loading, JSON, HTTP, JWT | Versions pinned in `Dependencies.kt` |

### State Model
The app owns no server-side domain data; its only client-side state is in-memory/preferences and is process-scoped:
- **DI/lifecycle flags** on `KitchenSinkApp.Companion` (`inForeground`, `isKoinModulesLoaded`, `isUCSSOLogin`) — advanced by process-lifecycle callbacks (`ON_START`/`ON_STOP`) and by `loadKoinModules`/`unloadKoinModules` on login/logout (`KitchenSinkApp.kt`).
- **Live call/session flags** on `WebexRepository` (`currentCallId`, `isSendingAudio`, `isLocalVideoMuted`, …) — mutated by SDK `CallObserver`/delegate callbacks; cleared on call end (`WebexRepository.kt`).
- **Live `Call` cache** in `CallObjectStorage` (in-memory `ArrayList<Call>`) — added on incoming/outgoing call, removed on disconnect (`utils/CallObjectStorage.kt`).
- **App preferences** in `SharedPreferences` via `utils/SharedPrefUtils` (login type, email) — the only durable local state.

Transitions are driven by SDK callbacks and the login/logout flow; nothing here is persisted server-side.

## Cross-Cutting Concerns
- **Security:** Identity via Webex authenticators (OAuth WebView, JWT, Access Token) and UC/CUCM login; secrets (`CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI`/`WEBHOOK_URL` + FedRAMP variants) read from `local.properties`, `SCOPE` from `gradle.properties` (`app/build.gradle`). FedRAMP restrictions gate login UI (`auth/LoginActivity.kt`). See `SECURITY.md`.
- **Observability:** Firebase Crashlytics + Analytics; `WebexRepository` enables SDK crash reporting (`buildCrashEnabledWebex`, `WebexModule.kt`); logging via `com.orhanobut:logger` and `android.util.Log`.

## Non-Functional Posture
Performance & footprint of a mobile sample: ABI splits produce per-architecture APKs plus a universal APK (`app/build.gradle`), keeping install size reasonable across `x86`, `x86_64`, `armeabi-v7a`, `arm64-v8a`. There are no formal SLOs; the app targets interactive responsiveness for calls and messaging, offloading heavy work to the SDK and RxJava schedulers. `[NEEDS HUMAN INPUT]` — no committed performance targets found.

## Dependency / Interaction Topology
```mermaid
graph LR
  auth --> WebexRepository
  calling --> WebexRepository
  messaging --> WebexRepository
  person --> WebexRepository
  search --> WebexRepository
  webhooks --> WebexRepository
  firebase --> WebexRepository
  WebexRepository --> SDK[Webex SDK]
```
| From | To | Kind (call / event) | Purpose |
|---|---|---|---|
| feature repositories | `WebexRepository` / `Webex` | call | Perform SDK operations |
| `WebexRepository` | feature listeners (e.g. `SpaceEventListener`, `CallObserver`) | event | SDK callbacks fan back to features |
| `KitchenSinkFCMService` | `WebexRepository` / `Webex.phone` | call | Process inbound push / incoming calls |

## Caching Catalog
| Cache | Backend | What it holds | TTL | Invalidation trigger |
|---|---|---|---|---|
| `CallObjectStorage` | in-memory synchronized `ArrayList<Call>` | Live `Call` objects keyed by call id | process lifetime | `removeCallObject`/`clearStorage` on call end (`utils/CallObjectStorage.kt`) |

## Observability Patterns
- **Logging:** `com.orhanobut:logger` and `android.util.Log` with per-class tags (e.g. `"WebexRepository"`, `"PUSHREST"`); no correlation-id convention. Never log secrets/tokens.
- **Metrics:** Firebase Analytics; no custom metric naming convention found.
- **Audit:** `[NEEDS HUMAN INPUT]` — no application-level audit trail found (sample app).

## Cross-Repo Dependency Graph
- **Internal (same org):** Cisco Webex Android SDK (`com.ciscowebex:webexsdk*`) — resolved from `devhub.cisco.com` Artifactory (`build.gradle`, `app/build.gradle`).
- **Cross-project:** none in-tree.
- **External read-only:** Firebase services (Google).
- **External services:** Webex cloud service (reached through the SDK); Unified CM (CUCM) for UC calling.

## Security Architecture
Trust boundary is the device/user vs. the Webex cloud. Identity is established by one of three SDK authenticators (OAuth via WebView, JWT, Access Token) or UC/CUCM login; the resulting authenticated `Webex` instance mediates all cloud access (`auth/`, `WebexRepository.kt`). Client credentials are build-time inputs from `local.properties` and are never committed. FedRAMP mode is a compile-time/runtime restriction that constrains available login paths (`auth/LoginActivity.kt`). Tokens are held by the SDK, not by app code. See `SECURITY.md` for the full posture.

---
→ Per-module orientation and detailed design live in each manifest-routed module spec, source-local as `<module-path>/ai-docs/<module-name>-spec.md`. Routing: `SPEC_INDEX.md`.

## Architecture Reference Links
| Reference | Location | When to read |
|---|---|---|
| Architecture decisions | `adr/` | To understand why major design choices were made (none recorded yet — assess-only) |
| Repo patterns | `patterns/` | To follow established implementation conventions (none extracted yet — assess-only) |
| Enforceable rules | `RULES.md` + `rules/` | To understand constraints every architecture-affecting change must obey |

## WS6 References
| WS6 artifact | Relevance to this repo | Link |
|---|---|---|
| N/A | No WS6 platform/enterprise architecture artifact applies to this standalone sample. | — |
