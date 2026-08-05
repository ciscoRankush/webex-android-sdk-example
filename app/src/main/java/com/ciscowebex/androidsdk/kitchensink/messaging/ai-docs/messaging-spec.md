# messaging — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `messaging` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-04T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Requirements cite `file path` evidence. No messaging tests were found; WHY comes from code. Assess-only baseline.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Module source code | API / architecture | used | Placed across sections by meaning |

## Overview
The `messaging` module covers Webex spaces, teams, memberships, and message composition. Each concern has its own repository — `SpacesRepository`, `TeamsRepository`, `MembershipRepository`, `TeamMembershipRepository`, `MessageComposerRepository` — extending a shared `MessagingRepository(webex)` base and wrapping SDK calls as RxJava observables. Space/membership/message realtime events are surfaced through the core `WebexRepository` observers and a `SpaceEventListener` bridge.

## Purpose / Responsibility
Owns spaces/teams/memberships/message-composer interactions with the Webex messaging APIs. It does NOT own the SDK observer registration (core) or push-triggered message notifications (`firebase/`).

## Stack
Kotlin; Webex SDK spaces/teams/memberships/messages APIs; RxJava2; AndroidX ViewModel. DI via `messagingModule` (`messaging/MessagingModule.kt`).

## Folder / Package Structure
```
messaging/
├── MessagingModule.kt            # Koin wiring for all messaging repos/view models
├── MessagingRepository(.kt)      # shared base(webex)
├── spaces/
│   ├── SpacesRepository.kt       # list/get/update spaces, read-status
│   ├── SpacesViewModel · detail/{SpaceDetailViewModel,MessageViewModel}
│   ├── members/{MembershipRepository,MembershipViewModel,membersReadStatus/...}
│   ├── readStatusDetails/SpaceReadStatusDetailViewModel
│   └── listeners/SpaceEventListener
├── teams/{TeamsRepository,TeamsViewModel,detail/TeamDetailViewModel,membership/{TeamMembershipRepository,TeamMembershipViewModel}}
├── composer/{MessageComposerRepository,MessageComposerViewModel}
└── search/  (searchPeopleModule wiring)
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `spaces/SpacesRepository.kt` | Space list/get/update + read-status logic |
| `MessagingModule.kt` | DI wiring for the messaging feature set |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `messaging.spaces.list` | SDK (internal) | `SpacesRepository.fetchSpacesList(teamId,max,sortBy)` | List spaces | internal app surface | `messaging/spaces/SpacesRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `messaging.spaces.get` | SDK (internal) | `SpacesRepository.fetchSpaceById(id)` | Fetch a space | internal app surface | `messaging/spaces/SpacesRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `messaging.spaces.update` | SDK (internal) | `SpacesRepository.updateSpace(id,name)` | Rename a space | internal app surface | `messaging/spaces/SpacesRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `messaging.memberships` | SDK (internal) | `MembershipRepository` / `TeamMembershipRepository` | Manage memberships | internal app surface | `messaging/spaces/members/`, `messaging/teams/membership/` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `messaging.composer` | SDK (internal) | `MessageComposerRepository` | Compose/post messages | internal app surface | `messaging/composer/` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Internal app surface; tracks SDK `3.16.3` messaging APIs.

## Requires (dependencies)
- Webex SDK `spaces`, `memberships`, `messages`, `teams` APIs; core `WebexRepository` for space/membership/message observers; RxJava2.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `MSG-R-001` | Spaces are listed by optional team, max count, and sort order, mapping SDK `Space` to `SpaceModel` and returning empty on none. | UI shows a bounded, sorted space list. | `messaging/spaces/SpacesRepository.kt` (`fetchSpacesList`) | None found | — | PRESENT |
| `MSG-R-002` | A space can be fetched by id and updated (renamed), returning the updated `SpaceModel`. | Supports space detail/edit screens. | `messaging/spaces/SpacesRepository.kt` (`fetchSpaceById`, `updateSpace`) | None found | — | PRESENT |
| `MSG-R-003` | Space/membership/message realtime events are surfaced through core observers and a `SpaceEventListener`. | Keeps messaging UI live. | `WebexRepository.kt` (`setSpaceObserver`, `setMembershipObserver`, `setMessageObserver`), `messaging/spaces/listeners/SpaceEventListener` | None found | — | PRESENT |
| `MSG-R-004` | Emitters are checked for disposal before error emission. | Avoids emitting to a disposed stream. | `messaging/spaces/SpacesRepository.kt` (`if (!emitter.isDisposed)`) | None found | — | PRESENT |

## Design Overview
Each messaging concern is a thin RxJava wrapper over the corresponding SDK client, sharing `MessagingRepository(webex)`. Realtime updates are not polled — they arrive through the core `WebexRepository` observers, which the space feature bridges to UI via `SpaceEventListener`. SDK entities are converted to app `*Model` types (e.g. `SpaceModel.convertToSpaceModel`) so the UI depends on app models, not raw SDK types.

## Data Flow
```mermaid
graph TD
    UI[Spaces/Teams ViewModels] -->|list/get/update| REPO[messaging repositories]
    REPO -->|SDK calls| SDK[Webex spaces/teams/messages]
    WR[WebexRepository observers] -->|Space/Membership/Message events| LISTENER[SpaceEventListener]
    LISTENER --> UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Space fetch/list | Space diagram | error emits onError (disposal-guarded) |
| Realtime event | Event diagram | listener bridge to UI |

```mermaid
sequenceDiagram
    participant UI
    participant Repo as SpacesRepository
    participant SDK as Webex.spaces
    UI->>Repo: fetchSpacesList(teamId, max, sortBy)
    Repo->>SDK: list(...)
    alt success
        SDK-->>Repo: List<Space>
        Repo-->>UI: onSuccess(List<SpaceModel>)
    else error
        SDK-->>Repo: error
        Repo-->>UI: onError(errorMessage) [if !disposed]
    end
```

## Class / Component Relationships
```mermaid
classDiagram
    MessagingRepository <|-- SpacesRepository
    SpacesViewModel --> SpacesRepository
    MembershipViewModel --> MembershipRepository
    TeamsViewModel --> TeamsRepository
    MessageComposerViewModel --> MessageComposerRepository
```

## Use Cases
- **UC-1 List spaces:** UI requests spaces → repository lists and maps to `SpaceModel`. Evidence: `messaging/spaces/SpacesRepository.kt`.
- **UC-2 Rename space:** UI submits new name → `updateSpace`. Evidence: `messaging/spaces/SpacesRepository.kt`.
- **UC-3 Receive message event:** SDK message observer fires → `SpaceEventListener`/message LiveData updates the space UI. Evidence: `WebexRepository.kt`.

## Concurrency & Reactive Flow
- SDK reads are wrapped in RxJava `Single`→`Observable`; realtime updates arrive on SDK observer callbacks and are posted to LiveData. Emitters guard against disposal (`messaging/spaces/SpacesRepository.kt`). Evidence: `WebexRepository.kt`.

## UI Flow
- Screens include `MessagingActivity`, `TeamDetailActivity`, `SpaceDetailActivity`, `MembershipActivity`, `MembershipReadStatusActivity`, `SpaceReadStatusDetailActivity`, `MessageComposerActivity`, `MessagingSearchActivity`, `TeamMembershipActivity`, `FileViewerActivity` (`app/src/main/AndroidManifest.xml`). Detailed screen states are `[NEEDS HUMAN INPUT]`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| SDK list/get/update failure | `onError(errorMessage)` (disposal-guarded) | UI shows error |
| Empty result | `onSuccess(emptyList())` | UI shows empty state |

## Pitfalls
- SDK types are converted to `*Model`; do not leak raw SDK entities into UI code.
- Realtime updates come from the core observers — do not add duplicate observers in messaging code (`WebexRepository.kt`).

## Key Design Trade-off
`[NEEDS HUMAN INPUT]` — whether converting SDK entities to app `*Model` types at the repository boundary (decoupling UI from raw SDK types at the cost of extra mapping code) is a deliberate trade-off is a developer-judgment call not resolvable from code in this automated assess-only run.

## Test-Case Strategy (module)
Add tests for space list/get/update success and error mapping. None exist today.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `MSG-R-001` list + mapping | None found | No unit test |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
