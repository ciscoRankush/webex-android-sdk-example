<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: contracts@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# Contracts Catalog — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this root contract index; detailed behavior lives in `app/ai-docs/app-spec.md`. Machine source `.sdd/manifest.json`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before adding any public-facing surface — check here first. Machine source of truth: `.sdd/manifest.json`.

**Public surface:** This repository is a standalone Android application (`applicationId
com.cisco.sdk_android`). It exposes **no outward library API, network API, event stream, or CLI** to other
code — it is consumed by end users through its UI. Its Android-manifest-declared components (Activities and
Services) are internal entry points, not a cross-module contract. Therefore the outbound-surface sections
(API Endpoints, Exported API & Types, Events, Commands & Flags) are **N/A** and omitted per the repo
profile. The meaningful contracts for this repo are its inbound dependencies below.

## Requires — what this repo depends on
| Dependency (service / package / datastore) | What is consumed | Schema / detail link | Availability assumption | Fallback on failure | Version floor |
|---|---|---|---|---|---|
| Cisco Webex Android SDK | Auth, phone/calls, spaces, messages, memberships, calendar meetings, virtual backgrounds | SDK API on classpath (`com.ciscowebex.androidsdk.*`); `app/build.gradle` | Assumed available at build via Artifactory; at runtime the Webex cloud must be reachable | Login/calls surface `WebexError` / failed `CompletionHandler`; UI shows error | 3.16.3 |
| Webex cloud | Backing service for all SDK operations | via the SDK | Network-dependent | SDK callbacks report failure; user retries | n/a |
| Firebase Cloud Messaging | Push for incoming calls / message notifications | `firebase.KitchenSinkFCMService`, `google-services.json` | Requires Google Play services + `google-services.json` | Foreground behavior degrades to in-app listeners | firebase-bom 26.1.0 |
| OAuth/JWT/Access-Token identity provider | User authentication | `auth/` activities; `local.properties` client credentials | Requires configured `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI` | Login fails with empty credentials | n/a |

## Compatibility & Deprecation Policy
- **Breaking-change rule:** As a sample app it publishes no consumer contract, so there is no external
  compatibility obligation. Internally, keep SDK integration behind `WebexRepository`/`WebexViewModel` so a
  Webex SDK version bump is absorbed in one layer.
- **Deprecation:** When the pinned Webex SDK version changes, update `app/build.gradle`, `README.md`, and
  `ai-docs/GETTING_STARTED.md` together.

## Maintenance
- When an inbound dependency (SDK version, Firebase, auth) is added/changed/removed, update this catalog,
  `app/ai-docs/app-spec.md` (Requires / Public Surface), and `.sdd/manifest.json` in the same change.
- Cross-reference: auth/credential handling → `SECURITY.md`.
