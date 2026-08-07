<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: glossary@0.2.2
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# Glossary — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`specs/index.md`](specs/index.md) · system [`architecture.md`](architecture.md). Then this doc; related: [`CONTRACTS.md`](CONTRACTS.md).
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read this before naming anything. Use the canonical name exactly; never introduce a synonym.

## Domain Terms

| Term | Definition (one or two sentences) | Authoritative location (file/type) | Notes / synonyms to avoid |
|---|---|---|---|
| `WebexRepository` | The app-level facade wrapping the SDK `Webex` object; registers observers and exposes state as `LiveData`. | `app/src/main/java/.../WebexRepository.kt` | Not "the SDK"; it is the app's wrapper |
| `KitchenSinkApp` | The `Application` subclass that bootstraps Firebase and Koin and loads per-login-type modules. | `app/src/main/java/.../KitchenSinkApp.kt` | not "MainApplication" |
| Login type | One of `OAuth`, `JWT`, `AccessToken` selected at sign-in. | `auth/LoginActivity.kt` (`LoginType`) | not "auth mode" |
| Space | A Webex conversation/room. | Webex SDK `space.Space`; `WebexRepository` `SpaceObserver` | not "channel" |
| Call | An active audio/video session tracked by call id. | Webex SDK `phone.Call`; `WebexRepository` `CallObserver` | not "meeting" (distinct concept) |
| UC login | Unified Communications (CUCM) login flow. | `WebexUCLoginDelegate` in `WebexRepository.kt`; `cucm/UCLoginActivity` | not "SSO" alone |

## Abbreviations & Acronyms

| Abbreviation | Expansion | Meaning in this repo |
|---|---|---|
| SDK | Software Development Kit | The Cisco Webex Android SDK (`com.ciscowebex:webexsdk`) |
| CUCM / UC | (Cisco) Unified Communications Manager | On-prem calling login path (`cucm/`) |
| FCM | Firebase Cloud Messaging | Push channel via `KitchenSinkFCMService` |
| SSO | Single Sign-On | UC SSO login variant handled by `WebexUCLoginDelegate` |
| WXC | Webex Calling | One of the SDK product flavors (`wxc`) |

## Maintenance

- When a new domain concept is introduced (new entity, event, state), add it here in the same change.
- Cross-reference: public-surface terms → [`CONTRACTS.md`](CONTRACTS.md).
