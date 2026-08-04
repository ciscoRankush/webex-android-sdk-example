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

> These rules are checkable. This is an assess-only baseline: rules are extracted from observed code conventions, not invented. Where a convention is not clearly enforced, it is marked `[NEEDS HUMAN INPUT]`.

## Coverage Map (which docs/specs to trust)
| Module | Manifest coverage state | What it means here |
|---|---|---|
| kitchensink/ (core) | Untracked | Code is source of truth; cross-check before relying on the spec |
| auth/ | Untracked | Code is source of truth |
| calling/ | Untracked | Code is source of truth |
| messaging/ | Untracked | Code is source of truth |
| person/ | Untracked | Code is source of truth |
| search/ | Untracked | Code is source of truth |
| webhooks/ | Untracked | Code is source of truth |
| extras/ | Untracked | Code is source of truth |
| firebase/ | Untracked | Code is source of truth |

## Autonomy & Ask-First
- **May proceed:** low-risk changes that don't touch auth, credentials, SDK version, or push handling.
- **Ask first / plan + confirm:** SDK version bumps, changes to `WebexRepository` observer wiring, auth flow changes, FCM push handling.
- **Never without explicit human approval:** committing credentials, deploying/publishing, altering the `extras/` crash-trigger behavior in a way that could ship to users.

## Naming
- Feature packages are lowercase capability names (`auth`, `calling`, `messaging`, `person`, `search`, `webhooks`, `extras`, `firebase`) (`app/src/main/java/.../kitchensink/`).
- Repositories are `<Feature>Repository`; view models are `<Feature>ViewModel`; Koin modules are `<feature>Module` vals (e.g. `callModule`, `messagingModule`) (`CallModule.kt`, `MessagingModule.kt`).
- SDK event mirrors are enums nested in `WebexRepository` (`CallEvent`, `SpaceEvent`, `MembershipEvent`, `MessageEvent`, `CalendarMeetingEvent`) (`WebexRepository.kt`).

## Logging
- Use Android `Log` with a per-class `tag`/`TAG` constant (`WebexRepository.kt` uses `tag = "WebexRepository"`; FCM service uses `TAG = "PUSHREST"`).
- Never log secrets or tokens (see `SECURITY.md`). No structured-logging/correlation-id convention is enforced — `[NEEDS HUMAN INPUT]` if one is desired.

## Error Handling
- SDK completion handlers are wrapped in RxJava `Single.create { ... }.toObservable()`; on `result.error != null` emit `onError(Throwable(result.error?.errorMessage))`, else `onSuccess` (`auth/LoginRepository.kt`, `person/PersonRepository.kt`, `webhooks/WebhooksRepository.kt`).
- Guard emitters with `if (!emitter.isDisposed)` before `onError` where the pattern is used (`person/PersonRepository.kt`, `search/SearchRepository.kt`).

## Imports / Dependencies
- One WebexSDK flavor dependency is active per build; do not add a second (`app/build.gradle` flavor-scoped `implementation`s).
- New third-party dependencies are declared centrally in `buildSrc/.../Dependencies.kt` / `Versions.kt`; prefer adding versions there rather than inline. `[NEEDS HUMAN INPUT]` for the dependency-vetting approver.

## Testing
- Unit tests live in `app/src/test/java`; instrumented tests in `app/src/androidTest/java` (`app/build.gradle`). Add at least one positive and one negative case per new behavior. No coverage bar is enforced (`gradle.properties` `enableCodeCoverage=OFF`).

## Security
- Keep credentials in `local.properties`/`gradle.properties`, never in source; never log tokens. See `SECURITY.md`.

## Spec-Currency & Drift Thresholds
- Update the affected module spec under `<module>/ai-docs/` in the SAME change as the code (spec-currency).
- All modules are `Untracked`; there is no drift budget to trust — re-verify against code. Promote a module only after a characterization baseline exists.

## Secrets Policy
- No hardcoded secrets/tokens/keys ever. Source from `local.properties` at build; never commit that file; never log values (`app/build.gradle`, `README.md`).

## Concurrency & Async
- SDK calls are bridged to RxJava; SDK callbacks may arrive off the main thread — post UI updates via `LiveData`/main dispatcher (`WebexRepository.kt` posts to `MutableLiveData`; `firebase/KitchenSinkFCMService.kt` uses `Dispatchers.Main`).
- `WebexRepository.setCallObserver` is `@Synchronized`; keep observer-map mutations synchronized (`WebexRepository.kt`).

## Maintenance
- Add a rule when a review correction recurs; remove it when a lint rule starts enforcing it.
