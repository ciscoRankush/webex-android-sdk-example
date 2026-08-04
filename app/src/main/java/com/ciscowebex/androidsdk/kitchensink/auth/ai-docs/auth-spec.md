# auth — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them.

## Metadata
| Field | Value |
|---|---|
| Module id | `auth` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-03T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement cites concrete source evidence using `file path`. Assess-only draft; code is source of truth. Unresolved judgment marked `[NEEDS HUMAN INPUT]`.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| `auth/` Kotlin sources | overview / architecture / API | used | Placed into sections below |

## Overview
The auth module owns the sample's login experience. `LoginActivity` is the launcher; it reads the previously chosen login type from preferences, loads the matching Koin modules, and routes to the type-specific login screen (OAuth WebView, JWT, or Access Token) (`LoginActivity.kt`). `LoginViewModel` exposes `authorizeOAuth`, `loginWithJWT`, `loginWithAccessToken`, and `initialize`, each delegating to `LoginRepository`, which calls the corresponding Webex SDK authenticator and posts success/error to `LiveData` (`LoginViewModel.kt`, `LoginRepository.kt`). FedRAMP restrictions can gate which paths are available (`LoginActivity.kt`).

A maintainer starts at `LoginActivity` to see routing, then `LoginRepository` to see the SDK authenticator calls.

## Purpose / Responsibility
Owns authentication/login UI and the bridge to the Webex SDK authenticators (OAuth/JWT/Token) plus session initialization. It does NOT own UC/CUCM login (see `cucm/`) or post-login feature behavior.

## Stack
Kotlin, AndroidX AppCompat Activities + data binding, RxJava2, Webex SDK authenticators (`OAuthWebViewAuthenticator`, `JWTAuthenticator`, `TokenAuthenticator`).

## Folder / Package Structure
```
auth/
├── LoginActivity.kt              # launcher; login-type routing; FedRAMP gating
├── LoginViewModel.kt             # exposes authorize/login/initialize to UI
├── LoginRepository.kt            # calls SDK authenticators; bridges to Rx
├── LoginModule.kt                # Koin: LoginViewModel, LoginRepository
├── OAuthWebLoginActivity.kt      # OAuth WebView flow
├── JWTLoginActivity.kt           # JWT flow
└── AccessTokenLoginActivity.kt   # Access-token flow
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `LoginActivity.kt` | `LoginType` enum; routing + FedRAMP gating |
| `LoginRepository.kt` | Exact SDK authenticator calls and Rx bridging |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `auth.loginOAuth` | SDK (internal) | `LoginViewModel.authorizeOAuth(webView)` | OAuth WebView login | internal | `LoginViewModel.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `auth.loginJWT` | SDK (internal) | `LoginViewModel.loginWithJWT(token)` | JWT login | internal | `LoginViewModel.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `auth.loginAccessToken` | SDK (internal) | `LoginViewModel.loginWithAccessToken(token, expiry)` | Access-token login | internal | `LoginViewModel.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `auth.initialize` | SDK (internal) | `LoginViewModel.initialize()` | Restore cached session | internal | `LoginViewModel.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Internal Surface — consumed by the app's own screens. The external contract is the Webex SDK authenticator API (see root `CONTRACTS.md`).

## Requires (dependencies)
- Webex SDK authenticators (`OAuthWebViewAuthenticator`, `JWTAuthenticator`, `TokenAuthenticator`) and `webex.initialize`.
- `utils/SharedPrefUtils` for login-type and email preferences.
- RxJava2; `BaseViewModel.autoDispose()`.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `AUTH-R-001` | Support three login types — OAuth (WebView), JWT, Access Token — selectable at launch. | Demonstrate every SDK authenticator. | `LoginActivity.kt` (`LoginType`), `LoginRepository.kt` | None found | — | PRESENT |
| `AUTH-R-002` | Load the login-type-specific Koin modules before starting the type's login screen. | The feature graph must match the auth path. | `LoginActivity.kt` (`loadModules`) | None found | — | PRESENT |
| `AUTH-R-003` | On authorize/login, post success to `isAuthorized` and errors to `errorData`; post `false` when the authenticator type mismatches. | UI reacts to auth outcome without touching the SDK. | `LoginViewModel.kt`, `LoginRepository.kt` | None found | — | PRESENT |
| `AUTH-R-004` | `initialize()` restores a cached session, posting `isAuthorizedCached`. | Skip re-login when a valid session exists. | `LoginViewModel.kt`, `LoginRepository.initialize` | None found | — | PRESENT |
| `AUTH-R-005` | When FedRAMP restrictions apply, gate the login UI accordingly. | Compliance: only permitted auth paths. | `LoginActivity.kt` (`AppConfiguration.containsFedRampRestrictions`) | None found | Exact FedRAMP obligations `[NEEDS HUMAN INPUT]` | WEAK |

## Design Overview
The module cleanly separates concerns: Activities own UI and navigation, `LoginViewModel` exposes intent-level operations, and `LoginRepository` performs the actual SDK authenticator calls, wrapping each `CompletionHandler` in an RxJava `Single`. ViewModels cast `webex.authenticator` to the expected authenticator type and post `false` on mismatch, so the UI can distinguish "wrong flow configured" from "auth failed". Session restore is a separate `initialize()` path so the app can silently resume.

## Data Flow
```mermaid
flowchart LR
  UI[Login*Activity] --> VM[LoginViewModel]
  VM --> Repo[LoginRepository]
  Repo --> Auth[SDK Authenticator]
  Auth -- CompletionHandler --> Repo
  Repo -- Rx onSuccess/onError --> VM
  VM -- LiveData --> UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Login (all three types) | Login sequence | authenticator type mismatch → post false; SDK error → post errorData |
| Session restore | covered as `alt` in the same diagram | initialize error → isAuthorizedCached=false |

The three login types share the same actor order and outcome shape (authenticator → Rx → LiveData), so one diagram covers them with the type as a parameter.

```mermaid
sequenceDiagram
  participant UI as Login*Activity
  participant VM as LoginViewModel
  participant Repo as LoginRepository
  participant Auth as SDK Authenticator
  UI->>VM: loginWithJWT / OAuth / AccessToken
  VM->>VM: cast webex.authenticator to expected type
  alt correct authenticator
    VM->>Repo: authorize(token/webview)
    Repo->>Auth: authorize(..., CompletionHandler)
    alt success
      Auth-->>Repo: result.isSuccessful
      Repo-->>VM: onSuccess(true)
      VM-->>UI: isAuthorized=true
    else error
      Auth-->>Repo: result.error
      Repo-->>VM: onError(message)
      VM-->>UI: errorData=message
    end
  else wrong type
    VM-->>UI: isAuthorized=false
  end
```

## Class / Component Relationships
```mermaid
classDiagram
  class LoginActivity
  class LoginViewModel
  class LoginRepository
  LoginActivity --> LoginViewModel : viewModel()
  LoginViewModel --> LoginRepository : uses
  LoginViewModel --|> BaseViewModel
  LoginRepository ..> OAuthWebViewAuthenticator
  LoginRepository ..> JWTAuthenticator
  LoginRepository ..> TokenAuthenticator
```

## Use Cases
- **UC-1 OAuth login:** user picks OAuth → email dialog → `OAuthWebLoginActivity` → `authorizeOAuth` → authorized. Evidence: `LoginActivity.kt`, `LoginViewModel.kt`.
- **UC-2 JWT login:** user picks JWT → `JWTLoginActivity` → `loginWithJWT(token)`. Evidence: `LoginActivity.kt`, `LoginRepository.kt`.
- **UC-3 Access-token login:** user picks Access Token → `AccessTokenLoginActivity` → `loginWithAccessToken`. Evidence: `LoginActivity.kt`.
- **UC-4 Silent resume:** `initialize()` restores a cached session. Evidence: `LoginRepository.initialize`.

UI flow (per use case): the login screen presents three buttons plus a FedRAMP toggle; OAuth additionally shows an email-input dialog before proceeding (`LoginActivity.kt`).

Cross-service flow (per use case): every login path crosses to the Webex identity service through the SDK authenticator.

## State Model
Login state is held in `LoginViewModel` `LiveData` (`isAuthorized`, `isAuthorizedCached`, `errorData`) and the chosen `LoginType` in preferences (`SharedPrefUtils`). In-memory + prefs only. Evidence: `LoginViewModel.kt`, `LoginActivity.kt`.

## Concurrency & Reactive Flow
SDK authenticator callbacks are wrapped in RxJava `Single`s observed on `AndroidSchedulers.mainThread()`; subscriptions auto-dispose via `BaseViewModel`. Authorize/login are single-shot; no ordering guarantee beyond the callback. Evidence: `LoginRepository.kt`, `LoginViewModel.kt`.

## State Machine
```mermaid
stateDiagram-v2
  [*] --> Unauthenticated
  Unauthenticated --> Authenticating: login*()
  Authenticating --> Authenticated: success
  Authenticating --> Unauthenticated: error / wrong type
  Unauthenticated --> Authenticated: initialize() cached session
  Authenticated --> Unauthenticated: logout (unload modules)
```

## UI Flow
- Login screen: JWT / OAuth / Access-Token buttons + FedRAMP toggle; buttons hide while a login is in progress (`toggleButtonsVisibility`). OAuth shows an email dialog; negative button clears email and restores buttons. Error state surfaces via `loginFailedTextView`. Evidence: `LoginActivity.kt`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Authenticator type mismatch | `isAuthorized=false` | Re-select the correct login type |
| SDK auth error | `errorData=message` | Show error; user retries |
| Cached init error | `isAuthorizedCached=false` | Fall back to interactive login |

## Pitfalls
- Casting `webex.authenticator as? <Type>` returns null if the SDK was built for a different authenticator; the flow then silently posts `false` (`LoginViewModel.kt`).
- Empty `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI` (unset `local.properties`) make OAuth fail; not obvious to a first-time builder (`app/build.gradle`).

## Key Design Trade-off
[NEEDS HUMAN INPUT] — whether the null-authenticator-cast "silent false" behavior is a deliberate trade-off (simplicity) versus surfacing a distinct "misconfigured flow" error is a developer judgment call not resolvable from code alone.

## Test-Case Strategy (module)
Login paths are UI-driven; suitable for instrumented/Espresso tests. None exist yet.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `AUTH-R-001` three login types | None found | Add instrumented tests per type (positive) |
| `AUTH-R-003` error posting | None found | Add negative test for SDK error → `errorData` |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
