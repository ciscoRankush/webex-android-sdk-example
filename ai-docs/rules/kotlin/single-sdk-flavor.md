# Rule — Exactly one WebexSDK flavor per build variant

**Severity:** Blocking (build/runtime correctness)
**Source:** `app/build.gradle` (`productFlavors` + `fullImplementation`/`meetingImplementation`/
`wxcImplementation`/`messageImplementation`; comment: "At a time only one WebexSDK should be used").
**Verification:** Review the dependency block per flavor; ensure only the matching flavor-scoped
`webexsdk*` dependency is linked. Enforcement: review only (no lint rule).

## Rule
Each product flavor (`full`, `meeting`, `wxc`, `message`) must link only its corresponding
`com.ciscowebex:webexsdk*` artifact. Never combine two SDK variants in one variant.

## Rationale
The Webex SDK variants are mutually exclusive at link time; combining them breaks the build/runtime.
