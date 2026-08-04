<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: test-index@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# Test Index — kitchenSink (Cisco Webex Android SDK sample)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). This doc is the repo-wide map of the test surface.
> Context-efficiency: this is an INDEX, not a case list. It links to where cases live — it does not duplicate them.

> Draft — assess-only. Mirrored from `.sdd/manifest.json` (`commands`, `tests`, `quality_gates`).

## Test Surface
| Tier | Command (role) | Test directory | Framework | External deps |
|---|---|---|---|---|
| Unit | `./gradlew :app:testFullDebugUnitTest` | `app/src/test` | JUnit 4 | none |
| E2E / Instrumented | `./gradlew :app:connectedFullDebugAndroidTest` | `app/src/androidTest` | AndroidX Test / Espresso | Android device or emulator |

Note: the committed unit-test surface is currently only a placeholder (`app/src/test/java/com/ciscowebex/androidsdk/kitchensink/ExampleUnitTest.kt`, `assertEquals(4, 2 + 2)`). Espresso/AndroidX test dependencies are declared (`app/build.gradle`) but substantive instrumented cases were not found in this assess-only pass.

## Where the Cases Live
- **Unit test cases** → each module's spec, "Test-Case Strategy (module)" section (see `SPEC_INDEX.md`). Most modules currently record test gaps.
- **Integration / E2E / QA cases** → not established in-repo; add a per-feature test strategy when instrumented flows are written.

## Coverage / Quality Gate
- `[NEEDS HUMAN INPUT]` — no enforced coverage/quality gate found. `gradle.properties` sets `enableCodeCoverage=OFF`; `.sdd/manifest.json` records `quality_gates.code_coverage.origin = unknown`. Confirm whether a SonarQube/CI/org gate applies.

## QA Dependencies & Environments
- A real Webex account/tenant and a device/emulator are needed to exercise auth, calling, and messaging end-to-end. No standing test environment or manual-QA tracker is recorded in-repo.

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Machine source of truth: `.sdd/manifest.json` (`commands`, `tests`, `quality_gates`).
