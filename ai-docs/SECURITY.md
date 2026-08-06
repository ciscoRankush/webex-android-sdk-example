<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: security@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Security Baseline — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; module-specific security behavior lives in the owning module spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before changing anything that touches input, identity, data, or external calls. This is an
> assess-only draft describing what the repo enforces today; gaps are marked `[NEEDS HUMAN INPUT]`.

## Trust Boundaries
| Boundary | Untrusted side | Trusted side | What is enforced at the crossing |
|---|---|---|---|
| Device ↔ Webex cloud | Webex services / network | App | Handled by the Webex SDK (auth token, TLS) |
| FCM push ↔ app | Firebase Cloud Messaging | App | `KitchenSinkFCMService` (`exported=false`); processes call notifications |
| User ↔ app config | User-entered credentials/email | App | OAuth/JWT/AccessToken via SDK `Authenticator` (`auth/LoginActivity.kt`) |

## Authentication & Authorization Model
- **Authentication:** Webex SDK `Authenticator` in three modes — OAuth web, JWT, Access Token — selected at launch (`auth/LoginActivity.kt`, `KitchenSinkApp.loadKoinModules`). Token lifecycle is owned by the SDK; `onReLoginRequired`/`onLoginFailed` are surfaced via `LiveData` (`WebexRepository.kt`).
- **Authorization:** OAuth scopes come from `SCOPE` in `gradle.properties`; the app itself performs no server-side authorization.
- **Default posture:** Unauthenticated until a login flow completes.

## Secret & Credential Handling
- Secrets source: `local.properties` (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `FEDRAMP_*`, `WEBHOOK_URL`) injected into `BuildConfig` at build time (`app/build.gradle`); never in source.
- Injection: read by Gradle from `local.properties` if readable; otherwise empty-string fallback.
- Rotation: `[NEEDS HUMAN INPUT]`.
- **Hard rule:** never commit secrets, tokens, keys, or connection strings; never log them.

## Data Classification & Handling
| Data class | Examples | Storage rule | Logging rule | In transit |
|---|---|---|---|---|
| Credentials | OAuth client id/secret, access token, JWT | `local.properties`/SDK-managed; not persisted by app | never log | TLS (SDK) |
| PII | user email, space/message content | not persisted durably by app (fetched from Webex) | never log content | TLS (SDK) |
| Config | `SCOPE`, webhook URL, FedRAMP flags | `gradle.properties` / SharedPreferences | avoid logging | n/a |

## Input Validation & Output Encoding Posture
- Validate user-entered values (email, tokens) before use; rely on the SDK for protocol-level validation of Webex traffic. Do not build queries/commands from unvalidated input.

<!-- repo handles sessions/cookies via OAuth web login -->
## Session & Cookie Posture
- OAuth web login uses a WebView-based flow (`auth/OAuthWebLoginActivity`); session/token storage is SDK-managed. App-level login-type/email preferences are stored via `utils/SharedPrefUtils`. Detailed cookie flags: `[NEEDS HUMAN INPUT]`.

## Known Sensitive Areas & Accepted Risks
| Area | Risk | Mitigation / why accepted | Owner |
|---|---|---|---|
| Empty-string secret fallback | Misconfigured build authenticates with `""` | Documented; fails at runtime; demo app | `[NEEDS HUMAN INPUT]` |
| FedRAMP mode | Restricted-config handling | Gated by `AppConfiguration.containsFedRampRestrictions()` | `[NEEDS HUMAN INPUT]` |

## Reporting & Review
- Security-relevant changes require `[NEEDS HUMAN INPUT]` review path. Suspected vulnerabilities: report to the repo owners / Cisco Webex SDK team.
- Cross-reference: module-specific security behavior lives in `app/ai-docs/app-spec.md`.
