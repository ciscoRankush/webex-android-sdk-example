<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: review-checklist@0.2.2
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# Review-Check Catalog — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`specs/index.md`](specs/index.md) · system [`architecture.md`](architecture.md). Then this doc at Review & Merge.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Each finding records: severity (Blocking / Important / Medium / Minor), check id, file path, what's wrong, why it matters, a concrete fix. Any Blocking finding fails the gate.

## Core checks (always run)

| # | Check | What it verifies | Severity if it fails |
|---|---|---|---|
| C1 | Spec-currency + WHAT/WHY | Spec/docs changed in the same change as code; every requirement states WHAT and WHY | Blocking |
| C2 | Contract correctness | User-facing surfaces (Activities, services, `FileProvider`) and SDK-flavor wiring are not broken without a documented reason | Blocking |
| C3 | Code-vs-spec match | Claims in the App module spec match actual code (file path) | Blocking |
| C4 | Test adequacy | Behavior changes add unit and/or instrumented tests with positive AND negative cases | Important |
| C5 | Error handling + input validation | SDK callback failures surfaced via `LiveData`, not swallowed; email/login input validated | Important |
| C6 | Security baseline | No hardcoded secrets; credentials from `local.properties`; no PII/tokens logged (per `SECURITY.md`) | Blocking |

## Coverage-conditional checks (run by the touched module's manifest coverage state)

| # | Check | When it applies | What it verifies | Severity |
|---|---|---|---|---|
| K1 | Regression guard | Modifying the `Partial` `app` module | A characterization/test baseline exists for the touched behavior | Blocking |
| K2 | Grounding | `app` is `Partial` | Claims cite real code (file path); uncovered surfaces flagged `[NEEDS HUMAN INPUT]` | Important |
| K3 | Drift threshold | Any tracked module | Module drift is within its status threshold (see `RULES.md`) | Important |
| K4 | Coverage-state accuracy | Coverage-state change proposed | The recorded manifest coverage state matches the evidence | Medium |

## Cross-cutting checks (apply at higher risk / autonomy)

| # | Check | What it verifies | Severity |
|---|---|---|---|
| X1 | Cross-model review | The artifact was validated by a different runtime than the one that generated it | Blocking when required |
| X2 | Observability | Logging adequate; nothing sensitive logged; Crashlytics unaffected | Medium |
| X3 | Rollout safety | SDK-flavor/version and service changes have a safe rollback path | Important |

## How the set is selected

1. Always run the 6 core checks.
2. Add the coverage-conditional checks whose "when it applies" matches the touched modules' manifest coverage state.
3. Add the cross-cutting checks when the change is high-risk or runs at higher autonomy.

## Output

- A compliance matrix + severity-sorted findings + a verdict (Pass / Pass-with-warnings / Blocked). Draft only; a human posts.
