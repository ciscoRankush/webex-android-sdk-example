<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: rules@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Rules — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry, carries the critical rules) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; per-language detail in `rules/<language>/`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> These rules are extracted from this repo's real build config and code. This is an assess-only draft;
> where enforcement is not configured, the rule is review-only and marked as such.

## Coverage Map (which docs/specs to trust)
| Module | Manifest coverage state | What it means here |
|---|---|---|
| `app/` | Partial | Draft spec generated on first onboarding; cross-check code before relying on it. Boundary/baseline are config-fallback assumptions, not human-verified. |

## Autonomy & Ask-First
- **May proceed:** UI/copy tweaks, doc updates, adding a unit test.
- **Ask first / plan + confirm:** changing the SDK flavor set, auth flow, Firebase/FCM wiring, or `BuildConfig` secret handling.
- **Never without explicit human approval:** committing any secret, pushing, publishing an APK, or altering `local.properties`/`gradle.properties` secret handling.

## Naming
- Kotlin classes in `PascalCase`; Activities suffixed `Activity`, view models `ViewModel`, Koin modules as lower-camel `val`s (`webexModule`, `callModule`, `messagingModule`) (`WebexModule.kt`, `KitchenSinkApp.kt`).
- SDK event families are modeled as nested enums (`WebexRepository.CallEvent`, `MessageEvent`, `SpaceEvent`) — reuse these rather than inventing string constants (`WebexRepository.kt`).

## Logging
- Use `android.util.Log` / Orhanobut Logger with a per-class `tag` (e.g. `WebexRepository.tag`). Never log secrets, tokens, or `BuildConfig` credential fields (see `SECURITY.md`).

## Error Handling
- SDK operations use `CompletionHandler`/`Result`; surface failures through `LiveData` (e.g. auth failures post to `_authLiveDataList`) rather than swallowing them (`WebexRepository.kt`).

## Imports / Dependencies
- New dependencies go through `buildSrc` (`Versions`/`Dependencies`) to keep versions centralized; do not hardcode versions ad hoc in `app/build.gradle` beyond what already exists.
- Keep the four Webex SDK flavor dependencies mutually exclusive per variant.

## Testing
- Add a JVM unit test under `app/src/test` for logic changes; instrumented tests under `app/src/androidTest`. Positive-and-negative cases where relevant. No coverage bar is enforced (`gradle.properties enableCodeCoverage=OFF`) — review-only.

## Security
- No hardcoded secrets. `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI`/`WEBHOOK_URL` come from `local.properties`; `SCOPE` from `gradle.properties`. Respect FedRAMP restrictions where `AppConfiguration.containsFedRampRestrictions()` applies. Full posture in `SECURITY.md`.

## Spec-Currency & Drift Thresholds
- Update the spec/docs in the SAME change as the code (spec-currency).
- Drift thresholds: mirror `.sdd/coverage-policy.defaults.yaml` if present, else the manifest coverage-state definitions.

## Secrets Policy
- No hardcoded secrets/tokens/keys/connection strings — ever. Source from `local.properties` / your secret store; never log or commit them.

## Concurrency & Async
<!-- repo is concurrent/async/reactive -->
- SDK callbacks are async — republish via `LiveData.postValue`; guard shared observer maps (`setCallObserver` is `@Synchronized`). Register the incoming-call listener once and de-duplicate observers (`WebexRepository.kt`).

## Maintenance
- Add a rule when a review correction recurs; remove it when a lint rule starts enforcing it.
- Cross-reference: patterns → `patterns/`; per-language → `rules/<language>/`.
