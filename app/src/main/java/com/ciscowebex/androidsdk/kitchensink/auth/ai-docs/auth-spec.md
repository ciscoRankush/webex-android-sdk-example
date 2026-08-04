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
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-04T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement cites concrete `file path` evidence. Assess-only on-ramp: code is the source of truth
where a test is absent.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Repo source code (`auth/`) | overview / architecture / API | used | Sign-in flows and public surface below. |

## Overview
`auth/` implements the sample app's sign-in. It offers three login strategies — OAuth web view, JWT, and
access token — each mapped to a Webex SDK `Authenticator`. `LoginActivity` (the LAUNCHER) presents the
buttons and a FedRAMP toggle; `LoginViewModel` drives the chosen authenticator through `LoginRepository`,
which wraps the SDK's callback API as RxJava2 `Observable`s. Success is published as `LiveData<Boolean>`.

Maintainers start at `LoginActivity.kt` (UI + login-type selection) and `LoginViewModel.kt` (the
operations). Dedicated activities exist for each flow: `OAuthWebLoginActivity`, `JWTLoginActivity`,
`AccessTokenLoginActivity`.

## Purpose / Responsibility
Owns establishing a Webex identity for the app via OAuth/JWT/access-token authenticators. It does NOT own
CUCM/UC login (that is `cucm/`) or the post-login session hub (`kitchensink/` core).

## Stack
Kotlin/Android, AndroidX data binding, Koin (`loginModule`), RxJava2. Evidence: `auth/LoginViewModel.kt`,
`KitchenSinkApp.kt`.

## Folder / Package Structure
```
auth/
├── LoginActivity.kt              # launcher; login-type selection + FedRAMP toggle
├── LoginViewModel.kt             # authorizeOAuth / loginWithJWT / loginWithAccessToken
├── LoginRepository.kt            # wraps SDK Authenticator callbacks as Rx Observables
├── OAuthWebLoginActivity.kt      # OAuth web-view flow
├── JWTLoginActivity.kt           # JWT flow
└── AccessTokenLoginActivity.kt   # access-token flow
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `LoginViewModel.kt` | The three login operations and their LiveData results |
| `LoginRepository.kt` | Exact SDK authenticator calls + error mapping |
| `LoginActivity.kt` | Login-type enum (`OAuth`/`JWT`/`AccessToken`) and FedRAMP gating |

## Public Surface
Internal Surface — internal use only.
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `auth.login.oauth` | SDK (in-process) | `LoginViewModel.authorizeOAuth(WebView)` | OAuth web sign-in | internal | `LoginViewModel.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |
| `auth.login.jwt` | SDK (in-process) | `LoginViewModel.loginWithJWT(token)` | JWT sign-in | internal | `LoginViewModel.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |
| `auth.login.token` | SDK (in-process) | `LoginViewModel.loginWithAccessToken(token, expiry)` | Access-token sign-in | internal | `LoginViewModel.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- The active authenticator type must match how `Webex` was constructed; a mismatch yields a null cast and a `false` result.

## Requires (dependencies)
`Webex.authenticator` typed as `OAuthWebViewAuthenticator` / `JWTAuthenticator` / `TokenAuthenticator`;
`BuildConfig` `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI`/`SCOPE` (and `FEDRAMP_*`). Evidence:
`LoginViewModel.kt`, `app/build.gradle`.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `AUTH-R-001` | Offer OAuth, JWT, and access-token sign-in, selected at login | Demonstrate every SDK auth path | `LoginActivity.kt` (`LoginType`) | None found | — | PRESENT |
| `AUTH-R-002` | Drive the chosen SDK authenticator and publish success as `LiveData<Boolean>` | Screens react to auth result | `LoginViewModel.kt`, `LoginRepository.kt` | None found | — | PRESENT |
| `AUTH-R-003` | On authenticator type mismatch, post `false` rather than crash | Robust to misconfigured session | `LoginViewModel.kt` (`as?` + `?: run { postValue(false) }`) | None found | — | PRESENT |
| `AUTH-R-004` | Restore cached authorization via `initialize` | Skip re-login when a valid session exists | `LoginRepository.kt` (`initialize`) | None found | — | PRESENT |
| `AUTH-R-005` | Gate FedRAMP credentials/toggle when configured | Support FedRAMP-restricted deployments | `LoginActivity.kt` (`containsFedRampRestrictions`), `app/build.gradle` | None found | — | PRESENT |

## Design Overview
Each login operation follows the same shape: cast `webex.authenticator` to the expected type, call its
`authorize(...)` with a `CompletionHandler`, bridge the callback to an RxJava2 `Single`/`Observable`,
observe on the main thread, and post to `LiveData`. Errors from the SDK become the `Observable`'s
`onError`, mapped to `_errorData`. This isolates SDK specifics in `LoginRepository` and keeps the
ViewModel declarative.

## Data Flow
```mermaid
flowchart LR
  UI[LoginActivity] --> VM[LoginViewModel]
  VM --> Repo[LoginRepository]
  Repo -->|authorize + CompletionHandler| Auth[SDK Authenticator]
  Auth -->|result/error| Repo
  Repo -->|Rx Observable| VM
  VM -->|LiveData isAuthorized/errorData| UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Sign-in (OAuth/JWT/token share one shape) | Login diagram | `alt` error branch → `errorData`; type-mismatch → `false` |

The three login flows share the same actors, ordering, and failure behavior, so one diagram covers them.
```mermaid
sequenceDiagram
  participant User
  participant UI as LoginActivity
  participant VM as LoginViewModel
  participant Repo as LoginRepository
  participant Auth as SDK Authenticator
  User->>UI: tap OAuth / JWT / Access Token
  UI->>VM: authorize / loginWithJWT / loginWithAccessToken
  VM->>Repo: call
  Repo->>Auth: authorize(..., CompletionHandler)
  alt success
    Auth-->>Repo: result.isSuccessful
    Repo-->>VM: onSuccess(true)
    VM-->>UI: isAuthorized = true
  else error or wrong authenticator type
    Auth-->>Repo: result.error
    Repo-->>VM: onError
    VM-->>UI: errorData / isAuthorized = false
  end
```

## Class / Component Relationships
```mermaid
classDiagram
  class LoginActivity
  class LoginViewModel
  class LoginRepository
  BaseViewModel <|-- LoginViewModel
  LoginActivity --> LoginViewModel : Koin viewModel()
  LoginViewModel --> LoginRepository
  LoginRepository --> Authenticator
```

## Use Cases
- **UC-1 OAuth sign-in:** user taps OAuth → web view authorize → `isAuthorized` true → Home. Evidence:
  `LoginActivity.kt`, `LoginViewModel.authorizeOAuth`.
- **UC-2 Cached session:** app `initialize` finds valid auth → skip login. Evidence: `LoginRepository.initialize`.
- **UC-3 FedRAMP toggle:** when FedRAMP restrictions apply, the toggle reflects employee status and is
  locked. Evidence: `LoginActivity.kt`.

## State Model
Transient auth state as `LiveData`: `isAuthorized`, `isAuthorizedCached`, `errorData`
(`LoginViewModel.kt`). Login type is persisted via `SharedPrefUtils` for module reload.

## Concurrency & Reactive Flow
All authenticator callbacks are wrapped in RxJava2, observed on `AndroidSchedulers.mainThread()`, and
auto-disposed via `BaseViewModel.autoDispose()`. Evidence: `LoginViewModel.kt`, `LoginRepository.kt`.

## UI Flow
- **Screens:** `LoginActivity` (launcher) lists the three sign-in options plus a FedRAMP toggle;
  `OAuthWebLoginActivity` hosts the OAuth `WebView`; `JWTLoginActivity` and `AccessTokenLoginActivity`
  take a token via form fields. Evidence: `LoginActivity.kt`, `OAuthWebLoginActivity.kt`,
  `JWTLoginActivity.kt`, `AccessTokenLoginActivity.kt`.
- **User actions:** pick a login type → provide credentials/token (or complete the OAuth web flow) →
  optionally flip the FedRAMP toggle before signing in.
- **State-driven UI:** the screen observes `isAuthorized`/`isAuthorizedCached`/`errorData`
  (`LoginViewModel.kt`); success navigates to `HomeActivity`, a cached-auth hit skips the login screen,
  and a `false`/error result keeps the user on the login screen.
- **Empty/loading/error:** no explicit progress spinner is defined here — the async authorize call leaves
  the buttons live; an SDK error surfaces via `errorData` as an on-screen message; the FedRAMP toggle is
  locked (non-interactive) when `containsFedRampRestrictions` applies (`LoginActivity.kt`).

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| SDK auth error | `result.error` → Rx `onError` → `errorData` | UI shows message; retry |
| Wrong authenticator type | `isAuthorized`/result posted `false` | user re-checks build config / login type |
| No cached auth | `isAuthorizedCached = false` | show login screen |

## Pitfalls
- Each login method silently posts `false` when the authenticator cast fails; a "login does nothing" bug
  usually means `Webex` was built with a different authenticator than the button used (`LoginViewModel.kt`).
- Empty `CLIENT_ID`/`REDIRECT_URI` (default `""`) make OAuth fail without an obvious error (`app/build.gradle`).

## Key Design Trade-off
- The app supports swapping the authenticator per login type at runtime rather than fixing one; this
  demonstrates all SDK paths but means each operation must defensively cast and handle a type mismatch.
  Evidence: `LoginViewModel.kt`.

## Test-Case Strategy (module)
No dedicated auth unit tests were found; sign-in is exercised indirectly by instrumented flows. Add tests
that assert the type-mismatch `false` path and the error-mapping path.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `AUTH-R-002` | None found | no test for success/error mapping |
| `AUTH-R-003` | None found | no test for authenticator-type-mismatch handling |

## Traceability
- Repo architecture: `../../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
