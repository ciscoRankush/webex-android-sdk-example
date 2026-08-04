# messaging — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them. Load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `messaging` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/` |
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
| Repo source code (`messaging/`) | overview / architecture / API | used | Tabbed hub, sub-packages, and surface below. |

## Overview
`messaging/` demonstrates the Webex messaging domain: teams, spaces, people, and memberships, plus a
message composer and search. `MessagingActivity` is a tabbed hub (ViewPager2) hosting `TeamsFragment`,
`SpacesFragment`, `PeopleFragment`, and `MembershipFragment`; detail activities cover team/space details,
memberships, read status, file viewing, and message composition. Live message/space/membership events are
delivered through the shared `WebexRepository` observers and republished as `LiveData`.

Maintainers start at `MessagingActivity.kt` (the tab host) and descend into `spaces/`, `teams/`,
`composer/`, and `search/` for detail screens.

## Purpose / Responsibility
Owns the sample's messaging UI over the Webex message/space/membership/team APIs. It does NOT own calling
or authentication.

## Stack
Kotlin/Android, ViewPager2 + fragments, data binding, Koin (`messagingModule`, `searchPeopleModule`),
RxJava2. Evidence: `MessagingActivity.kt`, `KitchenSinkApp.kt`.

## Folder / Package Structure
```
messaging/
├── MessagingActivity.kt          # tabbed hub (Teams/Spaces/People/Memberships)
├── MessagingPagerAdapter          # tab adapter
├── teams/                        # TeamsFragment, TeamDetailActivity, membership
├── spaces/                       # SpacesFragment, SpaceDetailActivity, members, read-status, file viewer
├── composer/                     # MessageComposerActivity
└── search/                       # MessagingSearchActivity
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `MessagingActivity.kt` | Tab set and menu-visibility rules per tab |
| `spaces/` detail activities | Space/membership/read-status behavior |
| `composer/MessageComposerActivity.kt` | Message creation flow |

## Public Surface
Internal Surface — internal use only.
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `messaging.hub` | SDK (in-process) | `MessagingActivity` tabs | Navigate teams/spaces/people/memberships | internal | `MessagingActivity.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |
| `messaging.compose` | SDK (in-process) | `MessageComposerActivity` | Compose/post a message | internal | `composer/MessageComposerActivity.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Tab order in `MessagingActivity` drives menu visibility; changing it requires updating the `when(position)` logic.

## Requires (dependencies)
Webex SDK message/space/membership/team APIs; the shared `WebexRepository` observers (Space/Membership/
Message event enums in `WebexRepository.kt`); AndroidX ViewPager2/RecyclerView. Evidence:
`MessagingActivity.kt`, `WebexRepository.kt`.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `MESSAGING-R-001` | Present teams, spaces, people, and memberships in one tabbed hub | Demonstrate the messaging domain | `MessagingActivity.kt` | `app/src/androidTest/.../HomeActivityTest.kt` (navigates to MessagingActivity) | — | PRESENT |
| `MESSAGING-R-002` | Set per-tab menu visibility | Only spaces tab exposes its menu | `MessagingActivity.kt` (`onPageSelected` when-block) | None found | — | PRESENT |
| `MESSAGING-R-003` | React to live space/membership/message events | Keep lists current | `WebexRepository.kt` (Space/Membership/MessageEvent enums + observers) | None found | — | PRESENT |
| `MESSAGING-R-004` | Support message composition and space file viewing | Complete the messaging demo | `composer/MessageComposerActivity.kt`, `spaces/detail/FileViewerActivity` | None found | — | PRESENT |

## Design Overview
The hub is a ViewPager2 with a fixed tab list; each tab is a fragment that lists a Webex resource via the
shared session hub. Detail activities are launched per item. Real-time updates rely on `WebexRepository`
observers converting SDK events into repository enums/`LiveData` that fragments observe. This keeps each
fragment a thin list-and-observe surface.

## Data Flow
```mermaid
flowchart LR
  Hub[MessagingActivity tabs] --> Frag[Teams/Spaces/People/Membership Fragments]
  Frag --> VM[WebexViewModel]
  VM --> Repo[WebexRepository]
  Repo -->|SDK message/space/membership observers| SDK[Webex SDK]
  SDK -->|events| Repo
  Repo -->|LiveData| Frag
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| List & observe a resource | List diagram | `alt` error branch → error LiveData |
| Compose a message | (separate outcome: creates, not lists) | error on post surfaced to UI |

Listing and composing differ in outcome (read vs. write), so two operation groups are noted; the list
diagram below is representative and composing follows the same request→result shape.
```mermaid
sequenceDiagram
  participant User
  participant Frag as SpacesFragment
  participant VM as WebexViewModel
  participant SDK as Webex SDK
  User->>Frag: open Spaces tab
  Frag->>VM: list spaces
  VM->>SDK: spaces.list(...)
  alt success
    SDK-->>VM: spaces
    VM-->>Frag: LiveData<List<Space>>
  else error
    SDK-->>VM: WebexError
    VM-->>Frag: error LiveData
  end
```

## Class / Component Relationships
```mermaid
classDiagram
  class MessagingActivity
  class SpacesFragment
  class TeamsFragment
  class PeopleFragment
  class MembershipFragment
  MessagingActivity --> SpacesFragment
  MessagingActivity --> TeamsFragment
  MessagingActivity --> PeopleFragment
  MessagingActivity --> MembershipFragment
  SpacesFragment --> WebexViewModel
```

## Use Cases
- **UC-1 Browse spaces:** open hub → Spaces tab lists spaces. Evidence: `MessagingActivity.kt`, `spaces/SpacesFragment`.
- **UC-2 Compose a message:** open composer → post. Evidence: `composer/MessageComposerActivity.kt`.
- **UC-3 View read status:** open a space's read-status detail. Evidence: `spaces/readStatusDetails/SpaceReadStatusDetailActivity`.

## State Model
Client-side list state lives in fragment ViewModels backed by `WebexRepository` `LiveData`; message/space/
membership event enums drive updates (`WebexRepository.kt`). No app-owned persistence.

## Concurrency & Reactive Flow
SDK list/observe calls are async; results are bridged via RxJava2/`LiveData` and disposed by
`BaseViewModel`. Multiple event enums (`MessageEvent`, `SpaceEvent`, `MembershipEvent`) are handled by the
repository. Evidence: `WebexRepository.kt`.

## UI Flow
- **Screens:** `MessagingActivity` is a ViewPager2 tab host with Teams / Spaces / People / Memberships
  tabs; detail activities cover team/space details, memberships, read status, file viewing, and the
  `MessageComposerActivity`; `MessagingSearchActivity` handles search. Evidence: `MessagingActivity.kt`,
  `teams/`, `spaces/`, `composer/`, `search/`.
- **User actions:** swipe/select a tab to list a resource, tap an item to open its detail activity,
  compose/post a message, or open search.
- **State-driven UI:** per-tab menu visibility is driven by the `onPageSelected` `when(position)` block —
  only the Spaces tab exposes its menu (`MessagingActivity.kt`); lists refresh from `WebexRepository`
  space/membership/message event `LiveData`.
- **Empty/loading/error:** a missing membership/space yields an empty list shown as an empty state; a
  list or compose failure surfaces a `WebexError` via error `LiveData` as an on-screen message.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| List/compose fails | `WebexError` → error `LiveData` | UI shows message; retry |
| Missing membership/space | empty list | UI shows empty state |

## Pitfalls
- Tab index and menu visibility are coupled by the `when(position)` block in `MessagingActivity`; reordering
  tabs without updating it hides/shows the wrong menu.

## Test-Case Strategy (module)
Instrumented navigation reaches `MessagingActivity`; per-fragment behavior is not unit-tested. Add tests
for the tab/menu coupling and event-driven list updates.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `MESSAGING-R-001` | `app/src/androidTest/.../HomeActivityTest.kt` (indirect) | no per-tab assertions |
| `MESSAGING-R-003` | None found | no event-update test |

## Traceability
- Repo architecture: `../../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
