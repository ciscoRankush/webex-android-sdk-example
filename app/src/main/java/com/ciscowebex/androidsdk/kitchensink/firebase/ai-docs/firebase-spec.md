# firebase — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `firebase` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/firebase/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-04T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Requirements cite `file path` evidence. No firebase tests were found; WHY comes from code. Assess-only baseline.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Module source code | API / architecture | used | Placed across sections by meaning |

## Overview
The `firebase` module handles inbound push. `KitchenSinkFCMService` (a `FirebaseMessagingService`) receives FCM messages, loads DI modules by login type, parses the VoIP/CUCM push payload through the Webex SDK, processes the push notification, and raises Android call/message notifications. It also refreshes push tokens on `onNewToken` when the WEBHOOK_URL is not configured.

## Purpose / Responsibility
Owns FCM push receipt and translation into Webex push processing and Android notifications. It does NOT own the call/message business logic (core `WebexRepository`) or webhook registration (`webhooks/`).

## Stack
Kotlin; Firebase Cloud Messaging + `FirebaseInstallations`; Webex SDK `phone` push APIs; Kotlin coroutines (`Dispatchers.Main`, `GlobalScope`); Android `NotificationManager`/`NotificationCompat` (`firebase/KitchenSinkFCMService.kt`).

## Folder / Package Structure
```
firebase/
├── KitchenSinkFCMService.kt   # FirebaseMessagingService: onMessageReceived/onNewToken, push parse, notifications
├── FCMPushModel / PushRestPayloadModel  # push payload models
└── RegisterTokenService        # referenced from WebexViewModel (token registration)
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `KitchenSinkFCMService.kt` | All push receipt, parsing, CUCM push REST flow, and notification building |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `firebase.onMessage` | event (internal) | `KitchenSinkFCMService.onMessageReceived(remoteMessage)` | Handle inbound push | internal app surface | `firebase/KitchenSinkFCMService.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `firebase.onNewToken` | event (internal) | `KitchenSinkFCMService.onNewToken(token)` | Register/refresh push token | internal app surface | `firebase/KitchenSinkFCMService.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Internal app surface; registered as an FCM service in `app/src/main/AndroidManifest.xml`.

## Requires (dependencies)
- Firebase Cloud Messaging + `FirebaseInstallations`; core `WebexRepository` (`webex.phone.processPushNotification`, `parseVoipPayload`, `buildNotificationPayload`, `decryptCUCMPushMessage`, `setPushTokens`); Kotlin coroutines; Android notification APIs.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `FCM-R-001` | On receipt, DI modules are loaded by login type; if the login type is unknown, the message is dropped. | Push processing needs an auth context. | `firebase/KitchenSinkFCMService.kt` (`onMessageReceived`, `loadModules`) | None found | — | PRESENT |
| `FCM-R-002` | The push payload is parsed via the SDK (`parseVoipPayload`/`buildNotificationPayload`) and processed; unauthorized sessions initialize first. | Correct VoIP/call handling per session state. | `firebase/KitchenSinkFCMService.kt` (`processFCMMessage`, `processPushMessageInternal`) | None found | — | PRESENT |
| `FCM-R-003` | Non-Webex-calling pushes fall through to a CUCM push REST flow that decrypts the payload and raises a call notification. | Supports CUCM calling push. | `firebase/KitchenSinkFCMService.kt` (`cucmPushRestFlow`) | None found | — | PRESENT |
| `FCM-R-004` | On `onNewToken`, when `WEBHOOK_URL` is empty, the FCM installation id + token are registered via `webex.phone.setPushTokens`. | Keeps push routing current. | `firebase/KitchenSinkFCMService.kt` (`onNewToken`) | None found | — | PRESENT |
| `FCM-R-005` | Message pushes fetch the latest message, person, and space, then raise a big-text notification. | Rich message notifications. | `firebase/KitchenSinkFCMService.kt` (`buildMessageNotification`, `sendNotification`) | None found | — | PRESENT |

## Design Overview
The service is push-type aware: it first tries the Webex VoIP/calling path (SDK payload parse → `processPushNotification`), and on `NotWebexCallingPush` falls back to the CUCM push REST flow (decrypt → notify). All work runs on `Dispatchers.Main` via coroutines. Incoming-call notifications are only raised for CUCM/WebexCalling/Broadworks calls; other call types are ignored.

## Data Flow
```mermaid
graph TD
    FCM[FCM] -->|RemoteMessage| SVC[KitchenSinkFCMService]
    SVC -->|loadModules by login type| DI[Koin]
    SVC -->|parseVoipPayload / processPushNotification| WR[WebexRepository.webex.phone]
    SVC -->|CUCM decrypt| WR
    SVC -->|notify| NM[Android NotificationManager]
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Inbound push processing | Push diagram | not-webex-calling → CUCM fallback; unauthorized → initialize then retry |
| Token refresh | separate diagram | authorized vs initialize-then-set |

```mermaid
sequenceDiagram
    participant FCM
    participant SVC as KitchenSinkFCMService
    participant WR as Webex.phone
    FCM->>SVC: onMessageReceived(remoteMessage)
    SVC->>SVC: loadModules() (drop if login type unknown)
    SVC->>WR: parse + processPushNotification(payload)
    alt Webex calling push
        WR-->>SVC: NoError
    else not Webex calling
        SVC->>WR: cucmPushRestFlow → decryptCUCMPushMessage
        SVC->>SVC: sendCallNotification / buildMessageNotification
    end
```

## Class / Component Relationships
```mermaid
classDiagram
    KitchenSinkFCMService --|> FirebaseMessagingService
    KitchenSinkFCMService --> WebexRepository : injected
    KitchenSinkFCMService ..> FCMPushModel
    KitchenSinkFCMService ..> PushRestPayloadModel
```

## Use Cases
- **UC-1 Incoming call push:** FCM delivers a VoIP push → SDK parses → call notification raised for CUCM/WxC/Broadworks. Evidence: `firebase/KitchenSinkFCMService.kt`.
- **UC-2 CUCM push REST:** non-Webex-calling push → decrypt → call notification. Evidence: `cucmPushRestFlow`.
- **UC-3 Message push:** message resource push → fetch message/person/space → big-text notification. Evidence: `buildMessageNotification`.
- **UC-4 Token refresh:** `onNewToken` → register token when WEBHOOK_URL empty. Evidence: `onNewToken`.

## Concurrency & Reactive Flow
- Push handling runs in coroutines on `Dispatchers.Main` (`GlobalScope.launch(Dispatchers.Main)`); SDK completion handlers are used for `processPushNotification` and `setPushTokens`. Unauthorized sessions call `webex.initialize` before processing. Ordering across multiple rapid pushes is not guaranteed. Evidence: `firebase/KitchenSinkFCMService.kt`.

## Pitfalls
- Uses `GlobalScope` — work is not tied to a lifecycle; be careful adding long-running tasks.
- Incoming-call notifications are gated to CUCM/WxC/Broadworks call types; other call types are intentionally ignored.
- Token registration is skipped when `WEBHOOK_URL` is set (webhook-driven push instead).
- The service does not return errors to a caller; failure conditions (unknown login type, push-processing error, FCM installation-id fetch failure) are logged internally and the push is dropped or retried on the next event rather than surfaced. Evidence: `firebase/KitchenSinkFCMService.kt`.

## Key Design Trade-off
`[NEEDS HUMAN INPUT]` — whether attempting the Webex VoIP/calling push path first and only falling back to the CUCM push REST flow on `NotWebexCallingPush` (a two-stage push resolution) is a deliberate trade-off is a developer-judgment call not resolvable from code in this automated assess-only run.

## Test-Case Strategy (module)
Push handling is best exercised with instrumented/manual tests (real FCM + SDK). Add characterization for the login-type-unknown drop and the Webex-vs-CUCM branch. None exist today.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `FCM-R-001` login-type-unknown drop | None found | No test |
| `FCM-R-003` CUCM fallback | None found | No test |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
