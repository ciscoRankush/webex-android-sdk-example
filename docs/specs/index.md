---
type: Reference
title: Specification index
description: Canonical specification registry and change-routing index for kitchenSink.
tags: [specifications, index]
---
<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: spec-index@0.3.0
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# Specification index

Use this page to find the canonical repository architecture and every
instantiated module and feature specification. Keep technical facts in one
owning document and use this page only for navigation, ownership, status, and
change/test routing.

Start with the [repository architecture](../architecture.md). This repository
is a client Android application and has no separately deployable service.

## Document roles

| Document                                            | Canonical ownership                                                                                          |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [Repository architecture](../architecture.md)       | Repository boundaries, resource inventory, interactions, dependency topology, and cross-cutting architecture |
| [Module specification starter](module/)             | Starting shape for stable behavior and design owned beside a code, package, or component boundary            |
| [Feature specification](feature/)                   | Problem, scope, evidence-backed requirements, and acceptance criteria for one change                         |
| [Feature design](feature/design.md)                 | Technical solution, interfaces, and design decisions                                                         |
| [Feature implementation](feature/implementation.md) | Delivery groups, reviewable units, ownership boundaries, sequencing, and rollback                            |
| [Feature testing](feature/testing.md)               | Evidence that the specification and design are satisfied                                                     |
| [ADR](../adr/)                                      | A durable decision, its deciders, rationale, consequences, and supersession lineage                          |

## Feature lifecycle and hand-offs

```mermaid
flowchart LR
  E[Intake and evidence] --> S[Feature specification]
  S --> D[Feature design]
  S --> T[Feature testing]
  D --> T
  D --> I[Implementation units]
  T --> I
  I --> O[Code, tests, and pull requests]
```

- Intake records are provenance. `feature/index.md` becomes the canonical owner
  of the problem, requirements, and acceptance criteria.
- Design consumes the approved feature specification and owns the technical
  solution and changed interfaces.
- Testing derives coverage from requirements, design, contracts, and risks.
- Implementation consumes the approved design and test strategy, then creates
  ordered, independently reviewable delivery units.

A later artifact links to the earlier owner instead of re-asking or restating
the same facts.

## Instantiated specification registry

| Resource   | Role         | Canonical path         | Owner                    | Status | Last verified |
| ---------- | ------------ | ---------------------- | ------------------------ | ------ | ------------- |
| Repository | Architecture | `docs/architecture.md` | KitchenSink maintainers  | Draft  | 2026-08-07    |
| app        | Module       | `app/docs/index.md`    | KitchenSink maintainers  | Draft  | 2026-08-07    |

### Module registry

One row per module in `.sdd/manifest.json`, which stays authoritative; this table is its
human-readable mirror and the reconciliation surface for `scripts/check_spec_index.py`.

| Module | Responsibility | Manifest coverage state | Start here |
| --- | --- | --- | --- |
| `app/` | The Kitchen Sink Android application: SDK integration, UI, and background services | Partial | `app/docs/index.md` |

## Change and verification routing

| Change affects                                          | Load and update                                                                   | Verification route                               |
| ------------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------ |
| Repository boundaries or cross-cutting architecture     | `docs/architecture.md` and applicable ADRs                                        | Repository test routing and the app module spec  |
| A stable code, package, or component boundary           | The app module spec (`app/docs/index.md`)                                         | Unit tests plus affected contracts               |
| A feature or behavior change                            | The feature package and the app module spec                                       | Feature testing strategy                         |
| A public surface (UI entry, service, provider)          | The owning architecture/module section plus the Android manifest                  | Instrumented/UI tests                            |

## Instantiating a specification

The `module/` and `feature/` directories are starting shapes. The app module's
specification lives beside its source at `app/docs/index.md`. Feature packages
remain under `docs/specs/features/<key>/`. Replace every placeholder with
repository evidence and add the resulting canonical path, owner, state, and
verification route to the registry in the same change.
