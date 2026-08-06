<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: review-checklist@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Review-Check Catalog — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc at Review & Merge.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Each finding records: severity (Blocking / Important / Medium / Minor), check id, file path, what's wrong,
> why it matters, a concrete fix. Any Blocking finding fails the gate. Run by a DIFFERENT runtime than the generator.

## Core checks (always run)
| # | Check | What it verifies | Severity if it fails |
|---|---|---|---|
| C1 | Spec-currency + WHAT/WHY | Spec/docs changed in the same change as code; every requirement states WHAT and WHY | Blocking |
| C2 | Contract correctness | Consumed-SDK/flavor dependency changes are complete and consistent across the four flavors | Blocking |
| C3 | Code-vs-spec match | Signatures, data flow, and architecture claims match actual code (file path) | Blocking |
| C4 | Test adequacy | Changed logic has a unit test (positive AND negative where relevant) | Important |
| C5 | Error handling + input validation | SDK failures surfaced via LiveData, not swallowed; user input validated | Important |
| C6 | Security baseline | No hardcoded secrets; `local.properties`/`gradle.properties` values not committed or logged | Blocking |

## Coverage-conditional checks (run by the touched module's manifest coverage state)
| # | Check | When it applies | What it verifies | Severity |
|---|---|---|---|---|
| K1 | Regression guard | Modifying the Partial `app/` module | A characterization baseline exists for changed behavior; invariants not claimed changed still hold | Blocking |
| K2 | Grounding | `app/` is Partial | Claims cite real code (file path); uncovered surfaces flagged `[NEEDS HUMAN INPUT]` | Important |
| K3 | Drift threshold | Any tracked module | Module drift within its status threshold (see `RULES.md`) | Important |
| K4 | Coverage-state accuracy | Coverage-state change proposed | Recorded manifest coverage state matches evidence | Medium |

## Cross-cutting checks (apply at higher risk / autonomy)
| # | Check | What it verifies | Severity |
|---|---|---|---|
| X1 | Cross-model review | Artifact validated by a different runtime than the generator | Blocking when required |
| X2 | Observability | Crashlytics/logging adequate; nothing sensitive logged | Medium |
| X3 | Rollout safety | Flavor/build change safe; no secret exposure; rollback path exists | Important |

## How the set is selected
1. Always run the 6 core checks.
2. Add the coverage-conditional checks matching `app/`'s manifest coverage state (currently Partial → K1/K2 apply).
3. Add the cross-cutting checks when the change is high-risk or higher-autonomy.

## Output
- A compliance matrix + severity-sorted findings + a verdict (Pass / Pass-with-warnings / Blocked).
  Draft only; a human posts.
