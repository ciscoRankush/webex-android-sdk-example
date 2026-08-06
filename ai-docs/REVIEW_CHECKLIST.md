<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: review-checklist@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Review-Check Catalog — kitchenSink (Cisco Webex Android SDK Example)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc at Review & Merge.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Each finding records: severity (Blocking / Important / Medium / Minor), check id, file path, what's wrong,
> why it matters, a concrete fix. Any Blocking finding fails the gate.

## Core checks (always run)
| # | Check | What it verifies | Severity if it fails |
|---|---|---|---|
| C1 | Spec-currency + WHAT/WHY | `app/ai-docs/app-spec.md` and standing docs changed in the same change as code; every requirement states WHAT and WHY | Blocking |
| C2 | Contract correctness | Exported Android surfaces (Activities/Services/provider/permissions) and consumed SDK contracts match the change; no undocumented breaking IPC/deep-link change | Blocking |
| C3 | Code-vs-spec match | Signatures, DI wiring, and flow claims in the spec match actual code (file path) | Blocking |
| C4 | Test adequacy | New behavior has a positive AND negative test (`app/src/test` / `app/src/androidTest`) | Important |
| C5 | Error handling + input validation | SDK failure paths handled and surfaced; intents/push payloads validated at exported surfaces | Important |
| C6 | Security baseline | No hardcoded secrets; credentials stay build-time/empty; data-classification/logging rules respected (per `SECURITY.md`) | Blocking |

## Coverage-conditional checks (run by the touched module's manifest coverage state)
| # | Check | When it applies | What it verifies | Severity |
|---|---|---|---|---|
| K1 | Regression guard | Modifying `app/` (Partial), or any MODIFIED/REMOVED requirement | A characterization/UI baseline exists; invariants the change claims NOT to alter still hold | Blocking |
| K2 | Grounding | `app/` is Partial | Claims cite real code (file path); uncovered surfaces flagged `[NEEDS HUMAN INPUT]` | Important |
| K3 | Drift threshold | Any tracked module | Module drift within its status threshold (see `RULES.md`) | Important |
| K4 | Coverage-state accuracy | Coverage-state change proposed | Recorded manifest state matches evidence; promotion rules honored | Medium |

## Cross-cutting checks (apply at higher risk / autonomy)
| # | Check | What it verifies | Severity |
|---|---|---|---|
| X1 | Cross-model review | The artifact was validated by a different runtime than the generator (generator ≠ validator) | Blocking when required |
| X2 | Observability | Logs adequate; nothing sensitive (credentials/tokens/email) logged | Medium |
| X3 | Rollout safety | Flavor/flag defaults are safe; SDK-version and permission changes are approved | Important |

## How the set is selected
1. Always run the 6 core checks.
2. Add the coverage-conditional checks whose "when it applies" matches the touched module's manifest coverage state (`app/` is Partial → run K1, K2).
3. Add the cross-cutting checks when the change is high-risk or runs at higher autonomy.

## Output
- A compliance matrix + severity-sorted findings + a verdict (Pass / Pass-with-warnings / Blocked).
  Draft only; a human posts.
