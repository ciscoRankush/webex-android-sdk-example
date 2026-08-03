<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: spec-index@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# Spec Index — kitchenSink (Cisco Webex Android SDK sample)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry). This file is the router; system overview in [`ARCHITECTURE.md`](ARCHITECTURE.md). Load `AGENTS.md` + this file first; pull every other doc on demand.
> Context-efficiency: link to canonical docs — don't duplicate them; route to the minimum needed per task.

> AI agent entry point after `AGENTS.md`. Load this once at session start; pull other docs on demand.
> **Source of truth:** `.sdd/manifest.json` (this file mirrors it for humans). Draft — assess-only.

## Module Registry
| Module | Responsibility | Manifest coverage state | Start here |
|---|---|---|---|
| `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/` | App core: SDK hub, DI wiring, app lifecycle | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/` | OAuth / JWT / Access-Token / UC login | Partial | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/auth/ai-docs/auth-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/` | Call UI, dialer, captions, CUCM call | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/calling/ai-docs/calling-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/cucm/` | Unified CM (CUCM) login/SSO | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/firebase/` | FCM push + CUCM PushREST | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/` | Spaces, teams, memberships, composer | Untracked | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/messaging/ai-docs/messaging-spec.md` |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/person/` | People lookup via the SDK | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/search/` | People/space search | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/setup/` | Call/media default setup | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/utils/` | Shared helpers (prefs, call storage, constants) | Untracked | No canonical spec (Untracked) |
| ↳ `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/webhooks/` | Webhook CRUD via the SDK | Untracked | No canonical spec (Untracked) |

Note: `extras/` is present in code but not yet registered as a module in this assess-only pass; add it in a later pass if it warrants a dedicated spec.

## Task Routing
| If the task is… | Load |
|---|---|
| Understanding the system | `ARCHITECTURE.md` |
| Working in a feature package | that module's spec (or read the code for Untracked modules) |
| Changing login/auth | `auth/ai-docs/auth-spec.md` + `SECURITY.md` |
| Running or changing tests | `TEST_INDEX.md` + the affected module spec |
| Updating docs after a code change | affected module specs + relevant standing indexes/contracts |

## Incident History
| INC id | Date | Module | One-line | Link |
|---|---|---|---|---|
| — | — | — | None recorded (assess-only sample). | — |

## Spec Registry
| Doc | Location | Purpose |
|---|---|---|
| Rules | `RULES.md` + `rules/` | enforceable do/don't beyond AGENTS.md critical rules |
| Glossary | `GLOSSARY.md` | ubiquitous language: term → definition → code location |
| Security | `SECURITY.md` | trust boundaries, authn/authz, secret handling |
| Contracts | `CONTRACTS.md` | root index of public-surface/consumed contracts |
| Service state | `SERVICE_STATE.md` | living as-built registry of current surfaces/deps |
| Test index | `TEST_INDEX.md` | test tiers, commands, locations, frameworks, gates |
| Getting started | `GETTING_STARTED.md` | clone/build/run + toolchain + registries |
| Decision records | `adr/` | standing ADRs (none yet — assess-only) |
| Review catalog | `REVIEW_CHECKLIST.md` | the review checks used at review & merge |
