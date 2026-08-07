<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: security@0.2.2
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# Security Baseline — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`specs/index.md`](specs/index.md) · system [`architecture.md`](architecture.md). Then this doc; module-specific security behavior lives in the App module spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before changing anything that touches input, identity, credentials, or external calls.
> This draft documents what the code does today; unverified items are marked `[NEEDS HUMAN INPUT]`.

## Trust Boundaries

| Boundary | Untrusted side | Trusted side | What is enforced at the crossing |
|---|---|---|---|
| Sign-in | End user | Webex SDK auth | Login delegated to SDK via OAuth/JWT/Access Token (`auth/LoginActivity.kt`) |
| FedRAMP gate | User environment | App config | `AppConfiguration.containsFedRampRestrictions()` locks the FedRAMP toggle (`auth/LoginActivity.kt`) |
| Push messages | Firebase/network | `KitchenSinkFCMService` | Handled as `MESSAGING_EVENT`; payload handling `[NEEDS HUMAN INPUT]` |

## Authentication & Authorization Model

- **Authentication:** OAuth, JWT, or Access Token, selected in `LoginActivity` and executed by the Webex SDK (`app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/LoginActivity.kt`).
- **Authorization:** delegated to the Webex service via granted `SCOPE` (`gradle.properties`); the app enforces no local RBAC.
- **Default posture:** the app requires a completed SDK login before feature screens are usable.

## Secret & Credential Handling

- Secrets source: `local.properties` supplies `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`, and FedRAMP equivalents at build time (`app/build.gradle`); defaults are empty strings.
- Injection: values become `BuildConfig` fields at compile time (`buildConfigField` in `app/build.gradle`).
- Rotation: `[NEEDS HUMAN INPUT]` — no rotation policy defined for demo credentials.
- **Hard rule:** never commit secrets, tokens, keys, or connection strings; never log them.

## Data Classification & Handling

| Data class | Examples | Storage rule | Logging rule | In transit |
|---|---|---|---|---|
| Credentials | OAuth client id/secret, webhook URL | Build-time `BuildConfig` from git-ignored `local.properties` | Never log | Used by SDK over TLS |
| User identity | Email entered at OAuth login | `SharedPreferences` via `SharedPrefUtils` | Avoid logging PII | N/A |
| Session tokens | SDK-held access/JWT tokens | Owned by the Webex SDK | Never log | TLS (SDK) |

## Input Validation & Output Encoding Posture

- User input is limited (login type selection, email entry). Validate email input before use; do not log it. The app relies on the SDK for network-facing validation.

## Known Sensitive Areas & Accepted Risks

| Area | Risk | Mitigation / why accepted | Owner |
|---|---|---|---|
| Demo credentials in `local.properties` | Accidental commit of secrets | Kept out of VCS; empty defaults in `app/build.gradle` | `[NEEDS HUMAN INPUT]` |
| FedRAMP handling | Misconfiguration exposes wrong environment | Toggle gated by `AppConfiguration` | `[NEEDS HUMAN INPUT]` |

## Reporting & Review

- Security-relevant changes require `[NEEDS HUMAN INPUT]` (review path not defined in-repo). Suspected vulnerabilities: `[NEEDS HUMAN INPUT]`.
- Cross-reference: module-specific security behavior lives in the [App module spec](../app/docs/index.md).
