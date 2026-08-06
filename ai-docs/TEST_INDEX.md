<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: test-index@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Test Index — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). This doc is the repo-wide map of the test surface.
> Context-efficiency: this is an INDEX, not a case list. It links to where cases live — it does not duplicate them.

## Test Surface
| Tier | Command (role) | Test directory | Framework | External deps |
|---|---|---|---|---|
| Unit | `./gradlew testFullDebugUnitTest` | `app/src/test` | JUnit 4 | none |
| E2E / Instrumented | `./gradlew connectedFullDebugAndroidTest` | `app/src/androidTest` | AndroidX Test + Espresso | connected device/emulator |

> Mirrored from `.sdd/manifest.json` (`commands`, `tests`). No integration tier and no coverage gate are configured.

## Where the Cases Live
- **Unit test cases** → the `app` module spec, "Test-Case Strategy (module)" section (`app/ai-docs/app-spec.md`).
- **Instrumented/E2E cases** → `app/src/androidTest` (currently Espresso dependencies configured; substantive suite not present in the read set).

## QA Dependencies & Environments
- Instrumented tests require a connected Android device/emulator. A valid Firebase `google-services.json` and Webex credentials are needed for any end-to-end flow. Manual-QA tracker: none — this repository contains no manual-QA plan, test-case tracker, or QA-environment configuration in source; verification is limited to the automated unit/instrumented tiers above.

## Where to Go Next
- Agent entry: `../AGENTS.md` · System shape: `ARCHITECTURE.md` · Routing: `SPEC_INDEX.md`
- Machine source of truth: `.sdd/manifest.json` (`commands`, `tests`, `quality_gates`).
