---
okf_version: '0.1'
---
<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: docs-index@0.3.0
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# kitchenSink documentation

Doc map for developers and agents working on the Cisco Webex Android SDK
Kitchen Sink sample app.

## Start here

- [Getting started](getting-started.md)
- [Repository architecture](architecture.md)
- [Documentation agent guide](AGENTS.md)

## Decisions

- [adr/](adr/) — architectural decision records

## Specifications

- [architecture.md](architecture.md) — canonical repository-wide architecture
- [specs/](specs/) — instantiated specification registry and change router
- [specs/module/](specs/module/) — starting shape for module behavior and design;
  the app module's canonical spec lives at [`app/docs/index.md`](../app/docs/index.md)
- [specs/feature/](specs/feature/) — change intent and acceptance criteria

## Standing references

- [CONTRACTS.md](CONTRACTS.md) — public-surface catalog (Provides/Requires)
- [SECURITY.md](SECURITY.md) — security posture and trust boundaries
- [GLOSSARY.md](GLOSSARY.md) — domain terms and their code homes
- [RULES.md](RULES.md) — enforceable conventions beyond AGENTS.md
- [TEST_INDEX.md](TEST_INDEX.md) — repo-wide test surface
- [REVIEW_CHECKLIST.md](REVIEW_CHECKLIST.md) — review-and-merge checks

## Optional (add links when folders exist)

- `contracts/` — northbound / southbound / storage narratives
- `ci/` · `operate/` · `diagrams/`

## Concept types (OKF)

If using OKF on concept docs, list allowed `type:` values here before introducing new ones:

- Getting Started · Architecture · Module Spec · Feature Spec ·
  Feature Design · Implementation Plan · Test Strategy · ADR · Runbook ·
  Reference
