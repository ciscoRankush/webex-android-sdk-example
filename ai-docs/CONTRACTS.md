<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: contracts@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# Contracts Catalog — kitchenSink (Cisco Webex Android SDK sample)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this root contract index; detailed contracts live with owning modules. Machine source `.sdd/manifest.json`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before adding any public-facing surface. Machine source of truth: `.sdd/manifest.json`.
> This app exposes no network/HTTP API, no published package, and no CLI of its own. Its "contract" is
> the **consumed** Cisco Webex Android SDK surface plus Android inter-process surfaces (activities,
> services, FCM). Sections that do not apply are recorded below rather than fabricated.

## Requires — what this repo depends on
| Dependency (service / package) | What is consumed | Schema / detail link | Availability assumption | Fallback on failure | Version floor |
|---|---|---|---|---|---|
| Cisco Webex Android SDK | `Webex`, authenticators (OAuth/JWT/Token), `webex.phone`, `webex.spaces`, `webex.messages`, `webex.people`, `webex.memberships`, `webex.webhooks`, UC login delegates | SDK API docs (Dokka) — `app/build.gradle` dep | Assumed available at pinned version | Errors surfaced to UI via `CompletionHandler`/Rx `onError` | `com.ciscowebex:webexsdk*` 3.16.3 |
| Webex cloud service | Auth, calls, spaces/teams, messages, people, webhooks | via SDK | Assumed reachable | SDK returns `WebexError`; UI shows error | — |
| Firebase Cloud Messaging | Inbound push for calls/messages | `firebase/KitchenSinkFCMService.kt` | Assumed configured (`google-services.json`) | Push simply not delivered | Firebase BOM 26.1.0 |
| Unified CM (CUCM) | UC calling login + PushREST | `WebexRepository` UC delegates, `firebase/KitchenSinkFCMService.kt` (`cucmPushRestFlow`) | Optional; UC-only | UC login failure events | — |

## Android Inter-Process Surfaces (as-built)
These are the app's own externally-addressable Android surfaces (declared in `app/src/main/AndroidManifest.xml`), useful when reasoning about entry points:
| Surface | Type | Purpose |
|---|---|---|
| `auth.LoginActivity` | Activity (LAUNCHER) | App entry / login-type selection |
| `calling.CallActivity` (exported) | Activity | Active call screen; incoming-call intents |
| `CallRejectService` (exported) | Service | Reject an incoming call from a notification |
| `firebase.KitchenSinkFCMService` | Service (FCM) | Receive push (`com.google.firebase.MESSAGING_EVENT`) |
| `KitchenSinkForegroundService` / `CallManagementService` | Foreground services | Keep call/media alive (specialUse / phoneCall) |
| `${applicationId}.provider` | FileProvider | Share files (not exported) |

## Compatibility & Deprecation Policy
- The app is versioned with the SDK it demonstrates (`versionName "3.16.3"`, `app/build.gradle`). It has no external consumers, so it carries no backward-compatibility guarantee of its own; when the SDK version bumps, update the demonstrated APIs to match.

## Maintenance
- When a demonstrated SDK API changes, update the owning module spec's `Public Surface`, this catalog's Requires table, and `.sdd/manifest.json` in the same change.
- Cross-reference: domain terms → `GLOSSARY.md`; security posture → `SECURITY.md`.
