<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: spec-index@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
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
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/` | App bootstrap, Koin wiring, `WebexRepository` SDK facade + observer fan-out, `WebexViewModel`, home/services | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/` | OAuth / JWT / AccessToken login + FedRAMP gating | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/ai-docs/auth-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/` | Calls, media, closed captions, calendar meetings, incoming-call UI | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/ai-docs/calling-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/cucm/` | Cisco CUCM/UC (SSO + non-SSO) login | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/extras/` | Token inspection + crash-trigger diagnostics | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/firebase/` | FCM push for incoming-call notifications | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/` | Spaces, teams, memberships, message composer, read-status | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/ai-docs/messaging-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/person/` | People get/list/create/update/delete | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/search/` | Space filter search + call history | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/setup/` | Device/media setup before calling | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/webhooks/` | Webhook CRUD | Untracked | No canonical spec (Untracked) |

## Task Routing
| If the task is… | Load |
|---|---|
| Understanding the system | `ARCHITECTURE.md` |
| Working in the core/app shell | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-spec.md` |
| Working on login/auth | `.../kitchensink/auth/ai-docs/auth-spec.md` |
| Working on calls/media | `.../kitchensink/calling/ai-docs/calling-spec.md` |
| Working on spaces/teams/messages | `.../kitchensink/messaging/ai-docs/messaging-spec.md` |
| Working in an Untracked module | read the code (source of truth) + this router; request a spec pass first |
| Running or changing tests | `TEST_INDEX.md` + the affected module spec |
| Updating docs after a code change | affected module specs + relevant standing indexes/contracts |

## Incident History
| INC id | Date | Module | One-line | Link |
|---|---|---|---|---|
| N/A | — | — | No incident history available in-repo (sample app). | — |

## Spec Registry
| Doc | Location | Purpose |
|---|---|---|
| Architecture | `ARCHITECTURE.md` | components, interactions, cross-cutting posture |
| Rules | `RULES.md` | enforceable do/don't beyond AGENTS.md critical rules |
| Glossary | `GLOSSARY.md` | ubiquitous language: term → definition → code location |
| Security | `SECURITY.md` | trust boundaries, authn/authz, secret handling |
| Contracts | `CONTRACTS.md` | root index of public-surface contracts (in-app facade + required Webex SDK) |
| Service state | `SERVICE_STATE.md` | living as-built registry of surfaces/deps/flags |
| Test index | `TEST_INDEX.md` | test tiers, commands, locations, frameworks |
| Getting started | `GETTING_STARTED.md` | clone/build/run + toolchain + config/secrets |
| Review catalog | `REVIEW_CHECKLIST.md` | 6-core + 4-coverage + 3-cross-cutting review checks |
