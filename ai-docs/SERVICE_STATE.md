<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: service-state@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# Service State (living) — kitchenSink (Cisco Webex Android SDK sample)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Read this FIRST before adding a surface; stable contracts in `CONTRACTS.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Draft — assess-only. As-built snapshot of what the app exposes and depends on now. This is a client
> app: it exposes no HTTP endpoints and owns no server data. Sections below describe its real Android
> surfaces, inbound events, in-memory stores, and external dependencies.

## Current Events
| Event / topic | Direction | Producer/consumer | Payload ref |
|---|---|---|---|
| FCM message | consume | `firebase/KitchenSinkFCMService.onMessageReceived` | `RemoteMessage.data` → SDK `processPushNotification` / CUCM PushREST |
| Incoming call | consume | `Phone.IncomingCallListener` via `WebexRepository` | SDK `Call` object |
| Space/message/membership observers | consume | SDK observers registered in `WebexRepository` | SDK model objects |

## Data Stores
| Store | Purpose | Owned by this service? |
|---|---|---|
| `SharedPreferences` (`utils/SharedPrefUtils`) | Login type, email, FedRAMP flag, app prefs | yes (device-local) |
| `CallObjectStorage` (in-memory) | Live `Call` objects during a session | yes (transient) |
| Webex cloud data (spaces/messages/people) | Domain data | no — owned by Webex service |

## External Dependencies
| Dependency | Used for | Timeout / retry | Circuit breaker / fallback |
|---|---|---|---|
| Cisco Webex Android SDK / cloud | All Webex operations | SDK-managed | Errors surfaced via `CompletionHandler`/Rx `onError` |
| Firebase Cloud Messaging | Inbound push | Firebase-managed | Push not delivered if unconfigured |
| CUCM | UC calling + PushREST | SDK-managed | UC login failure events |

## Feature Flags (current)
| Flag | Gates | Current default | Owner | Safe to remove when |
|---|---|---|---|---|
| Product flavor (`full`/`meeting`/`wxc`/`message`) | Which Webex SDK variant is linked | `full` (primary) | build | never — build dimension (`app/build.gradle`) |
| FedRAMP toggle | Restricts login paths | env/config dependent | auth | when FedRAMP support is dropped (`auth/LoginActivity.kt`) |

## Compliance / Certifications
- FedRAMP mode must keep its login-path restrictions intact when enabled (`auth/LoginActivity.kt`). `[NEEDS HUMAN INPUT]` — confirm exact FedRAMP obligations.

## Maintenance
- Update the relevant row in the same change that adds/changes/removes a surface, dependency, store, or flag.
- Cross-reference: consumed contracts → `CONTRACTS.md`; security posture → `SECURITY.md`.
