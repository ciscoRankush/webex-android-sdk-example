# Pattern — Koin module per feature area

**Where seen:** `WebexModule.kt`, `calling/CallModule.kt`, `KitchenSinkApp.kt`, and each feature's
`...Module` (`loginModule`, `messagingModule`, `searchModule`, `personModule`, `webhooksModule`,
`extrasModule`, `calendarMeetingsModule`).

## Convention
Each feature area contributes its own Koin `module { ... }` declaring that feature's ViewModels and
singletons. `KitchenSinkApp` composes the set to load based on the active `LoginType` and unloads them
on logout.

## Correct
```kotlin
val callModule = module {
    viewModel { CallViewModel(get()) }
    single { ClosedCaptionsRepository() }
}
// registered in KitchenSinkApp.loadKoinModules(type)
```

## Incorrect
- Instantiating `Webex` or feature dependencies directly in an Activity.
- Adding feature wiring to a shared/global module instead of a feature `...Module`.

## Rationale
Keeps each demo feature self-contained and lets the session's module set be loaded/unloaded as a unit.
