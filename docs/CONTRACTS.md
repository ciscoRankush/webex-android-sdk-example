<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: contracts@0.2.2
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# Contracts Catalog — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`specs/index.md`](specs/index.md) · system [`architecture.md`](architecture.md). Then this root contract index; detailed contracts live with the owning module. Machine source `.sdd/manifest.json`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> This repository is a sample Android application. It does not expose a network API, an
> exported library package, or a CLI, so those catalog sections are omitted. Its public
> surface is user-facing screens and Android services (see the App module spec), and it
> consumes the Webex Android SDK and Firebase.

## Requires — what this repo depends on

| Dependency (service / package / datastore) | What is consumed | Schema / detail link | Availability assumption | Fallback on failure | Version floor |
|---|---|---|---|---|---|
| Cisco Webex Android SDK | All Webex behavior (auth, phone, messaging, spaces) | `app/build.gradle` | Resolved at build from `devhub.cisco.com` or local AAR | Build fails without the artifact | `com.ciscowebex:webexsdk` 3.16.3 |
| Firebase (FCM/Analytics/Crashlytics) | Push notifications, analytics, crash reporting | `Dependencies.firebaseBom` | Requires valid `google-services.json` | App runs with degraded push/telemetry | firebase-bom 26.1.0 |
| OAuth / identity provider (via SDK) | Sign-in tokens | `auth/LoginActivity.kt` | Reachable at runtime for login | Login `LiveData` posts `LOGIN_FAILED` | N/A |

## Compatibility & Deprecation Policy

- **Breaking-change rule:** this is a demo app with no downstream consumers of an API; the primary compatibility boundary is the Webex SDK version. Change the SDK version deliberately and rebuild all four flavors.
- **Deprecation:** `[NEEDS HUMAN INPUT]` — no formal deprecation policy for demo screens.

## Detailed Interface Docs

- App-owned surfaces (Activities, services, `FileProvider`) are cataloged in the [App module spec](../app/docs/index.md) and `app/src/main/AndroidManifest.xml`.
- Webex SDK contracts are owned by the external SDK; link to its documentation rather than restating it here.

## Maintenance

- When a user-facing surface or service is added/changed/removed, update this catalog, the App module spec summary, the Android manifest, and `.sdd/manifest.json` in the same change.
- Cross-reference: domain terms → [`GLOSSARY.md`](GLOSSARY.md).
