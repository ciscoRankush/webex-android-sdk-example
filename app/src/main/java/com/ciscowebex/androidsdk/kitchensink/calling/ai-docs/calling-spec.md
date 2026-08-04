# calling — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them.

## Metadata
| Field | Value |
|---|---|
| Module id | `calling` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-03T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement cites concrete source evidence using `file path`. Assess-only draft; this is a large, `Untracked` module — code is the source of truth and this spec is a starting map. Unresolved judgment marked `[NEEDS HUMAN INPUT]`.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| `calling/` Kotlin sources | overview / architecture | used | Placed into sections below (representative, not exhaustive) |

## Overview
The calling module owns the sample's call experience: placing/receiving calls, in-call controls, closed captions, CUCM calls, dialer, calendar meetings, and lock-screen incoming-call UI. `CallActivity` is the main in-call screen; it implements the SDK's call-observer surface (`CallObserverInterface`) and manages permissions, picture-in-picture, and a queue of `Call` objects (`CallActivity.kt`). The Koin `callModule` provides `CallViewModel` and closed-captions components (`CallModule.kt`). Live `Call` objects are cached in the shared `CallObjectStorage` so incoming-call notifications can resolve the call (`utils/CallObjectStorage.kt`).

Most call operations are driven from `WebexViewModel`, which centralizes the SDK phone/call surface (`../../WebexViewModel.kt`, `../../WebexRepository.kt`); `CallViewModel` itself is a thin holder in this sample (`CallViewModel.kt`).

## Purpose / Responsibility
Owns call UI and in-call control flow for the sample, including closed captions and CUCM calls. It does NOT own authentication (`auth/`) or the FCM push receipt itself (`firebase/`), though it consumes call notifications produced there.

## Stack
Kotlin, AndroidX Activities/Fragments + data binding, PictureInPicture, foreground services (`CallManagementService`, `KitchenSinkForegroundService`), RxJava (`BehaviorSubject` for captions), Webex SDK `phone`/`Call` surface.

## Folder / Package Structure
```
calling/
├── CallActivity.kt            # main in-call screen; CallObserverInterface; PiP; permissions; call queue
├── CallViewModel.kt           # thin ViewModel (call ops centralized in WebexViewModel)
├── DialerActivity.kt          # dialer entry
├── CucmCallActivity.kt        # CUCM call screen
├── LockScreenActivity.kt      # incoming-call lock-screen UI
├── captions/                  # ClosedCaptions{Activity,ViewModel,Repository,...}
└── calendarMeeting/           # calendar meeting details
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `CallActivity.kt` | In-call lifecycle, permissions, PiP, call queue, observer wiring |
| `captions/ClosedCaptionsRepository.kt` | Caption `BehaviorSubject` stream |
| `../../utils/CallObjectStorage.kt` | Live `Call` cache used across call/notification code |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `calling.callActivity` | UI/intent | `CallActivity` (exported) + `getIncomingIntent`/`getCallAcceptIntent` | Show/accept a call | app-internal intents | `CallActivity.kt`, `AndroidManifest.xml` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `calling.captions` | SDK (internal) | `ClosedCaptionsRepository.dataStream` | Stream caption items to UI | internal | `captions/ClosedCaptionsRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Internal Surface — call operations are performed via the SDK `phone`/`Call` API (see root `CONTRACTS.md`).

## Requires (dependencies)
- Webex SDK `phone`/`Call`/`CallObserver`/`MediaOption` surface (via `WebexRepository`/`WebexViewModel`).
- `CallObjectStorage` (in-memory live-call cache), `RingerManager`.
- Android call permissions (mic/camera/phone), foreground services for ongoing calls.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `CALL-R-001` | Request required call permissions before dialing/answering, and retry the pending action once granted. | Calls fail without mic/camera/phone permissions. | `CallActivity.kt` (`callingPermissionLauncher`, `retryPendingDialIfAny`/`retryPendingAnswerIfAny`) | None found | — | PRESENT |
| `CALL-R-002` | Observe SDK call events via a call observer and update in-call UI/state. | UI must reflect connect/disconnect/media changes. | `CallActivity.kt` (`CallObserverInterface`) | None found | — | PRESENT |
| `CALL-R-003` | Cache live `Call` objects in a synchronized store keyed by call id. | Notifications and screens must resolve the current call. | `../../utils/CallObjectStorage.kt` | None found | — | PRESENT |
| `CALL-R-004` | Stream closed-caption items to the captions UI via a `BehaviorSubject`. | Late subscribers get the latest caption. | `captions/ClosedCaptionsRepository.kt` | None found | — | PRESENT |
| `CALL-R-005` | Support picture-in-picture for the call screen. | Keep video visible when leaving the app. | `CallActivity.kt` (`PictureInPictureParams`), `AndroidManifest.xml` (`supportsPictureInPicture`) | None found | — | PRESENT |

## Design Overview
Because this is a demo of a broad SDK surface, call operations are centralized in `WebexViewModel`/`WebexRepository` and the calling screens are relatively thin controllers over that surface. `CallActivity` handles the Android-specific concerns (permissions via `ActivityResultContracts`, PiP, foreground-service interplay, and a queue of concurrent calls) while delegating actual SDK calls upward. Captions use an Rx `BehaviorSubject` so the captions screen always sees the latest caption on (re)subscribe. `[NEEDS HUMAN INPUT]` — the full call-control design (hold/transfer/merge/breakout) spans many files and is not exhaustively mapped in this assess-only pass.

## Data Flow
```mermaid
flowchart LR
  Push[FCM incoming call] --> Store[CallObjectStorage]
  UI[CallActivity/Dialer] --> WVM[WebexViewModel]
  WVM --> Phone[SDK Phone/Call]
  Phone -- CallObserver --> WVM
  WVM -- LiveData --> UI
  Phone -- captions --> Cap[ClosedCaptionsRepository dataStream] --> CapUI[Captions screen]
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Outgoing call (dial) | Dial sequence | permission denied → toast; retry pending on grant |
| Incoming call (answer) | Answer sequence | shares actors with dial; permission retry via `retryPendingAnswerIfAny` |

Dial and answer share the same permission→SDK→observer ordering; one diagram covers both with the trigger differing.

```mermaid
sequenceDiagram
  participant UI as CallActivity
  participant WVM as WebexViewModel
  participant Phone as SDK Phone
  UI->>UI: request call permissions
  alt granted
    UI->>WVM: dial()/answer()
    WVM->>Phone: dial/answer(MediaOption, handler)
    Phone-->>WVM: CallObserver events (connected/media/disconnected)
    WVM-->>UI: LiveData update
  else denied
    UI-->>UI: toast; store pending; retry on later grant
  end
```

## Class / Component Relationships
```mermaid
classDiagram
  class CallActivity
  class CallViewModel
  class ClosedCaptionsRepository
  class CallObjectStorage
  CallActivity ..|> CallObserverInterface
  CallActivity --> CallObjectStorage : cache lookup
  CallActivity --> ClosedCaptionsRepository : captions stream
  CallViewModel --> Webex : holds
```

## Use Cases
- **UC-1 Place a call:** dialer → permissions → `WebexViewModel.dial` → in-call UI. Evidence: `DialerActivity.kt`, `CallActivity.kt`.
- **UC-2 Answer an incoming call:** notification/lock screen → `CallActivity` accept intent → answer. Evidence: `CallActivity.kt`, `LockScreenActivity.kt`, `../../firebase/KitchenSinkFCMService.kt`.
- **UC-3 View closed captions:** open captions screen → subscribe to `dataStream`. Evidence: `captions/ClosedCaptionsRepository.kt`.

UI flow (per use case): dialer → active-call screen (with controls) → PiP when backgrounded; incoming calls surface via full-screen lock-screen UI and notification actions (Accept/Reject). Evidence: `CallActivity.kt`, `LockScreenActivity.kt`.

Cross-service flow (per use case): each call operation crosses to the Webex/CUCM calling backend via the SDK phone surface.

## State Model
In-call flags live on `WebexRepository` (`currentCallId`, `isSendingAudio`, `isLocalVideoMuted`, …) and `CallActivity` holds the active `calls` list and per-call argument map. In-memory only. Evidence: `../../WebexRepository.kt`, `CallActivity.kt`.

## Concurrency & Reactive Flow
Multiple concurrent calls are supported (a `calls` queue in `CallActivity`). Captions flow through an Rx `BehaviorSubject`. `CallObjectStorage` uses `synchronized` blocks for thread-safe access from notification and UI threads. Keep observer callbacks non-blocking. Evidence: `CallActivity.kt`, `captions/ClosedCaptionsRepository.kt`, `../../utils/CallObjectStorage.kt`.

## State Machine
```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Ringing: incoming call
  Idle --> Dialing: dial()
  Dialing --> Connected: answered
  Ringing --> Connected: accept
  Ringing --> Idle: reject
  Connected --> Idle: disconnect
```

## UI Flow
- Active call screen with controls fragment; PiP on background; incoming-call lock-screen with Accept/Reject; captions screen with language selection (`captions/ClosedCaptionsLanguageActivity`). Empty/error states surface via toasts (e.g. permission denied). Evidence: `CallActivity.kt`, `AndroidManifest.xml`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Permission denied | toast | User grants; pending dial/answer retried |
| SDK call error | `WebexError` via observer/handler | Surface to UI; end call |
| Call already answered elsewhere | `OtherConnected` disconnect event | Cancel notification (`../../firebase/KitchenSinkFCMService.kt`) |

## Pitfalls
- Live `Call` objects are only in memory (`CallObjectStorage`); after process death an incoming-call notification cannot resolve them.
- PiP and foreground-service lifecycle must be coordinated or an ongoing call can be killed by the OS.

## Module Do's / Don'ts
- DO drive call operations through `WebexViewModel`/`WebexRepository` rather than touching the SDK `phone`/`Call` API directly from screens (`CallViewModel.kt`, `../../WebexViewModel.kt`).
- DO register/resolve live calls through the shared `CallObjectStorage` so notifications and screens see the same `Call` instance (`../../utils/CallObjectStorage.kt`).
- DO request call permissions before dialing/answering and retry the pending action on grant (`CallActivity.kt`).
- DON'T block SDK `CallObserver`/handler callbacks; keep them non-blocking so media/UI updates are not stalled (`CallActivity.kt`).
- DON'T start or stop the call foreground service without keeping PiP state consistent, or the OS may kill an active call.

## Key Design Trade-off
[NEEDS HUMAN INPUT] — centralizing call operations in `WebexViewModel` versus per-screen ViewModels is a design choice whose rationale (demo breadth vs. cohesion) is not determinable from code alone.

## Test-Case Strategy (module)
Call flows are UI/permission/SDK-heavy; suited to instrumented tests with a real account. None exist yet.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `CALL-R-001` permission retry | None found | Instrumented test: deny then grant → pending action runs |
| `CALL-R-003` call cache | None found | Unit test `CallObjectStorage` add/get/remove (positive + negative) |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
