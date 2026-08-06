<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: rules@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Rules — kitchenSink (Cisco Webex Android SDK Kitchen Sink)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry, carries the critical rules) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc. This is a single-language Kotlin repo, so all rules below apply repo-wide; there is no separate per-language rules directory.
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
- ⚠️ Current violation (not compliant today): `KitchenSinkFCMService.onNewToken` logs the full refreshed FCM registration token via `Log.d(TAG, "Refreshed token: $token")` (`app/src/main/java/com/ciscowebex/androidsdk/kitchensink/firebase/KitchenSinkFCMService.kt`). This rule is enforced by review only (no lint gate); the token log must be removed or redacted before the "never log tokens" rule can be claimed satisfied.

## Error Handling
- SDK operations use `CompletionHandler`/`Result`; surface failures through `LiveData` (e.g. auth failures post to `_authLiveDataList`) rather than swallowing them (`WebexRepository.kt`).

## Imports / Dependencies
- New dependencies go through `buildSrc` (`Versions`/`Dependencies`) to keep versions centralized; do not hardcode versions ad hoc in `app/build.gradle` beyond what already exists.
- Keep the four Webex SDK flavor dependencies mutually exclusive per variant.

## Testing
- Add a JVM unit test under `app/src/test` for logic changes; instrumented tests under `app/src/androidTest`. Positive-and-negative cases where relevant. No coverage bar is enforced (`gradle.properties enableCodeCoverage=OFF`) — review-only.

## Security
- No hardcoded secrets (goal — one known violation exists, see below). `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI`/`WEBHOOK_URL` come from `local.properties`; `SCOPE` from `gradle.properties`. Respect FedRAMP restrictions where `AppConfiguration.containsFedRampRestrictions()` applies. Full posture in `SECURITY.md`.
- ⚠️ Current violation: `Constants.Keys.PushRestEncryptionKey` in `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/utils/Constants.kt` is a hardcoded 256-bit AES key committed to source (per its own comment). Enforcement gap: no build/lint gate blocks it; review-only. This rule is NOT satisfied until the key is externalized (e.g. `local.properties`/secret store) and removed from source.

## Spec-Currency & Drift Thresholds
- Update the spec/docs in the SAME change as the code (spec-currency).
- Drift thresholds: mirror `.sdd/coverage-policy.defaults.yaml` if present, else the manifest coverage-state definitions.

## Secrets Policy
- No hardcoded secrets/tokens/keys/connection strings — ever. Source from `local.properties` / your secret store; never log or commit them.
- Two known open violations must not be treated as compliant: the hardcoded AES key (see **Security** above) and the logged FCM registration token (see **Logging** above). Those sections carry the affected symbols, risk, enforcement gap, and remediation.

## Concurrency & Async
<!-- repo is concurrent/async/reactive -->
- SDK callbacks are async — republish via `LiveData.postValue`; guard shared observer maps (`setCallObserver` is `@Synchronized`). Register the incoming-call listener once and de-duplicate observers (`WebexRepository.kt`).

## Maintenance
- Add a rule when a review correction recurs; remove it when a lint rule starts enforcing it.
- Cross-reference: patterns → `patterns/`. This repo is Kotlin-only, so there is no per-language rules split; keep all language rules in this file.
