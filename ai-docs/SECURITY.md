<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: security@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# Security Baseline — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; module-specific security behavior lives in `app/ai-docs/app-spec.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before changing anything that touches input, identity, credentials, or external calls. Don't weaken
> a documented control without an explicit, approved decision.

## Trust Boundaries
| Boundary | Untrusted side | Trusted side | What is enforced at the crossing |
|---|---|---|---|
| Login screen | End user + external identity provider | App / Webex SDK | User picks OAuth/JWT/Access-Token; SDK authenticator validates the token (`auth/LoginActivity.kt`) |
| Webex SDK ↔ Webex cloud | Network / remote service | App | TLS handled by the SDK; app never speaks the wire protocol directly |
| FCM push | Firebase / remote sender | App | Firebase-signed messaging; handled in `firebase.KitchenSinkFCMService` |
| Build-time config | `local.properties` (developer machine) | Built app | Credentials injected as `BuildConfig` fields, not committed (`app/build.gradle`) |

## Authentication & Authorization Model
- **Authentication:** Three interactive login types — OAuth (web via `OAuthWebViewAuthenticator`), JWT, and
  Access Token (`TokenAuthenticator`) — selected in `auth/LoginActivity.kt`; the chosen type is persisted
  with `SharedPrefUtils` and drives which Koin modules load. CUCM/UC login (SSO and non-SSO) is handled via
  `cucm/UCLoginActivity` and `WebexRepository`'s `WebexUCLoginDelegate` callbacks. FedRAMP mode uses
  separate client credentials and `AppConfiguration.containsFedRampRestrictions()`.
- **Authorization:** Delegated to the Webex service; the app requests scopes via `SCOPE` in
  `gradle.properties`. Re-authentication is triggered by `onReLoginRequired` / `onLoginFailed`
  (`WebexRepository.kt`).
- **Default posture:** No app-side access control; the SDK/service is the authority. `[NEEDS HUMAN INPUT]`
  to confirm whether any additional client-side gating is expected.

## Secret & Credential Handling
- Secrets source: `local.properties` (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`,
  `FEDRAMP_*`) read at build time into `BuildConfig`; `SCOPE` from `gradle.properties`
  (`app/build.gradle`). Defaults are empty strings.
- Injection: values compiled into `BuildConfig` fields; `google-services.json` supplies Firebase config.
- Rotation: `[NEEDS HUMAN INPUT]` — no rotation policy is defined in the repo.
- **Hard rule:** never commit secrets, tokens, keys, or connection strings; never log them.

## Data Classification & Handling
| Data class | Examples | Storage rule | Logging rule | In transit |
|---|---|---|---|---|
| Auth tokens | OAuth/JWT/access tokens | Held by SDK authenticator; not persisted by app in plain form | Never log | TLS via SDK |
| User/space content | messages, people, spaces | Fetched on demand from Webex; not stored in an app database | Avoid logging message bodies | TLS via SDK |
| Local preferences | login type, virtual-bg flag | Android `SharedPreferences` (`utils/SharedPrefUtils`) | N/A | device-local |

## Input Validation & Output Encoding Posture
- Untrusted content (messages, people data) originates from the Webex service and is rendered in Android
  views; the app relies on the SDK for transport integrity. Validate any user-entered IDs before passing to
  SDK calls.

<!-- Include if: the repo handles sessions or cookies -->
## Session & Cookie Posture
- OAuth uses a web-view authenticator (`OAuthWebViewAuthenticator`); session/token lifecycle is owned by
  the SDK. The app persists only the login *type* (not the token) via `SharedPrefUtils`. Re-login is
  prompted on `onReLoginRequired`. `[NEEDS HUMAN INPUT]` to confirm web-view cookie hardening expectations.

<!-- Include if: the repo has known security-sensitive areas or accepted risks -->
## Known Sensitive Areas & Accepted Risks
| Area | Risk | Mitigation / why accepted | Owner |
|---|---|---|---|
| Empty default credentials | App ships with empty `CLIENT_ID`/secret | Sample app; developer must supply via `local.properties` | `[NEEDS HUMAN INPUT]` |
| Diagnostic log upload/share | Logs may contain sensitive session data | User-initiated; sent to Webex backend or shared explicitly (`HomeActivity`) | `[NEEDS HUMAN INPUT]` |
| Hardcoded test UUIDs in `HomeActivity.testBase64*` | Demo-only sample identifiers | Non-production demonstration code | `[NEEDS HUMAN INPUT]` |

## Reporting & Review
- Security-relevant changes require human review; this baseline was drafted in an automated assess-only run
  and is **not human-verified** — items marked `[NEEDS HUMAN INPUT]` need owner confirmation.
- Cross-reference: auth flow architecture → `ARCHITECTURE.md` § Security Architecture; module detail →
  `app/ai-docs/app-spec.md`.
