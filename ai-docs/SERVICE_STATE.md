<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: service-state@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Service State (living) — kitchenSink (Cisco Webex Android SDK Example)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Read this FIRST before adding a surface; stable contracts in `CONTRACTS.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Source of truth for "does X already exist?" Keep current in the same change that adds/removes a surface.
> This is a client Android app, not a server; the as-built surfaces are Android components and external deps.

## Current Events
<!-- app consumes push + SDK observer events -->
| Event / topic | Direction | Producer/consumer | Payload ref |
|---|---|---|---|
| `com.google.firebase.MESSAGING_EVENT` | consume | `firebase.KitchenSinkFCMService` | `AndroidManifest.xml` |
| SDK observer callbacks (Call/Message/Space/Membership/CalendarMeeting) | consume | `WebexRepository` → `WebexViewModel` | `WebexRepository.kt` |

## Data Stores
| Store | Purpose | Owned by this service? |
|---|---|---|
| `SharedPreferences` | login type, email, FedRAMP toggle | yes (app-local, via `utils/SharedPrefUtils`) |
| In-memory `LiveData`/singletons | transient UI/session state | yes (`WebexViewModel`, `KitchenSinkApp`) |

No app-owned database or migrations exist; hence `DATA_MODEL.md` is not applicable for this repo
(manifest `section_profiles.repo.owns_datastore = false`).

## External Dependencies
| Dependency | Used for | Timeout / retry | Circuit breaker / fallback |
|---|---|---|---|
| Webex SDK / cloud | auth, calling, messaging, search, people | SDK-managed | SDK surfaces failure reasons; UI shows errors |
| Firebase Messaging | push notifications | Firebase-managed | App runs without push |
| Firebase Crashlytics/Analytics | crash/usage telemetry | async | non-blocking |
| Cisco devhub Maven registry | resolve `webexsdk*` at build | build-time | build fails if unreachable |

## Feature Flags (current)
| Flag | Gates | Current default | Owner | Safe to remove when |
|---|---|---|---|---|
| product flavor (`full`/`meeting`/`wxc`/`message`) | which Webex SDK variant is linked | `full` (build target dependent) | build config | never (core build axis) — `app/build.gradle` |
| `enableCodeCoverage` | coverage instrumentation | OFF | `gradle.properties` | when a coverage gate is adopted |
| FedRAMP toggle | FedRAMP auth configuration | user/pref driven | `auth/LoginActivity.kt` | `[NEEDS HUMAN INPUT]` |

## Maintenance
- Update the relevant row in the same change that adds/changes/removes a surface, dependency, or flag.
- Cross-reference: stable contracts → `CONTRACTS.md`; security posture → `SECURITY.md`.
