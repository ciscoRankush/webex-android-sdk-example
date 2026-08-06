<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: test-index@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Test Index — kitchenSink (Cisco Webex Android SDK Example)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). This doc is the repo-wide map of the test surface.
> Context-efficiency: this is an INDEX, not a case list. It links to where cases live — it does not duplicate them.

## Test Surface
| Tier | Command (role) | Test directory | Framework | External deps |
|---|---|---|---|---|
| Unit | `./gradlew testFullDebugUnitTest` | `app/src/test` | JUnit 4 | none |
| E2E / System (instrumented) | `./gradlew connectedFullDebugAndroidTest` | `app/src/androidTest` | AndroidX Test / Espresso | Android device or emulator (API 28+) |

> Only a placeholder unit test (`ExampleUnitTest`) and instrumented test scaffold exist today; the
> module spec records this as a coverage gap.

## Where the Cases Live
- **Unit test cases** → `app/ai-docs/app-spec.md`, "Test-Case Strategy (module)" section (see `SPEC_INDEX.md`).
- **Integration / E2E / QA cases** → not tracked in-repo; `[NEEDS HUMAN INPUT]` for any external QA suite.

## Coverage / Quality Gate
- Minimum: `[NEEDS HUMAN INPUT]` · Measures: — · Applies to: — · Enforced in: —.
  `gradle.properties` sets `enableCodeCoverage=OFF`; no enforced coverage/quality gate was found in
  committed config. Manifest records `quality_gates.code_coverage.origin = unknown`.

## QA Dependencies & Environments
- Instrumented tests require a connected Android device/emulator. No standing external QA tracker was
  discovered in the repo — `[NEEDS HUMAN INPUT]`.

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Machine source of truth: `.sdd/manifest.json` (`commands`, `tests`, `quality_gates`).
