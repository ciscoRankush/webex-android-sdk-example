# extras — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `extras` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/extras/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-04T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Requirements cite `file path` evidence. No extras tests were found; WHY comes from code. Assess-only baseline.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Module source code | API | used | Placed across sections by meaning |

## Overview
The `extras` module bundles developer/diagnostic utilities: reading the current access token, refreshing a JWT token, reading the JWT expiration, and deliberately triggering crashes to exercise crash reporting. `ExtrasRepository` reads tokens via the SDK authenticator and, for crash tests, reflects into the SDK's internal instance to invoke non-public test-crash methods.

## Purpose / Responsibility
Owns token-inspection and crash/diagnostic tooling for the demo. It does NOT own the auth flows themselves (`auth/`) or production error handling.

## Stack
Kotlin; Webex SDK authenticator (`JWTAuthenticator`) and internal instance (via reflection); Android `Os`/`Process` for native crash triggers; RxJava2. DI via `extrasModule` (`extras/ExtrasModule.kt`).

## Folder / Package Structure
```
extras/
├── ExtrasModule.kt      # Koin: ExtrasViewModel + ExtrasRepository
├── ExtrasRepository.kt  # token access/refresh/expiration + crash triggers
├── ExtrasViewModel(.kt)
└── ExtrasActivity        # extras screen (AndroidManifest.xml)
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `ExtrasRepository.kt` | Token utilities + all crash/diagnostic triggers (incl. reflection into SDK internals) |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `extras.accessToken` | SDK (internal) | `ExtrasRepository.getAccessToken()` | Read current access token | internal app surface | `extras/ExtrasRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `extras.refreshToken` | SDK (internal) | `ExtrasRepository.getRefreshToken()` | Refresh a JWT token | internal app surface | `extras/ExtrasRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `extras.jwtExpiration` | SDK (internal) | `ExtrasRepository.getJwtAccessTokenExpiration()` | Read JWT expiration | internal app surface | `extras/ExtrasRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `extras.crashTriggers` | SDK (internal) | `triggerJavaCrashForTesting` / `triggerNativeCrashForTesting` / `triggerOmniusService*ForTesting` / `triggerBridgeNativeCrashForTesting` / `triggerWrapperJniNativeCrashForTesting` | Exercise crash reporting | internal debug-only surface | `extras/ExtrasRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Crash triggers reflect into non-public SDK internals; they are debug-only and coupled to SDK internal layout (`3.16.3`).

## Requires (dependencies)
- Webex SDK authenticator (`JWTAuthenticator`) and internal `Webex.instance` (accessed via reflection for crash tests); Android `Os`/`OsConstants`; RxJava2.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `EXTRAS-R-001` | `getAccessToken()` returns the current token or a placeholder string, erroring on SDK failure. | Lets developers inspect the live token. | `extras/ExtrasRepository.kt` (`getAccessToken`) | None found | — | PRESENT |
| `EXTRAS-R-002` | `getRefreshToken()` refreshes only when the authenticator is a `JWTAuthenticator`, else errors. | Refresh is JWT-specific. | `extras/ExtrasRepository.kt` (`getRefreshToken`) | None found | — | PRESENT |
| `EXTRAS-R-003` | Crash triggers deliberately raise Java, native (SIGABRT), stack-overflow, and JNI/OmniusService crashes for testing. | Validates crash-reporting integration. | `extras/ExtrasRepository.kt` (`trigger*ForTesting`) | None found | Debug-only; not a production path | PRESENT |
| `EXTRAS-R-004` | Internal crash methods are invoked via reflection into `Webex.instance` and fail gracefully (logged) if unavailable. | Test utilities must cross module boundaries without polluting the public SDK API. | `extras/ExtrasRepository.kt` (`invokeTestCrashMethod`) | None found | Coupled to SDK internal layout | PRESENT |

## Design Overview
Token utilities follow the app's RxJava idiom over the SDK authenticator. The crash utilities are intentionally invasive: `invokeTestCrashMethod` uses reflection to reach non-public SDK internals, documented in code as the standard pattern for test/debug utilities that must cross module boundaries without polluting the public SDK interface.

## Data Flow
```mermaid
graph TD
    UI[ExtrasViewModel] -->|token ops| REPO[ExtrasRepository]
    REPO -->|authenticator.getToken/refreshToken| AUTH[Webex Authenticator]
    REPO -->|reflection| INTERNAL[Webex.instance internals]
    REPO -->|Observable / crash| UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Token read/refresh | Token diagram | non-JWT authenticator errors |
| Crash trigger | shown as separate opt | reflection failure logged, not thrown |

```mermaid
sequenceDiagram
    participant UI
    participant Repo as ExtrasRepository
    participant Auth as Webex Authenticator
    UI->>Repo: getRefreshToken()
    alt JWTAuthenticator
        Repo->>Auth: refreshToken(handler)
        Auth-->>Repo: token / error
        Repo-->>UI: onSuccess(token) / onError
    else not JWT
        Repo-->>UI: onError("Authenticator should be an instance of JWTAuthenticator")
    end
    opt crash test
        UI->>Repo: triggerOmniusServiceNativeCrashForTesting()
        Repo->>Repo: invokeTestCrashMethod(...) via reflection
    end
```

## Class / Component Relationships
```mermaid
classDiagram
    ExtrasViewModel --> ExtrasRepository
    ExtrasRepository --> Webex
    ExtrasRepository ..> JWTAuthenticator : checks type
```

## Use Cases
- **UC-1 Inspect token:** developer opens Extras → `getAccessToken()` shows the token. Evidence: `extras/ExtrasRepository.kt`.
- **UC-2 Refresh JWT:** developer taps refresh → `getRefreshToken()` (JWT only). Evidence: `extras/ExtrasRepository.kt`.
- **UC-3 Trigger a crash:** developer selects a crash type → corresponding `trigger*ForTesting` fires. Evidence: `extras/ExtrasRepository.kt`.

## Concurrency & Reactive Flow
- Token read/refresh operations wrap the SDK authenticator in an RxJava `Single`→`Observable` whose `CompletionHandler` may fire off the main thread. Crash triggers run synchronously and, for native/JNI variants, terminate the process; reflection-based invocation (`invokeTestCrashMethod`) catches and logs failures instead of throwing. There is no shared state or ordering guarantee across these independent operations. Evidence: `extras/ExtrasRepository.kt`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Token fetch failure | `onError(errorMessage)` | UI shows error |
| Refresh on non-JWT authenticator | `onError("Authenticator should be an instance of JWTAuthenticator")` | UI shows error |
| Reflection target missing | logged, no crash | crash test silently no-ops |

## Pitfalls
- Reflection into `Webex.instance` is tightly coupled to the SDK's internal layout; an SDK bump can break the crash triggers.
- Native crash triggers (SIGABRT, stack overflow) terminate the process by design.

## Module Do's / Don'ts
- DO: keep crash triggers behind the Extras (debug) screen; they are diagnostic tools, not production paths (`extras/ExtrasRepository.kt`).
- DON'T: promote the reflection-based `invokeTestCrashMethod` into a shipping code path — it depends on non-public SDK internals and can break on SDK upgrades.

## Key Design Trade-off
`[NEEDS HUMAN INPUT]` — whether reaching non-public SDK internals via reflection (`invokeTestCrashMethod`) to exercise crash reporting without polluting the public SDK API is a deliberate trade-off (accepting coupling to SDK internal layout) is a developer-judgment call not resolvable from code in this automated assess-only run.

## Test-Case Strategy (module)
Add tests for token success/error and non-JWT refresh error. Crash triggers are not unit-testable (they terminate the process); characterize via manual/instrumented runs.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `EXTRAS-R-002` non-JWT refresh error | None found | No unit test |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
