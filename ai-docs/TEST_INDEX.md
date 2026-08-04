<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: test-index@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->
# Test Index — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). This doc is the repo-wide map of the test surface.
> Context-efficiency: this is an INDEX, not a case list. It links to where cases live — it does not duplicate them.

## Test Surface
| Tier | Command (role) | Test directory | Framework | External deps |
|---|---|---|---|---|
| Unit | `./gradlew testFullDebugUnitTest` | `app/src/test/java` | JUnit 4 | none |
| Integration (instrumented UI) | `./gradlew connectedFullDebugAndroidTest` | `app/src/androidTest/java` | AndroidJUnit4 + Espresso | Android device or emulator (minSdk 28) |

> The unit tier is currently minimal (e.g. `ExampleUnitTest`). The instrumented tier contains real
> Espresso UI flows (e.g. `HomeActivityTest`) that drive activities like `HomeActivity`, `CallActivity`,
> `MessagingActivity`, and `SearchActivity`. Evidence: `app/build.gradle` (`testInstrumentationRunner`,
> Espresso deps in `buildSrc/.../Dependencies.kt`).

## Where the Cases Live
- **Unit test cases** → each module's spec, "Test-Case Strategy (module)" section (see `SPEC_INDEX.md`).
- **Instrumented/UI cases** → `app/src/androidTest/java/...` (Espresso), routed from the affected module spec.

## Coverage / Quality Gate
- No enforced repo coverage gate. `gradle.properties` sets `enableCodeCoverage=OFF` and there is no
  in-build JaCoCo/Sonar gate; recorded as `quality_gates.code_coverage.origin = none`.

## QA Dependencies & Environments
- Instrumented tests require a connected Android device/emulator and a signed-in Webex account for
  end-to-end flows. No manual-QA tracker is referenced in the repo.

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Machine source of truth: `.sdd/manifest.json` (`commands`, `tests`, `quality_gates`).
