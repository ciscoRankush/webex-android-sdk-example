# auth — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `auth` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-04T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Requirements cite `file path` evidence. No auth tests were found; WHY comes from code and README. Assess-only baseline.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Module source code | API / architecture | used | Placed across sections by meaning |
| `README.md` (native) | overview | reference-only | Credential setup summarized in Requires/Security |

## Overview
The `auth` module authenticates the user against Webex using one of three SDK authenticators and exposes each flow as an RxJava `Observable<Boolean>`. `LoginRepository` wraps `OAuthWebViewAuthenticator.authorize`, `Webex.initialize`, `JWTAuthenticator.authorize`, and `TokenAuthenticator.authorize`. The login type chosen by the user (`LoginActivity.LoginType`: JWT, AccessToken, OAuth) drives which Webex/DI module the core loads.

## Purpose / Responsibility
Owns user login/initialization against the Webex SDK. It does NOT own token storage or refresh policy (SDK-owned) or session UI beyond the login screens.

## Stack
Kotlin; Webex SDK authenticators (`JWTAuthenticator`, `OAuthWebViewAuthenticator`, `TokenAuthenticator`); RxJava2; AndroidX WebView for OAuth (`auth/LoginRepository.kt`).

## Folder / Package Structure
```
auth/
├── LoginRepository.kt   # RxJava wrappers over SDK authenticators
├── LoginModule.kt       # Koin: LoginViewModel + LoginRepository
├── LoginActivity(.kt)   # LAUNCHER; login-type selection (LoginType enum)
├── JWTLoginActivity · AccessTokenLoginActivity · OAuthWebLoginActivity  # per-flow screens
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `LoginRepository.kt` | The four auth flows and their success/error mapping |
| `LoginModule.kt` | DI wiring for auth |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `auth.oauth` | SDK (internal) | `LoginRepository.authorizeOAuth(webView, authenticator)` | OAuth web login | internal app surface | `auth/LoginRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `auth.jwt` | SDK (internal) | `LoginRepository.loginWithJWT(token, authenticator)` | JWT login | internal app surface | `auth/LoginRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `auth.token` | SDK (internal) | `LoginRepository.loginWithAccessToken(token, expiry, authenticator)` | Access-token login | internal app surface | `auth/LoginRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `auth.init` | SDK (internal) | `LoginRepository.initialize(webex)` | Initialize/restore session | internal app surface | `auth/LoginRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Internal app surface; behavior tracks SDK `3.16.3` authenticator APIs.

## Requires (dependencies)
- Webex SDK authenticators and `Webex.initialize`; RxJava2. Client credentials (`CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI`) injected via `BuildConfig` from `local.properties` (`app/build.gradle`, `README.md`).

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `AUTH-R-001` | Each login flow returns `Observable<Boolean>` that emits `onSuccess(result.isSuccessful)` or `onError(result.error.errorMessage)`. | Uniform reactive contract for the UI. | `auth/LoginRepository.kt` | None found | — | PRESENT |
| `AUTH-R-002` | OAuth login authorizes through a provided `WebView` via `OAuthWebViewAuthenticator.authorize`. | Webex OAuth uses an embedded web flow. | `auth/LoginRepository.kt` (`authorizeOAuth`) | None found | — | PRESENT |
| `AUTH-R-003` | `initialize(webex)` restores/validates the session and reports authorization state. | Lets the app resume an existing session. | `auth/LoginRepository.kt` (`initialize`) | None found | — | PRESENT |
| `AUTH-R-004` | Login type selection maps to the correct Webex DI module (JWT/AccessToken/OAuth). | Ensures the right authenticator is built. | `KitchenSinkApp.kt` (`loadKoinModules`), `JWTWebexModule.kt` | None found | Selection persisted via `SharedPrefUtils` | PRESENT |

## Design Overview
Each flow follows the same shape: build a `Single` that invokes the SDK authenticator with a `CompletionHandler`, translate the SDK result into RxJava success/error, and convert to `Observable`. This keeps the UI free of SDK callback plumbing and gives one consistent error channel.

## Data Flow
```mermaid
graph TD
    UI[LoginActivity/ViewModel] -->|token/webview| LR[LoginRepository]
    LR -->|authorize/initialize| AUTH[Webex Authenticator]
    AUTH -->|CompletionHandler result| LR
    LR -->|Observable Boolean| UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Login (any authenticator) | Login diagram | error path emits `onError` |

```mermaid
sequenceDiagram
    participant UI
    participant LR as LoginRepository
    participant Auth as SDK Authenticator
    UI->>LR: loginWithJWT(token, auth)
    LR->>Auth: authorize(token, handler)
    alt success
        Auth-->>LR: result.isSuccessful
        LR-->>UI: onSuccess(true)
    else error
        Auth-->>LR: result.error
        LR-->>UI: onError(errorMessage)
    end
```

## Class / Component Relationships
```mermaid
classDiagram
    LoginViewModel --> LoginRepository
    LoginRepository --> JWTAuthenticator
    LoginRepository --> OAuthWebViewAuthenticator
    LoginRepository --> TokenAuthenticator
```

## Use Cases
- **UC-1 JWT login:** user supplies a JWT → `loginWithJWT` authorizes → success/failure to UI. Evidence: `auth/LoginRepository.kt`.
- **UC-2 OAuth login:** user completes web flow in a `WebView` → `authorizeOAuth` → success/failure. Evidence: `auth/LoginRepository.kt`.
- **UC-3 Access-token login:** user supplies token+expiry → `loginWithAccessToken`. Evidence: `auth/LoginRepository.kt`.

## Concurrency & Reactive Flow
- Each authenticator call is wrapped in an RxJava `Single`→`Observable`; the SDK `CompletionHandler` fires on completion and is translated to `onSuccess`/`onError`. Callbacks may arrive off the main thread, so the UI observes on the main thread. Login flows are one-shot (no retry/idempotency guarantee); a second login attempt starts a fresh authorization. Evidence: `auth/LoginRepository.kt`.

## UI Flow
- `LoginActivity` is the LAUNCHER; it routes to `JWTLoginActivity`, `AccessTokenLoginActivity`, or `OAuthWebLoginActivity` by selected type (`app/src/main/AndroidManifest.xml`). Detailed screen states are `[NEEDS HUMAN INPUT]` beyond what the manifest and repository reveal.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Authorization failure | RxJava `onError(Throwable(errorMessage))` | UI shows failure; user retries |
| Not a JWT authenticator (refresh) | handled in `extras/` (`getRefreshToken` errors) | see `extras/ai-docs/extras-spec.md` |

## Pitfalls
- OAuth requires non-empty `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI`; empty `BuildConfig` defaults make authorization silently fail (`app/build.gradle`).
- Emitters should be checked for disposal before error emission (pattern used elsewhere in the app).

## Key Design Trade-off
`[NEEDS HUMAN INPUT]` — whether exposing all three authenticators (JWT/OAuth/access-token) as a uniform `Observable<Boolean>` (hiding per-flow differences behind one contract) is a deliberate trade-off vs. flow-specific result types is a developer-judgment call not resolvable from code in this automated assess-only run.

## Test-Case Strategy (module)
Add tests for each flow's success and error mapping (mock the authenticator's `CompletionHandler`). None exist today.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `AUTH-R-001` result mapping | None found | No unit test |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
