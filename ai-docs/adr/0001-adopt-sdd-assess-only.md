# ADR 0001 — Adopt SDD in assess-only mode for kitchenSink

- **Status:** Accepted (assess-only onboarding; automated run, config-fallback — not human-verified)
- **Date:** 2026-08-06

## Context
The Kitchen Sink Webex Android SDK demo app had no SDD documentation, only a native `README.md`. An
assess-only, host-deferred onboarding pass was requested to make the repo SDD-ready without gating on
interactive human confirmation.

## Decision
Generate a draft, non-authoritative SDD document set (root `AGENTS.md`, standing docs under `ai-docs/`,
one canonical module spec `app/ai-docs/app-spec.md`) and `.sdd/manifest.json` from committed source. Code
remains the source of truth; the single `app` module is recorded as `Partial`. No repository source is
deleted. Fidelity/conformance/coverage/validation are deferred to the host per
`source_fidelity_orchestration=host-deferred`.

## Consequences
- Docs surface what is/ isn't specced; unresolved confirmations are marked `[NEEDS HUMAN INPUT]`.
- Coverage is not yet measured; a later host-owned coverage/validation pass is required before any doc is
  treated as authoritative.

## Rejected alternatives
- Rigorous mode: not requested; would require interactive confirmation unavailable in this automated run.
