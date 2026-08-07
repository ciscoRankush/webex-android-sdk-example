<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: test-index@0.2.2
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# Test Index — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`specs/index.md`](specs/index.md) · system [`architecture.md`](architecture.md). This doc is the repo-wide map of the test surface.
> Context-efficiency: this is an INDEX, not a case list. It links to where cases live.

## Test Surface

| Tier | Command (role) | Test directory | Framework | External deps |
|---|---|---|---|---|
| Unit | `./gradlew testFullDebugUnitTest` (unit-test) | `app/src/test` | JUnit 4 | none |
| E2E / System | `./gradlew connectedFullDebugAndroidTest` (e2e) | `app/src/androidTest` | AndroidJUnit4 / Espresso | Android device or emulator (API 28+) |

> No dedicated integration tier exists in the committed build config.

## Where the Cases Live

- **Unit test cases** → the `app` module's spec verification section (see `specs/index.md` for the module registry). The current unit suite is minimal (`app/src/test/.../ExampleUnitTest.kt`).
- **Instrumented / UI cases** → `app/src/androidTest` (Espresso).

## Coverage / Quality Gate

- Minimum: `[NEEDS HUMAN INPUT]` · Measures: n/a · Applies to: n/a · Enforced in: no committed gate found (`enableCodeCoverage=OFF` in `gradle.properties`).

## QA Dependencies & Environments

- Instrumented tests require a connected Android device or emulator (API 28+). No manual-QA tracker referenced in-repo.

## Where to Go Next

- Agent entry: `../AGENTS.md` · System shape: `architecture.md` · Routing: `specs/index.md`
- Machine source of truth: `.sdd/manifest.json` (`commands`, `tests`, `quality_gates`).
