<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: rules@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-06T00:00:00Z
validation_status: not-run
-->
# Rules — kitchenSink (Cisco Webex Android SDK Example)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry, carries the critical rules) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc; per-language detail in `rules/<language>/`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> These rules are extracted from this repo's real code. This is an assess-only draft; where a rule could
> not be grounded it is marked `[NEEDS HUMAN INPUT]`.

## Coverage Map (which docs/specs to trust)
| Module | Manifest coverage state | What it means here |
|---|---|---|
| `app/` | Partial | Spec is a hint; cross-check the code. The canonical spec was drafted from source in assess-only mode and coverage is not yet measured. |

## Autonomy & Ask-First
- **May proceed:** UI copy/layout tweaks, adding a demo screen wired through an existing Koin module, non-behavioral refactors.
- **Ask first / plan + confirm:** changing auth flows, adding a new SDK flavor/dependency, editing `AndroidManifest.xml` permissions/services, changing `BuildConfig` credential wiring.
- **Never without explicit human approval:** committing any credential value, publishing an APK, changing the pinned Webex SDK version.

## Naming
- Kotlin/Android conventions: PascalCase Activities suffixed `Activity` (`LoginActivity`, `CallActivity`); Koin modules are lowerCamelCase `val`s suffixed `Module` (`webexModule`, `callModule`, `messagingModule`) — see `WebexModule.kt`, `KitchenSinkApp.kt`.
- Feature packages are lowercase nouns under `...kitchensink.` (`auth`, `calling`, `messaging`, `search`, `person`, `webhooks`, `extras`, `firebase`, `utils`).

## Logging
- Use `android.util.Log` with a per-class `private val tag` (e.g. `WebexRepository`, `WebexViewModel`). Never log credentials, tokens, or auth secrets (see `SECURITY.md`). No structured/correlation-id convention exists.

## Error Handling
- SDK operations report through `CompletionHandler`/observer callbacks and typed failure-reason enums (`WebexRepository.CallEvent`, `UCLoginFailureReason`, `WebexError`). Surface these to the UI via `LiveData`; do not swallow SDK errors silently (`WebexViewModel.kt`).

## Imports / Dependencies
- Add third-party libraries through the centralized `buildSrc` `Dependencies`/`Versions` objects, not ad-hoc version strings, so versions stay unified (`buildSrc/.../Dependencies.kt`).
- Keep exactly one WebexSDK flavor dependency active per build variant (`fullImplementation`, `meetingImplementation`, `wxcImplementation`, `messageImplementation`) — `app/build.gradle`.

## Testing
- Unit tests live in `app/src/test` (JUnit 4); instrumented/UI tests in `app/src/androidTest` (Espresso). Only placeholder tests exist today; add positive-and-negative cases for new behavior. Coverage bar: `[NEEDS HUMAN INPUT]` (no enforced gate; `enableCodeCoverage=OFF`).

## Security
- Credentials come from `local.properties`/`gradle.properties` at build time and must stay empty in committed config. Never hardcode or log secrets. Defer to `SECURITY.md` for the full posture.

## Spec-Currency & Drift Thresholds
- Update `app/ai-docs/app-spec.md` and the affected standing docs in the SAME change as the code.
- Drift thresholds: mirror `.sdd/coverage-policy.defaults.yaml` when present, or the repo's stricter manifest policy. A `Partial` module requires code cross-check on every change.

## Secrets Policy
- No hardcoded secrets/tokens/keys/connection strings — ever. Source `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL` from `local.properties`; never log them.

## Concurrency & Async
<!-- repo is concurrent/async/reactive -->
- SDK callbacks and RxJava streams run off the main thread; marshal UI updates back through `LiveData` observed on the main thread. Do not block the main thread on SDK calls; foreground/call work uses the declared foreground services (`AndroidManifest.xml`).

## Maintenance
- Add a rule when a review correction recurs; remove it when a lint rule starts enforcing it.
- Cross-reference: patterns → `patterns/`; per-language → `rules/<language>/`.
