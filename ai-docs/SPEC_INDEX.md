<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: spec-index@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->
# Spec Index — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry). This file is the router; system overview in [`ARCHITECTURE.md`](ARCHITECTURE.md). Load `AGENTS.md` + this file first; pull every other doc on demand.
> Context-efficiency: link to canonical docs — don't duplicate them; route to the minimum needed per task.

> AI agent entry point after `AGENTS.md`. Load this once at session start; pull other docs on demand.
> **Source of truth:** `.sdd/manifest.json` (this file mirrors it for humans).

## Module Registry
| Module | Responsibility | Manifest coverage state | Start here |
|---|---|---|---|
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/` | Core session hub: app bootstrap, Koin DI, shared `Webex` session, base classes, notification/foreground services | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/` | Sign-in flows: OAuth web, JWT, access token | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/ai-docs/auth-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/` | Calls & meetings: dial, controls, screen share, captions, calendar meetings | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/ai-docs/calling-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/cucm/` | Unified CM (CUCM) SSO / non-SSO login | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/extras/` | Extras / diagnostics screens | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/` | Teams, spaces, people, memberships, message composer | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/ai-docs/messaging-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/person/` | Person lookup / details screens | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/search/` | Search screens | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/setup/` | Setup and camera-setup screens | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/webhooks/` | Webhook create / read / update / delete | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/webhooks/ai-docs/webhooks-spec.md` |

## Task Routing
| If the task is… | Load |
|---|---|
| Understanding the system | `ARCHITECTURE.md` |
| Working in the core session hub | `.../kitchensink/ai-docs/kitchensink-spec.md` |
| Changing sign-in | `.../kitchensink/auth/ai-docs/auth-spec.md` + `SECURITY.md` |
| Changing calls/meetings | `.../kitchensink/calling/ai-docs/calling-spec.md` |
| Changing messaging | `.../kitchensink/messaging/ai-docs/messaging-spec.md` |
| Changing webhooks | `.../kitchensink/webhooks/ai-docs/webhooks-spec.md` |
| Running or changing tests | `TEST_INDEX.md` + the affected module spec |
| Updating docs after a code change | affected module specs + relevant standing indexes/contracts |

## Incident History
| INC id | Date | Module | One-line | Link |
|---|---|---|---|---|
| — | — | — | No incident history recorded for this sample app. | — |

## Phase-Based Loading Protocol
| Phase | Load |
|---|---|
| Orient | AGENTS.md + this file |
| Specify | relevant module specs |
| Build | the selected module SPEC(s) + patterns/rules |
| Verify | independent validation |

## Spec Registry
| Doc | Location | Purpose |
|---|---|---|
| Rules | `RULES.md` | enforceable do/don't beyond AGENTS.md critical rules |
| Glossary | `GLOSSARY.md` | ubiquitous language: term → definition → code location |
| Security | `SECURITY.md` | trust boundaries, authn, secret handling |
| Contracts | `CONTRACTS.md` | root index of public/consumed surfaces (this app consumes the Webex SDK) |
| Service state | `SERVICE_STATE.md` | living as-built registry of screens, events, dependencies |
| Test index | `TEST_INDEX.md` | test tiers, canonical commands, locations, frameworks |
| Getting started | `GETTING_STARTED.md` | clone/build/run + toolchain + config/secrets |
| Architecture | `ARCHITECTURE.md` | system shape, components, interaction |
| Review catalog | `REVIEW_CHECKLIST.md` | the review checks selected by coverage state |
