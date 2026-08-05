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
| Unit | `./gradlew testFullDebugUnitTest` | `app/src/test` | JUnit4 | none |
| E2E / System (instrumented) | `./gradlew connectedFullDebugAndroidTest` | `app/src/androidTest` | AndroidX Test + Espresso | connected device/emulator; logged-in Webex account |

> Instrumented UI tests are gated by `enableReleaseUITesting`/`enableReleaseTesting` flags in
> `gradle.properties` (currently `OFF`). SDK-side tests are gated by `enableSDKTests=OFF`.

## Where the Cases Live
- **Unit test cases** → `app/ai-docs/app-spec.md`, "Test-Case Strategy (module)" section.
- **Instrumented / E2E cases** → `app/src/androidTest` (Espresso flows).

## Coverage / Quality Gate
- No in-build coverage gate. `gradle.properties` sets `enableCodeCoverage=OFF`, and no JaCoCo/Sonar gate
  was found in committed config. Any org-level gate is unverified — `[NEEDS HUMAN INPUT]`.

## QA Dependencies & Environments
- Instrumented tests require a device/emulator (Android 7.0+) and a configured Webex account with valid
  credentials in `local.properties`. No standing shared QA environment is defined in the repo.

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Machine source of truth: `.sdd/manifest.json` (`commands`, `tests`, `quality_gates`).
