<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: rules@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->
# Rules — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry, carries the critical rules) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> These rules are extracted from this repo's real conventions (file path), not generic best practice.

## Coverage Map (which docs/specs to trust)
| Module | Manifest coverage state | What it means here |
|---|---|---|
| `kitchensink/` (core) | Partial | Spec is a hint; cross-check code (session hub is large). |
| `auth/`, `calling/`, `messaging/`, `webhooks/` | Partial | Spec is a hint; cross-check the SDK calls in code. |
| `person/`, `search/`, `cucm/`, `setup/`, `extras/` | Untracked | Code is the source of truth; no spec yet. |

## Autonomy & Ask-First
- **May proceed:** UI copy tweaks, adding a screen that follows the existing ViewModel+LiveData pattern.
- **Ask first / plan + confirm:** changing auth flows, bumping the Webex SDK version, changing foreground/
  call services, or touching credential/config wiring.
- **Never without explicit human approval:** committing credentials or `google-services.json`, publishing.

## Naming
- Kotlin: `PascalCase` types, `camelCase` members. Activities end in `Activity`, ViewModels in
  `ViewModel`, Koin modules are `lowerCamelCaseModule` (e.g. `callModule`, `messagingModule`). Evidence:
  `KitchenSinkApp.kt`, `auth/LoginViewModel.kt`.

## Logging
- Use `android.util.Log` with a per-class `private val tag` string (e.g. `WebexViewModel`,
  `WebexRepository`, `WebhooksViewModel`). Never log tokens, client secrets, or webhook secrets.

## Error Handling
- SDK calls are Rx or callback-based; errors are posted to a dedicated `MutableLiveData<String>`
  (e.g. `_errorData`, `_webhooksError`) and rendered in the UI. Do not swallow SDK `WebexError`.
  Evidence: `auth/LoginViewModel.kt`, `webhooks/WebhooksViewModel.kt`.

## Imports / Dependencies
- Feature packages depend on the core session hub and the Webex SDK, not on each other. New third-party
  dependencies go through `buildSrc/.../Dependencies.kt`, not ad-hoc version strings.

## Testing
- Add instrumented Espresso coverage in `app/src/androidTest` for new screens; keep host unit tests in
  `app/src/test`. There is no enforced coverage bar (`enableCodeCoverage=OFF`), so reviewers judge
  adequacy. Prefer a positive and a negative case per behavior.

## Security
- Credentials come from `local.properties` / `gradle.properties` as `BuildConfig` fields; never hardcode
  or log them. See `SECURITY.md`.

## Spec-Currency & Drift Thresholds
- Update the affected module spec/docs in the SAME change as the code (spec-currency).
- Partial modules: cross-check code before trusting the spec; Untracked modules: code wins.

## Secrets Policy
- No hardcoded secrets/tokens/keys — ever. `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`,
  and `FEDRAMP_*` come from `local.properties`; `google-services.json` is not committed.

## Concurrency & Async
- Bridge SDK callbacks to the main thread with RxJava2 (`observeOn(AndroidSchedulers.mainThread())`) and
  register every `Disposable` via `BaseViewModel.autoDispose()` so it is cleared in `onCleared()`.
  Guard the process-global `CallObjectStorage` with `synchronized` (already done in
  `utils/CallObjectStorage.kt`).

## Maintenance
- Add a rule when a review correction recurs; remove it when a lint rule starts enforcing it.
