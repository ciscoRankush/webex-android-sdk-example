# calling — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `calling` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-04T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Requirements cite `file path` evidence. No calling tests were found; WHY comes from code. Assess-only baseline.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Module source code | API / architecture | used | Placed across sections by meaning |

## Overview
The `calling` module drives Webex call control and its adjacent features: closed captions and calendar meetings. Call control itself relies on the core `WebexRepository`, which registers the SDK `CallObserver` and re-publishes call lifecycle events; `CallViewModel` consumes those. `ClosedCaptionsRepository` holds a reactive `BehaviorSubject<CaptionData>` stream for live captions, and `CalendarMeetingsRepository` fetches scheduled meetings and checks move-meeting support.

## Purpose / Responsibility
Owns the call-control UI layer, closed-caption streaming, and calendar-meeting retrieval. It does NOT own the low-level call observer registry (that is in the core `WebexRepository`) or push handling (`firebase/`).

## Stack
Kotlin; Webex SDK phone/calendar APIs; RxJava2 (BehaviorSubject); AndroidX ViewModel. DI via `callModule` and `calendarMeetingsModule` (`calling/CallModule.kt`, `calling/calendarMeeting/CalendarMeetingsModule.kt`).

## Folder / Package Structure
```
calling/
├── CallModule.kt              # Koin: CallViewModel, ClosedCaptionsViewModel, ClosedCaptionsRepository
├── CallViewModel(.kt)         # call control UI state
├── captions/
│   ├── ClosedCaptionsRepository.kt   # BehaviorSubject<CaptionData> stream
│   └── ClosedCaptionsViewModel.kt
├── calendarMeeting/
│   ├── CalendarMeetingsModule.kt
│   ├── CalendarMeetingsRepository.kt # list/getById/isMoveMeetingSupported
│   └── details/CalendarMeetingDetailsViewModel.kt
├── CallActivity · DialerActivity · CucmCallActivity · LockScreenActivity  # screens (AndroidManifest.xml)
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `calendarMeeting/CalendarMeetingsRepository.kt` | Calendar list/get/move-support logic |
| `captions/ClosedCaptionsRepository.kt` | Live caption stream |
| `CallModule.kt` | DI wiring for calling |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `calling.calendar.list` | SDK (internal) | `CalendarMeetingsRepository.listCalendarMeetings(from,to)` | List meetings in range | internal app surface | `calling/calendarMeeting/CalendarMeetingsRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `calling.calendar.get` | SDK (internal) | `CalendarMeetingsRepository.getCalendarMeetingById(id)` | Fetch one meeting | internal app surface | `calling/calendarMeeting/CalendarMeetingsRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `calling.calendar.moveSupported` | SDK (internal) | `CalendarMeetingsRepository.isMoveMeetingSupported(id)` | Check move support | internal app surface | `calling/calendarMeeting/CalendarMeetingsRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `calling.captions.stream` | event (internal) | `ClosedCaptionsRepository.dataStream` | Live caption events | internal app surface | `calling/captions/ClosedCaptionsRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Internal app surface; tracks SDK `3.16.3` phone/calendar APIs.

## Requires (dependencies)
- Core `WebexRepository` (call storage, `WxCallObserver` fan-out, media toggles).
- Webex SDK `phone` (call control, captions) and `calendarMeetings` APIs; RxJava2.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `CALL-R-001` | Calendar meetings are listed for an optional date range, returning an empty list when the SDK returns none. | UI shows a bounded meeting list. | `calling/calendarMeeting/CalendarMeetingsRepository.kt` (`listCalendarMeetings`) | None found | — | PRESENT |
| `CALL-R-002` | Fetching a meeting by id errors with "No calendar meeting found!" when the SDK returns no data. | Distinguishes empty from failure for the UI. | `calling/calendarMeeting/CalendarMeetingsRepository.kt` (`getCalendarMeetingById`) | None found | — | PRESENT |
| `CALL-R-003` | Move-meeting support is queried synchronously via the SDK. | Gates the move-meeting UI action. | `calling/calendarMeeting/CalendarMeetingsRepository.kt` (`isMoveMeetingSupported`) | None found | — | PRESENT |
| `CALL-R-004` | Live captions are delivered through a `BehaviorSubject<CaptionData>` so late subscribers get the latest caption. | Keeps the caption UI in sync. | `calling/captions/ClosedCaptionsRepository.kt` | None found | — | PRESENT |
| `CALL-R-005` | Call lifecycle (ringing/connected/disconnected/hold/membership/media) is observed via the core `WxCallObserver` and surfaced to `CallViewModel`. | Central call state must reach the call UI. | `WebexRepository.kt` (`WxCallObserver`), `calling/CallModule.kt` | None found | — | PRESENT |

## Design Overview
Calling splits into three concerns: call control (delegated to the core observer registry and consumed by `CallViewModel`), live captions (a hot `BehaviorSubject` so the UI always sees the latest caption), and calendar meetings (simple RxJava-wrapped SDK reads). Keeping the call observer in the core avoids duplicate SDK registrations across the many call-related screens.

## Data Flow
```mermaid
graph TD
    UI[CallActivity/CallViewModel] -->|control| WR[WebexRepository]
    WR -->|CallObserver events| UI
    CAP[ClosedCaptionsRepository] -->|BehaviorSubject| CAPUI[ClosedCaptionsViewModel]
    CVM[CalendarMeetingsRepository] -->|Observable| CALUI[CalendarMeetings UI]
    CVM -->|list/get| SDK[Webex calendarMeetings]
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Calendar fetch | Calendar diagram | not-found emits error |
| Live captions | Caption stream diagram | latest-value replay to new subscribers |

```mermaid
sequenceDiagram
    participant UI
    participant Repo as CalendarMeetingsRepository
    participant SDK as Webex.calendarMeetings
    UI->>Repo: getCalendarMeetingById(id)
    Repo->>SDK: getById(id, handler)
    alt data present
        SDK-->>Repo: meeting
        Repo-->>UI: onSuccess(meeting)
    else no data
        SDK-->>Repo: null
        Repo-->>UI: onError("No calendar meeting found!")
    end
```

## Class / Component Relationships
```mermaid
classDiagram
    CallViewModel --> WebexRepository
    ClosedCaptionsViewModel --> ClosedCaptionsRepository
    CalendarMeetingsViewModel --> CalendarMeetingsRepository
    CalendarMeetingsRepository --> Webex
```

## Use Cases
- **UC-1 Join/observe a call:** call screen observes core call events → UI updates on ring/connect/disconnect. Evidence: `WebexRepository.kt`, `calling/CallModule.kt`.
- **UC-2 View calendar meetings:** UI requests a date range → repository lists meetings. Evidence: `calling/calendarMeeting/CalendarMeetingsRepository.kt`.
- **UC-3 Show live captions:** caption UI subscribes to `dataStream` and renders each `CaptionData`. Evidence: `calling/captions/ClosedCaptionsRepository.kt`.

## State Model
- Call-related client state (mute/video/scaling/bandwidth toggles, current call id) is held centrally in `WebexRepository` and consumed here; the caption stream holds the latest `CaptionData`. Evidence: `WebexRepository.kt`, `calling/captions/ClosedCaptionsRepository.kt`.

## Concurrency & Reactive Flow
- Captions use an RxJava `BehaviorSubject` (hot, last-value). Call events arrive via SDK callbacks fanned out by the core `WxCallObserver`; UI updates via LiveData on the main thread. Evidence: `calling/captions/ClosedCaptionsRepository.kt`, `WebexRepository.kt`.

## State Machine
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Ringing : onStartRinging
    Ringing --> Connected : onConnected
    Connected --> OnHold : onCallHoldStateChanged(hold)
    OnHold --> Connected : onCallHoldStateChanged(resume)
    Connected --> Disconnected : onDisconnected
    Ringing --> Disconnected : onDisconnected
    Disconnected --> [*]
```
Derived from `WxCallObserver` callbacks in `WebexRepository.kt` (`onStartRinging`, `onConnected`, `onCallHoldStateChanged`, `onDisconnected`).

## UI Flow
- Screens: `CallActivity` (in-call, PiP-capable), `DialerActivity`, `CucmCallActivity`, `LockScreenActivity` (incoming on lock screen), plus closed-captions activities (`app/src/main/AndroidManifest.xml`). Detailed empty/loading/error states are `[NEEDS HUMAN INPUT]`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Meeting not found | `onError("No calendar meeting found!")` | UI shows not-found |
| SDK list/get failure | `onError(errorMessage)` | UI shows error |
| Call membership/media change | `WxCallObserver.onCallMembershipChanged` / `onMediaChanged` | UI re-renders |

## Pitfalls
- Removing a call observer without clearing on disconnect leaks state — rely on core `onDisconnected` → `CallObjectStorage.removeCallObject` (`WebexRepository.kt`).
- `BehaviorSubject` replays the last caption to new subscribers; do not treat a replay as a new caption event.

## Key Design Trade-off
`[NEEDS HUMAN INPUT]` — whether delegating the low-level call observer registry to the core `WebexRepository` (rather than owning a call-scoped observer here) is a deliberate trade-off favoring single SDK registration over module locality is a developer-judgment call not resolvable from code in this automated assess-only run.

## Test-Case Strategy (module)
Add tests for calendar list/get success and not-found error, and for caption stream replay. None exist today.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `CALL-R-002` not-found error | None found | No unit test |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
