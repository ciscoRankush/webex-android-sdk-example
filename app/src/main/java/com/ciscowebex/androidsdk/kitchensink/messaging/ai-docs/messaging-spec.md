# messaging — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them.

## Metadata
| Field | Value |
|---|---|
| Module id | `messaging` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-03T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement cites concrete source evidence using `file path`. Assess-only draft; large `Untracked` module — code is the source of truth. Unresolved judgment marked `[NEEDS HUMAN INPUT]`.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| `messaging/` Kotlin sources | overview / architecture / API | used | Placed into sections below (representative) |

## Overview
The messaging module owns the sample's collaboration surface: teams, spaces, memberships, message composing, read status, and file viewing. It follows a consistent Repository/ViewModel pattern: each repository extends `MessagingRepository(webex)` and wraps a Webex SDK client call (spaces, teams, messages, memberships) in an RxJava stream, mapping SDK models to local `*Model` types (`messaging/spaces/SpacesRepository.kt`). The Koin `messagingModule` registers all the ViewModels and repositories (`MessagingModule.kt`).

A maintainer starts at `MessagingModule.kt` to see the component set, then a specific repository (e.g. `SpacesRepository`) to see the exact SDK call and model mapping.

## Purpose / Responsibility
Owns messaging/collaboration UI and the bridge to the Webex spaces/teams/messages/memberships SDK clients. It does NOT own auth, calling, or people lookup (`person/`).

## Stack
Kotlin, AndroidX Activities/Fragments + data binding + RecyclerView, RxJava2 (`Single`/`Observable`), Webex SDK messaging clients.

## Folder / Package Structure
```
messaging/
├── MessagingModule.kt         # Koin registrations for all messaging components
├── MessagingActivity.kt       # messaging entry
├── MessagingRepository.kt     # base repository (holds webex)
├── teams/                     # TeamsRepository/ViewModel, detail, membership
├── spaces/                    # SpacesRepository/ViewModel, detail, members, readStatus
├── composer/                  # MessageComposerRepository/ViewModel + Activity
└── search/                    # MessagingSearchActivity
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `MessagingModule.kt` | The full component graph for messaging |
| `spaces/SpacesRepository.kt` | Exact `webex.spaces.*` calls + `SpaceModel` mapping |
| `MessagingRepository.kt` | Base class holding the `Webex` instance |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `messaging.spaces` | SDK (internal) | `SpacesRepository.fetchSpacesList/fetchSpaceById/updateSpace/...` | Space CRUD/list | internal | `spaces/SpacesRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `messaging.teams` | SDK (internal) | `TeamsRepository` | Team list/detail/membership | internal | `teams/TeamsRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `messaging.composer` | SDK (internal) | `MessageComposerRepository` | Compose/send messages | internal | `composer/MessageComposerRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Internal Surface — the external contract is the Webex messaging SDK client API (see root `CONTRACTS.md`).

## Requires (dependencies)
- Webex SDK clients: `webex.spaces`, `webex.messages`, `webex.memberships`, teams client (via `MessagingRepository`).
- RxJava2; `BaseViewModel.autoDispose()`; local `*Model` mappers (e.g. `SpaceModel.convertToSpaceModel`).

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `MSG-R-001` | List spaces with team filter, max count, and sort order, mapping SDK spaces to `SpaceModel`. | Space list UI needs domain models, not raw SDK types. | `spaces/SpacesRepository.kt` (`fetchSpacesList`) | None found | — | PRESENT |
| `MSG-R-002` | Fetch and update a single space by id. | Space detail/edit screens. | `spaces/SpacesRepository.kt` (`fetchSpaceById`, `updateSpace`) | None found | — | PRESENT |
| `MSG-R-003` | Wrap each SDK completion in an Rx stream, emitting `onError` on `result.error` (guarded against disposed emitters). | Consistent async error surfacing to ViewModels. | `spaces/SpacesRepository.kt` | None found | — | PRESENT |
| `MSG-R-004` | Provide teams, memberships, read-status, and message-composer operations through the same Repository/ViewModel pattern. | Uniform structure across messaging features. | `MessagingModule.kt` | None found | — | PRESENT |
| `MSG-R-005` | Map SDK model objects to local `*Model` types for the UI. | Decouple UI from SDK model churn. | `spaces/SpacesRepository.kt` (`SpaceModel.convertToSpaceModel`) | None found | — | PRESENT |

## Design Overview
Messaging uses a strict Repository/ViewModel split with a shared `MessagingRepository` base holding the `Webex` instance. Each operation is a small method that calls one SDK client method and adapts its `CompletionHandler` into an RxJava `Single`/`Observable`, translating success into a mapped `*Model` and failure into `onError`. This keeps each feature screen (teams, spaces, memberships, composer) independent while sharing the async and mapping conventions. The uniformity is deliberate — it makes the sample a clear catalog of "how to call each messaging API".

## Data Flow
```mermaid
flowchart LR
  UI[Messaging screens] --> VM[Feature ViewModels]
  VM --> Repo[*Repository extends MessagingRepository]
  Repo --> SDK[webex.spaces/teams/messages/memberships]
  SDK -- CompletionHandler --> Repo
  Repo -- Rx onSuccess mapped Model / onError --> VM
  VM -- LiveData --> UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Read (list/fetch) | Fetch sequence | `result.error` → Rx `onError`; disposed emitter guarded |
| Write (create/update) | shares actor order with read | same error path |

Read and write operations share the actor order (Repo → SDK client → Rx → ViewModel) and error handling, so one diagram represents both with the SDK method differing.

```mermaid
sequenceDiagram
  participant UI as Space screen
  participant VM as SpacesViewModel
  participant Repo as SpacesRepository
  participant SDK as webex.spaces
  UI->>VM: fetchSpacesList(...)
  VM->>Repo: fetchSpacesList(teamId, max, sortBy)
  Repo->>SDK: list(..., CompletionHandler)
  alt success
    SDK-->>Repo: result.data
    Repo-->>VM: onSuccess(List<SpaceModel>)
    VM-->>UI: LiveData update
  else error
    SDK-->>Repo: result.error
    Repo-->>VM: onError(errorMessage)
    VM-->>UI: error state
  end
```

## Class / Component Relationships
```mermaid
classDiagram
  class MessagingRepository
  class SpacesRepository
  class TeamsRepository
  class MembershipRepository
  class MessageComposerRepository
  SpacesRepository --|> MessagingRepository
  TeamsRepository --|> MessagingRepository
  MembershipRepository --|> MessagingRepository
  MessageComposerRepository --|> MessagingRepository
```

## Use Cases
- **UC-1 List spaces:** open messaging → `SpacesViewModel` → `fetchSpacesList` → render. Evidence: `spaces/SpacesRepository.kt`, `MessagingModule.kt`.
- **UC-2 Send a message:** composer screen → `MessageComposerViewModel` → SDK message send. Evidence: `composer/`, `MessagingModule.kt`.
- **UC-3 Manage memberships:** membership screen → `MembershipViewModel`. Evidence: `spaces/members/`.

UI flow (per use case): list screens (RecyclerView) → detail screens → composer/membership screens; empty/loading/error states surface via ViewModel `LiveData`. Evidence: `MessagingActivity.kt`, `AndroidManifest.xml` (messaging activities).

Cross-service flow (per use case): every operation crosses to the Webex messaging backend via the SDK client.

## State Model
Screen state (lists, selected space/team, composer input) lives in the feature ViewModels' `LiveData`; there is no owned datastore. In-memory only. Evidence: `MessagingModule.kt`, `spaces/SpacesRepository.kt`.

## Concurrency & Reactive Flow
Each SDK call is a single-shot Rx `Single`/`Observable`; emitters guard against disposal (`if (!emitter.isDisposed)`), observed on the main thread and auto-disposed via `BaseViewModel`. Space/message observers registered in `WebexRepository` deliver update events. Evidence: `spaces/SpacesRepository.kt`, `../../WebexRepository.kt`.

## UI Flow
- **Entry / list:** `MessagingActivity` is the messaging entry; feature list screens (spaces, teams) render via RecyclerView backed by ViewModel `LiveData`. Evidence: `MessagingActivity.kt`, `MessagingModule.kt`.
- **Detail / edit:** selecting a list item opens a detail screen (space/team detail, members, read status); edits (e.g. `updateSpace`) post back through the ViewModel. Evidence: `spaces/`, `teams/`.
- **Compose:** the composer screen sends messages via `MessageComposerViewModel`. Evidence: `composer/`.
- **States:** loading, empty, and error states are surfaced from ViewModel `LiveData` — empty results show an empty list; SDK errors show an error state; disposed screens suppress late emissions. Evidence: `spaces/SpacesRepository.kt`, `MessagingModule.kt`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| SDK returns error | Rx `onError(errorMessage)` | ViewModel posts error to UI |
| Emitter already disposed | error suppressed | No-op (screen gone) |
| Empty result | empty list | Show empty state |

## Pitfalls
- Repositories map SDK models to `*Model`; forgetting to update a mapper after an SDK change silently drops fields.
- Long space/team lists rely on `maxSpaces`/paging parameters; unbounded fetches can be slow (`spaces/SpacesRepository.kt`).

## Module Do's / Don'ts
- DO extend `MessagingRepository(webex)` for each new feature repository so the `Webex` instance is shared consistently (`MessagingRepository.kt`).
- DO map SDK model objects to local `*Model` types before exposing them to the UI (`spaces/SpacesRepository.kt`, `SpaceModel.convertToSpaceModel`).
- DO guard Rx emitters with `if (!emitter.isDisposed)` before emitting so late results on a gone screen are dropped safely (`spaces/SpacesRepository.kt`).
- DON'T call the Webex messaging clients directly from Activities/Fragments; go through the feature Repository/ViewModel pair (`MessagingModule.kt`).
- DON'T issue unbounded list fetches; pass `maxSpaces`/paging parameters to keep large space/team lists responsive (`spaces/SpacesRepository.kt`).

## Key Design Trade-off
[NEEDS HUMAN INPUT] — the uniform per-operation Repository method style favors catalog clarity over shared query abstractions; whether that is the intended trade-off is a developer judgment call.

## Test-Case Strategy (module)
Repository mapping and error-path logic are unit-testable with a mocked `Webex`; UI is instrumented. None exist yet.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `MSG-R-001` list mapping | None found | Unit test: SDK list → `SpaceModel` mapping (positive) |
| `MSG-R-003` error surfacing | None found | Unit test: SDK error → Rx `onError` (negative) |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
