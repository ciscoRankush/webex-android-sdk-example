<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: security@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# Security Baseline — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; module-specific security behavior lives in each owning module spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before changing anything that touches input, identity, data, or external calls.

## Trust Boundaries
| Boundary | Untrusted side | Trusted side | What is enforced at the crossing |
|---|---|---|---|
| Device ↔ Webex cloud | remote Webex services | app + Webex SDK | SDK authenticator establishes identity (OAuth/JWT/token); TLS handled by the SDK |
| Login UI ↔ authenticator | user input (email/token) | Webex SDK `Authenticator` | login-type selection; FedRAMP gating (`auth/LoginActivity.kt`) |
| App ↔ FCM | inbound push | app FCM service | notifications resolve to SDK `Call` objects (`firebase/`) |

## Authentication & Authorization Model
- **Authentication:** Webex SDK authenticators — `OAuthWebViewAuthenticator` (via
  `OAuthWebLoginActivity`), `JWTAuthenticator`, `TokenAuthenticator` — selected per `LoginType`
  (`auth/LoginActivity.kt`, `HomeActivity.kt`).
- **Authorization:** delegated to Webex; `SCOPE` (`gradle.properties`) defines granted OAuth scopes.
  FedRAMP restrictions gate flows via `AppConfiguration.containsFedRampRestrictions()` /
  `SettingsStore.isFedRAMPEmployee()` (`auth/LoginActivity.kt`).
- **Default posture:** no authenticated SDK operations until a login flow completes.

## Secret & Credential Handling
- Secrets source: `local.properties` (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`,
  `FEDRAMP_*`, `WEBHOOK_URL`) and `gradle.properties` (`SCOPE`); injected as `buildConfigField`
  (`app/build.gradle`). `google-services.json` provides Firebase config.
- Injection: read at build time from properties files that are not committed with real values.
- Rotation: `[NEEDS HUMAN INPUT]` — no in-repo rotation policy for the sample's credentials.
- **Hard rule:** never commit secrets, tokens, keys, or connection strings; never log them.

## Data Classification & Handling
| Data class | Examples | Storage rule | Logging rule | In transit |
|---|---|---|---|---|
| Credentials | client id/secret, access/JWT tokens | build config / SDK-held; not persisted by app | never log | TLS (via SDK) |
| User PII | email, person profile | held transiently in UI/SDK; email cached in `SharedPreferences` | do not log email/tokens | TLS (via SDK) |
| App prefs | login type, FedRAMP flag, virtual-bg flag | `SharedPreferences` (`SharedPrefUtils.kt`) | non-sensitive | n/a |

## Input Validation & Output Encoding Posture
- User inputs (email, tokens, webhook fields) are passed to SDK calls; validate presence before
  invoking SDK operations and surface `result.error` to the user rather than crashing.

## Session & Cookie Posture
- Session/token lifetime is owned by the Webex SDK authenticator. `ExtrasRepository` can read the
  current access token and refresh a JWT token for inspection (`extras/ExtrasRepository.kt`); treat
  those as diagnostics, not a place to persist tokens.

## Known Sensitive Areas & Accepted Risks
| Area | Risk | Mitigation / why accepted | Owner |
|---|---|---|---|
| `extras/` crash triggers | deliberately crashes the process / dereferences null via JNI | test-only diagnostics for Crashlytics validation; not reachable in normal flows | `[NEEDS HUMAN INPUT]` |
| `extras/` reflection into SDK internals | accesses non-public SDK `instance` field | documented as a test/debug utility that must cross module boundaries | `[NEEDS HUMAN INPUT]` |
| empty-string credential defaults | app builds without real creds; auth silently no-ops | acceptable for a sample; documented in README | `[NEEDS HUMAN INPUT]` |

## Reporting & Review
- Security-relevant changes (auth, secrets, external calls) require human review. Vulnerability
  reporting path: `[NEEDS HUMAN INPUT]` — not defined in-repo.
- Cross-reference: module-specific security behavior lives in the owning module spec (`auth/`, `extras/`).
