<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: glossary@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# Glossary — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; related: `CONTRACTS.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read this before naming anything. Use the canonical name exactly; never introduce a synonym.

## Domain Terms
| Term | Definition (one or two sentences) | Authoritative location (file/type) | Notes / synonyms to avoid |
|---|---|---|---|
| `WebexRepository` | In-app facade over the Webex SDK that holds call/media state and registers SDK observers, fanning one SDK callback out to many UI observers. | `.../kitchensink/WebexRepository.kt` | not "the SDK"; it wraps the SDK |
| `Space` | A Webex conversation/room (group or 1:1). | Webex SDK `com.ciscowebex.androidsdk.space.Space`; used in `messaging/spaces/` | not "channel" |
| `Team` | A collection of Webex spaces. | Webex SDK; `messaging/teams/` | not "org" |
| `Membership` | A person's participation in a space/team. | Webex SDK `membership.Membership`; `messaging/spaces/members/` | — |
| `Call` | An active Webex voice/video call object. | Webex SDK `phone.Call`; tracked in `utils/CallObjectStorage.kt` | not "session" |
| `LoginType` | The chosen auth flow: `OAuth`, `JWT`, or `AccessToken`. | `.../auth/LoginActivity.kt` (enum) | — |
| `Koin module` | A DI module (`<capability>Module`) that provides a capability's ViewModels/Repositories. | each `*Module.kt` | not "Gradle module" |
| `Flavor` | A Gradle product flavor selecting one Webex SDK variant (`full`/`meeting`/`wxc`/`message`). | `app/build.gradle` `productFlavors` | not "build type" (debug/release) |

## Abbreviations & Acronyms
| Abbreviation | Expansion | Meaning in this repo |
|---|---|---|
| SDK | Software Development Kit | The Cisco Webex Android SDK this app demonstrates |
| CUCM / UC | Cisco Unified Communications Manager / Unified Communications | On-prem calling login handled in `cucm/` |
| FCM | Firebase Cloud Messaging | Push channel for incoming-call notifications (`firebase/`) |
| DI | Dependency Injection | Provided by Koin |
| SSO | Single Sign-On | UC login variant in `cucm/` |
| WXC | Webex Calling | One of the SDK flavors (`wxc`) |

## Maintenance
- When a new domain concept is introduced (new capability, event enum, SDK surface), add it here in the
  same change.
- Cross-reference: public-surface terms → `CONTRACTS.md`.
