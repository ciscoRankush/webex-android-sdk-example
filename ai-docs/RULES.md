<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: rules@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-05T00:00:00Z
validation_status: not-run
-->
# Rules — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry, carries the critical rules) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> These rules are checkable and extracted from this repo's real conventions (file path), not generic
> best practice.

## Coverage Map (which docs/specs to trust)
| Module | Manifest coverage state | What it means here |
|---|---|---|
| core, auth, calling, messaging | Partial | Canonical spec exists but is not coverage-assessed; cross-check code before relying on it |
| person, search, webhooks, extras, cucm, setup, firebase | Untracked | No spec; code is the source of truth. Add a characterization baseline before risky change |

## Autonomy & Ask-First
- **May proceed:** low-risk UI/copy tweaks, adding a log line, extending an existing sample screen.
- **Ask first / plan + confirm:** changes to the `WebexRepository` facade or Koin wiring, bumping the
  Webex SDK version, changing the flavor matrix, altering auth flows.
- **Never without explicit human approval:** committing credentials, pushing, publishing, deleting any
  repository source.

## Naming
- Koin capability modules are `<capability>Module` vals (e.g. `callModule`, `messagingModule`,
  `loginModule`) — one per package (`*Module.kt`).
- MVVM triads use `<Capability>ViewModel` + `<Capability>Repository` (e.g. `PersonViewModel` /
  `PersonRepository`). Follow this when adding a capability (`person/`, `search/`, `webhooks/`).
- SDK event enums live on `WebexRepository` (`CallEvent`, `SpaceEvent`, `MessageEvent`, …); reuse them
  rather than inventing parallel enums (`WebexRepository.kt`).

## Logging
- Use `android.util.Log` with a per-class `tag` (e.g. `private val tag = "WebexRepository"`). Never log
  tokens, secrets, or full auth payloads. Crash reporting goes through Firebase Crashlytics.

## Error Handling
- SDK calls return via `CompletionHandler`; Repositories wrap them as RxJava `Single`/`Observable` and
  emit `onError(Throwable(result.error?.errorMessage))` on failure (see `SearchRepository.kt`,
  `PersonRepository.kt`, `WebhooksRepository.kt`). Preserve this idiom; do not swallow `result.error`.

## Imports / Dependencies
- Capability modules depend on the core facade, not on each other's internals. New third-party deps are
  declared centrally in `buildSrc/.../Dependencies.kt` and referenced by symbol in `app/build.gradle` —
  do not inline version strings ad hoc.

## Testing
- Unit tests run with `./gradlew test` (JUnit4, `app/src/test/java`); instrumented/E2E with
  `./gradlew connectedAndroidTest` (Espresso, `app/src/androidTest/java`). The repo currently ships
  only sample tests; add positive-and-negative cases when specifying a module.

## Security
- Never hardcode `CLIENT_ID`/`CLIENT_SECRET`/`REDIRECT_URI`/`WEBHOOK_URL`/`SCOPE`; source them from
  `local.properties`/`gradle.properties` (`app/build.gradle`). Respect FedRAMP gating. See `SECURITY.md`.

## Spec-Currency & Drift Thresholds
- Update the spec/docs in the SAME change as the code (spec-currency).
- Drift thresholds mirror `.sdd/manifest.json` `coverage_status_definitions` (Specced <5%, Partial
  40–80%, Untracked = code authoritative).

## Secrets Policy
- No hardcoded secrets/tokens/keys — ever. `local.properties` and `google-services.json` are
  environment-provided and must not be committed with real values; never log them.

<!-- Concurrency & Async kept: repo is async/reactive (RxJava + SDK observer callbacks) -->
## Concurrency & Async
- SDK callbacks arrive off the main flow; Repositories bridge them with RxJava and Repositories/UI use
  `LiveData` for main-thread delivery. `CallObjectStorage` and `WebexRepository` observer maps are
  accessed under `synchronized`/`@Synchronized` — keep that guarding when touching shared call state
  (`utils/CallObjectStorage.kt`, `WebexRepository.setCallObserver`). Balance observer add/remove to
  avoid leaks.

## Maintenance
- Add a rule when a review correction recurs; remove it when a lint rule starts enforcing it.
