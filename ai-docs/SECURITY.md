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
- Secrets source: `local.properties` (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `FEDRAMP_*`, `WEBHOOK_URL`) injected into `BuildConfig` at build time (`app/build.gradle`); these OAuth/webhook values are never in source.
- Injection: read by Gradle from `local.properties` if readable; otherwise empty-string fallback.
- Rotation: no automated secret-rotation mechanism exists in this repository — secrets live in a developer's local `local.properties`/`gradle.properties` (untracked) and in the Firebase console (`google-services.json`); rotation is a manual operator action against those sources and the Webex/Firebase consoles, not code-driven here.
- **Hard rule (goal — currently violated, see below):** never commit secrets, tokens, keys, or connection strings; never log them.
- ⚠️ **Current gap — hardcoded key in source:** `Constants.Keys.PushRestEncryptionKey` in `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/utils/Constants.kt` is a hardcoded 256-bit AES key (per its own comment) committed to the repository. The "never store secrets in source" control is NOT enforced here today. Remediation: externalize the key (`local.properties`/secret store) and remove it from source.
- ⚠️ **Current gap — token logged:** `KitchenSinkFCMService.onNewToken` emits the full refreshed FCM registration token through `Log.d` (`app/src/main/java/com/ciscowebex/androidsdk/kitchensink/firebase/KitchenSinkFCMService.kt`). The "never log tokens" control is NOT enforced here today. Remediation: remove or redact the token log line.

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
- OAuth web login uses a WebView-based flow (`auth/OAuthWebLoginActivity`); session/token storage is SDK-managed. App-level login-type/email preferences are stored via `utils/SharedPrefUtils`. Cookie flags: N/A — this app sets no HTTP cookies of its own; the OAuth WebView cookies and session/token cookie attributes are owned and managed by the Webex SDK / Cisco identity provider, and no cookie flags are configured in this repository's source.

## Known Sensitive Areas & Accepted Risks
| Area | Risk | Mitigation / why accepted | Owner |
|---|---|---|---|
| Empty-string secret fallback | Misconfigured build authenticates with `""` | Documented; fails at runtime; demo app | N/A — no `CODEOWNERS`/owners file is present in the repository, so no code-declared owner exists; ownership is the sample-app maintainers (Cisco Webex Android SDK team) |
| FedRAMP mode | Restricted-config handling | Gated by `AppConfiguration.containsFedRampRestrictions()` | N/A — no `CODEOWNERS`/owners file is present; ownership is the sample-app maintainers (Cisco Webex Android SDK team) |
| Hardcoded AES key in source | `Constants.Keys.PushRestEncryptionKey` (256-bit AES key) committed to `utils/Constants.kt` | **Open violation, not accepted** — must be externalized to `local.properties`/secret store and removed from source | N/A — no `CODEOWNERS`/owners file is present; ownership is the sample-app maintainers (Cisco Webex Android SDK team) |
| FCM registration token logged | `KitchenSinkFCMService.onNewToken` logs the full token via `Log.d` (`firebase/KitchenSinkFCMService.kt`) | **Open violation, not accepted** — remove or redact the log line | N/A — no `CODEOWNERS`/owners file is present; ownership is the sample-app maintainers (Cisco Webex Android SDK team) |

## Reporting & Review
- Review path: N/A — this repository defines no `SECURITY.md` policy file, `CODEOWNERS`, PR-template, or branch-protection/review configuration in source, so no code-declared security-review gate exists. Security-relevant changes are reviewed through the sample-app maintainers' normal pull-request process on the hosting Git platform.
- Vulnerability reporting: this is a demo/sample consumer of the Webex Android SDK; suspected vulnerabilities in the SDK itself go to the upstream Cisco Webex Android SDK project (`https://github.com/webex/webex-android-sdk`, referenced in `README.md`). Issues specific to this sample are reported to its maintainers via the hosting Git platform's issue tracker.
- Cross-reference: module-specific security behavior lives in `app/ai-docs/app-spec.md`.
