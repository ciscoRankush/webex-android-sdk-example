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
| Unit | `./gradlew testFullDebugUnitTest` | `app/src/test/java` | JUnit4 | none |
| E2E / System (instrumented) | `./gradlew connectedFullDebugAndroidTest` | `app/src/androidTest/java` | AndroidX Test + Espresso | connected Android device or emulator (API 28+) |

Note (assess-only observation): the committed test surface is currently minimal — the unit tier contains a placeholder test (`app/src/test/java/.../ExampleUnitTest.kt`) and instrumented dependencies (Espresso, fragment-testing) are configured in `app/build.gradle` but no substantive suites were found. Test frameworks are read from `app/build.gradle` (`testImplementation`/`androidTestImplementation`).

## Where the Cases Live
- **Unit test cases** → each module's spec, "Test-Case Strategy (module)" section (see `SPEC_INDEX.md` for the module registry).
- **Integration / E2E / system cases** → `app/src/androidTest/java` (currently minimal).

## Coverage / Quality Gate
- Minimum: none enforced · Measures: n/a · Applies to: n/a · Enforced in: not enforced.
- Evidence: `gradle.properties` sets `enableCodeCoverage=OFF`; no committed JaCoCo/Sonar in-build coverage gate was found. This was recorded by an automated bootstrap run (provider: config-fallback) and is **not human-verified**; confirm with the repo owner whether an external CI/org coverage gate applies.

## QA Dependencies & Environments
- Instrumented tests require a connected Android device or emulator (API 28+, per `minSdk` in `buildSrc/.../Versions.kt`). No standing test-environment or external QA tracker was found in the repo.

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Machine source of truth: `.sdd/manifest.json` (`commands`, `tests`, `quality_gates`).
