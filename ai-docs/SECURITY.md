<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: security@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Security Baseline — kitchenSink (Cisco Webex Android SDK Example)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; module-specific security behavior lives in the owning module spec.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before changing anything that touches input, identity, data, or external calls. Don't weaken a
> documented control without an explicit, approved decision (record it as an ADR).

## Trust Boundaries
| Boundary | Untrusted side | Trusted side | What is enforced at the crossing |
|---|---|---|---|
| Device app ↔ Webex cloud/identity provider | Network / IdP | App + Webex SDK | SDK authenticator (OAuth/JWT/AccessToken) establishes identity; TLS/token handling owned by the SDK (`auth/`, `WebexRepository.kt`) |
| Exported IPC surfaces | Other apps / system intents | This app | `CallRejectService`, `CallActivity` are `exported`; handle incoming intents defensively (`AndroidManifest.xml`) |
| Firebase push | FCM | `KitchenSinkFCMService` | Validate/route push payloads before acting (`AndroidManifest.xml`, `firebase/`) |

## Authentication & Authorization Model
- **Authentication:** One of three SDK authenticators selected by `LoginActivity.LoginType` — OAuth (`auth/OAuthWebLoginActivity`), JWT (`auth/JWTLoginActivity`), AccessToken (`auth/AccessTokenLoginActivity`); plus CUCM login (`cucm/UCLoginActivity`). Identity is established by the Webex SDK (`auth/LoginActivity.kt`).
- **Authorization:** Delegated to the Webex service; the demo app performs no local RBAC. OAuth scopes are supplied via `SCOPE` (`gradle.properties`).
- **Default posture:** No session until a login type is chosen and modules load (`KitchenSinkApp.loadKoinModules`).

## Secret & Credential Handling
- Secrets source: build-time from `local.properties` (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`, FedRAMP variants) and `SCOPE` from `gradle.properties`; injected into `BuildConfig` (`app/build.gradle`).
- Injection: read at build; committed defaults are empty strings.
- Rotation: `[NEEDS HUMAN INPUT]` — not defined in repo.
- **Hard rule:** never commit secrets, tokens, keys, or connection strings; never log them.

## Data Classification & Handling
| Data class | Examples | Storage rule | Logging rule | In transit |
|---|---|---|---|---|
| Auth credentials | CLIENT_ID/SECRET, access token | Build-time only; not committed | Never log | TLS (SDK-owned) |
| User preference | login type, email, FedRAMP toggle | `SharedPreferences` via `utils/SharedPrefUtils` | Do not log email | device-local |
| Media/messaging content | call media, messages, files | Handled by SDK; app may cache files via `FileProvider` | Never log content | TLS (SDK-owned) |

## Input Validation & Output Encoding Posture
- Validate intents/push payloads at exported surfaces before acting; treat all external input (deep links, FCM data, shared files) as untrusted (`AndroidManifest.xml` exported components).

## Transport & Headers
<!-- repo exposes a network surface via the SDK -->
- All Webex network transport is owned by the Webex SDK (TLS). The app itself opens no custom HTTP server; `okhttp` is available for auxiliary calls (`app/build.gradle`).

## Session & Cookie Posture
<!-- repo handles sessions via login state -->
- Session lifetime is tied to SDK auth state; the app persists only the chosen `LoginType`/email in preferences and unloads Koin modules on logout (`KitchenSinkApp.unloadKoinModules`). Token storage is SDK-managed.

## Known Sensitive Areas & Accepted Risks
| Area | Risk | Mitigation / why accepted | Owner |
|---|---|---|---|
| Exported `CallRejectService` / `CallActivity` | IPC exposure | Intended for call integration; handle intents defensively | `[NEEDS HUMAN INPUT]` |
| Empty committed credentials | App non-functional without local config | Intentional — demo requires developer-supplied credentials | `[NEEDS HUMAN INPUT]` |

## Reporting & Review
- Security-relevant changes (auth, exported components, permissions) require human review — `[NEEDS HUMAN INPUT]` for the exact path. Suspected vulnerabilities: `[NEEDS HUMAN INPUT]`.
- Cross-reference: module-specific security behavior lives in `app/ai-docs/app-spec.md`.
