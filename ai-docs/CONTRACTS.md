<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: contracts@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# Contracts Catalog — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this root contract index; detailed contracts live with owning modules. Machine source `.sdd/manifest.json`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before adding any public-facing surface — check here first. Machine source of truth: `.sdd/manifest.json`.

This app does not publish a network API, event bus, or CLI of its own — it is an SDK **consumer**. Its
"public surface" is the internal facade other UI modules consume, plus the external Webex SDK it
requires. The API-endpoint, exported-package, events, and command tables are therefore not applicable
and are omitted per the include-if conditions.

### Internal Surface (in-app facade consumed across modules)
| Contract ID | Owner module | Symbol | Purpose | Stability | Defined at |
|---|---|---|---|---|---|
| `core.webexRepository` | core | `WebexRepository` | Central SDK facade: call/media state, observer registration + fan-out (`setSpaceObserver`, `setMessageObserver`, `setCallObserver`, incoming-call listeners) | internal; changes ripple to all capability modules | `.../kitchensink/WebexRepository.kt` |
| `core.webexViewModel` | core | `WebexViewModel` | Call/media/share/UC operations exposed to UI as `LiveData` | internal | `.../kitchensink/WebexViewModel.kt` |
| `core.koinModules` | core | `loadKoinModules(LoginType)` / `unloadKoinModules()` | Loads the per-login-type object graph | internal | `.../kitchensink/KitchenSinkApp.kt` |
| `auth.loginActivity` | auth | `LoginActivity` + `LoginType {OAuth,JWT,AccessToken}` | Entry point + login-type selection | internal | `.../auth/LoginActivity.kt` |

## Requires — what this repo depends on
| Dependency (service / package) | What is consumed | Schema / detail link | Availability assumption | Fallback on failure | Version floor |
|---|---|---|---|---|---|
| Webex Android SDK | `Webex`, `Phone`, `Call`/`CallObserver`, `Spaces`, `Messages`, `Memberships`, `People`, `Webhooks`, `Authenticator`, `CalendarMeetings` | package entry points in `com.ciscowebex.androidsdk.*` imports | assumed available at the pinned version | none — SDK is required | `3.16.3` (`app/build.gradle`) |
| Webex cloud (via SDK) | auth, calls, spaces/messages, people, webhooks | Webex REST/media behind the SDK | network required | SDK surfaces errors via `CompletionHandler.error` | n/a |
| Firebase (FCM + Crashlytics) | push messages, crash reports | `google-services.json` | optional at build; required for push | app runs without push if unconfigured | BoM `26.1.0` |

## Compatibility & Deprecation Policy
- **Breaking-change rule:** as a sample app there is no external consumer contract; internal facade
  changes (`WebexRepository`/`WebexViewModel`) must update every dependent capability module in the
  same change.
- **SDK version:** the demonstrated SDK version is pinned (`3.16.3`); bumping it may change the
  available surface — verify against the flavor before relying on new APIs.

## Maintenance
- When the internal facade or a required SDK surface changes, update this catalog, the owning module
  spec summary, and `.sdd/manifest.json` in the same change.
- Cross-reference: domain terms → `GLOSSARY.md`.
