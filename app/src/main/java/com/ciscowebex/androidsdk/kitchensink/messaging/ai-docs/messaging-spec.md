# messaging — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them. Load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `messaging` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/` (incl. `spaces/`, `teams/`, `composer/`, `search/`) |
| Parent spec | `../../ai-docs/kitchensink-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-05T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement cites `file path`. Assess-only Stage-0 draft; unresolved items marked
`[NEEDS HUMAN INPUT]`. No messaging tests ship today.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Real code (`MessagingModule.kt`, `SpacesRepository.kt`, `WebexRepository` message/space/membership observers) | overview / architecture | used | placed into Overview, Requirements, Sequence |

## Overview
The messaging module implements Webex spaces, teams, memberships, and message composition. It is the
largest capability by Koin wiring: `messagingModule` provides repositories and viewmodels for spaces
(`SpacesRepository`/`SpacesViewModel`), space detail/messages, teams (`TeamsRepository`), team
memberships, space memberships and read-status, and the message composer
(`MessageComposerRepository`/`MessageComposerViewModel`). Repositories wrap SDK calls in RxJava; live
space/membership/message events flow through the core `WebexRepository` observers. Activities are
declared in `AndroidManifest.xml` (MessagingActivity, TeamDetailActivity, SpaceDetailActivity,
MembershipActivity, MessageComposerActivity, etc.).

## Purpose / Responsibility
Owns the spaces/teams/memberships/messages UI and their SDK-backed CRUD + listing; does NOT own the SDK
event observers themselves (registered by core `WebexRepository`).

## Stack
Kotlin, AndroidX + data-binding, Koin (`messagingModule`), RxJava2, Webex SDK `Spaces`/`Messages`/
`Memberships`/`Teams` clients.

## Folder / Package Structure
```
messaging/
├── MessagingModule.kt   # Koin: spaces/teams/membership/composer viewmodels + repositories
├── MessagingActivity.kt / MessagingRepository.kt
├── spaces/              # spaces list/detail, members, read-status
├── teams/               # teams list/detail, membership
├── composer/            # message composer (send/edit/delete/files)
└── search/              # people search (searchPeopleModule)
```

This module is documented as one capability; its `spaces/`, `teams/`, `composer/`, and `search/`
packages are internal sub-packages (no separate manifest module/spec), so they are described in the
Folder / Package Structure and Requirements rather than as routed sub-module specs.

## Key Files (source of truth)
| File | Holds |
|---|---|
| `MessagingModule.kt` | full Koin wiring for messaging viewmodels/repositories |
| `spaces/SpacesRepository.kt` | space list/get/update over the SDK (RxJava wrapping pattern) |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `messaging.spaces` | SDK (internal) | `SpacesRepository`/`SpacesViewModel` | list/get/update/create spaces | internal | `spaces/SpacesRepository.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |
| `messaging.teams` | SDK (internal) | `TeamsRepository`/`TeamsViewModel` | teams + team memberships | internal | `teams/` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |
| `messaging.composer` | SDK (internal) | `MessageComposerRepository`/`MessageComposerViewModel` | send/edit/delete messages + files | internal | `composer/` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |

## Requires (dependencies)
- Webex SDK `Spaces`, `Messages`, `Memberships`, `Teams` clients; `LocalFile` for attachments.
- Core `WebexRepository` space/membership/message observers; RxJava.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `MSG-R-001` | List, fetch, update, and create spaces (optionally by team, sorted). | Core spaces demonstration. | `spaces/SpacesRepository.fetchSpacesList`/`fetchSpaceById`/`updateSpace` | None found | — | PRESENT |
| `MSG-R-002` | Manage teams and team memberships (list/detail/membership). | Teams demonstration. | `MessagingModule` (`TeamsRepository`, `TeamMembershipRepository`) | None found | — | PRESENT |
| `MSG-R-003` | Manage space memberships and read-status views. | Membership + read-status demonstration. | `MessagingModule` (`MembershipRepository`, read-status viewmodels) | None found | — | PRESENT |
| `MSG-R-004` | Compose messages: send, edit, delete, and attach files. | Messaging demonstration. | `composer/MessageComposerRepository` | None found | — | PRESENT |
| `MSG-R-005` | Reflect live message/space/membership events pushed by the SDK. | UI must update when others act. | core `WebexRepository.setMessageObserver`/`setSpaceObserver`/`setMembershipObserver` | None found | — | PRESENT |

## Design Overview
Each sub-feature follows the shared MVVM + Repository + RxJava pattern: a repository wraps an SDK
`CompletionHandler` call in a `Single`/`Observable`, converting SDK models into app models (e.g.
`SpaceModel.convertToSpaceModel`). Viewmodels expose results to activities. Live events (message
received/edited/deleted, space created/updated/call-started, membership created/updated) are delivered
by the core `WebexRepository` observers into `LiveData` the messaging screens observe.

## Data Flow
```mermaid
flowchart LR
  UI[Messaging screens] --> VM[Spaces/Teams/Composer ViewModels]
  VM --> REPO[Messaging Repositories]
  REPO -->|CompletionHandler wrapped in Rx| SDK[Webex SDK Spaces/Messages/Memberships/Teams]
  SDK -.observer events.-> Core[WebexRepository]
  Core -.LiveData.-> VM
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Space listing (request/response) | "List spaces" | error branch emits `onError(errorMessage)` |
| Live message event | "Message received" | events re-published via core observer |

```mermaid
sequenceDiagram
  participant UI as SpacesViewModel
  participant Repo as SpacesRepository
  participant SDK as Webex SDK Spaces
  UI->>Repo: fetchSpacesList(...)
  Repo->>SDK: spaces.list(..., CompletionHandler)
  alt success
    SDK-->>Repo: result.data
    Repo-->>UI: onSuccess(List<SpaceModel>)
  else failure
    SDK-->>Repo: result.error
    Repo-->>UI: onError(errorMessage)
  end
```
```mermaid
sequenceDiagram
  participant SDK as Webex SDK Messages
  participant Core as WebexRepository
  participant UI as Messaging screen
  SDK-->>Core: MessageObserver.MessageReceived
  Core-->>UI: _messageEventLiveData(MessageEvent.Received, message)
```

## Class / Component Relationships
```mermaid
classDiagram
  class MessagingRepository
  class SpacesRepository
  class TeamsRepository
  class MessageComposerRepository
  MessagingRepository <|-- SpacesRepository
  SpacesRepository ..> SpaceModel
```
`SpacesRepository` extends `MessagingRepository(webex)`; sub-repositories share the SDK handle and the
model-conversion convention.

## Use Cases
- **UC-1 Browse spaces:** open MessagingActivity → `SpacesViewModel.fetchSpacesList` → list rendered.
  Evidence: `spaces/SpacesRepository.fetchSpacesList`.
- **UC-2 Send a message with a file:** composer collects text/attachment → `MessageComposerRepository`
  posts via SDK → `MessageReceived` event updates the thread. Evidence: `composer/`, core message observer.

Cross-service flow: all operations traverse the SDK to Webex messaging services.
UI flow (multi-screen): messaging hub → team/space detail → members/read-status → composer.

## State Model
Transient in-memory UI state only: viewmodels hold the fetched lists (spaces, teams, memberships,
messages) and expose them plus live-event updates as `LiveData`; there is no client-side store
framework and no persisted domain data. Triggers: a repository fetch replaces a list; a core
`WebexRepository` message/space/membership event appends or mutates the corresponding `LiveData`.
Evidence: `spaces/SpacesRepository.kt`, core `WebexRepository` message/space/membership observers.

## Business Rules & Invariants
- SDK→app model conversion is the boundary and must stay lossless: repositories convert every SDK model
  before exposing it (e.g. `SpaceModel.convertToSpaceModel`) — enforced in the repositories, not the UI.
- Repositories must surface `result.error` on the Rx `onError` path; a failed SDK call must not resolve
  as success — enforced in each messaging repository's `CompletionHandler` wrapping.
- Live message/space/membership state is driven only by core `WebexRepository` observers, so the
  messaging screens never register SDK observers directly (single source of live events).

## Concurrency & Reactive Flow
SDK calls are asynchronous `CompletionHandler` callbacks that repositories wrap in RxJava
`Single`/`Observable`; results and errors reach viewmodels off the calling thread and are published to
`LiveData` for main-thread delivery. Live events fan in through the core `WebexRepository` observers and
may arrive at any time, so list handlers must be idempotent (a re-received message event updates in
place rather than duplicating). Evidence: `SpacesRepository.kt`, core message/space/membership observers.

## UI Flow
- Multi-screen: messaging hub (MessagingActivity) → team detail / space detail → members / read-status →
  message composer. Lists show a loading state while a repository fetch is in flight and an error state
  when the Rx `onError` path fires; empty results render an empty list. The composer supports send / edit
  / delete and file attachment before posting. Evidence: `MessagingActivity.kt`, `spaces/`, `teams/`,
  `composer/`, `AndroidManifest.xml` activity declarations.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| SDK list/get/update failed | Rx `onError(Throwable(result.error?.errorMessage))` | show error, allow retry |
| Message edit/delete failed | Rx `onError` | surface message error |

## Pitfalls
- Repositories must not swallow `result.error`; the Rx `onError` path is how the UI learns of failures.
- Model conversion (`convertToSpaceModel`) is the boundary between SDK and app models — keep it lossless.

## Test-Case Strategy (module)
No messaging tests ship. Recommended: unit-test repository success/`onError` mapping with a mocked SDK
client (positive + negative); verify model conversion.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `MSG-R-001` | None found | no spaces repository test |
| `MSG-R-005` | None found | no live-event handling test |

## Traceability
- Repo architecture: `../../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Parent: `../../ai-docs/kitchensink-spec.md` · Coverage state & contracts baseline: `.sdd/manifest.json`
