<!-- sdd-generated-metadata
doc_kind: standing-doc
generated_from: contracts@0.2.2
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-04T00:00:00Z
validation_status: not-run
-->
# Contracts Catalog — kitchenSink

> Start here → root [`AGENTS.md`](../AGENTS.md) (agent entry) · router [`SPEC_INDEX.md`](SPEC_INDEX.md) · system [`ARCHITECTURE.md`](ARCHITECTURE.md). Then this root contract index; detailed contracts live with owning modules. Machine source `.sdd/manifest.json`.
> Context-efficiency: link to canonical docs — don't duplicate them; load on demand, not upfront.

> Read before adding any public-facing surface — check here first. Machine source of truth: `.sdd/manifest.json`.

> **Scope note.** kitchenSink is a sample **application**, not a published library or service. It exposes
> no network API, package export, event stream, or CLI to outside consumers. Its "contracts" are the
> external surfaces it *consumes* (below) and its internal module boundaries. The Include-if sections for
> API Endpoints, Exported API & Types, Events, and Commands & Flags are dropped because the app publishes
> none of those.

## Requires — what this repo depends on
| Dependency (service / package / datastore) | What is consumed | Schema / detail link | Availability assumption | Fallback on failure | Version floor |
|---|---|---|---|---|---|
| Cisco Webex Android SDK | `Webex`, `Phone`/`Call`, `Authenticator` (OAuth/JWT/Token), message/space/membership/webhook/calendar-meeting APIs | `com.ciscowebex:webexsdk` javadoc/README (linked from repo `README.md`) | SDK artifact resolvable from `devhub.cisco.com` or local `aars/` | Build fails without the artifact; runtime surfaces `WebexError` to the UI | `3.16.3` (`app/build.gradle`) |
| Webex cloud (via SDK) | People, spaces, messages, calls, webhooks | native SDK | assumed available when signed in | SDK returns typed errors observed as `LiveData` | n/a |
| Firebase | FCM push, Analytics, Crashlytics | `google-services.json` | requires valid Firebase project | Firebase init failure degrades push/analytics only | BoM 26.1.0 (`app/build.gradle`) |

## Internal Module Boundaries (app-internal, not public contracts)
| Boundary | Owner module | Consumed by | Detail |
|---|---|---|---|
| `WebexViewModel` LiveData + operations | `kitchensink/` (core) | all feature screens | `.../kitchensink/ai-docs/kitchensink-spec.md` |
| `LoginViewModel` sign-in operations | `auth/` | `LoginActivity` | `.../auth/ai-docs/auth-spec.md` |
| `CallControlsFragment.OnCallActionListener`, `CallObserverInterface` | `calling/` | call screens | `.../calling/ai-docs/calling-spec.md` |
| `WebhooksViewModel` CRUD | `webhooks/` | `WebhooksActivity` | `.../webhooks/ai-docs/webhooks-spec.md` |

## Compatibility & Deprecation Policy
- **Breaking-change rule:** as a sample app there is no external consumer contract to preserve; the only
  hard compatibility constraint is the pinned Webex SDK version per flavor. Bumping the SDK version may
  change available APIs and must be verified against the code that calls them.
- **Deprecation:** follow the upstream Webex SDK deprecation notes when upgrading the artifact.

## Maintenance
- When a screen starts consuming a new SDK surface, update the owning module spec's `Public Surface`,
  this Requires table, and `.sdd/manifest.json` in the same change.
- Cross-reference: domain terms → `GLOSSARY.md`.
