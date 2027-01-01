# Conductor

<!-- project-family:start -->
> **Project family:** [OS Apps](https://github.com/alvarovillalbaa#os-apps) · **Area:** iOS
<!-- project-family:end -->

## Agent coordination moved to Smart Agents

The 21 December 2026 decision places new agent-completion work in
[Smart Agents](https://github.com/alvarovillalbaa/smart-agents). Keep one hub
for Claude, Codex, Hermes and OpenClaw. Its
`docs/specs/completion-groups.md` tracks watches, macOS, Windows, LG webOS
and Chrome new tabs. Conductor contributes the idea of freezing a group
and waiting for confirmed outcomes. An estimate, elapsed timer or missing
agent cannot confirm completion.

Keep the native app, existing data and test history here as a reference.
No iOS plans, backups, credentials or notification permissions move to the
hub. Do not add a separate agent connector to the app. Validate new group
behavior in Smart Agents with `npm test`, then check actual delivery on each
target separately. The following sections describe the original iOS source.

A native iOS coordinator for tasks that need to finish together. Define the
tasks and their durations, choose a shared finish time, and Conductor works
backward to show when each task should start.

**Try the scheduling idea from Conductor’s original iOS design.**

[Download the native source ZIP](https://github.com/alvarovillalbaa/conductor/archive/refs/heads/main.zip) · [Offline exercise](docs/launch/index.html) · [Watch the 30-second walkthrough](docs/launch/demo.mp4) · [Five workflows](docs/launch/use-cases.md) · [Contribute](CONTRIBUTING.md) · [MIT](LICENSE)

[![Conductor offline exercise showing how to work backwards from a shared deadline and check whether each task can start on time.](docs/launch/preview.png)](docs/launch/demo.mp4)

**Try the example.** Download [index.html](docs/launch/index.html) using **Download raw file** and open it locally without an account or API key. Both the video and the interactive example show a browser exercise. It uses a fictional clock without starting tasks, delivering reminders or storing plans.

**Source only.** With Xcode 15+, an iOS 17+ SDK and the storage checks satisfied, run `./script/check_native.sh ios-simulator` from the extracted source. This builds an unsigned generic target. It does not install an iOS app. See [development checks](#development-checks).

**Initial native implementation. Forty core tests and an unsigned generic iOS
Simulator build passed in approved CI. The full simulator journey, physical-device
behavior, notifications and distribution remain unverified.**
The later app icon passed its SVG/PNG comparison, metadata checks and
[unsigned asset-catalog compilation](docs/results/2026/10-31/app-icon-build.md).
Its system appearance remains unverified.
This is not a released iOS application.

On 11 November, the actual failure screenshot revealed that a fresh install
entered recovery for its absent workspace file, disabling plan creation. The
[file-store repair](docs/fixes/fresh-install-workspace.md) now confirms filesystem
absence before returning an empty workspace and preserves errors for existing
paths. Seven focused storage regressions passed on macOS in CI. The subsequent
iOS case failed during Xcode app launch before reaching the repaired screen;
the full UI journey remains unverified. Earlier failures and their source seals
are preserved in the [current-toolchain evidence](docs/proposals/ui-current-toolchain.md).

The later [startup investigation](docs/results/2026/11-13/ui-startup.md) retained
two observer repairs and two successful unsigned builds. Post-boot inventory,
source and cleanup queries then timed out before app installation; there is no
new first-screen or UI acceptance. That run's explicit Simulator deletion remains
unverified. Its temporary workflow is disabled and all three task refs are gone.

## Intended workflow

- Save reusable plans with up to 20 tasks, each lasting 1 second to 24 hours.
- Pick a feasible common finish time or the soonest target; confirm each task's
  actual start yourself.
- Start, pause, resume, complete or skip tasks explicitly; inspect late/early
  estimates without silently moving the shared target.
- Keep the current run locally between visits. Plan edits affect future runs.
- Enable optional local reminders in context. In-app cues work without them.
- Export data and retain unread/failed data for recovery.

A timer reaching zero does not mark a physical task complete. Local reminders
depend on iOS permissions/settings and may be delayed or suppressed. There is no
continuous background execution, server, remote push, account, model provider,
collaboration or iCloud sync. Device clock changes affect Date-based estimates.

## Project layout

- `Conductor.xcodeproj`: native iPhone/iPad app project, shared Conductor scheme.
- `App/Conductor`: SwiftUI views, app state, local storage and notification adapter.
- `Sources/ConductorCore`: scheduling/state/validation/codec, Foundation only.
- `Tests/ConductorCoreTests`: authored deterministic core tests.
- `Resources`: app-icon asset catalog, bundle metadata and provisional privacy manifest.
- `artwork/app-icon.svg`: editable original icon; `script/render_app_icon.py`
  exports its opaque 1024-square PNG using Python's standard library.

The app links the local Swift package; there are no external package dependencies.
The default bundle ID is `com.alvarovillalbaa.Conductor`. No Apple team or signing
identity is embedded. An Expo account is not used.

## Development checks

Use Xcode 15 or newer with an iOS 17+ SDK. Open `Conductor.xcodeproj` and select an
appropriate simulator for manual development. Respect the local Storage Guard
before native builds/tests; never delete unrelated data to bypass it.

```sh
./script/check_native.sh core-tests
./script/check_native.sh ios-simulator
```

The second command builds an unsigned generic Simulator target and never boots
a simulator or launches an app. The Codex action is explicitly a build action.
Physical-device signing, notification delivery and store distribution need their
own account/acceptance steps; no paid enrollment is created by these scripts.
The app-icon source and Xcode resource wiring are prepared. Run
`python3 script/render_app_icon.py --check` to compare the PNG with its SVG
master, or omit `--check` to export changes. Icon compilation passed on Xcode
16.4 / iOS Simulator SDK 18.5 at immutable source
`e278b0798faaea57df97a5d2b63b910340b55e0c`. That asset receipt applies to its pinned
revision; later UI preparation has separate source seals and results. Reproduce
the guarded compilation at the receipt's revision. System appearance, screenshots
and App Store publication remain open.

The current repair was checked at
`cb542661210e28d6b2396cec9f7aa06845c2483a` with Xcode 27.2, iOS Simulator 27.2
and iPhone 17 on arm64. Storage checks use the same Foundation file-store source
in a separate SwiftPM test target. Publication `01acb656` retained that result
without changing its application, package, tests or controller. The later
startup observer has its own exact seals and failures; application/project,
package, resources and test bytes remain unchanged. Reproduce each receipt at
its checked source rather than applying an older seal to this documentation edition.

## Scope and evidence

- [Product brief](docs/specs/product.md)
- [Core/app contract](docs/specs/core-contract.md)
- [Architecture](docs/architecture.md)
- [Prepared native checks](docs/proposals/native-checks.md)
- [Initial source receipt](docs/results/2026/10-27/initial-source.md)
- [Approved native check results](docs/results/2026/10-27/native-checks.md)
- [App-icon source evidence](docs/results/2026/10-28/app-icon.md)
- [App-icon compilation results](docs/results/2026/10-31/app-icon-build.md)
- [UI acceptance status and source contract](docs/proposals/ui-acceptance.md)
- [Fresh-install workspace repair and verification limits](docs/fixes/fresh-install-workspace.md)

This local app needs neither Vercel nor Supabase. Source publication does not
establish working native delivery; the broader all-project goal remains active.
