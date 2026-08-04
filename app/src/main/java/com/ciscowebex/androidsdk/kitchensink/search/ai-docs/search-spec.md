# search — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `search` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/search/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-04T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Requirements cite `file path` evidence. No search tests were found; WHY comes from code. Assess-only baseline.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Module source code | API | used | Placed across sections by meaning |

## Overview
The `search` module provides two read operations: filtering Webex spaces by a query string and fetching the local call-history records. `SearchRepository` wraps `webex.spaces.filter` (async, RxJava) and `webex.phone.getCallHistory` (synchronous, wrapped in `Observable.just`).

## Purpose / Responsibility
Owns space search and call-history retrieval for the search UI. It does NOT own people search (that is `messaging/search`/`person`) or space CRUD (`messaging`).

## Stack
Kotlin; Webex SDK spaces/phone APIs; RxJava2. DI via `searchModule` (`search/SearchModule.kt`).

## Folder / Package Structure
```
search/
├── SearchModule.kt      # Koin: SearchViewModel + SearchRepository
├── SearchRepository.kt  # search(query), getCallHistory()
├── SearchViewModel(.kt)
└── SearchActivity        # search screen (AndroidManifest.xml)
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `SearchRepository.kt` | Space filter + call-history logic |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `search.spaces` | SDK (internal) | `SearchRepository.search(query)` | Filter spaces by query | internal app surface | `search/SearchRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `search.callHistory` | SDK (internal) | `SearchRepository.getCallHistory()` | List call-history records | internal app surface | `search/SearchRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Internal app surface; tracks SDK `3.16.3` spaces/phone APIs.

## Requires (dependencies)
- Webex SDK `spaces.filter` and `phone.getCallHistory`; RxJava2.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `SEARCH-R-001` | `search(query)` filters spaces and returns an empty list when the SDK returns none. | Bounded, safe search results. | `search/SearchRepository.kt` (`search`) | None found | — | PRESENT |
| `SEARCH-R-002` | `getCallHistory()` returns the SDK's call-history records synchronously via `Observable.just`, defaulting to empty. | Call history is a local synchronous read. | `search/SearchRepository.kt` (`getCallHistory`) | None found | — | PRESENT |

## Design Overview
`search` is a minimal wrapper: the space filter uses the standard async RxJava idiom, while call history is a synchronous SDK read wrapped in `Observable.just` (no completion handler). The asymmetry reflects the SDK's own API shapes.

## Data Flow
```mermaid
graph TD
    UI[SearchViewModel] -->|query| REPO[SearchRepository]
    REPO -->|spaces.filter| SDK[Webex.spaces]
    REPO -->|phone.getCallHistory| SDKP[Webex.phone]
    REPO -->|Observable| UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Space filter (async) | Search diagram | error emits onError (disposal-guarded) |
| Call history (sync) | shown as opt branch | no error channel (synchronous read) |

```mermaid
sequenceDiagram
    participant UI
    participant Repo as SearchRepository
    participant SDK as Webex.spaces
    UI->>Repo: search(query)
    Repo->>SDK: filter(query, handler)
    alt success
        SDK-->>Repo: List<Space>
        Repo-->>UI: onSuccess(list or empty)
    else error
        SDK-->>Repo: error
        Repo-->>UI: onError(errorMessage) [if !disposed]
    end
    opt call history
        UI->>Repo: getCallHistory()
        Repo-->>UI: Observable.just(records or empty)
    end
```

## Class / Component Relationships
```mermaid
classDiagram
    SearchViewModel --> SearchRepository
    SearchRepository --> Webex
```

## Use Cases
- **UC-1 Filter spaces:** user types a query → `search(query)` → matching spaces. Evidence: `search/SearchRepository.kt`. UI flow: results render in `SearchActivity`.
- **UC-2 View call history:** user opens history → `getCallHistory()` → records list. Evidence: `search/SearchRepository.kt`.

## Concurrency & Reactive Flow
- `search(query)` is asynchronous: it wraps `spaces.filter` in an RxJava `Single`→`Observable` whose SDK `CompletionHandler` may fire off the main thread, with the emitter disposal-guarded before error emission. `getCallHistory()` is synchronous and wrapped in `Observable.just`, so it emits immediately with no async callback or error channel. The two operations have no shared state or ordering guarantee. Evidence: `search/SearchRepository.kt`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Space filter failure | `onError(errorMessage)` (disposal-guarded) | UI shows error |
| No call history | `Observable.just(emptyList())` | UI shows empty state |

## Pitfalls
- `getCallHistory()` is synchronous inside `Observable.just`; it does not surface async errors — do not assume an error channel.

## Key Design Trade-off
`[NEEDS HUMAN INPUT]` — whether the asymmetry of an async `search` versus a synchronous `getCallHistory` (mirroring the SDK's own API shapes rather than normalizing to one reactive contract) is a deliberate trade-off is a developer-judgment call not resolvable from code in this automated assess-only run.

## Test-Case Strategy (module)
Add tests for filter success/empty/error and call-history empty default. None exist today.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `SEARCH-R-001` filter results | None found | No unit test |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
