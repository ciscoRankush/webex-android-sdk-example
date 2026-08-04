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
| `Webex` | The SDK entry object that owns authentication, phone/calling, messaging, and admin APIs. | `com.ciscowebex.androidsdk.Webex` (external SDK) | not "client" or "session object" |
| `WebexViewModel` | The app-wide session hub ViewModel: holds the `Webex` instance and exposes `LiveData` streams. | `WebexViewModel.kt` | not "MainViewModel" |
| `WebexRepository` | Implements SDK delegate/observer interfaces and fans events to the ViewModel. | `WebexRepository.kt` | not "DataStore" (it owns no persistence) |
| `Space` | A Webex conversation container (formerly "room"). | Webex SDK `space` package | do not call it "room" or "channel" |
| `Team` | A collection of spaces with shared membership. | Webex SDK `membership`/`team` APIs; `messaging/teams/` | — |
| `Membership` | A person's participation in a space/team. | Webex SDK `membership` package | — |
| `Call` | An active Webex call/meeting session object. | Webex SDK `phone.Call`; `utils/CallObjectStorage.kt` | not "meeting object" |
| `Authenticator` | The SDK strategy for sign-in: OAuth web / JWT / access token. | Webex SDK `auth` package; `auth/LoginViewModel.kt` | — |
| `Koin module` | A DI module (e.g. `callModule`) loaded/unloaded at login/logout. | `KitchenSinkApp.kt` | not "Dagger component" |

## Abbreviations & Acronyms
| Abbreviation | Expansion | Meaning in this repo |
|---|---|---|
| SDK | Software Development Kit | The Cisco Webex Android SDK this app demonstrates |
| CUCM / UC | (Cisco) Unified Communications Manager | On-prem calling login flow (`cucm/UCLoginActivity.kt`) |
| FCM | Firebase Cloud Messaging | Push notifications (`firebase/KitchenSinkFCMService`) |
| JWT | JSON Web Token | Guest-login authenticator option |
| OAuth | Open Authorization | Web-view sign-in authenticator option |
| PiP | Picture-in-Picture | Call screen mode (`calling/CallActivity`) |

## Maintenance
- When a new domain concept is introduced (new screen concept, event, state), add it here in the same change.
- Cross-reference: consumed surfaces → `CONTRACTS.md`.
