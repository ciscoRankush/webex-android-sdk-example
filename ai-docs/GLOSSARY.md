<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: glossary@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->

# Glossary — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; related: `CONTRACTS.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read this before naming anything. Use the canonical name exactly; never introduce a synonym.

## Domain Terms
| Term | Definition (one or two sentences) | Authoritative location (file/type) | Notes / synonyms to avoid |
|---|---|---|---|
| Kitchen Sink | The sample app itself — demonstrates all Webex SDK features by sequence. | `README.md`, `KitchenSinkApp.kt` | not "the SDK" |
| `Webex` | The external SDK entry object providing phone, spaces, messages, people, calendar, webhooks, and auth. | provided by `com.ciscowebex:webexsdk` | not "WebexRepository" |
| `WebexRepository` | App-wide facade holding the `Webex` instance, registering SDK observers, and re-publishing events as LiveData. | `WebexRepository.kt` | not "the SDK" |
| Space | A Webex conversation/room; the app lists, fetches, and updates spaces. | `messaging/spaces/SpacesRepository.kt` | not "room" in new code |
| Team | A grouping of spaces/members. | `messaging/teams/TeamsRepository.kt` | — |
| Membership | A person's membership in a space/team. | `WebexRepository.kt` (`MembershipEvent`), `messaging/.../MembershipRepository.kt` | — |
| Call | An active/incoming Webex call tracked by the app via `CallObserver`. | `WebexRepository.kt` (`WxCallObserver`) | — |
| Calendar Meeting | A scheduled meeting fetched from the SDK calendar API. | `calling/calendarMeeting/CalendarMeetingsRepository.kt` | — |
| CUCM | Cisco Unified Communications Manager calling (UC login / push handling). | `WebexRepository.kt` (`UCCallEvent`), `firebase/KitchenSinkFCMService.kt` | — |
| WxC | Webex Calling (a build flavor and calling mode). | `app/build.gradle` (`wxc` flavor) | — |
| Webhook | A Webex webhook registration managed by the webhooks feature. | `webhooks/WebhooksRepository.kt` | — |

## Abbreviations & Acronyms
| Abbreviation | Expansion | Meaning in this repo |
|---|---|---|
| SDK | Software Development Kit | The Cisco Webex Android SDK dependency |
| FCM | Firebase Cloud Messaging | Push channel handled by `KitchenSinkFCMService` |
| CUCM | Cisco Unified Communications Manager | UC calling backend / login type |
| WxC | Webex Calling | Calling mode and SDK build flavor |
| SSO | Single Sign-On | UC SSO login path (`WebexRepository.UCCallEvent`) |
| JWT | JSON Web Token | One of the login authenticator types |
| ABI | Application Binary Interface | Per-ABI APK splits in `app/build.gradle` |

## Maintenance
- When a new domain concept is introduced (new event, feature module, SDK surface), add it here in the same change.
- Cross-reference: public-surface terms → `CONTRACTS.md`.
