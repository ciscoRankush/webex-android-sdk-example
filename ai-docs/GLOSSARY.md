<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: glossary@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Glossary — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; related: `CONTRACTS.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read this before naming anything. Use the canonical name exactly; never introduce a synonym.

## Domain Terms
| Term | Definition (one or two sentences) | Authoritative location (file/type) | Notes / synonyms to avoid |
|---|---|---|---|
| Webex SDK | The Cisco Webex Android SDK the app consumes for all Webex functionality | `com.ciscowebex.androidsdk.Webex` (external), `WebexRepository.kt` | not "the app"; the app is a consumer |
| `WebexRepository` | The app's single facade over the SDK; owns observers and in-memory call/space/message state | `WebexRepository.kt` | not a persistence "repository" — holds no database |
| Flavor | A Gradle product flavor selecting one SDK edition: `full`, `meeting`, `wxc`, `message` | `app/build.gradle` `productFlavors` | not "variant" (variant = flavor + build type) |
| Login type | The chosen auth mechanism: `OAuth`, `JWT`, `AccessToken` | `auth/LoginActivity.kt` `LoginType` | — |
| Space | A Webex conversation/room; app renders spaces and their messages/members | `messaging/spaces/`, `WebexRepository.SpaceEvent` | not "channel" |
| UC login | Unified Communications (CUCM) login flow, optionally SSO | `cucm/UCLoginActivity`, `WebexRepository.UCCallEvent` | — |

## Abbreviations & Acronyms
| Abbreviation | Expansion | Meaning in this repo |
|---|---|---|
| SDK | Software Development Kit | The Cisco Webex Android SDK |
| FCM | Firebase Cloud Messaging | Push transport for incoming calls/notifications |
| CUCM / UC | (Cisco) Unified Communications Manager | On-prem calling login flow |
| WXC | Webex Calling | The `wxc` SDK flavor |
| DI | Dependency Injection | Provided by Koin |

## Maintenance
- When a new domain concept is introduced (new event enum, new login type), add it here in the same change.
- Cross-reference: public-surface terms → `CONTRACTS.md`.
