<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: contracts@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Contracts Catalog — kitchenSink (Cisco Webex Android SDK Example)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this root contract index; detailed contracts live with the owning module or native sources. Machine source `.sdd/manifest.json`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before adding any public-facing surface — check here first. Machine source of truth: `.sdd/manifest.json`.

This app exposes no network/HTTP API, no library exports, and no CLI. Its "public surface" is the set of
Android platform surfaces declared in `app/src/main/AndroidManifest.xml`, plus the external contracts it
consumes (the Webex SDK and cloud, Firebase). The relevant tables below are kept; the API/library/CLI
tables do not apply and are omitted per template Include-if rules.

### Android Platform Surfaces (exported / entry points)
| Contract ID | Owner module | Surface | Purpose | Compatibility / deprecation | Defined at |
|---|---|---|---|---|---|
| `app.launcher` | `app/` | Activity `auth.LoginActivity` (MAIN/LAUNCHER, exported) | App entry / login | Stable app entry | `AndroidManifest.xml` |
| `app.callReject` | `app/` | Service `.CallRejectService` (exported) | Handle call-rejection intents | Exported IPC surface | `AndroidManifest.xml` |
| `app.fcm` | `app/` | Service `.firebase.KitchenSinkFCMService` (`com.google.firebase.MESSAGING_EVENT`) | Receive push notifications | Bound to Firebase Messaging contract | `AndroidManifest.xml` |
| `app.foreground` | `app/` | Service `.KitchenSinkForegroundService` (specialUse), `.CallManagementService` (phoneCall) | Keep calls/session alive in foreground | Requires FGS types on Android 14+ | `AndroidManifest.xml` |
| `app.fileProvider` | `app/` | `FileProvider` authority `${applicationId}.provider` | Share files via content URIs | Grant-uri permissions | `AndroidManifest.xml` |
| `app.callActivity` | `app/` | Activity `.calling.CallActivity` (exported, singleTask, PiP) | In-call UI, deep-linkable | Exported | `AndroidManifest.xml` |

## Requires — what this repo depends on
| Dependency (service / package / datastore) | What is consumed | Schema / detail link | Availability assumption | Fallback on failure | Version floor |
|---|---|---|---|---|---|
| Webex Android SDK | Auth, calling, messaging, search, people APIs | `com.ciscowebex:webexsdk*` (Cisco devhub) | Required at build+runtime | None — core dependency | 3.16.3 (pinned) |
| Webex cloud + identity provider | OAuth/JWT/AccessToken auth, real-time media/messaging | via SDK | Network required | SDK surfaces failure reasons to UI | n/a |
| Firebase (Messaging/Crashlytics/Analytics) | Push, crash/usage telemetry | firebase-bom | Optional at runtime | App still runs without push | BoM 26.1.0 |

## Compatibility & Deprecation Policy
- **Breaking-change rule:** Changing an exported Activity/Service name or the `FileProvider` authority is a breaking IPC/deep-link change — treat as requiring explicit approval and a migration note.
- **Deprecation:** Track the pinned Webex SDK version; upgrading the SDK may change consumed contracts and is an ask-first change (see `RULES.md`).

## Detailed Interface Docs
- Consumed SDK contracts are owned by the external Webex Android SDK; this repo links to it as a native
  source rather than re-documenting its API. Module-level surface detail: `app/ai-docs/app-spec.md`.

## Maintenance
- When an exported surface (Activity/Service/provider/permission) is added/changed/removed, update this
  catalog, `AndroidManifest.xml`, the module spec summary, and `.sdd/manifest.json` in the same change.
- Cross-reference: domain terms → `GLOSSARY.md`.
