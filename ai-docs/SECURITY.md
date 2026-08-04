<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: security@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->
# Security Baseline — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; module-specific security behavior lives in each owning module spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before changing anything that touches input, identity, credentials, or external calls.

## Trust Boundaries
| Boundary | Untrusted side | Trusted side | What is enforced at the crossing |
|---|---|---|---|
| Device app ↔ Webex cloud | remote Webex services | the app + SDK | SDK `Authenticator` establishes identity; HTTPS handled by SDK |
| User ↔ sign-in screen | end user input | `auth/` | Token/JWT/email validated by the SDK authenticator (`auth/LoginActivity.kt`) |
| App ↔ Firebase | FCM/analytics backend | the app | Firebase SDK auth via `google-services.json` |

## Authentication & Authorization Model
- **Authentication:** one of OAuth web view, JWT, or access token, chosen at login and driven through
  `Webex.authenticator` (`auth/LoginActivity.kt`, `auth/LoginViewModel.kt`). CUCM adds SSO/non-SSO UC
  login (`cucm/UCLoginActivity.kt`).
- **Authorization:** delegated entirely to the Webex backend and the granted `SCOPE`
  (`gradle.properties`); the app enforces no local RBAC.
- **Default posture:** unauthenticated until a login flow succeeds; `HomeActivity` is reached only after auth.

## Secret & Credential Handling
- Secrets source: `local.properties` (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`,
  `FEDRAMP_*`) and `gradle.properties` (`SCOPE`), surfaced as `BuildConfig` fields (`app/build.gradle`).
- Injection: read at build time; never checked into source.
- Rotation: managed by the developer's Webex app registration — `[NEEDS HUMAN INPUT]` for a formal policy.
- **Hard rule:** never commit secrets, tokens, keys, `local.properties`, or `google-services.json`; never log them.

## Data Classification & Handling
| Data class | Examples | Storage rule | Logging rule | In transit |
|---|---|---|---|---|
| Auth credentials | OAuth client id/secret, JWT, access token | never persisted in app code; build-time only | never log | TLS via SDK |
| User content | messages, spaces, people, call metadata | not persisted by the app (lives in Webex cloud) | never log message bodies | TLS via SDK |
| Local prefs | login type, email hint | Android SharedPreferences (`utils/SharedPrefUtils.kt`) | avoid logging PII | device-local |

## Input Validation & Output Encoding Posture
- Untrusted input (tokens, webhook fields) is validated by the SDK; the app should still reject empty
  required fields at the UI before calling the SDK.

## Transport & Headers
- All Webex/Firebase traffic is HTTPS handled by the respective SDKs; the app makes no raw cleartext calls.

## Known Sensitive Areas & Accepted Risks
| Area | Risk | Mitigation / why accepted | Owner |
|---|---|---|---|
| Sample credentials in `local.properties` | leaked developer credentials | file is git-ignored; sample-app scope | developer |
| Global `CallObjectStorage` holds live `Call`s | stale/leaked call objects | `synchronized` access; remove on call end | `calling/` |

## Reporting & Review
- Security-relevant changes (auth, credentials, services) require human review before merge. Report
  suspected vulnerabilities through the repository owner's normal security channel.
- Cross-reference: module-specific security behavior lives in `auth/` and `calling/` module specs.
