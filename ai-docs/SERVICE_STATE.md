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

> As-built snapshot of what this app exposes and depends on right now. Read FIRST before adding a
> screen/service/dependency, to avoid duplicating or breaking it. This app exposes no network endpoints;
> its as-built surface is its activities, Android services, and external dependencies.

## Current Screens (Activities)
<!-- app has UI activities rather than network endpoints; enumerated from AndroidManifest.xml -->
| Activity | Owner package | Launch role |
|---|---|---|
| `LoginActivity` | `auth/` | LAUNCHER entry |
| `HomeActivity` | core | Router to all features |
| `JWTLoginActivity` / `AccessTokenLoginActivity` / `OAuthWebLoginActivity` | `auth/` | Sign-in variants |
| `CallActivity` / `DialerActivity` / `CucmCallActivity` / `LockScreenActivity` | `calling/` | Calling |
| `ClosedCaptionsActivity` / `ClosedCaptionsLanguageActivity` | `calling/captions/` | Captions |
| `CalendarMeetingDetailsActivity` | `calling/calendarMeeting/` | Meeting details |
| `MessagingActivity` / `MessageComposerActivity` / `MessagingSearchActivity` | `messaging/` | Messaging hub & composer |
| `TeamDetailActivity` / `TeamMembershipActivity` | `messaging/teams/` | Teams |
| `SpaceDetailActivity` / `MembershipActivity` / `MembershipReadStatusActivity` / `SpaceReadStatusDetailActivity` / `FileViewerActivity` | `messaging/spaces/` | Spaces |
| `WebhooksActivity` | `webhooks/` | Webhook CRUD |
| `SearchActivity` | `search/` | Search |
| `UCLoginActivity` | `cucm/` | Unified CM login |
| `SetupActivity` / `SetupCameraActivity` | `setup/` | Setup |
| `ExtrasActivity` | `extras/` | Extras/diagnostics |

## Current Events
| Event / topic | Direction | Producer/consumer | Payload ref |
|---|---|---|---|
| FCM message | consume | `firebase/KitchenSinkFCMService` | Firebase `RemoteMessage` |
| Webex call/message/space/membership/calendar events | consume | `WebexRepository` observers | Webex SDK observer callbacks (`WebexRepository.kt`) |

## Android Services
| Service | Purpose | Exported |
|---|---|---|
| `KitchenSinkFCMService` | Receive FCM push | no |
| `KitchenSinkForegroundService` | Foreground (specialUse) work | no |
| `CallManagementService` | Foreground phoneCall service | no |
| `CallRejectService` | Handle call-reject action | yes |

## External Dependencies
| Dependency | Used for | Timeout / retry | Circuit breaker / fallback |
|---|---|---|---|
| Webex Android SDK | all Webex capabilities | handled by SDK | errors surfaced to UI via LiveData |
| Firebase (FCM/Analytics/Crashlytics) | push, analytics, crash | handled by Firebase | degrades push/analytics only |

## Feature Flags (current)
| Flag | Gates | Current default | Owner | Safe to remove when |
|---|---|---|---|---|
| `enableCodeCoverage` | build-time coverage instrumentation | OFF | build | — (`gradle.properties`) |
| product flavor `sdktype` | which Webex SDK artifact is linked | `full` | build | — (`app/build.gradle`) |
| FedRAMP config | FedRAMP client credentials at login | present if `FEDRAMP_*` set | `auth/` | when FedRAMP unsupported |

## Compliance / Certifications
- FedRAMP-restricted operation is supported via separate `FEDRAMP_*` credentials and a login toggle
  (`auth/LoginActivity.kt`, `app/build.gradle`). Do not weaken this path without approval.

## Maintenance
- Update the relevant row in the same change that adds/changes/removes a screen, service, event, or dependency.
- Cross-reference: consumed contracts → `CONTRACTS.md`; security posture → `SECURITY.md`.
