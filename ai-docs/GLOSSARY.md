<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: glossary@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# Glossary — kitchenSink (Cisco Webex Android SDK sample)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; related: `CONTRACTS.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Draft — assess-only. Use the canonical name exactly; never introduce a synonym.

## Domain Terms
| Term | Definition (one or two sentences) | Authoritative location (file/type) | Notes / synonyms to avoid |
|---|---|---|---|
| Webex (instance) | The Cisco Webex Android SDK entry object; owns the authenticator and feature clients. | `WebexRepository.kt` (holds `webex: Webex`) | not "client" alone |
| `WebexRepository` | The app's single hub around the `Webex` instance; implements SDK auth/UC delegates and fans callbacks to features. | `WebexRepository.kt` | not "the SDK" |
| Authenticator | SDK strategy that establishes identity: `OAuthWebViewAuthenticator`, `JWTAuthenticator`, `TokenAuthenticator`. | `auth/LoginRepository.kt` | not "auth provider" |
| Login type | The chosen auth path (`OAuth`, `JWT`, `AccessToken`) that also selects which Koin modules load. | `auth/LoginActivity.kt` (`LoginType`) | not "login mode" |
| Space | A Webex conversation container (group or direct). | `messaging/spaces/SpacesRepository.kt` (`SpaceModel`) | not "room" (SDK legacy term) |
| Team | A collection of spaces. | `messaging/teams/TeamsRepository.kt` | — |
| Membership | A person's participation in a space/team. | `messaging/spaces/members/MembershipRepository.kt` | — |
| Call | A Webex phone call object, cached live in memory. | `utils/CallObjectStorage.kt` (`Call`) | not "session" |
| CUCM | Cisco Unified Communications Manager — UC calling backend. | `cucm/`, `WebexRepository` UC delegates | expand on first use |
| PushREST | CUCM push-notification REST flow decoded from FCM. | `firebase/KitchenSinkFCMService.kt` (`cucmPushRestFlow`) | — |
| FedRAMP | US-gov compliance mode that restricts available login paths. | `auth/LoginActivity.kt` | — |

## Abbreviations & Acronyms
| Abbreviation | Expansion | Meaning in this repo |
|---|---|---|
| SDK | Software Development Kit | The Cisco Webex Android SDK this app demonstrates |
| FCM | Firebase Cloud Messaging | Inbound push transport |
| CUCM | Cisco Unified Communications Manager | UC calling backend |
| WxC | Webex Calling | A calling variant/flavor (`wxc`) |
| DI | Dependency Injection | Koin-based wiring |
| VM | ViewModel | Android `ViewModel` per feature |
| JWT | JSON Web Token | One authenticator type |

## Maintenance
- When a new domain concept (entity, event, state) is introduced, add it here in the same change.
- Cross-reference: public-surface terms → `CONTRACTS.md`.
