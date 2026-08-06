<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: spec-index@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Spec Index — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry). This file is the router (generated at `ai-docs/SPEC_INDEX.md`); system overview in [`ARCHITECTURE.md`](ARCHITECTURE.md). Load `AGENTS.md` + this file first; pull every other doc on demand.
> Context-efficiency: link to canonical docs — don't duplicate them; route to the minimum needed per task.

> AI agent entry point after `AGENTS.md`. Load this once at session start; pull other docs on demand.
> **Source of truth:** `.sdd/manifest.json` (this file mirrors it for humans).

## Module Registry
| Module | Responsibility | Manifest coverage state | Start here |
|---|---|---|---|
| `app/` | Android Kitchen Sink demo app exercising the Cisco Webex Android SDK (auth, calling/meetings, messaging, spaces/teams, webhooks) | Partial | `app/ai-docs/app-spec.md` |

## Task Routing
| If the task is… | Load |
|---|---|
| Understanding the system | `ARCHITECTURE.md` |
| Working in `app/` | `app/ai-docs/app-spec.md` |
| Auth / login flows | `app/ai-docs/app-spec.md` (UI Flow + Sequence Diagrams) + `SECURITY.md` |
| Running or changing tests | `TEST_INDEX.md` + the module spec's Test-Case Strategy |
| Updating docs after a code change | the module spec + relevant standing indexes/contracts |

## Incident History
| INC id | Date | Module | One-line | Link |
|---|---|---|---|---|
| N/A | — | — | No incidents recorded during onboarding | — |

## Spec Registry
| Doc | Location | Purpose |
|---|---|---|
| Rules | `RULES.md` + `rules/` | enforceable do/don't beyond AGENTS.md critical rules |
| Glossary | `GLOSSARY.md` | ubiquitous language: term → definition → code location |
| Security | `SECURITY.md` | trust boundaries, authn/authz, secret handling, data classification |
| Contracts | `CONTRACTS.md` | root index of public-surface contracts; details at owning module or native sources |
| Service state | `SERVICE_STATE.md` | living as-built registry — read first to avoid duplicate/breaking surfaces |
| Test index | `TEST_INDEX.md` | test tiers, canonical commands, locations, frameworks, dependencies, quality gates |
| Getting started | `GETTING_STARTED.md` | clone/build/run + toolchain and registries |
| Decision records | `adr/` | standing ADRs — why the architecture is the way it is |
| Review catalog | `REVIEW_CHECKLIST.md` | the 6-core + 4-coverage + 3-cross-cutting review checks |
