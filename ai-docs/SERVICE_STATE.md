<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: service-state@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Service State (living) — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Read this FIRST before adding a surface; stable contracts in `CONTRACTS.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Source of truth for "does X already exist?" Keep current in the same change that adds/removes a surface.
> This app exposes no server endpoints; the as-built snapshot below covers its Android components,
> consumed events, and external dependencies.

## Current Events
<!-- the app consumes SDK events via observers and FCM push -->
| Event / topic | Direction | Producer/consumer | Payload ref |
|---|---|---|---|
| Space events (Created/Updated/CallStarted/CallEnded) | consume | Webex SDK → `WebexRepository.setSpaceObserver` | `WebexRepository.SpaceEvent` |
| Membership events (Created/Updated/Deleted/MessageSeen) | consume | Webex SDK → `setMembershipObserver` | `WebexRepository.MembershipEvent` |
| Message events (Received/Edited/Deleted/Updated/ThumbnailUpdated) | consume | Webex SDK → `setMessageObserver` | `WebexRepository.MessageEvent` |
| Calendar-meeting events (Created/Updated/Deleted) | consume | Webex SDK → `setCalendarMeetingObserver` | `WebexRepository.CalendarMeetingEvent` |
| Call events (Dial/Answer/Connected/Disconnected/…) | consume | Webex SDK → `WxCallObserver` | `WebexRepository.CallEvent` |
| Incoming-call push | consume | FCM → `KitchenSinkFCMService` → repository | `AndroidManifest.xml` |

## Data Stores
| Store | Purpose | Owned by this service? |
|---|---|---|
| SharedPreferences (`utils/SharedPrefUtils`) | login type, toggles, email, FedRAMP flag | yes (local prefs only) |
| `CallObjectStorage` (in-memory) | active `Call` objects keyed by id | yes (transient) |
| Webex cloud data (spaces/messages/people) | domain data | no — owned by Webex services |

## External Dependencies
| Dependency | Used for | Timeout / retry | Circuit breaker / fallback |
|---|---|---|---|
| Webex SDK / cloud | All Webex functionality | SDK-managed | SDK-managed; `onReLoginRequired`/`onLoginFailed` surfaced |
| Firebase Cloud Messaging | Incoming-call push | Firebase-managed | features degrade without valid config |
| Firebase Crashlytics/Analytics | Telemetry | Firebase-managed | non-blocking |

## Feature Flags (current)
| Flag | Gates | Current default | Owner | Safe to remove when |
|---|---|---|---|---|
| SDK product flavor | Which Webex SDK edition compiles | `full` | build config | n/a (build dimension) |
| FedRAMP toggle | Restricted configuration | derived from `AppConfiguration`/prefs | N/A — no `CODEOWNERS`/owners file in the repo declares a flag owner; the toggle is defined in application source (`AppConfiguration`, `utils/SharedPrefUtils`) and owned by the sample-app maintainers (Cisco Webex Android SDK team) | n/a |
| `enableCodeCoverage` | Coverage instrumentation | OFF | `gradle.properties` | when a coverage gate is adopted |

## Maintenance
- Update the relevant row in the same change that adds/changes/removes a surface, dependency, or flag.
- Cross-reference: stable contracts → `CONTRACTS.md`; security posture → `SECURITY.md`.
