<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: review-checklist@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# Review-Check Catalog — kitchenSink (Cisco Webex Android SDK sample)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc at Review & Merge.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Draft — assess-only. Each finding records: severity (Blocking / Important / Medium / Minor), check id, file path, what's wrong, why it matters, a concrete fix. Any Blocking finding fails the gate. Run by a different runtime than the generator.

## Core checks (always run)
| # | Check | What it verifies | Severity if it fails |
|---|---|---|---|
| C1 | Spec-currency + WHAT/WHY | Spec/docs changed with the code for modules that have a canonical spec; every requirement states WHAT and WHY | Blocking |
| C2 | Contract correctness | Consumed SDK surface changes reflected in `CONTRACTS.md` + owning module spec; no undocumented breaking change | Blocking |
| C3 | Code-vs-spec match | Signatures, data-flow, and architecture claims match the actual Kotlin code (file path) | Blocking |
| C4 | Test adequacy | New repository behavior has a positive AND a negative test (unit or instrumented) | Important |
| C5 | Error handling + input validation | SDK `WebexError`/Rx `onError` handled, not swallowed; user-entered ids validated before SDK calls | Important |
| C6 | Security baseline | No hardcoded secrets; credentials stay in `local.properties`; no secrets logged (per `SECURITY.md`) | Blocking |

## Coverage-conditional checks (run by the touched module's manifest coverage state)
| # | Check | When it applies | What it verifies | Severity |
|---|---|---|---|---|
| K1 | Regression guard | Modifying an Untracked/Partial module | A characterization/instrumented baseline exists; claimed-unchanged behavior still holds | Blocking |
| K2 | Grounding | Untracked/Partial module | Claims cite real code (file path); uncovered surfaces flagged `[NEEDS HUMAN INPUT]` | Important |
| K3 | Drift threshold | Any tracked module | Module drift within its status threshold (see `RULES.md`) | Important |
| K4 | Coverage-state accuracy | Coverage-state change proposed | Recorded manifest state matches evidence | Medium |

## Cross-cutting checks (apply at higher risk / autonomy)
| # | Check | What it verifies | Severity |
|---|---|---|---|
| X1 | Cross-model review | Validated by a different runtime than the generator (generator ≠ validator) | Blocking when required |
| X2 | Observability | Adequate logging without leaking secrets/PII | Medium |
| X3 | Rollout safety | Flavor/dependency/SDK-version change is safe and reversible | Important |

## How the set is selected
1. Always run the 6 core checks.
2. Add the coverage-conditional checks whose "when it applies" matches the touched modules' manifest coverage state.
3. Add the cross-cutting checks when the change is high-risk (auth, push, credentials, SDK bump) or higher autonomy.

## Output
- A compliance matrix + severity-sorted findings + a verdict (Pass / Pass-with-warnings / Blocked). Draft only; a human posts.
