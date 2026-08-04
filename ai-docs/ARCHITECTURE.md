<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: architecture@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->
# ARCHITECTURE — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md). This is the system architecture; per-module detail lives in each manifest-routed module spec.
> Context-efficiency: link to canonical docs — don't duplicate them; this loads on demand, not upfront.

## Design Overview
kitchenSink is a single-module Android application whose job is to demonstrate the Cisco Webex Android
SDK by sequence. The design is deliberately thin: every feature screen is a thin UI layer over an
`androidx.lifecycle.ViewModel` that calls the Webex SDK and republishes results as `LiveData`. There is
no backend and no owned datastore — all domain data (people, spaces, messages, calls) lives in the
Webex cloud and is reached through the SDK.

The one piece of shared architecture is the **session hub**: `WebexViewModel` (backed by
`WebexRepository`) owns the single `Webex` instance, registers the SDK observers (call, message, space,
membership, calendar-meeting, UC-login), and exposes the app-wide `LiveData` streams that feature
screens observe. Dependency injection is done with Koin: `KitchenSinkApp` loads a fixed set of modules
at login time (`mainAppModule`, `webexModule`, `loginModule`, `callModule`, `messagingModule`,
`personModule`, `searchModule`, `searchPeopleModule`, `webhooksModule`, `extrasModule`,
`calendarMeetingsModule`) and unloads them on logout.

The app is organized by capability package (`auth/`, `calling/`, `messaging/`, `webhooks/`, plus
supporting `person/`, `search/`, `cucm/`, `setup/`, `extras/`). Each package maps to Android activities
declared in `app/src/main/AndroidManifest.xml`, so the manifest is the authoritative screen inventory.

## Component Inventory & Responsibilities
| Component | Responsibility (one line) | Docs |
|---|---|---|
| `kitchensink/` (core) | App bootstrap, Koin DI, shared `Webex` session hub, base classes, FCM/foreground services | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-spec.md` |
| `kitchensink/auth/` | Sign-in: OAuth web, JWT, access token | `.../kitchensink/auth/ai-docs/auth-spec.md` |
| `kitchensink/calling/` | Calls & meetings: dial, controls, screen share, captions, calendar meetings | `.../kitchensink/calling/ai-docs/calling-spec.md` |
| `kitchensink/messaging/` | Teams, spaces, people, memberships, message composer | `.../kitchensink/messaging/ai-docs/messaging-spec.md` |
| `kitchensink/webhooks/` | Webhook CRUD | `.../kitchensink/webhooks/ai-docs/webhooks-spec.md` |
| `kitchensink/person/`, `search/`, `cucm/`, `setup/`, `extras/` | Supporting feature screens (Untracked in this pass) | `SPEC_INDEX.md` |

## Component Interaction
```mermaid
graph TD
  Login[LoginActivity] --> Home[HomeActivity]
  Home --> Auth[auth/]
  Home --> Call[calling/]
  Home --> Msg[messaging/]
  Home --> Hook[webhooks/]
  Home --> Misc[person / search / cucm / setup / extras]
  subgraph Hub[Session hub]
    VM[WebexViewModel] --> Repo[WebexRepository]
  end
  Auth --> VM
  Call --> VM
  Msg --> VM
  Hook --> VM
  Repo --> SDK[Webex Android SDK]
```
Feature activities obtain a `WebexViewModel` (or a feature ViewModel) through Koin, invoke SDK calls,
and observe `LiveData`. `WebexRepository` implements the SDK delegate/observer interfaces
(`WebexAuthDelegate`, `WebexUCLoginDelegate`, call/message/space/membership observers) and fans events
out to the ViewModel. Entry point: `LoginActivity` (the launcher) → `HomeActivity` (the router to every
feature). Evidence: `HomeActivity.kt`, `WebexViewModel.kt`, `WebexRepository.kt`, `KitchenSinkApp.kt`.

## Execution & Flow
**App / Sign-in Flow (representative):** launch `LoginActivity` → user picks OAuth/JWT/AccessToken →
`KitchenSinkApp.loadKoinModules(type)` loads the DI graph → `LoginViewModel` drives the chosen
`Webex.authenticator` → on success, register FCM token and open `HomeActivity` → `HomeActivity` routes
to a feature activity (e.g. `CallActivity`, `MessagingActivity`, `WebhooksActivity`), which observes the
shared `WebexViewModel` `LiveData`. Evidence: `auth/LoginActivity.kt`, `auth/LoginViewModel.kt`,
`KitchenSinkApp.kt`, `HomeActivity.kt`.

## Dependencies
| Dependency | Type (internal / external / peer) | How used | Failure / version handling |
|---|---|---|---|
| `com.ciscowebex:webexsdk` | external | The whole point: all Webex capabilities | Resolved from `devhub.cisco.com` or local `aars/`; pinned `3.16.3` per flavor (`app/build.gradle`) |
| Firebase (BoM 26.1.0) | external | Push (FCM), analytics, crash reporting | Requires `google-services.json`; plugin applied in `app/build.gradle` |
| Koin `2.2.3` | peer | Dependency injection / module lifecycle | Modules loaded at login, unloaded at logout (`KitchenSinkApp.kt`) |
| RxJava2 / RxAndroid / RxKotlin | peer | Async bridging of SDK callbacks to `LiveData` | `CompositeDisposable` auto-dispose in `BaseViewModel.kt` |
| AndroidX (AppCompat, data binding, ViewPager2, RecyclerView, Material) | peer | UI toolkit | Versions pinned in `buildSrc/.../Dependencies.kt` |

<!-- repo.holds_client_state = true -->
### State Model
The app owns no persistent domain data; client-side state is the in-memory session model plus a few
process-global flags. `KitchenSinkApp` holds `inForeground`, `isUCSSOLogin`, and `isKoinModulesLoaded`;
login/logout transitions load/unload the Koin module graph (`KitchenSinkApp.kt`). Session state lives in
`WebexViewModel` as `LiveData` streams that SDK observer callbacks in `WebexRepository` mutate, and
feature screens observe. Login type is persisted via `SharedPrefUtils` so the DI graph can be restored on
process restart. Evidence: `KitchenSinkApp.kt`, `WebexViewModel.kt`, `WebexRepository.kt`.

## Cross-Cutting Concerns
- **Security:** OAuth/JWT/access-token sign-in via `Webex.authenticator`; client credentials and webhook
  URL come from `local.properties` (`app/build.gradle` `buildConfigField`s), `SCOPE` from
  `gradle.properties`. FedRAMP configuration is gated at login (`auth/LoginActivity.kt`). See `SECURITY.md`.
- **Observability:** `android.util.Log` is used throughout with per-class `tag` fields; Firebase
  Crashlytics and Analytics are wired in `app/build.gradle`; the app can upload SDK diagnostic logs
  (`WebexViewModel` `UploadDiagnosticLogsResponse`).

## Non-Functional Posture
**Performance & Footprint (mobile app):** targets Android 7.0+ (minSdk 28) up to SDK 34; per-ABI APK
splits (`x86`, `x86_64`, `armeabi-v7a`, `arm64-v8a`) plus a universal APK; release builds enable R8
minification (`app/build.gradle`). Media/calling load is handled by the native Webex SDK, not app code.

<!-- repo.components_interact = true -->
## Dependency / Interaction Topology
```mermaid
graph LR
  FA[Feature Activities] -->|call| VM[WebexViewModel]
  VM -->|observe LiveData| FA
  VM --> Repo[WebexRepository]
  Repo -->|SDK observers/delegates| SDK[Webex SDK]
  SDK -->|events| Repo
  KS[KitchenSinkApp] -->|Koin load/unload| VM
```
| From | To | Kind (call / event) | Purpose |
|---|---|---|---|
| Feature activity | WebexViewModel | call | Invoke SDK operation |
| WebexViewModel | Feature activity | event (LiveData) | Publish result / error |
| Webex SDK | WebexRepository | event (observer/delegate) | Deliver call/message/space/membership/auth events |
| KitchenSinkApp | DI graph | call | Load/unload Koin modules on login/logout |

<!-- repo.observability_convention = true -->
## Observability Patterns
- **Logging:** unstructured `android.util.Log` with a per-class `tag` string (e.g. `WebexViewModel`,
  `WebexRepository`); no correlation-id convention. Never log tokens/credentials.
- **Metrics / crash:** Firebase Analytics + Crashlytics (`app/build.gradle`).
- **Audit:** none app-side; the Webex backend owns audit.

<!-- repo.shared_base_libs = true -->
## Shared / Base Libraries
| Library | What every module inherits from it | Version floor |
|---|---|---|
| `BaseViewModel` | Rx `CompositeDisposable` + `autoDispose()` lifecycle cleanup | in-repo (`BaseViewModel.kt`) |
| `BaseActivity` | Common `webexViewModel`, logging `tag`, shared activity setup | in-repo (`BaseActivity.kt`) |
| `utils/` | `SharedPrefUtils`, `CallObjectStorage`, `Constants`, dialog/permission helpers | in-repo |

<!-- repo.cross_repo_deps_material = true -->
## Cross-Repo Dependency Graph
- **Internal (same org):** consumes the Webex Android SDK (`com.ciscowebex:webexsdk`) published to
  `devhub.cisco.com`; this app is a downstream consumer only.
- **External services:** Webex cloud (via SDK), Firebase Cloud Messaging / Analytics / Crashlytics.
- **External read-only:** the SDK's own README is linked from this repo's `README.md` for usage examples.

<!-- repo.security_arch_warranted = true -->
## Security Architecture
- **Trust boundary:** the device app ↔ Webex cloud. Identity is established by the SDK `Authenticator`
  (OAuth web view, JWT, or access token); the app never holds long-lived Webex credentials itself.
- **Credential flow:** OAuth `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI` and `WEBHOOK_URL` are injected as
  `BuildConfig` fields from `local.properties`; `SCOPE` from `gradle.properties`. FedRAMP variants use
  separate `FEDRAMP_*` fields (`app/build.gradle`).
- **Transport:** all traffic to Webex/Firebase is HTTPS handled by the SDK / Firebase libraries.

---
→ Per-module orientation and detailed design live in each manifest-routed module spec. Routing: `SPEC_INDEX.md`.

## Architecture Reference Links
| Reference | Location | When to read |
|---|---|---|
| Enforceable rules | `RULES.md` | Constraints every architecture-affecting change must obey |
| Contracts index | `CONTRACTS.md` | The app's consumed SDK surfaces and internal boundaries |
| Security posture | `SECURITY.md` | Before touching auth, tokens, or credential config |

## WS6 References
| WS6 artifact | Relevance to this repo | Link |
|---|---|---|
| — | No WS6 platform/enterprise-architecture artifacts are referenced by this sample app. | — |
