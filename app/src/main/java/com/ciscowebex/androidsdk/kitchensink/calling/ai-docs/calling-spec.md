# calling — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them. Load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `calling` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/` |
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
| Repo source code (`calling/`) | overview / architecture / API | used | Call lifecycle, controls, and observer surface below. |

## Overview
`calling/` implements calls and meetings on top of the Webex SDK `Phone`/`Call` APIs. `CallActivity` hosts
an in-call UI with a `CallControlsFragment`; `DialerActivity` starts calls; `CucmCallActivity` handles UC
calls; `LockScreenActivity` shows incoming calls over the lock screen; sub-packages cover captions
(`captions/`) and calendar meetings (`calendarMeeting/`). Because the SDK emits media events faster than
`LiveData` can safely coalesce, the module registers a direct `CallObserverInterface` from the UI so no
event is dropped.

Maintainers start at `CallActivity.kt` (the in-call host and `CallObserverInterface` implementer) and
`CallObserverInterface.kt` (the full event surface).

## Purpose / Responsibility
Owns the sample's call/meeting lifecycle UI and SDK wiring: dial, answer, in-call controls, screen share,
captions, breakout sessions, and calendar-meeting details. It does NOT own authentication or messaging.

## Stack
Kotlin/Android, data binding, Koin (`callModule`, `calendarMeetingsModule`), RxJava2, Android
`MediaProjection` for screen share, foreground services for ongoing calls. Evidence: `CallActivity.kt`,
`app/src/main/AndroidManifest.xml`.

## Folder / Package Structure
```
calling/
├── CallActivity.kt               # in-call host; implements CallObserverInterface
├── CallControlsFragment.kt       # in-call controls (OnCallActionListener)
├── DialerActivity.kt             # start a call
├── CucmCallActivity.kt           # Unified CM call
├── LockScreenActivity.kt         # incoming call over lock screen
├── CallObserverInterface.kt      # full SDK call/media/breakout/caption event surface
├── captions/                     # ClosedCaptions + language activities
└── calendarMeeting/              # meeting list + details
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `CallObserverInterface.kt` | The exact set of call/media/breakout/caption events the UI handles |
| `CallActivity.kt` | In-call state handling, PiP, notifications, listener wiring |
| `../utils/CallObjectStorage.kt` | Process-global registry of active `Call` objects |

## Public Surface
Internal Surface — internal use only.
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `calling.controls.listener` | SDK (in-process) | `CallControlsFragment.OnCallActionListener` | UI ↔ call actions | internal | `CallControlsFragment.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |
| `calling.observer` | SDK (in-process) | `CallObserverInterface` | Receive SDK call/media events directly | internal; avoids LiveData coalescing | `CallObserverInterface.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- New SDK call events should be added to `CallObserverInterface` and handled in `CallActivity`.

## Requires (dependencies)
Webex SDK `Phone`/`Call`/`CallObserver`/`MediaOption`, `BreakoutSession`, `closedCaptions`; the core
session hub (`WebexViewModel`); `utils.CallObjectStorage`; Android `MediaProjectionManager` and foreground
services (`CallManagementService`, `KitchenSinkForegroundService`). Evidence: `CallActivity.kt`,
`WebexViewModel.kt`, `AndroidManifest.xml`.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `CALLING-R-001` | Present in-call UI reacting to connect/ring/hold/disconnect/media events | Demonstrate the full call lifecycle | `CallActivity.kt`, `CallObserverInterface.kt` | `app/src/androidTest/.../HomeActivityTest.kt` (navigates to CallActivity) | — | PRESENT |
| `CALLING-R-002` | Deliver high-frequency media events via a direct observer, not `LiveData` | Prevent dropped media/quality events | `CallObserverInterface.kt` (header comment) | None found | — | PRESENT |
| `CALLING-R-003` | Register/deregister active `Call` objects in `CallObjectStorage` | Share the live call across activities/services safely | `../utils/CallObjectStorage.kt` | None found | — | PRESENT |
| `CALLING-R-004` | Support breakout sessions and closed captions events | Demonstrate advanced meeting features | `CallObserverInterface.kt` (breakout/caption callbacks) | None found | — | PRESENT |
| `CALLING-R-005` | Run a foreground service while a call is active | Keep the call alive in background per Android policy | `AndroidManifest.xml` (`CallManagementService` phoneCall) | None found | — | PRESENT |

## Design Overview
`CallActivity` implements `CallObserverInterface` and registers directly with the SDK call so that media
and quality callbacks bypass `LiveData.postValue` coalescing (documented in the interface header). Control
actions flow through `CallControlsFragment.OnCallActionListener`. Active `Call` instances are kept in the
process-global `CallObjectStorage` so services (reject, management, lock screen) and activities share the
same object. Screen share uses Android `MediaProjection`; ongoing calls hold a `phoneCall` foreground
service.

## Data Flow
```mermaid
flowchart LR
  Dial[DialerActivity] --> VM[WebexViewModel]
  VM --> Phone[SDK Phone/Call]
  Phone -->|events| CA[CallActivity : CallObserverInterface]
  CA --> Store[CallObjectStorage]
  CA --> Svc[CallManagementService fg]
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Outgoing call | Dial → connect diagram | `alt` disconnect/decline branch |
| Incoming call | (shares actors/ordering with outgoing via observer) | covered by disconnect branch |

Outgoing and incoming calls share the same observer surface and terminal outcomes, so one diagram with an
alt branch is used.
```mermaid
sequenceDiagram
  participant User
  participant Dial as DialerActivity
  participant VM as WebexViewModel
  participant Phone as SDK Phone/Call
  participant CA as CallActivity
  User->>Dial: dial
  Dial->>VM: dial(address, mediaOption)
  VM->>Phone: dial(...)
  Phone-->>CA: onRinging → onConnected
  CA->>CA: register in CallObjectStorage, start fg service
  alt disconnected
    Phone-->>CA: onDisconnected(event)
    CA->>CA: remove from CallObjectStorage, stop fg service
  end
```

## Class / Component Relationships
```mermaid
classDiagram
  class CallActivity
  class CallControlsFragment
  class CallObserverInterface
  CallActivity ..|> CallObserverInterface
  CallActivity ..|> OnCallActionListener
  CallControlsFragment --> OnCallActionListener
  CallActivity --> CallObjectStorage
```

## Use Cases
- **UC-1 Place a call:** user dials → connect → in-call controls. Evidence: `DialerActivity.kt`, `CallActivity.kt`.
- **UC-2 Receive on lock screen:** incoming call → `LockScreenActivity` over lock. Evidence: `AndroidManifest.xml`, `LockScreenActivity`.
- **UC-3 Closed captions:** enable captions → items arrive via observer. Evidence: `captions/`, `CallObserverInterface.kt`.

## State Model
Client-side call state is process-global rather than per-screen: active `Call` objects are registered in
the `synchronized` `../utils/CallObjectStorage.kt` so activities (`CallActivity`, `LockScreenActivity`)
and services (`CallManagementService`, `CallRejectService`) share the same live object. In-call UI state
(connect / ring / hold / disconnect, media, breakout, captions) is driven directly by
`CallObserverInterface` callbacks in `CallActivity` — deliberately not via `LiveData` — so no
high-frequency event is coalesced. Terminal disconnect removes the call from `CallObjectStorage` and stops
the foreground service. Evidence: `CallActivity.kt`, `CallObserverInterface.kt`, `../utils/CallObjectStorage.kt`.

## Business Rules & Invariants
- A finished call MUST be removed from `CallObjectStorage`; the foreground `phoneCall` service runs only
  while a call is active. Enforced in `CallActivity` disconnect handling + `../utils/CallObjectStorage.kt`.
- Media/quality events MUST be delivered through the direct observer, not `LiveData`
  (`CallObserverInterface.kt`).

## Concurrency & Reactive Flow
Call/media events are asynchronous and high-frequency; the direct `CallObserverInterface` avoids LiveData
coalescing, and `CallObjectStorage` guards its list with `synchronized`. Evidence:
`CallObserverInterface.kt`, `../utils/CallObjectStorage.kt`.

## State Machine
```mermaid
stateDiagram-v2
  [*] --> Ringing
  Ringing --> Connected: onConnected
  Ringing --> Disconnected: decline/timeout
  Connected --> OnHold: onCallHoldStateChanged
  OnHold --> Connected: resume
  Connected --> Disconnected: onDisconnected
  Disconnected --> [*]
```

## UI Flow
- **Screens:** `DialerActivity` starts a call; `CallActivity` is the in-call host with an embedded
  `CallControlsFragment`; `LockScreenActivity` presents an incoming call over the lock screen;
  `CucmCallActivity` handles Unified CM calls; `captions/` screens manage closed captions and language.
  Evidence: `CallActivity.kt`, `DialerActivity.kt`, `LockScreenActivity.kt`, `CucmCallActivity.kt`, `captions/`.
- **User actions:** dial an address, answer/decline an incoming call, use in-call controls
  (mute, hold, screen share, captions), and end the call.
- **State-driven UI:** the in-call UI reacts to `CallObserverInterface` events (ring → connected → hold →
  disconnected) delivered directly (not via `LiveData`) to avoid dropping media/quality updates; PiP and
  the ongoing-call notification track the same call state (`CallActivity.kt`).
- **Empty/loading/error:** screen share requires a `MediaProjection` grant; a disconnect closes the in-call
  UI and cleans up `CallObjectStorage` and the foreground service; breakout/move-meeting failures surface
  a message while staying in the main session.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Call disconnected | `onDisconnected(call, event)` | UI closes, storage/service cleaned up |
| Breakout error | `onBreakoutError(error)` | surface message; stay in main session |
| Move meeting failed | `onMoveMeetingFailed(call)` | notify user |

## Pitfalls
- Relying on `LiveData` for media events drops the intermediate values — use `CallObserverInterface`
  (documented in `CallObserverInterface.kt`).
- Not removing a call from `CallObjectStorage` leaves a stale global call object across screens/services.

## Key Design Trade-off
- Media events use a direct callback interface instead of `LiveData` to guarantee delivery, trading
  lifecycle-safety conveniences of `LiveData` for correctness of high-frequency streams. Evidence:
  `CallObserverInterface.kt` header comment.

## Test-Case Strategy (module)
Instrumented navigation to `CallActivity` exists; there is no unit coverage of the observer/state
handling. Add characterization tests for disconnect cleanup and the media-observer path before refactors.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `CALLING-R-001` | `app/src/androidTest/.../HomeActivityTest.kt` (indirect) | no direct call-state assertions |
| `CALLING-R-003` | None found | no test for storage add/remove symmetry |

## Traceability
- Repo architecture: `../../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
