# webhooks — SPEC

> Start here → root [`AGENTS.md`](../../../../../../../../../../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](../../../../../../../../../../ai-docs/SPEC_INDEX.md) · system [`ARCHITECTURE.md`](../../../../../../../../../../ai-docs/ARCHITECTURE.md). This is the module's canonical spec.
> Context-efficiency: link to canonical docs — don't duplicate them. Load specs on demand per `SPEC_INDEX.md`.

## Metadata
| Field | Value |
|---|---|
| Module id | `webhooks` |
| Source path(s) | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/webhooks/` |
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
| Repo source code (`webhooks/`) | overview / architecture / API | used | CRUD operations and surface below. |

## Overview
`webhooks/` is a small feature demonstrating Webex webhook management: list, create, get, update, and
delete webhooks. `WebhooksActivity` presents the UI; `WebhooksViewModel` exposes each operation and
publishes results/errors as `LiveData`; `WebhooksRepository` wraps the SDK webhook API. It is the
clearest, smallest example of the app's ViewModel+LiveData+repository pattern.

Maintainers start at `WebhooksViewModel.kt` — its five methods are the whole surface.

## Purpose / Responsibility
Owns the sample's webhook CRUD demo over the Webex webhooks API. It does NOT receive webhook callbacks
(that would be a server concern); `WEBHOOK_URL` targets an external endpoint.

## Stack
Kotlin/Android, data binding, Koin (`webhooksModule`), RxJava2. Evidence: `WebhooksViewModel.kt`,
`KitchenSinkApp.kt`.

## Folder / Package Structure
```
webhooks/
├── WebhooksActivity.kt       # webhook list + CRUD UI
├── WebhooksViewModel.kt      # list/create/get/update/delete + LiveData
└── WebhooksRepository.kt     # wraps SDK webhook API as Rx Observables
```

## Key Files (source of truth)
| File | Holds |
|---|---|
| `WebhooksViewModel.kt` | The five CRUD operations, `WebhookEvent` enum, and LiveData |

## Public Surface
Internal Surface — internal use only.
| Contract ID | Type | Surface | Purpose | Compatibility / deprecation | Schema / detail link | Root index |
|---|---|---|---|---|---|---|
| `webhooks.crud` | SDK (in-process) | `WebhooksViewModel.list/create/get/update/delete` | Manage Webex webhooks | internal | `WebhooksViewModel.kt` | `../../../../../../../../../../ai-docs/CONTRACTS.md` |

Compatibility notes:
- Method signatures mirror the SDK webhook fields (name, targetUrl, resource, event, filter, secret).

## Requires (dependencies)
Webex SDK webhooks API (`com.ciscowebex.androidsdk.webhook.Webhook`); the shared session; RxJava2.
Evidence: `WebhooksViewModel.kt`.

## Requirements
| ID | WHAT | WHY | Source Evidence | Test / Example Evidence | Assumptions / Gaps | Confidence |
|---|---|---|---|---|---|---|
| `WEBHOOKS-R-001` | List webhooks up to a max count | Show existing webhooks | `WebhooksViewModel.kt` (`list`) | None found | — | PRESENT |
| `WEBHOOKS-R-002` | Create a webhook from name/targetUrl/resource/event/filter/secret | Demonstrate creation | `WebhooksViewModel.kt` (`create`) | None found | — | PRESENT |
| `WEBHOOKS-R-003` | Get, update, and delete a webhook by id | Full CRUD demo | `WebhooksViewModel.kt` (`get`/`update`/`delete`) | None found | — | PRESENT |
| `WEBHOOKS-R-004` | Surface SDK errors to `webhooksError` LiveData | UI can show failures | `WebhooksViewModel.kt` (error callbacks) | None found | — | PRESENT |

## Design Overview
Each operation calls the repository, observes on the main thread, and posts either a typed result
(`Pair<WebhookEvent, Webhook>` or a list/boolean) or an error string. `WebhookEvent` (CREATE/GET/UPDATE)
lets the single `webhookData` stream disambiguate which operation completed. Disposal is via
`BaseViewModel.autoDispose()`.

## Data Flow
```mermaid
flowchart LR
  UI[WebhooksActivity] --> VM[WebhooksViewModel]
  VM --> Repo[WebhooksRepository]
  Repo -->|Rx| SDK[Webex webhooks API]
  SDK -->|Webhook/list/bool| Repo
  Repo -->|LiveData| UI
```

## Sequence Diagram(s)
Sequence coverage:

| Operation group | Diagram | Failure / recovery coverage |
|---|---|---|
| Webhook CRUD (list/create/get/update/delete share one shape) | CRUD diagram | `alt` error → `webhooksError` |

All five operations share actors, ordering, transport, and failure behavior, so one diagram covers them.
```mermaid
sequenceDiagram
  participant User
  participant UI as WebhooksActivity
  participant VM as WebhooksViewModel
  participant Repo as WebhooksRepository
  participant SDK as Webex webhooks API
  User->>UI: trigger CRUD action
  UI->>VM: list/create/get/update/delete
  VM->>Repo: call
  Repo->>SDK: webhooks.<op>(...)
  alt success
    SDK-->>Repo: result
    Repo-->>VM: value
    VM-->>UI: webhooksList / webhookData / deleteWebhook
  else error
    SDK-->>Repo: error
    Repo-->>VM: onError
    VM-->>UI: webhooksError
  end
```

## Class / Component Relationships
```mermaid
classDiagram
  class WebhooksActivity
  class WebhooksViewModel
  class WebhooksRepository
  BaseViewModel <|-- WebhooksViewModel
  WebhooksActivity --> WebhooksViewModel
  WebhooksViewModel --> WebhooksRepository
```

## Use Cases
- **UC-1 Create webhook:** fill form → `create(...)` → `webhookData(CREATE, webhook)`. Evidence: `WebhooksViewModel.create`, `WebhooksActivity.kt`.
- **UC-2 List/delete:** list webhooks → delete by id → `deleteWebhook` true. Evidence: `WebhooksViewModel.list/delete`.

## State Model
Client-side state is transient and held in `WebhooksViewModel` `LiveData`, with no app-owned persistence:
`webhooksList` (the fetched webhooks), a shared `webhookData` (`Pair<WebhookEvent, Webhook>` keyed by the
`WebhookEvent` CREATE/GET/UPDATE enum to disambiguate which op completed), `deleteWebhook` (a boolean
result), and `webhooksError`. Each CRUD result posts to the matching stream; the source of truth for the
webhook records is the Webex backend. Evidence: `WebhooksViewModel.kt`.

## Concurrency & Reactive Flow
Each CRUD call is a single async Rx operation observed on the main thread and auto-disposed. A shared
`webhookData` stream is keyed by `WebhookEvent` to distinguish create/get/update. Evidence:
`WebhooksViewModel.kt`.

## Error Handling & Failure Modes
| Condition | Signal (error/code/result) | Caller recovery |
|---|---|---|
| Any CRUD op fails | `error.message` → `webhooksError` LiveData | UI shows message; retry |
| Delete returns false | `deleteWebhook = false` | UI reports failure |

## Pitfalls
- All three of create/get/update share one `webhookData` LiveData; observers must switch on `WebhookEvent`
  or they will misattribute the result (`WebhooksViewModel.kt`).

## Test-Case Strategy (module)
No dedicated tests were found. Add unit tests around the `WebhookEvent` disambiguation and error mapping.

| Behavior / Requirement | Existing test evidence | Gap |
|---|---|---|
| `WEBHOOKS-R-002` | None found | no create-path test |
| `WEBHOOKS-R-004` | None found | no error-mapping test |

## Traceability
- Repo architecture: `../../../../../../../../../../ai-docs/ARCHITECTURE.md` · Registry: `../../../../../../../../../../ai-docs/SPEC_INDEX.md`
- Coverage state & contracts baseline: `.sdd/manifest.json`
