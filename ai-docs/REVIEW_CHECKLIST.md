<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: review-checklist@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# Review-Check Catalog — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc at Review & Merge.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Each finding records: severity (Blocking / Important / Medium / Minor), check id, file path, what's
> wrong, why it matters, a concrete fix. Any Blocking finding fails the gate.

## Core checks (always run)
| # | Check | What it verifies | Severity if it fails |
|---|---|---|---|
| C1 | Spec-currency + WHAT/WHY | Spec/docs changed in the same change as code; every requirement states WHAT and WHY | Blocking |
| C2 | Contract correctness | Internal facade (`WebexRepository`/`WebexViewModel`) and required-SDK deltas are real and complete; no undocumented break to a consumed module | Blocking |
| C3 | Code-vs-spec match | Signatures, data-flow, and architecture claims match actual code (file path) | Blocking |
| C4 | Test adequacy | Each acceptance criterion has a positive AND negative test where feasible | Important |
| C5 | Error handling + input validation | SDK `CompletionHandler.error` surfaced, not swallowed; inputs validated before SDK calls | Important |
| C6 | Security baseline | No hardcoded secrets; FedRAMP/auth respected; tokens never logged (per `SECURITY.md`) | Blocking |

## Coverage-conditional checks (run by the touched module's manifest coverage state)
| # | Check | When it applies | What it verifies | Severity |
|---|---|---|---|---|
| K1 | Regression guard | Modifying an Untracked/Partial module | A characterization baseline exists; invariants not claimed to change still hold | Blocking |
| K2 | Grounding | Partial/Untracked module | Claims cite real code (file path); uncovered surfaces flagged `[NEEDS HUMAN INPUT]` | Important |
| K3 | Drift threshold | Any tracked module | Module drift within its status threshold (see `RULES.md`) | Important |
| K4 | Coverage-state accuracy | Coverage-state change proposed | Recorded manifest state matches evidence; ratchet honored | Medium |

## Cross-cutting checks (apply at higher risk / autonomy)
| # | Check | What it verifies | Severity |
|---|---|---|---|
| X1 | Cross-model review | The artifact was validated by a different runtime than the generator (generator ≠ validator) | Blocking when required |
| X2 | Observability | Logging adequate; nothing sensitive logged; Crashlytics not broken | Medium |
| X3 | Rollout safety | Flavor/flag defaults safe; no accidental credential commit | Important |

## How the set is selected
1. Always run the 6 core checks.
2. Add coverage-conditional checks whose "when it applies" matches the touched modules' manifest state
   (most modules here are Untracked/Partial, so K1/K2 commonly apply).
3. Add cross-cutting checks for high-risk or higher-autonomy changes.

## Output
- A compliance matrix + severity-sorted findings + a verdict (Pass / Pass-with-warnings / Blocked).
  Draft only; a human posts.
