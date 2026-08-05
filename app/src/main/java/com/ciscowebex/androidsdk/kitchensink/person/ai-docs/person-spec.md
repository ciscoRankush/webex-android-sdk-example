# person — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `person` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/person/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-04T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Requirements cite `file path` evidence. No person tests were found; WHY comes from code. Assess-only baseline.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Module source code | API | used | Placed across sections by meaning |

## Overview
The `person` module wraps the Webex people API to support person CRUD and self-lookup. `PersonRepository` exposes `getMe`, `getPersonDetail`, `getPeopleList`, `createPerson`, `updatePerson`, and `deletePerson`, each returning an RxJava `Observable` and mapping SDK `Person` objects to the app's `PersonModel`.

## Purpose / Responsibility
Owns people read/write operations against the Webex people API. It does NOT own the caller UI screens beyond what `PersonViewModel` drives, nor identity/auth.

## Stack
Kotlin; Webex SDK people API; RxJava2. DI via `personModule` (`person/PersonModule.kt`).

## Folder / Package Structure
```
person/
├── PersonModule.kt      # Koin: PersonViewModel + PersonRepository
├── PersonRepository.kt  # getMe/get/list/create/update/delete
├── PersonViewModel(.kt)
└── PersonModel(.kt)     # SDK Person → app model
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `PersonRepository.kt` | All people operations + `PersonModel` mapping |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `person.getMe` | SDK (internal) | `PersonRepository.getMe()` | Fetch current user | internal app surface | `person/PersonRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `person.get` | SDK (internal) | `PersonRepository.getPersonDetail(id)` | Fetch a person | internal app surface | `person/PersonRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `person.list` | SDK (internal) | `PersonRepository.getPeopleList(email,displayName,id,orgId,max)` | Search people | internal app surface | `person/PersonRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `person.create` | SDK (internal) | `PersonRepository.createPerson(...)` | Create a person | internal app surface | `person/PersonRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `person.update` | SDK (internal) | `PersonRepository.updatePerson(...)` | Update a person | internal app surface | `person/PersonRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `person.delete` | SDK (internal) | `PersonRepository.deletePerson(id)` | Delete a person | internal app surface | `person/PersonRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Internal app surface; tracks SDK `3.16.3` people API.

## Requires (dependencies)
- Webex SDK `people` API; RxJava2.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `PERSON-R-001` | Each operation returns an `Observable<PersonModel>` (or list/Boolean) mapping SDK `Person` → `PersonModel`. | UI depends on app models, not raw SDK types. | `person/PersonRepository.kt` | None found | — | PRESENT |
| `PERSON-R-002` | List returns an empty list when the SDK returns none, and errors are disposal-guarded. | Robust list handling for UI. | `person/PersonRepository.kt` (`getPeopleList`) | None found | — | PRESENT |
| `PERSON-R-003` | Create/update/delete surface success/failure and log the outcome. | Demonstrates full people CRUD. | `person/PersonRepository.kt` (`createPerson`,`updatePerson`,`deletePerson`) | None found | — | PRESENT |

## Design Overview
A single repository maps directly onto the SDK people client. Every method follows the app's RxJava wrapping idiom (build `Single`, translate `CompletionHandler` result, expose as `Observable`), converting SDK entities to `PersonModel` so screens stay decoupled from the SDK.

## Data Flow
```mermaid
graph TD
    UI[PersonViewModel] -->|CRUD| REPO[PersonRepository]
    REPO -->|people.*| SDK[Webex.people]
    SDK -->|Person| REPO
    REPO -->|PersonModel| UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| People CRUD/read | CRUD diagram | error path emits onError (disposal-guarded) |

This module has one operation group (people CRUD/read) sharing the same actors, transport, and failure behavior, so a single diagram is valid.

```mermaid
sequenceDiagram
    participant UI
    participant Repo as PersonRepository
    participant SDK as Webex.people
    UI->>Repo: getPeopleList(...)
    Repo->>SDK: list(..., handler)
    alt success
        SDK-->>Repo: List<Person>
        Repo-->>UI: onSuccess(List<PersonModel>)
    else error
        SDK-->>Repo: error
        Repo-->>UI: onError(errorMessage) [if !disposed]
    end
```

## Class / Component Relationships
```mermaid
classDiagram
    PersonViewModel --> PersonRepository
    PersonRepository --> Webex
    PersonRepository ..> PersonModel : maps
```

## Use Cases
- **UC-1 Get me:** UI requests current user → `getMe` → `PersonModel`. Evidence: `person/PersonRepository.kt`.
- **UC-2 Search people:** UI queries by email/name/org → `getPeopleList`. Evidence: `person/PersonRepository.kt`.
- **UC-3 Manage a person:** UI creates/updates/deletes → corresponding repository method. Evidence: `person/PersonRepository.kt`.

## Concurrency & Reactive Flow
- Each people operation builds an RxJava `Single` around the SDK `people` client and exposes it as an `Observable`; the SDK `CompletionHandler` may fire off the main thread. Emitters are disposal-guarded before error emission, and operations are independent one-shot reads/writes with no ordering or idempotency guarantee across concurrent calls. Evidence: `person/PersonRepository.kt`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| SDK operation failure | `onError(errorMessage)` (disposal-guarded) | UI shows error |
| Empty list | `onSuccess(emptyList())` | UI shows empty state |

## Pitfalls
- Always map to `PersonModel`; do not leak SDK `Person` into UI.
- `deletePerson` returns a `Boolean` observable — a UI expecting a model must handle the different type.

## Key Design Trade-off
`[NEEDS HUMAN INPUT]` — whether `deletePerson` emitting a `Boolean` observable while the other CRUD methods emit `PersonModel` (non-uniform return types) is a deliberate trade-off is a developer-judgment call not resolvable from code in this automated assess-only run.

## Test-Case Strategy (module)
Add tests for list mapping/empty and CRUD success/error. None exist today.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `PERSON-R-001` model mapping | None found | No unit test |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
