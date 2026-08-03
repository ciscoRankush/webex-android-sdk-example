<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: rules@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-03T00:00:00Z
validation_status: not-run
-->
# Rules — kitchenSink (Cisco Webex Android SDK sample)

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry, carries the critical rules) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this doc.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Draft — assess-only. Rules extracted from real code conventions observed in this repo.

## Coverage Map (which docs/specs to trust)
| Module | Manifest coverage state | What it means here |
|---|---|---|
| `kitchensink/` (core) | Partial | Draft spec exists; cross-check code before relying on it |
| `auth/` | Partial | Draft spec exists; cross-check code |
| `calling/` | Untracked | Code is source of truth; spec is a starting map |
| `messaging/` | Untracked | Code is source of truth; spec is a starting map |
| `person/`, `search/`, `webhooks/`, `firebase/`, `cucm/`, `setup/`, `utils/` | Untracked | No spec yet — read the code |

## Autonomy & Ask-First
- **May proceed:** UI copy tweaks, adding a demonstration screen that reuses existing repositories.
- **Ask first / plan + confirm:** changes to auth flows, credential/`BuildConfig` handling, push parsing, SDK version bumps, flavor/dependency changes.
- **Never without explicit human approval:** committing secrets, pushing, publishing an APK, changing FedRAMP restrictions.

## Naming
- Kotlin: PascalCase types, camelCase members. Feature packages are lowercase (`auth`, `calling`, `messaging`). Koin module vals are `<feature>Module` (e.g. `callModule`, `messagingModule`, `loginModule` — `*/…Module.kt`). Repositories end in `Repository`, ViewModels in `ViewModel`, models in `Model`.

## Logging
- Use `android.util.Log` / `com.orhanobut:logger` with a per-class tag (e.g. `private val tag = "WebexRepository"`). Never log tokens/secrets; review debug logs that print titles/payloads before shipping (`firebase/KitchenSinkFCMService.kt`).

## Error Handling
- SDK operations return via `CompletionHandler`; repositories bridge them to RxJava `Single`/`Observable`, calling `emitter.onError(...)` on `result.error` and posting error strings to `LiveData` in ViewModels (`auth/LoginRepository.kt`, `messaging/spaces/SpacesRepository.kt`). Do not swallow `WebexError`.

## Imports / Dependencies
- UI → ViewModel → Repository → `WebexRepository`/SDK. Do not call the SDK directly from an Activity. New third-party deps go through `buildSrc/.../Dependencies.kt` version constants.

## Testing
- Unit tests live in `app/src/test`; instrumented tests in `app/src/androidTest`. Add at least one positive and one negative case per new repository behavior. Current committed unit tests are placeholder-only — new work should add real coverage.

## Security
- Validate/limit user-entered ids before SDK calls; keep credentials in `local.properties`; never log secrets. Full posture in `SECURITY.md`.

## Spec-Currency & Drift Thresholds
- Update the module spec/docs in the SAME change as the code for any module with a canonical spec.
- Drift thresholds: `[NEEDS HUMAN INPUT]` — no `.sdd/coverage-policy.defaults.yaml` in-repo; use default Specced ≤5% / Partial ≤15% / Untracked ≤25% until a repo policy is set.

## Secrets Policy
- No hardcoded secrets/tokens/keys — ever. Source from `local.properties`/`gradle.properties` `BuildConfig` fields; never log them.

## Concurrency & Async
- SDK callbacks are bridged with RxJava2 and observed on `AndroidSchedulers.mainThread()`; subscriptions are cleared via `BaseViewModel.autoDispose()`. FCM handling uses coroutines (`Dispatchers.Main`). `CallObjectStorage` guards its list with `synchronized`. Keep SDK callback handling non-blocking and idempotent for repeated push delivery.

## Maintenance
- Add a rule when a review correction recurs; remove it when a lint rule starts enforcing it.
- Cross-reference: patterns → `patterns/` (not yet populated — assess-only).
