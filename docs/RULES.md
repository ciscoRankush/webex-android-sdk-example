<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: rules@0.2.2
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# Rules — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry, carries the critical rules) · router [`specs/index.md`](specs/index.md) · system [`architecture.md`](architecture.md). Then this doc.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> These rules are extracted from this repository's real code and conventions, not generic best practice.

## Coverage Map (which docs/specs to trust)

| Module | Manifest coverage state | What it means here |
|---|---|---|
| `app` | Partial | Draft spec generated from source in assess-only mode; cross-check code before relying on the spec. |

## Autonomy & Ask-First

- **May proceed:** doc/copy tweaks, adding tests, low-risk UI changes that don't touch auth, services, or SDK wiring.
- **Ask first / plan + confirm:** changing SDK flavor wiring, the Webex SDK version, Koin module composition, Firebase/FCM config, or foreground-service behavior.
- **Never without explicit human approval:** committing credentials, pushing, publishing artifacts.

## Naming

- Koin module vals are lowerCamelCase ending in `Module` (e.g. `webexModule`, `callModule`, `messagingModule` in `WebexModule.kt` / `KitchenSinkApp.kt`).
- Activities are PascalCase ending in `Activity` and live in their feature package (e.g. `messaging.MessagingActivity`, `calling.CallActivity`).
- SDK-facing event enums live in `WebexRepository` (e.g. `CallEvent`, `MessageEvent`, `SpaceEvent`).

## Logging

- Use `android.util.Log` with a per-class `tag` (see `WebexRepository` `tag = "WebexRepository"`).
- Never log credentials, tokens, or user email/PII (see [`SECURITY.md`](SECURITY.md)).

## Error Handling

- SDK operations return results via `CompletionHandler`; surface success/failure to the UI through `LiveData` rather than throwing (see `WebexRepository.stopShare`, auth callbacks).
- Auth failures post `Constants.Callbacks.LOGIN_FAILED` / `RE_LOGIN_REQUIRED` to the auth `LiveData` list; do not swallow them.

## Imports / Dependencies

- Add third-party dependencies through `buildSrc/.../build/Dependencies.kt` and reference them by the `Dependencies.*` constant, not inline coordinate strings (a few inline strings exist in `app/build.gradle` and should be consolidated).
- Only one WebexSDK flavor dependency is active per build variant.

## Testing

- Unit tests live in `app/src/test` (JUnit 4); instrumented/UI tests in `app/src/androidTest` (Espresso).
- Add or update tests for behavior changes; cover failure paths, not only happy paths.
- Coverage bar: `[NEEDS HUMAN INPUT]` — no enforced gate found (`enableCodeCoverage=OFF`).

## Security

- No hardcoded secrets; credentials come from `local.properties` at build time. Defer to [`SECURITY.md`](SECURITY.md) for the full posture.

## Spec-Currency & Drift Thresholds

- Update the spec/docs in the SAME change as the code (spec-currency).
- Drift thresholds: `[NEEDS HUMAN INPUT]` — no `coverage-policy.defaults.yaml` present; the `app` module is `Partial`, so cross-check code.

## Secrets Policy

- No hardcoded secrets/tokens/keys/connection strings — ever. Source them from `local.properties`; never log them.

## Concurrency & Async

- SDK callbacks arrive asynchronously; marshal UI-facing updates through `LiveData` (`postValue`) rather than touching views directly from callback threads.
- `WebexRepository.setCallObserver` is `@Synchronized`; preserve that guard when modifying observer registration.
- Idempotency: incoming-call listeners are keyed by type in `_incomingCallListeners`; register once (`_isIncomingCallListenerSet`).

## Maintenance

- Add a rule when a review correction recurs; remove it when Android lint starts enforcing it.
