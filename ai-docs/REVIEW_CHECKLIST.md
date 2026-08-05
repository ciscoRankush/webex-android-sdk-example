<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: review-checklist@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->

# Review-Check Catalog — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc at Review & Merge.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Each finding records: severity (Blocking / Important / Medium / Minor), check id, file path, what's wrong, why it matters, a concrete fix. Any Blocking finding fails the gate.

## Core checks (always run)
| # | Check | What it verifies | Severity if it fails |
|---|---|---|---|
| C1 | Spec-currency + WHAT/WHY | Spec/docs changed in the same change as code; every requirement (incl. ADDED) states WHAT and WHY | Blocking |
| C2 | Contract correctness | Repository/SDK-usage surface delta is real and complete; no undocumented breaking change to a public surface | Blocking |
| C3 | Code-vs-spec match | Signatures, data-flow, and architecture claims in the spec match the actual code (file path) | Blocking |
| C4 | Test adequacy | Each behavior has a test with a positive AND a negative case where feasible | Important |
| C5 | Error handling + input validation | SDK/push results and untrusted input handled, not swallowed | Important |
| C6 | Security baseline | No hardcoded secrets; credentials remain in `local.properties`; tokens not logged (per `SECURITY.md`) | Blocking |

## Coverage-conditional checks (run by the touched module's manifest coverage state)
| # | Check | When it applies | What it verifies | Severity |
|---|---|---|---|---|
| K1 | Regression guard | Modifying any module (all are Untracked) or any MODIFIED/REMOVED requirement | A characterization baseline exists; invariants the change claims NOT to alter still hold | Blocking |
| K2 | Grounding | Any Untracked module (all modules here) | Claims cite real code (file path), not memory; uncovered surfaces flagged `[NEEDS HUMAN INPUT]` | Important |
| K3 | Drift threshold | Any tracked module | Module drift within its status threshold (see `RULES.md`) | Important |
| K4 | Coverage-state accuracy | Coverage-state change proposed | The recorded manifest coverage state matches the evidence | Medium |

## Cross-cutting checks (apply at higher risk / autonomy)
| # | Check | What it verifies | Severity |
|---|---|---|---|
| X1 | Cross-model review | The artifact was validated by a different runtime than the one that generated it (generator ≠ validator) | Blocking when required |
| X2 | Observability | Logs adequate for the change; nothing sensitive logged | Medium |
| X3 | Rollout safety | SDK version/flavor change is intentional; rollback path exists | Important |

## How the set is selected
1. Always run the 6 core checks.
2. Add the coverage-conditional checks whose "when it applies" matches the touched modules' manifest coverage state — here, every module is `Untracked`, so K1/K2 apply to any change.
3. Add the cross-cutting checks when the change is high-risk or runs at higher autonomy.

## Output
- A compliance matrix + severity-sorted findings + a verdict (Pass / Pass-with-warnings / Blocked). Draft only; a human posts.
