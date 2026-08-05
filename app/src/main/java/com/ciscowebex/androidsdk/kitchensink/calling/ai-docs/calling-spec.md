# calling — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them. Load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `calling` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/` (incl. `captions/`, `calendarMeeting/`) |
| Parent spec | `../../ai-docs/kitchensink-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-05T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Every requirement cites `file path`. Assess-only Stage-0 draft; unresolved items marked
`[NEEDS HUMAN INPUT]`. No calling tests ship today.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Real code (`CallModule.kt`, `WebexRepository` call APIs/observers, `AndroidManifest.xml` call activities) | overview / architecture | used | placed into Overview, Requirements, State Machine, Sequence |

## Overview
The calling module implements the app's voice/video calling experience over the Webex SDK `Phone`/`Call`
APIs. It provides call setup (dial/answer), in-call media controls (mute, video, screen share,
composited layout, virtual backgrounds), closed captions (`captions/`), and calendar-meeting join
(`calendarMeeting/`). Call activities are declared in `AndroidManifest.xml` (`CallActivity`,
`DialerActivity`, `CucmCallActivity`, `LockScreenActivity`, closed-captions activities). The module
relies on the core `WebexRepository` for call-observer registration/fan-out and `CallObjectStorage` for
resolving active calls by id.

## Purpose / Responsibility
Owns the call lifecycle UI and media controls (dial → connect → in-call → disconnect) plus captions and
calendar-meeting join; does NOT own SDK observer registration (delegated to core `WebexRepository`).

## Stack
Kotlin, AndroidX + data-binding, Koin (`callModule`), Webex SDK `Phone`/`Call`/`CallObserver`/`MediaOption`.

## Folder / Package Structure
```
calling/
├── CallModule.kt                 # Koin: CallViewModel, ClosedCaptionsViewModel, ClosedCaptionsRepository
├── CallActivity.kt / DialerActivity.kt / CucmCallActivity.kt / LockScreenActivity.kt
├── captions/                     # closed captions capture + language
└── calendarMeeting/              # calendar meeting list + details + join
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `CallModule.kt` | Koin wiring for calling |
| `../WebexRepository.kt` (core) | `CallEvent` enum, call state flags, `WxCallObserver` fan-out |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `calling.callViewModel` | SDK (internal) | `CallViewModel` | dial/answer/hold/share/media operations | internal | `CallModule.kt` + core `WebexViewModel.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |
| `calling.closedCaptions` | SDK (internal) | `ClosedCaptionsRepository`/`ClosedCaptionsViewModel` | caption capture + language | internal | `captions/` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |

## Requires (dependencies)
- Webex SDK `Phone`, `Call`, `CallObserver`, `MediaOption`, `VirtualBackground`, closed-captions types.
- Core `WebexRepository` (observer fan-out, call state) and `WebexViewModel` (operations),
  `utils/CallObjectStorage`.
- Runtime permissions (camera/mic) — declared in flavor manifests per `AndroidManifest.xml` comment.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `CALL-R-001` | Support dialing and answering calls, tracking the active call by id. | Core calling capability; multiple screens resolve the same call. | `WebexRepository` call state + `CallObjectStorage`, `CallActivity` | None found | — | PRESENT |
| `CALL-R-002` | Forward SDK call lifecycle events (ringing, connected, media changed, disconnected, breakout) to registered observers. | UI must react to call state changes it did not originate. | `WebexRepository.WxCallObserver` | None found | — | PRESENT |
| `CALL-R-003` | Provide in-call media controls: audio/video mute, screen share, composited layout, virtual backgrounds. | Demonstrates the SDK media surface. | core `WebexViewModel` share/layout/VB live data + `WebexRepository` flags | None found | `[NEEDS HUMAN INPUT]` to enumerate every control as a formal requirement | PRESENT |
| `CALL-R-004` | Capture and display closed captions with language selection. | Accessibility feature of the SDK. | `captions/` (`ClosedCaptionsRepository`, activities) | None found | — | PRESENT |
| `CALL-R-005` | Join and view calendar meetings. | Meeting-join demonstration. | `calendarMeeting/` + `CalendarMeetingsRepository` | None found | — | PRESENT |
| `CALL-R-006` | Remove the call from storage and clear call state on disconnect. | Prevent leaked calls/observers. | `WxCallObserver.onDisconnected`, `WebexRepository.clearCallData` | None found | — | PRESENT |

## Design Overview
`CallViewModel` (Koin) drives the call screens and delegates call/media operations to the core
`WebexViewModel`/`WebexRepository`, keeping call state central. The SDK reports call progress through a
single `WxCallObserver` (installed by the core per call id) that fans events out to every registered
`CallObserver`; the calling UI registers via `WebexRepository.setCallObserver`. Closed captions and
calendar meetings are separate sub-flows with their own repositories/viewmodels within the module.

## Data Flow
```mermaid
flowchart LR
  UI[CallActivity/DialerActivity] --> VM[CallViewModel / WebexViewModel]
  VM --> REPO[WebexRepository]
  REPO -->|dial/answer/media| SDK[Webex SDK Phone/Call]
  SDK -.CallObserver events.-> REPO
  REPO -.LiveData / observer fan-out.-> UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Outbound/inbound call lifecycle | "Call lifecycle" | disconnect removes call; dial-failed event via `CallEvent.DialFailed` |

```mermaid
sequenceDiagram
  participant UI as Call UI
  participant Repo as WebexRepository
  participant SDK as Webex SDK Phone
  UI->>Repo: dial / answer
  Repo->>SDK: Phone.dial / Call.answer
  SDK-->>Repo: onRinging -> onConnected (WxCallObserver)
  Repo-->>UI: forward to registered CallObservers
  SDK-->>Repo: onDisconnected
  Repo->>Repo: CallObjectStorage.removeCallObject(callId)
  Note over Repo,UI: DialFailed / AnswerFailed surfaced via CallEvent live data
```

## Class / Component Relationships
```mermaid
classDiagram
  class CallViewModel
  class WebexRepository
  class WxCallObserver
  class ClosedCaptionsRepository
  class CalendarMeetingsRepository
  CallViewModel --> WebexRepository
  WebexRepository *-- WxCallObserver
  CallViewModel ..> ClosedCaptionsRepository
  CallViewModel ..> CalendarMeetingsRepository
```

## Use Cases
- **UC-1 Place a call:** user dials in `DialerActivity` → `CallViewModel`/`WebexRepository` → SDK
  `Phone.dial` → connected events update `CallActivity`. Evidence: `DialerActivity`, `WebexRepository`.
- **UC-2 View closed captions:** during a call, captions arrive via `onClosedCaptionsArrived` and are
  shown by the captions activity. Evidence: `WxCallObserver.onClosedCaptionsArrived`, `captions/`.

Cross-service flow: all call/media operations traverse the SDK to Webex media services.
UI flow (multi-screen): dialer → in-call → captions/lock-screen are distinct activities.

## State Model
Transient in-memory call/media state, owned centrally by the core `WebexRepository` rather than the
calling screens: `currentCallId`, media flags (`isSendingAudio`, `isLocalVideoMuted`, `doMuteAll`),
scaling/stream modes, and observer maps, plus `CallObjectStorage`'s synchronized registry of active
`Call` objects keyed by id. Triggers: dial/answer set the active call; SDK `WxCallObserver` callbacks
mutate media flags and post `LiveData`; `onDisconnected` removes the call and `clearCallData()` resets
call state. Evidence: core `WebexRepository.kt`, `utils/CallObjectStorage.kt`.

## Business Rules & Invariants
- A call must be resolvable by its id across every screen while active and must be removed from
  `CallObjectStorage` on disconnect — enforced in `WxCallObserver.onDisconnected`.
- Call lifecycle events flow through the single core `WxCallObserver` fan-out; the calling UI registers
  via `WebexRepository.setCallObserver` and must not observe the SDK `Call` directly — preserving
  consistent delivery to all observers.
- Call state must be reset (`clearCallData`) at end of call so stale flags cannot corrupt the next call.

## Concurrency & Reactive Flow
The Webex SDK reports call progress asynchronously via `CallObserver` callbacks delivered on SDK
threads; the core fans each event out to every registered `CallObserver` and posts UI state through
`LiveData` for main-thread consumption. Observer add/remove must be balanced
(`removeCallObserver`/`clearCallObservers`) to avoid leaked call state, and fan-out forwarding must be
side-effect-safe because one event reaches multiple observers. Evidence: core `WebexRepository`
`WxCallObserver`, `setCallObserver` (`@Synchronized`).

## State Machine
```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Ringing: dial / incoming
  Ringing --> Connected: onConnected
  Ringing --> Idle: DialFailed / AnswerFailed
  Connected --> OnHold: hold
  OnHold --> Connected: resume
  Connected --> Disconnected: onDisconnected
  Disconnected --> [*]
```
Guards/terminal: `onDisconnected` removes the call from `CallObjectStorage`; failed dial/answer returns
to Idle without a stored call. Evidence: `WxCallObserver` callbacks, `CallEvent` enum.

## UI Flow
- Multi-screen: `DialerActivity` (place a call) → `CallActivity` (in-call: mute, video, screen share,
  layout, virtual backgrounds) → closed-captions activity and `LockScreenActivity` for incoming/locked
  states. Incoming calls surface via push and the lock-screen/incoming UI. Non-happy-path states:
  dial/answer failures show an error and return to the dialer; permission-required prompts request
  camera/mic then retry; password/captcha/meeting-pin prompts gate join. Evidence: `CallActivity.kt`,
  `DialerActivity.kt`, `LockScreenActivity.kt`, `captions/`, `CallEvent` enum.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Dial failed | `CallEvent.DialFailed` via calling live data | show error, allow retry |
| Answer needs permissions | `CallEvent.AnswerPermissionsRequired` | request permissions then retry |
| Password/captcha required | `CallEvent.MeetingPinOrPasswordRequired`/`CaptchaRequired` | prompt user |
| CPU threshold hit | `CallObserver.onCpuHitThreshold` | UI may reduce media quality |

## Pitfalls
- Media APIs differ by SDK flavor; calling code is unavailable in the `message` flavor build.
- Not removing observers on disconnect leaks call state (`removeCallObserver`/`clearCallObservers`).
- Camera/mic permissions are declared in flavor manifests, not the base manifest — verify before calling.

## Test-Case Strategy (module)
No calling tests ship. Recommended: unit-test call-state reset on disconnect (positive) and
double-disconnect safety (negative); instrument dialer → connected happy path with a mock.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `CALL-R-002` | None found | no observer fan-out test |
| `CALL-R-006` | None found | no disconnect-cleanup test |

## Traceability
- Repo architecture: `../../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Parent: `../../ai-docs/kitchensink-spec.md` · Coverage state & contracts baseline: `.sdd/manifest.json`
