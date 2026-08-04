<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: service-state@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->

# Service State (living) — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Read this FIRST before adding a surface; stable contracts in `CONTRACTS.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Source of truth for "does X already exist?" Keep current in the same change that adds/removes a surface.

This is an Android client app, not a service: it exposes no network endpoints. The living state below is the set of push events consumed, in-app event streams, and the small local preference store as of the current commit.

## Current Events
| Event / topic | Direction | Producer/consumer | Payload ref |
|---|---|---|---|
| FCM `com.google.firebase.MESSAGING_EVENT` | consume | `KitchenSinkFCMService` | Webex VoIP payload / CUCM push REST (`firebase/KitchenSinkFCMService.kt`) |
| Call events (Dial/Answer/Association/Captcha/…) | in-app publish | `WebexRepository._callingLiveData` → UI | `WebexRepository.CallEvent` (`WebexRepository.kt`) |
| Space events (Created/Updated/CallStarted/CallEnded) | in-app publish | `WebexRepository.setSpaceObserver` → UI | `WebexRepository.SpaceEvent` |
| Membership events (Created/Updated/Deleted/MessageSeen) | in-app publish | `WebexRepository.setMembershipObserver` → UI | `WebexRepository.MembershipEvent` |
| Message events (Received/Edited/Deleted/ThumbnailUpdated/Updated) | in-app publish | `WebexRepository.setMessageObserver` → UI | `WebexRepository.MessageEvent` |
| Calendar meeting events (Created/Updated/Deleted) | in-app publish | `WebexRepository.setCalendarMeetingObserver` → UI | `WebexRepository.CalendarMeetingEvent` |

## Data Stores
| Store | Purpose | Owned by this service? |
|---|---|---|
| Android SharedPreferences (`KitchenSinkSharedPref`) | login type, user email prefs | yes (local device only) — `utils/SharedPrefUtils.kt` |
| `CallObjectStorage` (in-memory) | tracks active `Call` objects by id | yes (in-memory) — referenced from `WebexRepository.kt` |

## External Dependencies
| Dependency | Used for | Timeout / retry | Circuit breaker / fallback |
|---|---|---|---|
| Cisco Webex Android SDK / Webex cloud | all Webex capabilities | SDK-managed | errors surfaced via `CompletionHandler`/RxJava `onError` |
| Firebase Cloud Messaging | push delivery | FCM-managed | push handling no-ops when unauthorized/unconfigured (`firebase/KitchenSinkFCMService.kt`) |
| Firebase Crashlytics/Analytics | crash + usage reporting | Firebase-managed | non-blocking |

## Feature Flags (current)
| Flag | Gates | Current default | Owner | Safe to remove when |
|---|---|---|---|---|
| `SCOPE` (gradle.properties) | OAuth scopes requested | identity/spark scopes set | `[NEEDS HUMAN INPUT]` | n/a — build config, not a runtime flag |
| build flavor (`full`/`meeting`/`wxc`/`message`) | which SDK artifact + features | `full` | `[NEEDS HUMAN INPUT]` | n/a |
| `WebexRepository` toggles (e.g. `enableSpeechEnhancement`, `multiStreamNewApproach`, `maxVideoBandwidth`) | runtime call/media behavior | see field defaults | `[NEEDS HUMAN INPUT]` | when the demonstrated SDK feature is removed (`WebexRepository.kt`) |

## Maintenance
- Update the relevant row in the same change that adds/changes/removes an event, dependency, or flag.
- Cross-reference: stable contracts → `CONTRACTS.md`; security posture → `SECURITY.md`.
