<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: architecture@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# ARCHITECTURE — kitchenSink (Cisco Webex Android SDK Example)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md). This is the system architecture; per-module detail lives in each manifest-routed module spec, source-local as `app/ai-docs/app-spec.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; this loads on demand, not upfront.

## Design Overview
Kitchen Sink is a single-module Android application whose purpose is to demonstrate the Cisco Webex
Android SDK. Its architecture is a thin MVVM shell over the SDK: Activities/Fragments render UI, one
shared `WebexViewModel` exposes SDK operations and results as `LiveData`, and `WebexRepository` is the
single seam that holds the `Webex` instance and implements the SDK's delegate/observer callbacks
(`WebexRepository.kt`, `WebexViewModel.kt`). The app deliberately keeps almost no business logic of its
own — the SDK owns calling, messaging, auth, and transport — so the code reads as example usage.

The key structural choice is **dependency injection by Koin with a module per feature area**
(`WebexModule.kt` and each feature's `...Module`). At startup `KitchenSinkApp` calls `startKoin`, and on
login it loads the full set of feature modules selected by the chosen `LoginType`
(`KitchenSinkApp.loadKoinModules`); logout unloads them. This makes each feature (auth, calling,
messaging, search, person, webhooks, extras, calendar meetings) an independently wired unit that shares
the single `webexModule` singleton.

Because the app targets four SDK variants, Gradle **product flavors** (`full`, `meeting`, `wxc`,
`message`) decide at build time which `com.ciscowebex:webexsdk*` artifact is linked (`app/build.gradle`).
This is the one repo-wide variability axis and explains the flavor-scoped dependency declarations.

## Component Inventory & Responsibilities
| Component | Responsibility (one line) | Docs |
|---|---|---|
| `app/` | The entire Kitchen Sink demo app: UI, DI wiring, SDK access, and all feature areas. | `app/ai-docs/app-spec.md` |

Within the single `app/` module, the notable internal areas (all documented in the module spec, not as
separate manifest modules) are: `auth/` (OAuth/JWT/AccessToken/CUCM login), `calling/` (calls, meetings,
captions), `messaging/` (spaces, teams, composer, search), `search/`, `person/`, `webhooks/`,
`extras/`, `firebase/` (FCM), and `utils/`.

## Component Interaction
```mermaid
flowchart LR
  UI[Activities / Fragments] --> VM[WebexViewModel LiveData]
  VM --> Repo[WebexRepository]
  Repo --> SDK[Webex Android SDK]
  SDK --> Cloud[Webex cloud + identity provider]
  FCM[KitchenSinkFCMService] --> Repo
  App[KitchenSinkApp startKoin] -. loads by LoginType .-> VM
  App -. loads .-> Repo
```
Main paths: `KitchenSinkApp` bootstraps Koin and loads feature modules on login (`KitchenSinkApp.kt`);
Activities obtain `WebexViewModel` via Koin (`by viewModel()`, e.g. `auth/LoginActivity.kt`); the
ViewModel calls into `WebexRepository`, which holds the `Webex` instance and forwards SDK observer/
delegate callbacks back up as `LiveData`. Firebase push arrives through `KitchenSinkFCMService`
(`AndroidManifest.xml`).

## Execution & Flow
**App start & login flow** (grounded in `KitchenSinkApp.kt`, `auth/LoginActivity.kt`,
`WebexModule.kt`): App process starts → `KitchenSinkApp.onCreate` initializes Firebase and `startKoin`
→ launcher `LoginActivity` resolves `WebexViewModel` and, on the user's chosen `LoginType`
(OAuth/JWT/AccessToken), `KitchenSinkApp.loadKoinModules` loads the feature modules → the selected auth
activity drives the SDK's authenticator → on success the app navigates into the feature UI
(HomeActivity and feature activities). Logout calls `unloadKoinModules`.

## Dependencies
| Dependency | Type (internal / external / peer) | How used | Failure / version handling |
|---|---|---|---|
| `com.ciscowebex:webexsdk*` 3.16.3 | external | Core SDK linked per flavor; all Webex behavior | Pinned 3.16.3; resolved from Cisco devhub Maven registry (`build.gradle`) |
| Webex cloud + identity provider | external | Auth, calling, messaging backends | Network-dependent; errors surfaced via SDK failure-reason enums (`WebexRepository.kt`) |
| Firebase (BoM 26.1.0) | external | Crashlytics, Analytics, Cloud Messaging | Version via `firebase-bom`; init in `KitchenSinkApp.onCreate` |
| Koin 2.2.3 | external | Dependency injection (module-per-feature) | Pinned in `Versions.kt` |
| RxJava2 / RxAndroid / RxKotlin | external | Async composition in feature code | Pinned in `Dependencies.kt` |
| AndroidX (AppCompat, ConstraintLayout, RecyclerView, ViewPager2, DataBinding, Media) | external | UI toolkit | Pinned in `Dependencies.kt` |

### State Model
<!-- repo.holds_client_state = true -->
Client state is UI/session-scoped, not persisted domain data: `WebexViewModel` exposes many
`MutableLiveData`/`LiveData` streams (call, auth, UC, share state, etc.) that Activities observe
(`WebexViewModel.kt`); `KitchenSinkApp` holds process-level flags (`inForeground`, `isUCSSOLogin`,
`isKoinModulesLoaded`) and the `KitchenSinkApp.instance` singleton (`KitchenSinkApp.kt`); durable
preferences (login type, email, FedRAMP toggle) live in `SharedPreferences` via `utils/SharedPrefUtils`.
Transitions are triggered by user actions and SDK callbacks; Koin module load/unload gates whether
feature state is available.

## Cross-Cutting Concerns
- **Security:** Auth uses the Webex SDK authenticators for OAuth, JWT, and AccessToken flows (`auth/`
  activities). Client credentials (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`) are read
  from `local.properties` at build time and default to empty; `SCOPE` comes from `gradle.properties`
  (`app/build.gradle`). FedRAMP restrictions switch configuration when applicable
  (`AppConfiguration.containsFedRampRestrictions()`). See `SECURITY.md`.
- **Observability:** Per-class `android.util.Log` tags (e.g. `WebexRepository`, `WebexViewModel`) and
  Firebase Crashlytics enabled at build (`build.gradle`) and via the SDK's `enableCrashReporting`
  (`WebexModule.kt`). No structured/correlation-id logging convention. See `SERVICE_STATE.md`.

## Non-Functional Posture
**Performance & footprint (Android app):** Targets Android 7.0+ (minSdk 28, compileSdk 34). Ships
per-ABI split APKs (`x86`, `x86_64`, `armeabi-v7a`, `arm64-v8a`) plus a universal APK, and the release
build enables R8/ProGuard minification (`app/build.gradle`, `proguard-rules.pro`). No formal SLOs; this
is a demo client, so responsiveness during calls/media is the practical quality bar. `[NEEDS HUMAN
INPUT]` for any explicit performance targets.

<!-- ===== Conditional extras — keep a section only when its Include-if condition holds ===== -->

## Dependency / Interaction Topology
<!-- repo.components_interact = true -->
```mermaid
flowchart LR
  LoginActivity -->|call| WebexViewModel
  WebexViewModel -->|call| WebexRepository
  WebexRepository -->|call| WebexSDK
  WebexRepository -.->|observer callbacks| WebexViewModel
  KitchenSinkFCMService -->|push event| WebexRepository
  KitchenSinkApp -->|startKoin + loadKoinModules| WebexViewModel
```
| From | To | Kind (call / event) | Purpose |
|---|---|---|---|
| `LoginActivity` (and feature activities) | `WebexViewModel` | call | Invoke SDK operations, observe LiveData |
| `WebexViewModel` | `WebexRepository` | call | Access the `Webex` instance / SDK ops |
| `WebexRepository` | `WebexViewModel` | event | SDK observer/delegate callbacks → LiveData |
| `KitchenSinkFCMService` | `WebexRepository` | event | Incoming push (e.g. call/message notifications) |
| `KitchenSinkApp` | Koin graph | call | Bootstrap + load/unload feature modules by `LoginType` |

## Observability Patterns
<!-- repo.observability_convention = true -->
- **Logging:** Class-scoped `android.util.Log` with a per-class `tag` field (e.g. `WebexRepository.tag`,
  `WebexViewModel.tag`). No JSON/correlation-id convention. Never log auth credentials or tokens.
- **Metrics:** None app-owned; crash/usage telemetry via Firebase Crashlytics/Analytics
  (`KitchenSinkApp.onCreate`, `build.gradle`).
- **Audit:** `[NEEDS HUMAN INPUT]` — no app-specific audit trail found in code.

## Cross-Repo Dependency Graph
<!-- repo.cross_repo_deps_material = true -->
- **Internal (same org):** N/A — this demo app is a leaf repo; it does not consume or publish any
  other same-org SDD/source repo (`.sdd/manifest.json` topology `Single-repo`, no internal repo deps).
- **Cross-project:** Consumes the Cisco Webex Android SDK artifacts `com.ciscowebex:webexsdk*` 3.16.3
  (flavors `full` / `meeting` / `wxc` / `message`) resolved per Gradle product flavor from the Cisco
  devhub Maven registry `devhub.cisco.com` (`app/build.gradle`, `build.gradle`). No source is shared —
  only the published binary SDK contract.
- **External read-only:** N/A — no external repositories are vendored or referenced read-only.
- **External services:** Cisco Webex cloud + identity provider (OAuth / JWT / AccessToken auth, calling,
  messaging, transport, owned by the SDK); Firebase (Crashlytics, Analytics, Cloud Messaging) via
  `firebase-bom` 26.1.0 (`KitchenSinkApp.kt`, `build.gradle`).

## Security Architecture
<!-- repo.security_arch_warranted = true -->
Trust boundary is the device app ↔ Webex cloud/identity provider. Identity is established through one of
three SDK authenticators selected by `LoginType` (OAuth via `OAuthWebLoginActivity`, JWT via
`JWTLoginActivity`, AccessToken via `AccessTokenLoginActivity`) plus a CUCM (`cucm/UCLoginActivity`)
path; the app persists only the chosen login type/email in preferences, not long-lived secrets in
source. Build-time client credentials are injected from `local.properties` (empty defaults) into
`BuildConfig` fields (`app/build.gradle`). Transport encryption and token exchange are owned by the
Webex SDK. FedRAMP mode adjusts allowed configuration. Detailed posture: `SECURITY.md`.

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
| N/A | No WS6 platform/enterprise architecture source is referenced by this demo repo. | — |
