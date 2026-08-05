<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: service-state@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# Service State (living) — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Read this FIRST before adding a surface; stable contracts in `CONTRACTS.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Source of truth for "does X already exist?" Keep current in the same change that adds/removes a surface.

This is an Android app, not a network service: it exposes no HTTP endpoints and publishes no events of
its own. The endpoint/event/rate-limit/SLO sections are omitted per their include-if conditions. What
follows is the as-built registry of the app's in-process surfaces and external dependencies.

## Data Stores
| Store | Purpose | Owned by this service? |
|---|---|---|
| `SharedPreferences` (`KitchenSinkSharedPref`) | login type, email, FedRAMP flag, virtual-bg/background flags | yes (device-local, `utils/SharedPrefUtils.kt`) |
| `CallObjectStorage` (in-memory) | active `Call` objects keyed by call id | yes (in-memory, `utils/CallObjectStorage.kt`) |

## External Dependencies
| Dependency | Used for | Timeout / retry | Circuit breaker / fallback |
|---|---|---|---|
| Webex Android SDK / Webex cloud | auth, calling, messaging, people, webhooks | owned by the SDK | errors surfaced via `CompletionHandler.error` |
| Firebase Cloud Messaging | incoming-call push notifications | owned by FCM | app functions without push if unconfigured |
| Firebase Crashlytics | crash reporting | async upload | best-effort |

## Feature Flags (current)
| Flag | Gates | Current default | Owner | Safe to remove when |
|---|---|---|---|---|
| `SCOPE` (gradle.properties) | OAuth scopes requested | identity + spark scopes | build config | n/a (config, not a toggle) |
| `enableCodeCoverage` | Gradle coverage instrumentation | OFF | build config | n/a |
| FedRAMP toggle | restricted auth behavior | derived from `SettingsStore`/pref | `auth/` | when FedRAMP support is removed |
| SDK flavor (`full`/`meeting`/`wxc`/`message`) | which Webex SDK variant is linked | `full` (typical) | `app/build.gradle` | n/a (build variant) |

## Maintenance
- Update the relevant row in the same change that adds/changes/removes a store, dependency, or flag.
- Cross-reference: stable contracts → `CONTRACTS.md`; security posture → `SECURITY.md`.
