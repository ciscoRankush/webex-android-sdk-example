<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: test-index@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# Test Index — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). This doc is the repo-wide map of the test surface.
> Context-efficiency: this is an INDEX, not a case list. It links to where cases live — it does not duplicate them.

## Test Surface
| Tier | Command (role) | Test directory | Framework | External deps |
|---|---|---|---|---|
| Unit | `./gradlew test` (unit-test) | `app/src/test/java` | JUnit4 | none |
| E2E / Instrumented | `./gradlew connectedAndroidTest` (e2e) | `app/src/androidTest/java` | AndroidX Test + Espresso | connected device/emulator |

## Where the Cases Live
- **Unit test cases** → each module's spec, "Test-Case Strategy (module)" section (see `SPEC_INDEX.md`).
- **Instrumented/E2E cases** → `app/src/androidTest/java` (Espresso). The repo currently ships only a
  sample unit test (`ExampleUnitTest.kt`); substantive coverage is a gap to close during spec passes.

## Coverage / Quality Gate
- No enforced repo coverage gate: `gradle.properties` sets `enableCodeCoverage=OFF`. There is no
  committed in-build coverage threshold, so none is recorded in `.sdd/manifest.json` `quality_gates`.

## QA Dependencies & Environments
- Instrumented tests need a connected Android device/emulator. Authenticated end-to-end flows need
  valid Webex credentials in `local.properties` (see `GETTING_STARTED.md`). No external manual-QA
  tracker is referenced in-repo.

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Machine source of truth: `.sdd/manifest.json` (`commands`, `tests`).
