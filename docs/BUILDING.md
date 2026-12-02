# Building Emerald Tablet

These are the developer build steps. Players can install the published IPA as
described in the [README](../README.md#get-emerald-tablet).

The source builds a self-contained arm64 macOS app plus one arm64 iOS/iPadOS
target with a minimum iOS version of 15.0.

## Requirements

- a Mac with full Xcode and its command-line tools
- CMake 3.25+ and Ninja
- an Apple ID configured in Xcode for a physical-device build
- your own legally obtained copy of the **1999 Pharaoh + Cleopatra** release

Clone the complete source tree:

```sh
git clone --recurse-submodules https://github.com/chrissotraidis/emeraldtablet.git
cd emeraldtablet
scripts/apply-patches.sh
```

## Apple Silicon Mac

```sh
scripts/build-macos.sh
scripts/audit-macos-app.sh build/macos/akhenaten.app
open build/macos/akhenaten.app
```

Select your Pharaoh + Cleopatra installation folder when prompted. The Mac
build uses ordinary mouse and keyboard controls and does not include the
iPad-only Pencil, touch, document-picker, or native three-dot menu paths.

See the complete [macOS guide](INSTALL_MACOS.md) for prerequisites, launch
options, data setup, and package verification.

## iPhone or iPad Simulator

```sh
scripts/build-ios-sim.sh
scripts/audit-ios-app.sh \
  build/ios-sim/RelWithDebInfo-iphonesimulator/akhenaten.app
```

Boot exactly one Simulator, then install and launch the app:

```sh
xcrun simctl boot "<UDID>"
xcrun simctl install "<UDID>" \
  build/ios-sim/RelWithDebInfo-iphonesimulator/akhenaten.app
xcrun simctl launch "<UDID>" mt.dalerank.akhenaten
```

Simulator builds need no signing and are for development and UI testing.
Simulator evidence is not physical-device acceptance.

## Physical iPhone or iPad

Set `IOS_PROVISIONING_PROFILE` and `IOS_CODE_SIGN_IDENTITY`, then run:

```sh
scripts/build-ios-device.sh
```

The development app installs in place, so the measured update path preserves
the app's Documents and preferences. Never uninstall the app or remove its
content when you are trying to preserve imported data or saves. iPad is the
physically tested experience, and iPhone remains a smaller-screen preview.
Follow the [iOS installation guide](INSTALL_IPA.md) for signing, sideloading,
and backup details.

## Reproducible and data-free

```mermaid
flowchart LR
    A["Emerald Tablet scripts"] --> B["Pinned Akhenaten source"]
    B --> C["Ordered Apple patches"]
    C --> D["Mac or iOS app"]
    E["Your Pharaoh + Cleopatra folder"] --> F["Local app storage"]
    D --> G["Native game launch"]
    F --> G
```

Akhenaten is pinned at
`38cb947ead3895408ea32f74fda6e37921a42bd3`. The Apple work is maintained as
20 ordered patches under [`patches/akhenaten/`](../patches/akhenaten/), rather
than as an opaque edited engine checkout. Run the safety gate before every
commit or package:

```sh
scripts/check-repo-safety.sh
```

The build never reads game data from `ref/`, and generated apps and packages
remain ignored. Repository and package audits reject original game data, saves,
generated apps, signing material, and private evidence. The public IPA is an unsigned iPhoneOS package for personal
re-signing, not an App Store or TestFlight artifact. Packaging and publication
gates are in the [release checklist](RELEASE_CHECKLIST.md).

## Validation and troubleshooting

- Full iOS Simulator rebuilds can take 30 to 45 minutes. For source-only
  iteration, use `cmake --build build/ios-sim --config RelWithDebInfo`.
- If a pinned dependency download fails, restore network access and retry. A
  mismatched archive is rejected.
- If the engine checkout no longer matches the patch queue, reconstruct it
  with `git submodule update --init --force engines/akhenaten` followed by
  `scripts/apply-patches.sh`.
- Keep exactly one Simulator booted during validation.
- Run `scripts/run-macos-hermetic.sh` for the engine suite and read the current
  expected boundary in `STATE.md`. Do not convert known failures into passes.
- Use `scripts/audit-upstream-patches.sh /path/to/Akhenaten <ref>` to measure
  the ordered queue against another upstream revision without changing the
  pinned checkout.

The expanded hermetic suite reports `195 passed, 2 failed`. The two failures
are documented upstream timing-sensitive kingdom-favour tests, and all three
downstream synthetic regression tests pass. Build, install, process, render,
gameplay, input, audio, save, and lifecycle evidence are tracked separately in
[STATE.md](../STATE.md) and [`docs/validation/`](validation/).

## Project map

| Path | Purpose |
|---|---|
| [`patches/akhenaten/`](../patches/akhenaten/) | Ordered Apple and compatibility changes applied to the pinned engine |
| [`scripts/`](../scripts/) | Build, audit, package, patch, and safety automation |
| [`docs/INSTALL_MACOS.md`](INSTALL_MACOS.md) | Complete Apple Silicon Mac setup |
| [`docs/INSTALL_IPA.md`](INSTALL_IPA.md) | iOS signing, installation, and preservation guidance |
| [`docs/CONTROLS.md`](CONTROLS.md) | Touch and Apple Pencil controls |
| [`docs/COMPATIBILITY.md`](COMPATIBILITY.md) | Measured game, map, and save boundary |
| [`docs/RELEASE_CHECKLIST.md`](RELEASE_CHECKLIST.md) | Source and binary publication gates |
| [`docs/UPSTREAM_SYNC.md`](UPSTREAM_SYNC.md) | Patch ownership and upstream drift policy |
| [`docs/validation/`](validation/) | Evidence summaries, with private captures excluded |
| [`STATE.md`](../STATE.md) | Current gate status and experiment ledger |
| [`RIGHTS_AND_LICENSES.md`](../RIGHTS_AND_LICENSES.md) | Rights, licensing, and distribution boundary |

The README gameplay image was captured from the accepted physical-iPad build on
August 24, 2026. Its original game data was supplied locally and is not part of
this repository.
