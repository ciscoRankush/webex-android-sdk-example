<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: contracts@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Contracts Catalog — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this root contract index; detailed contracts live with owning modules or canonical schema files. Machine source `.sdd/manifest.json`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before adding any public-facing surface — check here first. Machine source of truth: `.sdd/manifest.json`.

This repository is a terminal Android application. It **provides no outward public surface** — no
network/HTTP API, no library exports, no CLI, and no event stream consumed by other code. Its entire
public contract is inbound: it *consumes* the Cisco Webex Android SDK and Firebase. The only external
entry point is the Android launcher Activity (`auth.LoginActivity`, `app/src/main/AndroidManifest.xml`).

## Requires — what this repo depends on
| Dependency (service / package / datastore) | What is consumed | Schema / detail link | Availability assumption | Fallback on failure | Version floor |
|---|---|---|---|---|---|
| `com.ciscowebex:webexsdk*` | Webex APIs: `Authenticator`, `Phone`, messages, spaces, calendarMeetings | `app/build.gradle`, `WebexRepository.kt` | Registry `devhub.cisco.com` reachable | Build/auth fails | 3.16.3 (pinned) |
| Firebase (FCM/Analytics/Crashlytics) | Push, telemetry, crash reporting | `app/build.gradle`, `firebase/` | Valid `google-services.json` | Build fails / features disabled | BOM (`buildSrc`) |
| Koin, RxJava, AndroidX, Glide, OkHttp | DI, async, UI, image loading, HTTP | `app/build.gradle`, `buildSrc` | Registry reachable | Build fails | pinned in `buildSrc` |

## Compatibility & Deprecation Policy
- **Breaking-change rule:** No consumer contract to break — this app is not consumed by other code. Changes to the *consumed* SDK version must move all four flavor dependencies together and be validated per flavor.
- **Deprecation:** Follow the Webex SDK's own deprecation notes when bumping `3.16.3`.

## Detailed Interface Docs
- The authoritative interface is the Webex Android SDK API (external). This app links to it via the pinned Maven artifacts; no local schema is owned.

## Maintenance
- When the consumed SDK version or Firebase wiring changes, update this catalog, the `app` module spec `Requires`, and `.sdd/manifest.json` (`artifacts`) in the same change.
- Cross-reference: domain terms → `GLOSSARY.md`.
