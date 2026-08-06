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

This repository is a terminal Android application. It exposes **no network/HTTP API, no library
exports, no CLI, and no event stream consumed by other code**; its inbound dependency contract is to
*consume* the Cisco Webex Android SDK and Firebase. Its only outward surface is the set of `exported`
Android manifest components (`app/src/main/AndroidManifest.xml`) that the Android OS and other
on-device apps may start via intents: the launcher Activity `auth.LoginActivity`, the call-UI
Activity `calling.CallActivity`, and the `CallRejectService` (`.CallRejectService`).

## Provides — exported Android components (on-device intent surface)
| Contract ID | Type | Component | Intent / action & extras | Behavior | Compatibility / deprecation | Source |
|---|---|---|---|---|---|---|
| `app.launcher` | Android Activity (exported) | `auth.LoginActivity` | intent-filter `action=android.intent.action.MAIN` / `category=android.intent.category.LAUNCHER`; no custom extras | App entry point; user picks login type (OAuth/JWT/AccessToken) | app-internal; no external consumers | `app/src/main/AndroidManifest.xml`, `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/LoginActivity.kt` |
| `app.call-activity` | Android Activity (exported) | `calling.CallActivity` | no intent-filter; started explicitly. Actions used by app: `Constants.Action.WEBEX_CALL_ACTION` (incoming), `WEBEX_CALL_ACCEPT_ACTION` (accept); extras `Constants.Intent.CALL_ID` (String), `Constants.Intent.CALLING_ACTIVITY_ID` (int), outgoing extras `OUTGOING_CALL_CALLER_ID`/`CALL_TYPE`/`MOVE_MEETING` | Call UI; `singleTask`, shows on lock screen and supports picture-in-picture | app-internal; `exported=true` for lock-screen/notification launch — no documented external consumer | `app/src/main/AndroidManifest.xml`, `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/CallActivity.kt` |
| `app.call-reject-service` | Android Service (exported) | `.CallRejectService` | `action=Constants.Action.WEBEX_CALL_REJECT_ACTION`; extras `Constants.Intent.CALL_ID` (String) and `Constants.Intent.CALLING_ACTIVITY_ID` (int) | On start with the reject action, cancels the `WEBEX_CALL` notification and rejects the identified call via `WebexRepository.getCall(callId).reject{…}`; no-op if `CALL_ID` is null/blank | app-internal; `exported=true` for notification-action reject — no documented external consumer | `app/src/main/AndroidManifest.xml`, `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/CallRejectService.kt` |

These surfaces are `exported` for OS/notification/lock-screen integration on the same device, not for
consumption by other codebases. They match `modules[0].contracts.provides` in `.sdd/manifest.json`.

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
