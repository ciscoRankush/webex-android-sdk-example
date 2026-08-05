<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: spec-index@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->

# Spec Index — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry). This file is the router (generated at `ai-docs/SPEC_INDEX.md`); system overview in [`ARCHITECTURE.md`](ARCHITECTURE.md). Load `AGENTS.md` + this file first; pull every other doc on demand.
> Context-efficiency: link to canonical docs — don't duplicate them; route to the minimum needed per task.

> AI agent entry point after `AGENTS.md`. Load this once at session start; pull other docs on demand.
> **Source of truth:** `.sdd/manifest.json` (this file mirrors it for humans).

## Module Registry
| Module | Responsibility | Manifest coverage state | Start here |
|---|---|---|---|
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/` | App core: Webex SDK facade (`WebexRepository`), shared `WebexViewModel`, Koin DI graph, app lifecycle | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/` | Login flows: JWT, OAuth web, access-token | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/ai-docs/auth-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/` | Call control, closed captions, calendar meetings | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/ai-docs/calling-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/extras/` | Token utilities + crash/diagnostic triggers | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/extras/ai-docs/extras-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/firebase/` | FCM push handling (VoIP payloads, call/message notifications) | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/firebase/ai-docs/firebase-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/` | Spaces, teams, memberships, message composer | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/ai-docs/messaging-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/person/` | People CRUD (get me/list/create/update/delete) | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/person/ai-docs/person-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/search/` | Space filter search + call history | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/search/ai-docs/search-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/webhooks/` | Webhook CRUD | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/webhooks/ai-docs/webhooks-spec.md` |

## Task Routing
| If the task is… | Load |
|---|---|
| Understanding the system | `ARCHITECTURE.md` |
| Working in a feature module | that module's spec under `<module>/ai-docs/` |
| Changing SDK usage / public surface | `CONTRACTS.md` + the owning module spec |
| Running or changing tests | `TEST_INDEX.md` + the affected module spec |
| Updating docs after a code change | affected module specs + relevant standing indexes/contracts |
| Auth/login changes | `auth/ai-docs/auth-spec.md` + `SECURITY.md` |

## Incident History
| INC id | Date | Module | One-line | Link |
|---|---|---|---|---|
| — | — | — | No incident history recorded during assess-only onboarding. | — |

## Spec Registry
| Doc | Location | Purpose |
|---|---|---|
| Rules | `RULES.md` | enforceable do/don't beyond AGENTS.md critical rules |
| Glossary | `GLOSSARY.md` | ubiquitous language: term → definition → code location |
| Security | `SECURITY.md` | trust boundaries, auth model, secret handling, data classification |
| Contracts | `CONTRACTS.md` | root index of public-surface contracts; details live at owning modules |
| Service state | `SERVICE_STATE.md` | living as-built registry — read first to avoid duplicate/breaking surfaces |
| Test index | `TEST_INDEX.md` | test tiers, commands, locations, frameworks, and quality gates |
| Getting started | `GETTING_STARTED.md` | clone/build/run + toolchain + registries |
| Architecture | `ARCHITECTURE.md` | system components, interaction, cross-cutting posture |
| Review catalog | `REVIEW_CHECKLIST.md` | the 6-core + 4-coverage + 3-cross-cutting review checks |
