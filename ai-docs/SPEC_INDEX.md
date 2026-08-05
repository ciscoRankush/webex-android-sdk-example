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
| `app/` | Android sample app wiring Koin DI, `WebexRepository`/`WebexViewModel`, and all feature screens over the Webex SDK | Untracked | `app/ai-docs/app-spec.md` |

## Task Routing
| If the task is… | Load |
|---|---|
| Understanding the system | `ARCHITECTURE.md` |
| Working in the app | `app/ai-docs/app-spec.md` |
| Auth/login behavior | `app/ai-docs/app-spec.md` (auth flows) + `SECURITY.md` |
| Running or changing tests | `TEST_INDEX.md` + `app/ai-docs/app-spec.md` (Test-Case Strategy) |
| Updating docs after a code change | `app/ai-docs/app-spec.md` + affected standing docs |
| External dependency / SDK contract | `CONTRACTS.md` + `ARCHITECTURE.md` Cross-Repo Dependency Graph |

## Incident History
No incidents are recorded for this repository. This is an automated first-onboarding assessment of a
Cisco Webex Android SDK sample app with a single visible release commit and no RCA/ticket history in
this checkout. Add a one-line reference row per incident (with a link to the full RCA) as incidents
occur; do not paste full RCAs here.

| INC id | Date | Module | One-line | Link |
|---|---|---|---|---|
| None recorded | — | `app/` | No incident history available in this checkout | — |

## Spec Registry
| Doc | Location | Purpose |
|---|---|---|
| Architecture | `ARCHITECTURE.md` | components, interactions, cross-cutting posture |
| Contracts | `CONTRACTS.md` | root index of public-surface / external-contract dependencies |
| Security | `SECURITY.md` | auth modes, credential handling, data classification |
| Getting started | `GETTING_STARTED.md` | clone/build/run, toolchain, registries |
| Test index | `TEST_INDEX.md` | test tiers, commands, locations, frameworks, quality gates |
| Module spec | `app/ai-docs/app-spec.md` | the app's canonical module spec |
