# webhooks — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `webhooks` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/webhooks/` |
| Parent spec | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| Doc kind | Module spec |
| Coverage score | Pending coverage assessment |
| Generated from | `module-spec` @ SDLC template library `0.2.2` |
| generated_by / approved_by / updated_at | claude-cli / pending / 2026-08-04T00:00:00Z |
| Validation status | not-run |

## Evidence Rules
Requirements cite `file path` evidence. No webhooks tests were found; WHY comes from code. Assess-only baseline.

## Source Material Register
| Source material | Scope | Decision | Detail location or disposition |
|---|---|---|---|
| Module source code | API | used | Placed across sections by meaning |

## Overview
The `webhooks` module wraps the Webex webhooks API for full CRUD. `WebhooksRepository` exposes `list`, `create`, `get`, `update`, and `delete`, each returning an RxJava `Observable` over the SDK `Webhook` type.

## Purpose / Responsibility
Owns webhook CRUD against the Webex webhooks API. It does NOT own inbound webhook delivery/handling (that would be server-side; push handling is in `firebase/`).

## Stack
Kotlin; Webex SDK webhooks API; RxJava2. DI via `webhooksModule` (`webhooks/WebhooksModule.kt`).

## Folder / Package Structure
```
webhooks/
├── WebhooksModule.kt       # Koin: WebhooksRepository + WebhooksViewModel (+ reuses PersonRepository/ViewModel)
├── WebhooksRepository.kt   # list/create/get/update/delete
└── WebhooksViewModel(.kt)
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `WebhooksRepository.kt` | All webhook operations |

## Public Surface
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `webhooks.list` | SDK (internal) | `WebhooksRepository.list(max)` | List webhooks | internal app surface | `webhooks/WebhooksRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `webhooks.create` | SDK (internal) | `WebhooksRepository.create(name,targetUrl,resource,event,filter,secret)` | Create a webhook | internal app surface | `webhooks/WebhooksRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `webhooks.get` | SDK (internal) | `WebhooksRepository.get(id)` | Fetch a webhook | internal app surface | `webhooks/WebhooksRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `webhooks.update` | SDK (internal) | `WebhooksRepository.update(id,name,targetUrl,secret,status)` | Update a webhook | internal app surface | `webhooks/WebhooksRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |
| `webhooks.delete` | SDK (internal) | `WebhooksRepository.delete(id)` | Delete a webhook | internal app surface | `webhooks/WebhooksRepository.kt` | `../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Internal app surface; tracks SDK `3.16.3` webhooks API.

## Requires (dependencies)
- Webex SDK `webhooks` API; RxJava2.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `WH-R-001` | `list(max)` returns the webhook list or an empty list when the SDK returns none. | Bounded list for the UI. | `webhooks/WebhooksRepository.kt` (`list`) | None found | — | PRESENT |
| `WH-R-002` | `create`/`get`/`update` emit the resulting `Webhook`, or `onError` when the SDK returns no data. | Distinguish success from empty. | `webhooks/WebhooksRepository.kt` | None found | Empty-data path emits `onError(Throwable(""))` | PRESENT |
| `WH-R-003` | `delete(id)` emits `true` on success. | Confirms deletion to the UI. | `webhooks/WebhooksRepository.kt` (`delete`) | None found | — | PRESENT |

## Design Overview
A single repository maps directly to the SDK webhooks client using the app's RxJava wrapping idiom, guarding emitters against disposal before error emission.

## Data Flow
```mermaid
graph TD
    UI[WebhooksViewModel] -->|CRUD| REPO[WebhooksRepository]
    REPO -->|webhooks.*| SDK[Webex.webhooks]
    SDK -->|Webhook| REPO
    REPO -->|Observable| UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Webhook CRUD | CRUD diagram | error/empty-data path emits onError |

This module has one operation group (webhook CRUD) sharing actors, transport, and failure behavior, so a single diagram is valid.

```mermaid
sequenceDiagram
    participant UI
    participant Repo as WebhooksRepository
    participant SDK as Webex.webhooks
    UI->>Repo: create(name, url, resource, event, ...)
    Repo->>SDK: create(..., handler)
    alt success + data
        SDK-->>Repo: Webhook
        Repo-->>UI: onSuccess(webhook)
    else success but no data
        SDK-->>Repo: null
        Repo-->>UI: onError("")
    else error
        SDK-->>Repo: error
        Repo-->>UI: onError(errorMessage) [if !disposed]
    end
```

## Class / Component Relationships
```mermaid
classDiagram
    WebhooksViewModel --> WebhooksRepository
    WebhooksRepository --> Webex
```

## Use Cases
- **UC-1 List webhooks:** UI requests up to `max` → `list`. Evidence: `webhooks/WebhooksRepository.kt`.
- **UC-2 Create webhook:** UI submits fields → `create`. Evidence: `webhooks/WebhooksRepository.kt`.
- **UC-3 Update/delete webhook:** UI edits/removes → `update`/`delete`. Evidence: `webhooks/WebhooksRepository.kt`.

## Concurrency & Reactive Flow
- Each webhook operation wraps the SDK `webhooks` client in an RxJava `Single`→`Observable`; the SDK `CompletionHandler` may fire off the main thread and the emitter is disposal-guarded before error emission. Operations are independent one-shot CRUD calls with no ordering or idempotency guarantee across concurrent invocations. Evidence: `webhooks/WebhooksRepository.kt`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| SDK error | `onError(errorMessage)` (disposal-guarded) | UI shows error |
| Success with null data (create/get/update) | `onError(Throwable(""))` | UI treats as failure |
| No webhooks | `onSuccess(emptyList())` | UI shows empty state |

## Pitfalls
- Create/get/update emit `onError(Throwable(""))` with an empty message when data is null — the UI must handle an empty error message.

## Key Design Trade-off
`[NEEDS HUMAN INPUT]` — whether signalling null-data success as `onError(Throwable(""))` with an empty message (rather than a distinct empty/absent result type) is a deliberate trade-off is a developer-judgment call not resolvable from code in this automated assess-only run.

## Test-Case Strategy (module)
Add tests for list empty, create success/null-data, and delete success. None exist today.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `WH-R-002` null-data error path | None found | No unit test |

## Traceability
- Repo architecture: `../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
