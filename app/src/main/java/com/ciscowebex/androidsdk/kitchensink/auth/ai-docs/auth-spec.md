# auth — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them. Load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `auth` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/` |
| Parent spec | `../../ai-docs/kitchensink-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-05T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement cites `file path`. Assess-only Stage-0 draft; unresolved items marked
`[NEEDS HUMAN INPUT]`. Test evidence is absent (no auth tests shipped).

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Real code (`LoginActivity.kt`, `LoginModule.kt`, JWT/OAuth/AccessToken activities) | overview / architecture | used | placed into Overview, Requirements, Sequence, UI Flow |
| `README.md` (native, "Note" section on credentials) | overview | reference-only | linked from `SECURITY.md`/`GETTING_STARTED.md` |

## Overview
The auth module drives the app's entry: `LoginActivity` is the `LAUNCHER` activity. It lets the user
pick one of three Webex authentication flows — OAuth (web view), JWT, or Access Token — and routes to
the matching activity (`OAuthWebLoginActivity`, `JWTLoginActivity`, `AccessTokenLoginActivity`). It also
exposes a FedRAMP toggle whose state and clickability depend on
`AppConfiguration.containsFedRampRestrictions()`. Login type is persisted via `SharedPrefUtils` so the
app can re-load the correct Koin modules on next launch.

## Purpose / Responsibility
Owns login-type selection and the OAuth/JWT/AccessToken login entry flows plus FedRAMP gating; does NOT
own SDK session lifecycle after login (that is the SDK authenticator, surfaced via core `WebexRepository`).

## Stack
Kotlin, AndroidX AppCompat + data-binding, Koin (`loginModule`), Webex SDK authenticators.

## Folder / Package Structure
```
auth/
├── LoginActivity.kt            # launcher; login-type selection + FedRAMP toggle
├── LoginModule.kt              # Koin loginModule: LoginViewModel, LoginRepository
├── LoginViewModel.kt / LoginRepository.kt
├── JWTLoginActivity.kt         # JWT login entry
├── AccessTokenLoginActivity.kt # access-token login entry
└── OAuthWebLoginActivity.kt    # OAuth web-view login entry
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `LoginActivity.kt` | `LoginType {OAuth, JWT, AccessToken}` enum; routing + FedRAMP gating |
| `LoginModule.kt` | Koin wiring for the auth module |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `auth.loginActivity` | SDK (internal) | `LoginActivity` + `LoginType` | app entry + login-flow selection | internal | `LoginActivity.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- `LoginType.value` strings are persisted in prefs; renaming them breaks stored login-type resolution.

## Requires (dependencies)
- Webex SDK authenticators (`OAuthWebViewAuthenticator`, `JWTAuthenticator`, `TokenAuthenticator`),
  `AppConfiguration`, `SettingsStore`.
- Core `WebexViewModel` (`enableBackgroundConnection`) and `KitchenSinkApp.loadKoinModules`.
- `utils/SharedPrefUtils` (login type + email persistence).

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `AUTH-R-001` | Present three login options (OAuth, JWT, AccessToken) and route each to its activity, loading the matching Koin modules first. | The active authenticator differs per flow and must be wired before the login activity runs. | `LoginActivity.buttonClicked`, `startJWTActivity`/`startAccessTokenActivity`/`startOAuthActivity` | None found | — | PRESENT |
| `AUTH-R-002` | For OAuth, collect the user email via a dialog before starting the OAuth web-login. | Webex OAuth flow keys off the user's email/org. | `LoginActivity.showEmailDialog`, `saveEmailPref` | None found | — | PRESENT |
| `AUTH-R-003` | Reflect FedRAMP restriction state: when restrictions apply, show the toggle as checked and non-clickable; otherwise reflect the saved preference. | FedRAMP employees must not toggle the restriction off. | `LoginActivity.onCreate` (`containsFedRampRestrictions`) | None found | `[NEEDS HUMAN INPUT]` on the exact FedRAMP policy | PRESENT |
| `AUTH-R-004` | Persist the chosen login type so the app re-loads the correct modules on relaunch. | Avoid asking the user to re-pick a flow every launch. | `SharedPrefUtils.saveLoginTypePref`/`getLoginTypePref`, `KitchenSinkApp.loadModules` | None found | — | PRESENT |

## Design Overview
`LoginActivity` uses data-binding and wires each button to `buttonClicked(LoginType)`. JWT/AccessToken
start their activity directly; OAuth first collects email, then starts the OAuth web-login and enables a
background connection via `WebexViewModel`. On resume with a saved login-type pref, `loadModules(type)`
loads the right Koin graph and forwards to the matching activity. The three concrete login activities
own the flow-specific credential entry and call the SDK authenticator.

## Data Flow
```mermaid
flowchart LR
  User --> LA[LoginActivity]
  LA -->|OAuth| OAuth[OAuthWebLoginActivity]
  LA -->|JWT| JWT[JWTLoginActivity]
  LA -->|AccessToken| AT[AccessTokenLoginActivity]
  OAuth & JWT & AT --> SDKAuth[Webex SDK Authenticator]
  SDKAuth -.result.-> Core[WebexRepository auth delegate]
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Login-type selection + routing | "Select login flow" | negative branch: email dialog cancelled restores buttons |

```mermaid
sequenceDiagram
  participant U as User
  participant LA as LoginActivity
  participant App as KitchenSinkApp
  participant Act as Flow Activity
  U->>LA: tap OAuth/JWT/AccessToken
  alt OAuth
    LA->>U: showEmailDialog
    U-->>LA: email (or cancel)
    Note over LA: cancel -> clearEmailPref + restore buttons
  end
  LA->>App: loadKoinModules(loginTypeCalled)
  LA->>Act: startActivity(flow activity) + finish()
```

## Class / Component Relationships
```mermaid
classDiagram
  class LoginActivity
  class LoginViewModel
  class LoginRepository
  class OAuthWebLoginActivity
  class JWTLoginActivity
  class AccessTokenLoginActivity
  LoginActivity --> LoginViewModel : viewModel()
  LoginViewModel --> LoginRepository
  LoginActivity ..> OAuthWebLoginActivity
  LoginActivity ..> JWTLoginActivity
  LoginActivity ..> AccessTokenLoginActivity
```

## Use Cases
- **UC-1 OAuth login:** user taps OAuth → enters email → OAuth web-login opens → SDK authenticates.
  Evidence: `LoginActivity.showEmailDialog`, `startOAuthActivity`.
- **UC-2 Relaunch with saved flow:** app resumes → `loadModules(savedType)` → forwards to the saved
  flow's activity. Evidence: `LoginActivity.loadModules`.

Cross-service flow (crosses_service_boundaries): all three flows ultimately call the Webex SDK
authenticator, which talks to Webex identity services; results return through the core auth delegate.

UI flow (has_ui): the login screen shows the three buttons + FedRAMP toggle; on selection it hides the
button layout and forwards to the flow activity.

## State Model
Transient UI state only: `loginTypeCalled` (the pending selection) and button visibility; durable state
is the persisted login-type/email/FedRAMP preferences in `SharedPreferences`
(`SharedPrefUtils.kt`). No client-side store framework.

## Business Rules & Invariants
- Exactly one `LoginType` is active per session; it is persisted and drives module loading
  (`LoginActivity`, `KitchenSinkApp.loadModules`).
- FedRAMP toggle is non-clickable and forced-checked when `containsFedRampRestrictions()` holds
  (`LoginActivity.onCreate`).

## Concurrency & Reactive Flow
Login flows are UI-driven; SDK authentication is asynchronous and its result is delivered through the
core `WebexRepository` auth delegate (`onLoginFailed`, `onReLoginRequired`) rather than blocking the UI.

## UI Flow
- Login screen: JWT / OAuth / AccessToken buttons + FedRAMP toggle. Selecting a flow hides the button
  layout and forwards to the flow activity. Cancelling the OAuth email dialog restores the buttons and
  clears the saved email. Empty/error state: login-failed text view is hidden by default and shown on
  failure. Evidence: `LoginActivity.toggleButtonsVisibility`, `showEmailDialog`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| OAuth email dialog cancelled | negative-button callback | clear email pref, restore buttons |
| SDK login failed | core `onLoginFailed` → `LOGIN_FAILED` live data | show failure, stay on login |
| Re-login required | core `onReLoginRequired` → `RE_LOGIN_REQUIRED` | re-enter a login flow |

## Pitfalls
- Renaming `LoginType.value` strings breaks resolution of the persisted login-type pref.
- Starting a flow activity without first calling `loadKoinModules` leaves ViewModels unbound.

## Test-Case Strategy (module)
No auth tests ship today. Recommended: unit-test login-type persistence round-trip (positive) and
missing-pref default (negative); instrument the FedRAMP-restricted toggle state.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `AUTH-R-001` | None found | no routing test |
| `AUTH-R-004` | None found | no persistence test |

## Traceability
- Repo architecture: `../../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Parent: `../../ai-docs/kitchensink-spec.md` · Coverage state & contracts baseline: `.sdd/manifest.json`
