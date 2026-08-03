<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: security@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# Security Baseline — kitchenSink (Cisco Webex Android SDK sample)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; module-specific security behavior lives in each owning module spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Draft — assess-only; documents what the code enforces today. Read before changing anything that touches input, identity, credentials, or external calls.

## Trust Boundaries
| Boundary | Untrusted side | Trusted side | What is enforced at the crossing |
|---|---|---|---|
| Login | User / OAuth WebView | Webex SDK authenticator | Authenticator validates credentials; app holds no password (`auth/`) |
| Webex cloud | App | SDK `Webex` instance | All cloud calls go through an authenticated `Webex`; SDK owns tokens (`WebexRepository.kt`) |
| Inbound push | FCM / CUCM PushREST | `KitchenSinkFCMService` | Payload parsed via SDK (`processPushNotification`, `decryptCUCMPushMessage`); only CUCM/WxC incoming-call pushes acted on (`firebase/KitchenSinkFCMService.kt`) |

## Authentication & Authorization Model
- **Authentication:** One of three Webex authenticators — `OAuthWebViewAuthenticator` (WebView), `JWTAuthenticator`, `TokenAuthenticator` — plus UC/CUCM login. Selected in `auth/LoginActivity.kt`; authorization performed in `auth/LoginRepository.kt` (`authenticator.authorize(...)`).
- **Authorization:** Delegated to the Webex service/SDK; the app performs no local RBAC. OAuth scopes come from `SCOPE` in `gradle.properties`.
- **Default posture:** Unauthenticated until a login flow succeeds; `webex.initialize` restores a cached session (`auth/LoginRepository.initialize`).

## Secret & Credential Handling
- Secrets source: `local.properties` (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`, FedRAMP variants) and `gradle.properties` (`SCOPE`), injected as `BuildConfig` fields at build time (`app/build.gradle`). Defaults are empty strings when unset.
- Injection: read into `BuildConfig` by Gradle; the SDK receives them at runtime.
- Rotation: `[NEEDS HUMAN INPUT]` — no rotation policy in-repo (sample app).
- **Hard rule:** never commit secrets/tokens/keys; never log them. `local.properties` must stay untracked.

## Data Classification & Handling
| Data class | Examples | Storage rule | Logging rule | In transit |
|---|---|---|---|---|
| Credentials | client id/secret, tokens | Not stored in source; tokens held by SDK | Never log | TLS via SDK |
| User content | messages, space titles, people | Owned by Webex cloud; only transient in-memory in UI | Avoid logging content; some debug logs print titles (`firebase/KitchenSinkFCMService.kt`) — review before release | TLS via SDK |
| App prefs | login type, email, FedRAMP flag | Android `SharedPreferences` (`utils/SharedPrefUtils`) | Do not log email | device-local |

## Input Validation & Output Encoding Posture
- Untrusted push/JSON payloads are parsed via the SDK and Gson (`firebase/KitchenSinkFCMService.kt`); message text is rendered with `Html.fromHtml(...)` in notifications — treat as untrusted HTML. Validate/limit any user-entered ids (space/team ids) before SDK calls.

## Session & Cookie Posture
- Sessions/tokens are managed inside the Webex SDK, not by app code. OAuth uses a WebView (`auth/OAuthWebLoginActivity`); the app does not persist raw tokens.

## Known Sensitive Areas & Accepted Risks
| Area | Risk | Mitigation / why accepted | Owner |
|---|---|---|---|
| Debug logging of titles/payloads | Potential info leak in logcat | Sample/demo scope; strip before shipping a real app | `[NEEDS HUMAN INPUT]` |
| FedRAMP mode | Restricted login paths must be honored | UI gates login when FedRAMP restrictions apply (`auth/LoginActivity.kt`) | `[NEEDS HUMAN INPUT]` |

## Reporting & Review
- Security-relevant changes (auth flow, credential handling, push parsing) should get an explicit review. `[NEEDS HUMAN INPUT]` — no vulnerability-reporting path recorded in-repo.
- Cross-reference: module-specific security behavior lives in the owning module spec (`auth/ai-docs/auth-spec.md`).
