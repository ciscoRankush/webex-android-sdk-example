<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: docs-agents@0.3.0
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# Documentation Agent Instructions

These instructions apply to the `docs/` directory and its descendants. They
supplement the repository-wide root [`AGENTS.md`](../AGENTS.md); they are not a
replacement for it. Treat `index.md` as the documentation map before changing
repository documentation.

## Working Method

- Start with `index.md` for the published documentation map and
  `architecture.md` for repository-wide technical context.
- Keep narrative documentation here; the app's canonical module spec lives beside
  its source at [`app/docs/index.md`](../app/docs/index.md).
- Organize durable specifications by resource domain under `specs/`. Use
  `index.md` for each domain entry and concise role names such as
  `specs/feature/design.md`; do not repeat the parent domain in the filename.
- Record structural decisions in `adr/`.
- Replace placeholders with verified repository-local commands and paths.

## Specification Ownership

- `architecture.md` owns repository boundaries, resource inventory, interactions,
  dependency topology, and cross-cutting architecture.
- This repository has no separately deployable service, so there is no
  `service.md`; the app module is a client Android application.
- `specs/index.md` routes to instantiated canonical specifications; it does not
  duplicate their technical content.
- `specs/module/` is the starting shape for module behavior and design; the
  instantiated canonical owner is [`app/docs/index.md`](../app/docs/index.md).
- `specs/feature/index.md` owns feature intent and acceptance criteria;
  `design.md`, `implementation.md`, and `testing.md` own solution, delivery, and
  verification respectively.
- Link to the owning document rather than copying the same fact into several
  specifications.

## Evidence and Review

- Ground claims in code, tests, resources, configuration, or recorded decisions.
- Use `[NEEDS HUMAN INPUT]` for unresolved required facts; do not invent them.
- Keep public surfaces, compatibility, security, failure behavior, and test
  evidence aligned with implementation changes.
- Run the smallest repository-local validation set that covers the changed paths,
  then report any checks that could not be run.

## File Naming

- Do not add `.template`, `-template`, `_example`, or `-example` to documentation filenames.
- Use lowercase ASCII names and hyphens only when a role needs multiple words.
- Preserve reserved names such as `README.md` and `AGENTS.md`, and numbered ADRs.

## Validation

Before finalizing documentation changes, run the repository-local Android lint
and build commands defined by the repository-wide instructions
(`./gradlew lint`, `./gradlew assembleFullDebug`).
