<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: architecture@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# ARCHITECTURE — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md). This is the system architecture; per-module detail lives in each manifest-routed module spec.
> Context-efficiency: link to canonical docs — don't duplicate them; this loads on demand, not upfront.

## Design Overview
kitchenSink is a single-module Android application that demonstrates the Cisco Webex Android SDK. It is
deliberately organized by capability (auth, calling, messaging, people, search, webhooks, CUCM/UC,
diagnostics), each capability wired independently through Koin dependency injection so a developer can
read one feature end-to-end without untangling the whole app.

The dominant pattern is **MVVM + Repository over the Webex SDK**: an Activity/Fragment observes a
`ViewModel` (provided by Koin), the ViewModel calls a per-capability `Repository`, and the Repository
calls the Webex SDK's clients (`Phone`, `Spaces`, `Messages`, `People`, `Webhooks`, `Authenticator`).
Because the SDK reports asynchronous events through observer callbacks, the app centralizes SDK
observer registration in `WebexRepository`, which fans a single SDK callback out to many UI observers
via `LiveData`. This keeps call/space/message/membership event handling consistent across screens.

Koin modules are loaded lazily per login type: `KitchenSinkApp.loadKoinModules(LoginType)` selects the
authenticator module (`JWTWebexModule` / `AccessTokenWebexModule` / `OAuthWebexModule`) plus the shared
capability modules, and `unloadKoinModules()` tears them down. This makes the active object graph a
function of the chosen authentication flow.

## Component Inventory & Responsibilities
| Component | Responsibility (one line) | Docs |
|---|---|---|
| `.../kitchensink/` (core) | App bootstrap, Koin wiring, `WebexRepository` SDK facade + observer fan-out, `WebexViewModel`, Home + foreground/call services | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-spec.md` |
| `.../kitchensink/auth/` | OAuth / JWT / AccessToken login flows + FedRAMP gating | `.../auth/ai-docs/auth-spec.md` |
| `.../kitchensink/calling/` | Calls, media controls, closed captions, calendar meetings, incoming-call UI | `.../calling/ai-docs/calling-spec.md` |
| `.../kitchensink/messaging/` | Spaces, teams, memberships, message composer, read-status | `.../messaging/ai-docs/messaging-spec.md` |
| `.../kitchensink/person/` | People get/list/create/update/delete | Untracked — code is source of truth |
| `.../kitchensink/search/` | Space filter search + call history | Untracked — code is source of truth |
| `.../kitchensink/webhooks/` | Webhook CRUD | Untracked — code is source of truth |
| `.../kitchensink/extras/` | Token inspection + crash-trigger diagnostics | Untracked — code is source of truth |
| `.../kitchensink/cucm/` | Cisco CUCM/UC (SSO + non-SSO) login | Untracked — code is source of truth |
| `.../kitchensink/setup/` | Device/media setup before calling | Untracked — code is source of truth |
| `.../kitchensink/firebase/` | FCM push for incoming-call notifications | Untracked — code is source of truth |

## Component Interaction
```mermaid
graph TD
  UI["Activities / Fragments"] --> VM["ViewModels (Koin)"]
  VM --> REPO["Per-capability Repositories"]
  REPO --> WR["WebexRepository (SDK facade + observer fan-out)"]
  WR --> SDK["Webex Android SDK: Phone / Spaces / Messages / People / Webhooks / Auth"]
  SDK --> CLOUD["Webex cloud"]
  SDK -. observer callbacks .-> WR
  WR -. LiveData .-> VM
  FCM["firebase/ FCM service"] -. incoming-call push .-> WR
```
The main path: an Activity binds a Koin-provided ViewModel; the ViewModel delegates to its Repository;
Repositories call the SDK and return results via RxJava `Observable`/`CompletionHandler`. Live SDK
events (calls, space/membership/message events, calendar-meeting events, UC login) enter through
`WebexRepository`'s registered observers and are re-published as `LiveData` the UI subscribes to. The
`firebase/` FCM service delivers incoming-call notifications that resolve into SDK `Call` objects.

## Execution & Flow
### Init & Call Flow
`KitchenSinkApp.onCreate` initializes Firebase and starts Koin → `LoginActivity` selects a `LoginType`
and calls `KitchenSinkApp.loadKoinModules(type)` → the type-specific authenticator + capability modules
load → the user authenticates (`auth/`) → `HomeActivity` routes to a capability screen → the screen's
ViewModel calls its Repository → the Repository invokes the Webex SDK → results return via
RxJava/CompletionHandler and live events via `WebexRepository` → `LiveData` → UI. Evidence:
`KitchenSinkApp.kt`, `auth/LoginActivity.kt`, `HomeActivity.kt`, `WebexRepository.kt`.

## Dependencies
| Dependency | Type (internal / external / peer) | How used | Failure / version handling |
|---|---|---|---|
| `com.ciscowebex:webexsdk` (+ meeting/wxc/message flavors) | external | The SDK the app demonstrates: `Phone`, `Spaces`, `Messages`, `People`, `Webhooks`, `Authenticator` | Pinned `3.16.3`; exactly one flavor active per build (`app/build.gradle`) |
| Firebase (BoM, Messaging, Analytics, Crashlytics) | external | Push for incoming calls; crash/telemetry reporting | BoM `26.1.0`; requires `google-services.json` |
| Koin | peer | Dependency injection for ViewModels/Repositories | `2.2.3` (`Dependencies.kt`) |
| RxJava2 (rxjava/rxandroid/rxkotlin) | peer | Async wrapping of SDK callbacks in Repositories | pinned in `Dependencies.kt` |
| AndroidX + Material + data-binding | peer | UI layer | pinned in `Dependencies.kt` |

<!-- State Model kept: repo.holds_client_state = true -->
### State Model
The app holds in-memory session/call state rather than persisted domain data. `WebexRepository` carries
mutable call/media flags and observer maps (`currentCallId`, `isSendingAudio`, `isLocalVideoMuted`,
`_callObservers`, `_incomingCallListeners`, per-event `MutableLiveData`), and `CallObjectStorage` keeps
a synchronized in-memory registry of active `Call` objects keyed by call id. `clearCallData()` resets
call state at end of call. User preferences (login type, email, FedRAMP, virtual-background flags) live
in `SharedPreferences` via `SharedPrefUtils`. Evidence: `WebexRepository.kt`,
`utils/CallObjectStorage.kt`, `utils/SharedPrefUtils.kt`.

## Cross-Cutting Concerns
- **Security:** Identity is established via the Webex SDK authenticators (OAuth web view, JWT, access
  token) selected in `auth/`; a FedRAMP toggle gates restricted behavior (`auth/LoginActivity.kt`,
  `SettingsStore`). App secrets (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`) are read
  from `local.properties` and `SCOPE` from `gradle.properties`; empty-string defaults ship in
  `app/build.gradle`. See `SECURITY.md`.
- **Observability:** `android.util.Log` throughout, plus Firebase Crashlytics for crash reporting
  (`build.gradle` crashlytics plugin; `extras/` provides deliberate crash triggers for validation).

## Non-Functional Posture
### Performance & Footprint
As a demonstration app the priorities are correctness and coverage of SDK features rather than SLOs.
Media performance is delegated to the Webex SDK and native libraries; the app builds per-ABI APKs
(`x86`, `x86_64`, `armeabi-v7a`, `arm64-v8a`) plus a universal APK, and picks first `libc++_shared.so`
per ABI (`app/build.gradle` `splits`/`packagingOptions`).

<!-- ===== Conditional extras (kept only where the repo profile holds) ===== -->

<!-- Dependency / Interaction Topology kept: repo.components_interact = true -->
## Dependency / Interaction Topology
```mermaid
graph LR
  auth --> core
  calling --> core
  messaging --> core
  person --> core
  search --> core
  webhooks --> core
  cucm --> core
  firebase --> core
  core --> webexsdk[(Webex SDK)]
```
| From | To | Kind (call / event) | Purpose |
|---|---|---|---|
| capability modules | core `WebexViewModel`/`WebexRepository` | call | shared SDK access + call/media operations |
| Webex SDK | core `WebexRepository` | event | call/space/membership/message/calendar/UC observer callbacks |
| `firebase/` FCM service | core `WebexRepository` | event | incoming-call push resolves to a `Call` |
| core → capability ViewModels | UI | event | `LiveData` re-published from SDK observers |

<!-- Observability Patterns kept: repo.observability_convention = true -->
## Observability Patterns
- **Logging:** Unstructured `android.util.Log` (tag + message) is the app-wide convention throughout
  repositories, viewmodels, and activities; there is no correlation-id propagation. Secrets/tokens are
  not logged — `ExtrasRepository` reads tokens only for on-screen inspection, not into logs. Evidence:
  `WebexRepository.kt`, `extras/ExtrasRepository.kt`.
- **Metrics:** No custom metric naming convention or dashboards ship; runtime signal is delegated to
  Firebase Crashlytics crash/telemetry reporting enabled via the `build.gradle` crashlytics plugin.
- **Audit:** No dedicated audit trail. `extras/` provides deliberate crash triggers used to validate
  Crashlytics reporting rather than to audit privileged actions. Evidence: `extras/`.

<!-- Cross-Repo Dependency Graph kept: repo.cross_repo_deps_material = true -->
## Cross-Repo Dependency Graph
- **Internal (same org):** consumes the Cisco Webex Android SDK (`com.ciscowebex:webexsdk`) resolved
  from `devhub.cisco.com/artifactory/webexsdk` (`build.gradle`, `app/build.gradle`).
- **External services:** the Webex cloud (via the SDK) and Firebase Cloud Messaging / Crashlytics.
- **External read-only:** none modified here; the SDK repo is referenced as a versioned artifact only.

<!-- Security Architecture kept: repo.security_arch_warranted = true -->
## Security Architecture
Trust boundary is the device-to-Webex-cloud edge, crossed by the SDK authenticator. Identity flows:
(1) OAuth — `OAuthWebViewAuthenticator` via `OAuthWebLoginActivity`; (2) JWT — `JWTAuthenticator`;
(3) Access token — `TokenAuthenticator`. FedRAMP mode restricts flows and is surfaced as a
non-clickable toggle when `AppConfiguration.containsFedRampRestrictions()` holds. Tokens are held by the
SDK authenticator (`ExtrasRepository` can read/refresh them for inspection); the app stores only
non-secret preferences locally. Evidence: `auth/`, `WebexRepository.kt` (auth delegate), `extras/ExtrasRepository.kt`.

---
→ Per-module orientation and detailed design live in each manifest-routed module spec, source-local as `<module-path>/ai-docs/<module-name>-spec.md`. Routing: `SPEC_INDEX.md`.

## Architecture Reference Links
| Reference | Location | When to read |
|---|---|---|
| Enforceable rules | `RULES.md` | Constraints every architecture-affecting change must obey |
| Contracts index | `CONTRACTS.md` | The in-app facade surface and required external Webex SDK contracts |
| Security posture | `SECURITY.md` | Before changing auth, secrets, or external calls |

## WS6 References
| WS6 artifact | Relevance to this repo | Link |
|---|---|---|
| None on record | No WS6 / platform / shared-service / enterprise-architecture specs are referenced by this sample app; it consumes only the versioned Cisco Webex Android SDK artifact and its native README. | — |
