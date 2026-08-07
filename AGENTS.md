<!-- sdd-generated-metadata
doc_kind: agent-entry
generated_from: agents@0.3.0
generator_plugin: repo-annotation@1.0.2+workflow.1
generated_by: claude-cli
approved_by: pending
updated_at: 2026-08-07T00:00:00Z
validation_status: not-run
-->

# AI Agent Instructions

Root agent entry for **kitchenSink** — the Cisco Webex Android SDK Kitchen Sink
sample app. This document is a draft generated in assess-only mode; unresolved
confirmations are marked `[NEEDS HUMAN INPUT]` and code remains the source of
truth until a rigorous pass verifies these facts.

## Working Method

- Read the relevant repository files before editing. Do not edit blind.
- Understand the task and affected surfaces before writing code.
- Prefer focused edits over rewriting whole files.
- Do not invent commands, paths, exports, or behavior. Verify them from repository-local source.
- Build or run the affected flavor before declaring done.
- Keep output concise. If something is uncertain, say so instead of guessing.

## 1. Commands (Run First)

Use only documented commands. Do not invent alternatives when a command is missing.
This is a Gradle Android project with four `sdktype` product flavors
(`full`, `meeting`, `wxc`, `message`); the `full` flavor is the primary target.

| Task                     | Command                                      |
| ------------------------ | -------------------------------------------- |
| Build (full/debug APK)   | `./gradlew assembleFullDebug`                |
| Run unit tests           | `./gradlew testFullDebugUnitTest`            |
| Run instrumented tests   | `./gradlew connectedFullDebugAndroidTest`    |
| Run Android lint         | `./gradlew lint`                             |
| Clean build outputs      | `./gradlew clean`                            |

Install (dependency resolution) happens automatically on the first Gradle
invocation from the configured repositories in `build.gradle`. If a required
command is unknown, stop and ask for the exact command.

## 2. Agent Persona and Scope

You are the engineering assistant for `kitchenSink`, a single-module
demonstration app that exercises the Cisco Webex Android SDK.

Primary outcomes:

- Deliver production-safe changes with passing builds and tests.
- Preserve existing behavior unless a change request explicitly requires a behavior change.
- Keep docs and configuration aligned with code changes.

Definition of done:

1. Requested change is implemented.
2. Relevant build/test/lint checks pass locally for the affected flavor.
3. Updated docs/config cover new behavior.
4. PR summary includes risks and rollback notes.

## 3. Repository Knowledge

### Tech Stack

| Area             | Tooling                          | Version           |
| ---------------- | -------------------------------- | ----------------- |
| Language runtime | Kotlin / JVM target              | Kotlin 2.1.20, JVM 17 |
| Build tool       | Gradle + Android Gradle Plugin   | AGP 8.7.3         |
| Android SDK      | compileSdk / minSdk / targetSdk  | 34 / 28 / 34      |
| Test framework   | JUnit 4 (unit), Espresso (UI)    | JUnit 4.12        |
| DI               | Koin                             | 2.2.3             |

Source of truth for versions: `buildSrc/.../build/Versions.kt` and
`buildSrc/.../build/Dependencies.kt`.

### Project Map

- `app/`: the single application module (all Kotlin source, resources, tests).
- `app/src/main/java/com/ciscowebex/androidsdk/kitchensink/`: application code, organized by feature package (`auth`, `calling`, `messaging`, `search`, `webhooks`, `cucm`, `person`, `extras`, `firebase`, `utils`).
- `buildSrc/`: shared Gradle build logic (`Versions`, `Dependencies`).
- `docs/`: generated SDD documentation (this onboarding output).

### Critical Constraints

- All Webex behavior flows through the `com.ciscowebex:webexsdk` dependency (v3.16.3); do not reimplement SDK behavior in the app.
- Only one WebexSDK flavor is active per build (`fullImplementation`, `meetingImplementation`, `wxcImplementation`, `messageImplementation`).
- Credentials (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `WEBHOOK_URL`) come from `local.properties`; `SCOPE` from `gradle.properties`. Never commit these values.

## 4. Testing Workflow

Run checks in this order:

1. `./gradlew testFullDebugUnitTest` (fast JVM unit tests)
2. `./gradlew lint` (Android lint)
3. `./gradlew connectedFullDebugAndroidTest` (instrumented/Espresso tests; requires a device or emulator)

Testing rules:

- Add or update tests for every behavior change.
- Cover failure paths and edge cases, not only happy paths.
- Do not remove tests to make CI pass.

## 5. Code Style and Patterns

- Follow Kotlin conventions and Android lint output.
- Use Koin modules for dependency wiring (see `WebexModule.kt` and per-feature `*Module`).
- Access Webex SDK behavior through `WebexRepository`; keep observer/listener fan-out centralized there.
- Use `LiveData`/`MutableLiveData` for UI-facing state and RxJava where the existing code already does.
- Make error handling explicit at SDK callback boundaries (`CompletionHandler`, observer callbacks).

## 6. Git Workflow

- Branch naming: `[feature|fix|chore]/[short-description]`
- Commit format: conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`)
- Keep commits focused and reversible.
- Rebase on the target branch before opening a PR.

PR checklist:

- What changed and why.
- Tests run and results (name the flavor).
- Risk/impact areas.
- Rollback approach.

## 7. Boundaries and Escalation

### Always

- Prefer existing patterns (Koin modules, `WebexRepository` facade) over introducing new architecture.
- Keep changes minimal for the requested scope.
- Call out assumptions and unknowns explicitly.

### Ask First

- Adding new dependencies or external services.
- Changing SDK flavor wiring or the Webex SDK version.
- Security-sensitive changes (auth, token handling, FedRAMP configuration).
- Any change to Firebase/FCM configuration or foreground-service behavior.

### Never

- Commit secrets, keys, OAuth credentials, or `local.properties` values.
- Bypass required checks by disabling tests or lint.
- Rewrite history on shared branches.
- Change unrelated files "while here" without clear need.

## Where To Go Next

- Documentation index: [`docs/index.md`](docs/index.md)
- Repository architecture: [`docs/architecture.md`](docs/architecture.md)
- Specification index and module registry: [`docs/specs/index.md`](docs/specs/index.md)
- App module spec: [`app/docs/index.md`](app/docs/index.md)
- Machine source of truth: `.sdd/manifest.json`
