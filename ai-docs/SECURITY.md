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

> Read before changing anything that touches input, identity, data, or external calls. Don't weaken a documented control without an explicit, approved decision (record it as an ADR).

## Trust Boundaries
| Boundary | Untrusted side | Trusted side | What is enforced at the crossing |
|---|---|---|---|
| Webex cloud edge | Webex/Cisco services | this app (via SDK) | SDK authenticator establishes identity (JWT/OAuth/token); HTTPS transport by SDK | 
| FCM push edge | Firebase / push server | `KitchenSinkFCMService` | payload parsed via `webex.parseVoipPayload` / `decryptCUCMPushMessage`; only authorized sessions process push (`firebase/KitchenSinkFCMService.kt`) |
| Build-config injection | developer machine / CI | app `BuildConfig` | credentials read from `local.properties`/`gradle.properties`, defaulting to empty (`app/build.gradle`) |

## Authentication & Authorization Model
- **Authentication:** Delegated to Webex SDK authenticators — `JWTAuthenticator`, `OAuthWebViewAuthenticator`, and `TokenAuthenticator` — selected by login type (`auth/LoginRepository.kt`, `auth/LoginModule.kt`, `JWTWebexModule.kt`).
- **Authorization:** Not enforced by the app; the Webex service authorizes actions per the authenticated identity and granted `SCOPE` (`gradle.properties`).
- **Default posture:** Unauthenticated until a login flow succeeds; feature Koin modules load only after login type is known (`KitchenSinkApp.kt`).

## Secret & Credential Handling
- Secrets source: `local.properties` (Client ID/Secret, redirect URI, webhook URL, FedRAMP variants) and `SCOPE` in `gradle.properties`; injected into `BuildConfig` at build time (`app/build.gradle`).
- Injection: read at Gradle configuration and exposed via `BuildConfig.CLIENT_ID` etc.; empty-string defaults when absent.
- Rotation: `[NEEDS HUMAN INPUT]` — no rotation policy is defined in the repo.
- **Hard rule:** never commit secrets, tokens, keys, or connection strings; never log them. `local.properties` is a developer-local file and must not be committed.

## Data Classification & Handling
| Data class | Examples | Storage rule | Logging rule | In transit |
|---|---|---|---|---|
| Credentials/secrets | CLIENT_SECRET, tokens | not stored in app-owned datastore; held by SDK authenticator | never log | HTTPS (SDK) |
| Auth tokens | access/refresh token | SDK-managed | avoid logging; `extras/` can read them for display | HTTPS (SDK) |
| User content (messages, spaces, people) | message text, display names | not persisted by app (fetched on demand) | avoid logging PII | HTTPS (SDK) |
| Preferences | login type, email | Android SharedPreferences (`utils/SharedPrefUtils.kt`) | non-secret | n/a |

## Input Validation & Output Encoding Posture
- Untrusted push payloads are parsed through SDK APIs (`parseVoipPayload`, `decryptCUCMPushMessage`, `buildNotificationPayload`) rather than ad-hoc parsing (`firebase/KitchenSinkFCMService.kt`). As a demo app there is no repo-wide input-validation framework; treat all remote/push data as untrusted.

## Known Sensitive Areas & Accepted Risks
| Area | Risk | Mitigation / why accepted | Owner |
|---|---|---|---|
| `extras/` crash triggers | Deliberately crashes the app/native layer (SIGABRT, stack overflow, reflection into SDK internals) | Intentional diagnostic tooling for a sample app; not a shipping production path (`extras/ExtrasRepository.kt`) | `[NEEDS HUMAN INPUT]` |
| Reflection into `Webex` internals | Accesses non-public SDK fields/methods | Test/debug utility documented in code as intentional (`extras/ExtrasRepository.kt`) | `[NEEDS HUMAN INPUT]` |
| Empty credential defaults | App builds with empty CLIENT_ID/SECRET | Keeps secrets out of source; login simply fails until configured | `[NEEDS HUMAN INPUT]` |

## Reporting & Review
- Security-relevant changes require review; the exact review path and vulnerability-reporting channel are `[NEEDS HUMAN INPUT]` (not defined in the repo).
- Cross-reference: module-specific security behavior lives in the owning module spec (`auth/`, `extras/`, `firebase/`).
