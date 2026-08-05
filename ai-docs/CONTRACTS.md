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

This repo is a sample **application**, not a published library or network service. It exposes no HTTP API, no exported package surface, and no CLI. Its "public surface" is the set of feature repository/view-model entry points the UI calls, all of which delegate to the external Cisco Webex Android SDK. The exact SDK contract is owned by the SDK (see `README.md` link to `webex/webex-android-sdk`), and this app links to it rather than restating its schemas.

### Exported API & Types
<!-- Internal app surface: repository entry points the UI layer consumes. -->
| Contract ID | Owner module/package | Symbol | Signature | Stability / deprecation | Schema / detail link | Defined at |
|---|---|---|---|---|---|---|
| `core.repository` | kitchensink/ | `WebexRepository` | facade over `Webex`; observers + LiveData event streams | internal app surface | `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/ai-docs/kitchensink-core-spec.md` | `WebexRepository.kt` |
| `auth.login` | kitchensink/auth/ | `LoginRepository.loginWithJWT / loginWithAccessToken / authorizeOAuth / initialize` | `(...) : Observable<Boolean>` | internal app surface | `.../auth/ai-docs/auth-spec.md` | `auth/LoginRepository.kt` |
| `calling.calendar` | kitchensink/calling/ | `CalendarMeetingsRepository.listCalendarMeetings / getCalendarMeetingById / isMoveMeetingSupported` | `(...) : Observable<...> / Boolean` | internal app surface | `.../calling/ai-docs/calling-spec.md` | `calling/calendarMeeting/CalendarMeetingsRepository.kt` |
| `calling.captions` | kitchensink/calling/ | `ClosedCaptionsRepository.dataStream / setCaption` | `BehaviorSubject<CaptionData>` | internal app surface | `.../calling/ai-docs/calling-spec.md` | `calling/captions/ClosedCaptionsRepository.kt` |
| `messaging.spaces` | kitchensink/messaging/ | `SpacesRepository.fetchSpacesList / fetchSpaceById / updateSpace` | `(...) : Observable<SpaceModel...>` | internal app surface | `.../messaging/ai-docs/messaging-spec.md` | `messaging/spaces/SpacesRepository.kt` |
| `person.crud` | kitchensink/person/ | `PersonRepository.getMe / getPersonDetail / getPeopleList / createPerson / updatePerson / deletePerson` | `(...) : Observable<PersonModel...>` | internal app surface | `.../person/ai-docs/person-spec.md` | `person/PersonRepository.kt` |
| `search.query` | kitchensink/search/ | `SearchRepository.getCallHistory / search` | `(...) : Observable<...>` | internal app surface | `.../search/ai-docs/search-spec.md` | `search/SearchRepository.kt` |
| `webhooks.crud` | kitchensink/webhooks/ | `WebhooksRepository.list / create / get / update / delete` | `(...) : Observable<Webhook...>` | internal app surface | `.../webhooks/ai-docs/webhooks-spec.md` | `webhooks/WebhooksRepository.kt` |
| `extras.token` | kitchensink/extras/ | `ExtrasRepository.getAccessToken / getRefreshToken / getJwtAccessTokenExpiration` | `(...) : Observable<String?> / Date?` | internal app surface | `.../extras/ai-docs/extras-spec.md` | `extras/ExtrasRepository.kt` |

### Events
<!-- Realtime SDK events re-published by WebexRepository as typed LiveData events consumed by the UI. -->
| Contract ID | Owner module | Event / topic | Direction (publish/consume) | Payload schema link | Delivery guarantees | Compatibility / deprecation | Defined at |
|---|---|---|---|---|---|---|---|
| `core.callEvent` | kitchensink/ | `CallLiveData` (DialCompleted, AnswerCompleted, … NonExistentCallPull) | publish (to UI) | see `WebexRepository.CallEvent` enum | Android LiveData (main-thread, last-value) | internal app surface | `WebexRepository.kt` |
| `core.spaceEvent` | kitchensink/ | Space Created/Updated/CallStarted/CallEnded | publish (to UI) | `WebexRepository.SpaceEvent` enum | LiveData | internal app surface | `WebexRepository.kt` (`setSpaceObserver`) |
| `core.membershipEvent` | kitchensink/ | Membership Created/Updated/Deleted/MessageSeen | publish (to UI) | `WebexRepository.MembershipEvent` enum | LiveData | internal app surface | `WebexRepository.kt` (`setMembershipObserver`) |
| `core.messageEvent` | kitchensink/ | Message Received/Edited/Deleted/ThumbnailUpdated/Updated | publish (to UI) | `WebexRepository.MessageEvent` enum | LiveData | internal app surface | `WebexRepository.kt` (`setMessageObserver`) |
| `core.calendarEvent` | kitchensink/ | CalendarMeeting Created/Updated/Deleted | publish (to UI) | `WebexRepository.CalendarMeetingEvent` enum | LiveData | internal app surface | `WebexRepository.kt` (`setCalendarMeetingObserver`) |
| `firebase.push` | kitchensink/firebase/ | FCM `MESSAGING_EVENT` (VoIP + message push) | consume (from FCM) | Webex VoIP payload / CUCM push REST | at-least-once (FCM) | internal app surface | `firebase/KitchenSinkFCMService.kt` |

## Requires — what this repo depends on
| Dependency (service / package / datastore) | What is consumed | Schema / detail link | Availability assumption | Fallback on failure | Version floor |
|---|---|---|---|---|---|
| Cisco Webex Android SDK | phone/calling, spaces, messages, memberships, people, calendar, webhooks, auth | `README.md` → `webex/webex-android-sdk` | assumed available at build (Artifactory) | build fails if unresolved | `com.ciscowebex:webexsdk:3.16.3` |
| Webex cloud services | all runtime capabilities (via SDK) | SDK-owned | assumed reachable | errors surfaced via `CompletionHandler.error` / RxJava `onError` | n/a |
| Firebase Cloud Messaging | push delivery for calls/messages | Firebase-owned | requires google-services config | push handling no-ops without FCM | Firebase BoM 26.1.0 |

## Compatibility & Deprecation Policy
- **Breaking-change rule:** This is a demo app with an internal-only surface; there is no external consumer contract to preserve. Treat the pinned SDK version (`3.16.3`) as the compatibility anchor — bumping it may require updating repository/observer call sites.
- **Deprecation:** Not applicable to the app's internal surface. `[NEEDS HUMAN INPUT]` if the team wants a formal deprecation policy for the sample APIs.

## Maintenance
- When a repository entry point or SDK event mapping is added/changed/removed, update this catalog, the owning module spec `Public Surface`, and `.sdd/manifest.json` in the same change.
- Cross-reference: domain terms → `GLOSSARY.md`.
