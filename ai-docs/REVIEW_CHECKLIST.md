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

> Each finding records: severity (Blocking / Important / Medium / Minor), check id, file path, what's wrong,
> why it matters, a concrete fix. Any Blocking finding fails the gate.

## Core checks (always run)
| # | Check | What it verifies | Severity if it fails |
|---|---|---|---|
| C1 | Spec-currency + WHAT/WHY | Affected module spec/docs changed in the same change as code; every requirement states WHAT and WHY | Blocking |
| C2 | Contract correctness | Consumed Webex SDK surfaces and internal module boundaries are still accurate; no undocumented break | Blocking |
| C3 | Code-vs-spec match | Signatures, data flow, and screen/service claims match the actual code (file path) | Blocking |
| C4 | Test adequacy | New/changed screens have Espresso coverage where practical; positive AND negative behavior | Important |
| C5 | Error handling + input validation | SDK errors surfaced (not swallowed); empty required fields rejected before SDK calls | Important |
| C6 | Security baseline | No hardcoded secrets; credentials from `local.properties`; nothing sensitive logged (per `SECURITY.md`) | Blocking |

## Coverage-conditional checks (run by the touched module's manifest coverage state)
| # | Check | When it applies | What it verifies | Severity |
|---|---|---|---|---|
| K1 | Regression guard | Modifying a Partial/Untracked module or a MODIFIED/REMOVED behavior | Existing screen flows still behave; a characterization/UI test pins current behavior | Blocking |
| K2 | Grounding | Any Partial/Untracked module | Claims cite real code (file path); uncovered surfaces flagged `[NEEDS HUMAN INPUT]` | Important |
| K3 | Drift threshold | Any tracked module | Module drift stays within its status threshold (see `RULES.md`) | Important |
| K4 | Coverage-state accuracy | Coverage-state change proposed | Recorded manifest state matches the evidence | Medium |

## Cross-cutting checks (apply at higher risk / autonomy)
| # | Check | What it verifies | Severity |
|---|---|---|---|
| X1 | Cross-model review | The artifact was validated by a different runtime than the generator (generator ≠ validator) | Blocking when required |
| X2 | Observability | Logs adequate for the change; no tokens/PII logged | Medium |
| X3 | Rollout safety | Flavor/FedRAMP/foreground-service change is safe; call cleanup preserved | Important |

## How the set is selected
1. Always run the 6 core checks.
2. Add the coverage-conditional checks whose "when it applies" matches the touched modules' state
   (all current specced modules are Partial, so K1/K2 apply on modification).
3. Add the cross-cutting checks when the change is high-risk (auth, calling services, SDK bump).

## Output
- A compliance matrix + severity-sorted findings + a verdict (Pass / Pass-with-warnings / Blocked).
  Draft only; a human posts.
