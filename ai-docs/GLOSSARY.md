<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: glossary@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Glossary — kitchenSink (Cisco Webex Android SDK Example)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; related: `CONTRACTS.md`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read this before naming anything. Use the canonical name exactly; never introduce a synonym.

## Domain Terms
| Term | Definition (one or two sentences) | Authoritative location (file/type) | Notes / synonyms to avoid |
|---|---|---|---|
| Kitchen Sink | The demo app itself — a sample exercising every Webex SDK feature. | `README.md`, `KitchenSinkApp` | Not the SDK; don't call it "the SDK" |
| Webex SDK | The external `com.ciscowebex:webexsdk*` library this app consumes. | `app/build.gradle`, `Webex` type | Not app code |
| WebexRepository | The single seam holding the `Webex` instance and implementing SDK delegates/observers. | `WebexRepository.kt` | Not "the model" |
| LoginType | The enum of supported auth flows: OAuth, JWT, AccessToken. | `auth/LoginActivity.kt` `LoginType` | Not "auth mode" |
| Koin module | A DI module (`webexModule`, `callModule`, etc.) loaded per feature on login. | `WebexModule.kt`, `KitchenSinkApp.kt` | Not "Gradle module" |
| Product flavor | Gradle build variant selecting the SDK variant (`full`/`meeting`/`wxc`/`message`). | `app/build.gradle` `productFlavors` | Not "build type" (that is debug/release) |
| CUCM / UC login | Cisco Unified Communications Manager login path. | `cucm/UCLoginActivity` | — |
| FedRAMP mode | Restricted auth configuration for FedRAMP environments. | `auth/LoginActivity.kt` (`AppConfiguration.containsFedRampRestrictions()`) | — |

## Abbreviations & Acronyms
| Abbreviation | Expansion | Meaning in this repo |
|---|---|---|
| SDK | Software Development Kit | The Webex Android SDK dependency |
| DI | Dependency Injection | Provided by Koin |
| FCM | Firebase Cloud Messaging | Push delivery via `KitchenSinkFCMService` |
| VM | ViewModel | `WebexViewModel` and feature ViewModels |
| CUCM | Cisco Unified Communications Manager | Enterprise calling login path |
| WXC | Webex Calling | The `wxc` product flavor |
| PiP | Picture-in-Picture | `CallActivity` supports it (`AndroidManifest.xml`) |

## Maintenance
- When a new domain concept is introduced (new feature area, login type, flavor), add it here in the same change.
- Cross-reference: public-surface terms → `CONTRACTS.md`.
