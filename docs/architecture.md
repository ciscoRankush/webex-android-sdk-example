---
type: Architecture
title: kitchenSink architecture
description: Repository-wide boundaries, resources, interactions, dependencies, and cross-cutting architecture for the Webex Android SDK Kitchen Sink app.
tags: [architecture]
---
<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: architecture@0.3.0
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# kitchenSink architecture

Canonical repository-wide architecture for the Cisco Webex Android SDK Kitchen
Sink sample app. This draft was generated in assess-only mode; claims are
grounded in source but not yet human-verified.

Related context: [specification index](specs/) ·
[documentation agent instructions](AGENTS.md)

## Applicability

| Condition ID                         | Status     | Evidence or reason | Owned section                       |
| ------------------------------------ | ---------- | ------------------ | ----------------------------------- |
| `repo.owns_datastore`                | N/A        | No app-owned database; state is in-memory and `SharedPreferences` (`utils/SharedPrefUtils`) | Repository data and schema |
| `repo.holds_client_state`            | Applicable | `WebexRepository` holds call/session state; `LiveData` streams to UI | Client state model |
| `repo.components_interact`           | Applicable | Koin modules wire feature packages to `WebexRepository`/SDK (`WebexModule.kt`) | Dependency and interaction topology |
| `repo.domain_data_across_components` | N/A        | Single client app; no cross-component domain data ownership | Object and data ownership |
| `repo.caches_data`                   | N/A        | No explicit repository-owned cache found | Caching catalog |
| `repo.observability_convention`      | Applicable | `android.util.Log` throughout; Firebase Crashlytics/Analytics enabled | Observability patterns |
| `repo.deploys_to_infra`              | N/A        | Client Android app; not deployed to server infrastructure | Runtime and infrastructure |
| `repo.shared_base_libs`              | N/A        | Only `buildSrc` build logic is shared; no shared runtime base lib | Shared and base libraries |
| `repo.is_monorepo`                   | N/A        | Single `:app` module (`settings.gradle`) | Package map and dependencies |
| `repo.multi_platform`                | N/A        | Android only | Platform matrix |
| `repo.published_package`             | N/A        | Sample app, not published as a library | Release and versioning |
| `repo.embedded_in_host`              | N/A        | Standalone application | Host integration and theming |
| `repo.exposes_commands_or_artifacts` | N/A        | No CLI/generator surface | Commands and generated artifacts |
| `repo.cross_repo_deps_material`      | Applicable | Depends materially on the external Webex Android SDK and Firebase | Cross-repository topology |
| `repo.security_arch_warranted`       | Applicable | OAuth/JWT/token auth, FedRAMP handling, credentials in `local.properties` | Security architecture |

## Design overview

kitchenSink is a single-module (`:app`) Android application that demonstrates
the Cisco Webex Android SDK. Its purpose is to exercise SDK features — sign-in,
calling, messaging, spaces/teams, calendar meetings, search, webhooks, CUCM
login, and closed captions — with copy-pasteable example code.

The architecture is a thin client over the SDK:

- `KitchenSinkApp` (Application) initializes Firebase and Koin and lazily loads
  per-login-type dependency graphs (`app/src/main/java/com/ciscowebex/androidsdk/kitchensink/KitchenSinkApp.kt`).
- `WebexRepository` is the central facade wrapping the SDK `Webex` object,
  exposing behavior and streaming SDK events to the UI via `LiveData`
  (`app/src/main/java/com/ciscowebex/androidsdk/kitchensink/WebexRepository.kt`).
- Feature packages (`auth`, `calling`, `messaging`, …) contribute Koin modules
  and Activities/ViewModels wired at login time.

The organizing decision is to centralize SDK access and observer fan-out in one
repository so that feature screens depend on app-level state rather than on the
SDK directly.

## Resource inventory and responsibilities

| Resource | Kind | Responsibility | Owner | Source | Detailed specification |
| -------- | ---- | -------------- | ----- | ------ | ---------------------- |
| `app` module | Android application | The entire Kitchen Sink sample: UI, SDK integration, services | KitchenSink maintainers | `app/` | `app/docs/index.md` |
| `KitchenSinkApp` | Application class | Firebase + Koin bootstrap, per-login-type module loading | app | `app/src/main/java/.../KitchenSinkApp.kt` | `app/docs/index.md` |
| `WebexRepository` | SDK facade | Wrap `Webex`, register observers, stream events as `LiveData` | app | `app/src/main/java/.../WebexRepository.kt` | `app/docs/index.md` |
| Feature packages | UI/feature modules | Auth, calling, messaging, search, webhooks, calendar meetings, CUCM | app | `app/src/main/java/.../{auth,calling,messaging,...}` | `app/docs/index.md` |
| Background services | Android services | Call management, foreground service, FCM, call-reject | app | `app/src/main/AndroidManifest.xml` | `app/docs/index.md` |
| `buildSrc` | Build logic | Centralized versions and dependency coordinates | build | `buildSrc/.../build/{Versions,Dependencies}.kt` | N/A |

## Interaction and execution flows

The representative end-to-end flow is sign-in: the user picks a login type in
`LoginActivity`, the app loads the matching Koin graph, and control transfers to
the login activity for that type.

```mermaid
flowchart LR
  User[User] --> Login[LoginActivity]
  Login --> App[KitchenSinkApp.loadKoinModules]
  App --> Repo[WebexRepository]
  Repo --> SDK[Webex Android SDK]
  SDK --> Repo
  Repo --> UI[Feature Activities / ViewModels]
```

| From | To | Interaction or transport | Purpose | Failure or compatibility behavior |
| ---- | -- | ------------------------ | ------- | --------------------------------- |
| `LoginActivity` | `KitchenSinkApp` | Method call (`loadKoinModules`) | Load DI graph for chosen login type | On failed login, `LiveData` posts `LOGIN_FAILED`/`RE_LOGIN_REQUIRED` (`WebexRepository`) |
| `WebexRepository` | Webex SDK | In-process SDK calls + observer callbacks | Perform SDK operations, receive events | SDK `CompletionHandler` results surfaced to UI via `LiveData` |
| Webex SDK | `WebexRepository` | Observer callbacks (`CallObserver`, `MessageObserver`, `SpaceObserver`, …) | Deliver async events | Fan-out to registered per-call observers |
| Firebase FCM | `KitchenSinkFCMService` | Push message | Incoming call / notification delivery | `[NEEDS HUMAN INPUT]` — full push-to-call path not verified |

## Dependency topology

| Dependency | Type | Used by | Purpose | Version, failure, or fallback policy |
| ---------- | ---- | ------- | ------- | ------------------------------------ |
| `com.ciscowebex:webexsdk` | External | app | All Webex behavior | 3.16.3; one flavor active at a time (`app/build.gradle`) |
| Koin | External | app | Dependency injection | 2.2.3 (`Versions.koin`) |
| Firebase BoM (Messaging/Analytics/Crashlytics) | External | app | Push, analytics, crash reporting | BoM 26.1.0 (`Dependencies.firebaseBom`) |
| RxJava 2 / RxAndroid / RxKotlin | External | app | Reactive flows | 2.2.11 / 2.1.1 / 2.4.0 |
| AndroidX (appcompat, core-ktx, constraintlayout, recyclerview, …) | External | app | UI foundation | See `Dependencies.kt` |
| Glide, Gson, OkHttp, Logger, Nimbus JOSE JWT | External | app | Images, JSON, HTTP, logging, JWT | See `Dependencies.kt` |

Exact versions live in `buildSrc/.../build/Dependencies.kt` and
`app/build.gradle`; this table links rather than duplicating them. The Webex SDK
is a single point of dependency for all core behavior.

## Public and consumer surfaces

This repository is a sample application; its "public surface" is the set of
user-facing screens and Android services rather than an exported API.

| Surface | Type | Owner | Consumers | Compatibility policy | Source |
| ------- | ---- | ----- | --------- | -------------------- | ------ |
| Launcher `LoginActivity` | UI (Activity) | app | End user | Sample; no compatibility promise | `app/src/main/AndroidManifest.xml` |
| Feature Activities (Call, Messaging, Search, Webhooks, …) | UI (Activity) | app | End user | Sample | `app/src/main/AndroidManifest.xml` |
| `CallManagementService`, `KitchenSinkForegroundService` | Android service | app | Android OS | `foregroundServiceType` phoneCall/specialUse | `app/src/main/AndroidManifest.xml` |
| `KitchenSinkFCMService` | Android service | app | Firebase Messaging | Consumes `MESSAGING_EVENT` | `app/src/main/AndroidManifest.xml` |
| `FileProvider` (`${applicationId}.provider`) | Content provider | app | Other apps (file share) | `@xml/file_paths` | `app/src/main/AndroidManifest.xml` |

## Client state model

Client-side state is held in memory by `WebexRepository` and surfaced to the UI
through `LiveData`. `SharedPrefUtils` persists small settings (login type, email,
FedRAMP toggle).

| State or slice | Owner | Transition triggers | Persistence or reset boundary |
| -------------- | ----- | ------------------- | ----------------------------- |
| Active call state (`currentCallId`, mute/video flags) | `WebexRepository` | SDK call observer callbacks | `clearCallData()` on call end |
| Auth/UC login state (`isUCServerLoggedIn`, connection status) | `WebexRepository` | `WebexUCLoginDelegate` callbacks | Reset on logout |
| Login type / email / FedRAMP toggle | `SharedPrefUtils` | User selection at login | Persisted in `SharedPreferences` |
| Feature event streams (call, message, membership, space, calendar) | `WebexRepository` `LiveData` | SDK observers | Nulled in `clearCallData`/`clearSpaceData` |

## Cross-cutting architecture

### Security

- Trust boundaries and identity flow: authentication is delegated to the Webex SDK via OAuth, JWT, or Access Token (`auth/LoginActivity.kt`, `auth/*LoginActivity`). FedRAMP restrictions are handled via `AppConfiguration`/`SettingsStore`.
- Sensitive surfaces and data classes: OAuth client credentials and webhook URL are build-time config from `local.properties`; access tokens/JWTs are handled by the SDK.
- Encryption and secret boundaries: secrets must not be committed; `local.properties` supplies them at build time (`app/build.gradle`). See [SECURITY.md](SECURITY.md).

### Observability and operations

- Logging and correlation: `android.util.Log` with per-class tags (e.g. `WebexRepository` uses `tag = "WebexRepository"`).
- Metrics, traces, and audit signals: Firebase Analytics and Crashlytics are enabled (`WebexModule.buildCrashEnabledWebex`, `google-services`).
- Ownership and operational entry points: crash reports flow to Firebase Crashlytics; no in-repo dashboards.

### Quality attributes

This is a demonstration app, so quality expectations are correctness of the
demonstrated flows and buildability across the four SDK flavors (`full`,
`meeting`, `wxc`, `message`). Concrete SLOs are not defined; `[NEEDS HUMAN
INPUT]` for any performance/accessibility targets.

## Dependency and interaction topology

```mermaid
flowchart LR
  KoinModules[Per-login Koin modules] -->|inject| Repo[WebexRepository]
  Repo -->|call/import| SDK[Webex Android SDK]
  SDK -->|observer events| Repo
  Repo -->|LiveData| Features[Feature Activities/ViewModels]
```

| From | To | Kind | Purpose | Ordering or failure boundary |
| ---- | -- | ---- | ------- | ---------------------------- |
| Koin modules | `WebexRepository`, ViewModels | Import (DI) | Wire dependencies at login | Loaded per login type in `KitchenSinkApp` |
| `WebexRepository` | Webex SDK | Call | Invoke SDK behavior | Results via `CompletionHandler` |
| Webex SDK | `WebexRepository` | Event | Async call/message/space/membership events | Fan-out to per-call observer lists |

## Observability patterns

| Signal  | Convention or required fields | Propagation or naming rule | Primary evidence |
| ------- | ----------------------------- | -------------------------- | ---------------- |
| Logs    | `android.util.Log` with a per-class `tag` string; no structured/redacted log schema is enforced | Tag is the class name (e.g. `WebexRepository` uses `tag = "WebexRepository"`) | `app/src/main/java/.../WebexRepository.kt` |
| Metrics | Firebase Analytics events (default SDK collection); no custom metric names defined in-app | Firebase-managed; no in-repo naming rule | `WebexModule.buildCrashEnabledWebex`, `google-services` |
| Traces  | No distributed tracing/span instrumentation in the app; transport-level tracing owned by the SDK | N/A — `[NEEDS HUMAN INPUT]` for any SDK-side propagation | none found |
| Audit   | No app-defined audit trail; crash reports are the only durable operational signal | Crashlytics identity/retention is Firebase-managed | Firebase Crashlytics (`WebexModule.buildCrashEnabledWebex`) |

## Cross-repository topology

| Repository or external system | Relationship | Exchanged contract or artifact | Owner | Sequencing constraint |
| ----------------------------- | ------------ | ------------------------------ | ----- | --------------------- |
| Cisco Webex Android SDK | Consumes | `com.ciscowebex:webexsdk` AAR (3.16.3) | Cisco Webex | SDK version drives app behavior; keep in lockstep |
| Firebase (Google) | Consumes | FCM, Analytics, Crashlytics via `google-services.json` | Google/Firebase | Requires valid `google-services.json` |
| `devhub.cisco.com` Maven registry | Consumes | SDK artifact resolution | Cisco | Network egress required at build |

## Security architecture

```mermaid
flowchart LR
  User[User] -->|OAuth / JWT / Access Token| Login[Login flow]
  Login -->|delegated auth| SDK[Webex SDK]
  SDK -->|authenticated session| Repo[WebexRepository]
  Repo --> Features[Feature screens]
```

Identity is established through one of three login types selected in
`LoginActivity`; the SDK owns token exchange and session management. FedRAMP
environments are gated by `AppConfiguration.containsFedRampRestrictions()`.
Build-time credentials come from `local.properties`. See [SECURITY.md](SECURITY.md)
for the enforced posture and gaps.

## Domain language

| Term | Repository-specific meaning | Authoritative source |
| ---- | --------------------------- | -------------------- |
| Space | A Webex conversation/room the user participates in | `WebexRepository` (`SpaceObserver`), Webex SDK `space.Space` |
| Team | A grouping of spaces | Webex SDK `messaging/teams` |
| Call | An active audio/video session | `WebexRepository` (`CallObserver`), SDK `phone.Call` |
| Membership | A person's participation in a space | Webex SDK `membership.Membership` |
| UC login | Unified Communications (CUCM) login flow | `WebexUCLoginDelegate` (`WebexRepository`) |

## References and maintenance

- Decisions: [adr/](adr/)
- Instantiated specifications and routing: [specs/](specs/)
- Repository rules: [RULES.md](RULES.md) · security: [SECURITY.md](SECURITY.md) · contracts: [CONTRACTS.md](CONTRACTS.md)
- Update this document in the same change that alters repository boundaries,
  resource ownership, cross-resource interaction, or cross-cutting architecture.
