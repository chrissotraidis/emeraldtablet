# Emerald Tablet

<p align="center">
  <img src="assets/ios/AppIcon.png" width="128" height="128" alt="Emerald Tablet app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 15+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="Apple Silicon macOS 11.7+" src="https://img.shields.io/badge/macOS-Apple%20Silicon%2011.7%2B-0A84FF?logo=apple">
  <img alt="Powered by Akhenaten" src="https://img.shields.io/badge/engine-Akhenaten-8B5A2B">
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Pharaoh data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Emerald Tablet setup in PadMint" src="https://img.shields.io/badge/PadMint-guided%20setup-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the Emerald Tablet Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Pharaoh + Cleopatra on iPad, iPhone and Apple Silicon Mac, powered by the open-source Akhenaten engine.**
Emerald Tablet brings the original 1999 *Pharaoh + Cleopatra* to Apple devices
with touch navigation, Apple Pencil construction, crisp scaling, native
game-speed controls and a small persistent controls menu. Landscape iPadOS is
the primary experience. The same source also builds for iPhone and Apple
Silicon Mac.

The game runs on [Akhenaten](https://github.com/dalerank/Akhenaten) by dalerank
and contributors, which reimplements the game's runtime and reads the original
data files. Emerald Tablet provides the Apple integration as an ordered patch
queue on a pinned Akhenaten revision, plus tests and build scripts. It contains
no Pharaoh, Cleopatra, saved games or other original game data. Supply your own
legally obtained copy.

> [!IMPORTANT]
> Emerald Tablet is a **developer preview**. The accepted physical-iPad build
> can navigate, construct one- and multi-tile buildings, cancel build tools,
> adjust game speed and save. Physical-iPhone testing, audible-output and
> interruption checks, long-session performance and broad campaign acceptance
> remain open. There is no App Store listing or public TestFlight.

> [!NOTE]
> **AI disclosure:** Emerald Tablet uses substantial AI assistance for code,
> tests, documentation, debugging and maintenance. Some support replies and
> maintenance tasks are automated. There is no audited percentage of
> AI-generated code. Build, test and device records describe what was checked.
> This disclosure concerns Emerald Tablet's workflow, not the authorship of its
> upstream projects.

![Emerald Tablet running Pharaoh and Cleopatra on a physical iPad](assets/screenshots/emerald-tablet-gameplay-ipad.png)

<a id="get-started"></a>
## Get Emerald Tablet

The IPA on the [releases page](https://github.com/chrissotraidis/emeraldtablet/releases)
contains no game data, so no build is needed. You add your own game files in the
app. [PadMint](https://github.com/chrissotraidis/padmint) lists Emerald Tablet
with the same steps.

You need your own copy of the original **1999 *Pharaoh + Cleopatra*** release,
for example from [Steam](https://store.steampowered.com/app/564530/Pharaoh__Cleopatra/)
or [GOG](https://www.gog.com/en/game/pharaoh_cleopatra). *Pharaoh: A New Era* is
a different game and its files don't work. The installation folder must contain
at least `campaign.txt` and `Data/`.

1. Download `EmeraldTablet-0.1.1-preview.4-unsigned.ipa` from
   [0.1.1 Preview 4](https://github.com/chrissotraidis/emeraldtablet/releases/tag/v0.1.1-preview.4)
   and check it against the SHA-256 file beside it.
2. Install it with AltStore Classic, SideStore or Sideloadly, signed with your
   own Apple ID. AltStore PAL can't install it.
3. Open Emerald Tablet. At **Game Data Required**, choose your Pharaoh +
   Cleopatra installation folder in the Files picker, and keep the app open
   while it checks the folder and copies it. The copy is staged before it
   replaces any existing data.
4. Start with **Play Pharaoh/Cleopatra → Create Family → Begin Family History
   → Predynastic → Nubt**. **⋮ → Touch help** shows this route and the gestures
   at any time.

Your imported files and saves stay in the app's Files-visible Documents
folder. The [iOS installation guide](docs/INSTALL_IPA.md) covers signing,
refreshing and backups.

**Updating:** install the new IPA over the old one with the same Apple ID.
Don't uninstall the app or remove its content, because that can delete your
imported data and saves. Back up the Documents folder before changing signing
identities or using a tool whose update behavior you haven't checked.

**Mac:** there is no Mac download yet. The self-contained Apple Silicon app
builds from source ([build instructions](docs/BUILDING.md)) and asks for your
Pharaoh + Cleopatra folder on first launch. It uses ordinary mouse and keyboard
controls. See the [macOS guide](docs/INSTALL_MACOS.md).

## Current status

Emerald Tablet **0.1.1 Preview 3** (build 7) is the current release. It shows
the game the right way up and full screen when iPadOS puts it on a TV or monitor
as an extended display. A build of this release was played on an iPad Pro over a
TV in November 2026, where the main menu loaded correctly.

A signed development build has been installed in place and played on a
12.9-inch iPad Pro (6th generation) running iPadOS 26.6. That hands-on pass
covers Apple Pencil movement, long-press construction cancellation, game-speed
controls with a visible percentage, placing a Hunting Lodge, Road, Granary and
Bazaar, and the Save Game flow. Existing saves and preferences were preserved
byte for byte across the update.

| Area | Current result |
|---|---|
| Game setup | The Files picker imports your folder through a staged, validated copy |
| Rendering | Full-screen Metal-backed city rendering. iPad mini, 11-inch and 13-inch layouts measured in the Simulator |
| Touch and Pencil | Pan, zoom, selection, construction, cancellation, native controls and a separate Pencil mode |
| Maps | 22 of 22 sampled early, middle, late, Cleopatra and custom maps load. Not every mission has been played through |
| Saves | Akhenaten format-189 saves load across Mac and iOS. Background autosave and in-place preservation are implemented |
| Still open | Physical iPhone, audible output on each audio route, interruption recovery, long sessions and complete campaigns |

Two tested original-1999 saves were unsuitable for play, so native Akhenaten
saves are the supported path. See [compatibility](docs/COMPATIBILITY.md),
[project status](STATE.md) and the [validation records](docs/validation/).

## Frequently asked questions

<details>
<summary><strong>Where is the IPA?</strong></summary>

On the [releases page](https://github.com/chrissotraidis/emeraldtablet/releases).
It is an unsigned arm64 iPhone and iPad package for personal re-signing. It
contains no game data and isn't an App Store, TestFlight or AltStore PAL release.

</details>

<details>
<summary><strong>Does this repository include Pharaoh or Cleopatra?</strong></summary>

No. Provide your own legally obtained installation. Don't open issues requesting
game data, saved games, extracted assets or download links.

</details>

<details>
<summary><strong>Is Emerald Tablet an emulator?</strong></summary>

No. Emerald Tablet is a native Apple wrapper around the open-source Akhenaten
engine. Akhenaten reimplements the game runtime but still needs the original
Pharaoh + Cleopatra data files.

</details>

<details>
<summary><strong>Which version of Pharaoh do I need?</strong></summary>

The original 1999 *Pharaoh + Cleopatra* release. *Pharaoh: A New Era* is a
different game and its files aren't compatible.

</details>

<details>
<summary><strong>How do touch and Apple Pencil controls work?</strong></summary>

Tap to select or place, drag with one finger or the Pencil to pan, and pinch to
zoom. **Options → Pencil mode ON** makes the Pencil select and place while
fingers only navigate. The native **⋮** menu pauses, changes speed, cancels a
build tool, toggles crisp scaling and opens game options and help. See the full
[touch and Pencil controls](docs/CONTROLS.md).

</details>

<details>
<summary><strong>How do I stop placing roads or buildings?</strong></summary>

Long press the map, use a deliberate two-finger tap, tap the already-selected
tool again with Apple Pencil, or choose **⋮ → Cancel build tool**. All four
clear the active construction action.

</details>

<details>
<summary><strong>How do I see or change game speed?</strong></summary>

Open the native **⋮** menu. It shows the current speed as a percentage and has
repeatable **Speed −** and **Speed +** controls.

</details>

<details>
<summary><strong>Will my saves survive an update?</strong></summary>

They survived the measured in-place physical-iPad updates byte for byte. Every
sideloading tool or signing-identity change isn't guaranteed safe. Back up the
Files-visible Documents folder, install in place, and don't uninstall or remove
existing content when your saves matter.

</details>

<details>
<summary><strong>Can I load original 1999 save files?</strong></summary>

Akhenaten can parse some original saves, but Emerald Tablet doesn't claim broad
playable compatibility. Both private legacy saves used in testing showed serious
simulation or routing problems. Use Akhenaten's format-189 saves for supported
play and keep irreplaceable originals backed up.

</details>

<details>
<summary><strong>Does audio work?</strong></summary>

Audio starts and plays on the Mac, and the physical iPad build reaches the
expected audio-engine paths. Audible output from the intended physical route,
headphones, Bluetooth and interruption recovery still need a complete hands-on
pass, so they aren't claimed yet.

</details>

<details>
<summary><strong>Is this an App Store or TestFlight release?</strong></summary>

No. App Store, TestFlight, AltStore PAL and other hosted binary channels are
separate release projects with their own signing, policy, rights and review
requirements.

</details>

## Report a problem

[Open an issue](https://github.com/chrissotraidis/emeraldtablet/issues) with
your device and OS version, the Emerald Tablet version, how you installed it,
the screen or map where it happened and the steps that led to it. A screenshot
helps with display problems.

Never upload or link original game data, saved games, extracted assets, signing
certificates or provisioning profiles.

## Build and contribute

Development uses a Mac with full Xcode, CMake 3.25+ and Ninja. Akhenaten is a
pinned submodule, and the Apple changes live as ordered patches in
[`patches/akhenaten/`](patches/akhenaten/). In a clean checkout:

```sh
git clone --recurse-submodules https://github.com/chrissotraidis/emeraldtablet.git
cd emeraldtablet
scripts/apply-patches.sh
scripts/check-repo-safety.sh
```

[Build instructions](docs/BUILDING.md) · [iOS install and signing](docs/INSTALL_IPA.md) ·
[macOS guide](docs/INSTALL_MACOS.md) · [Upstream sync](docs/UPSTREAM_SYNC.md) ·
[Release checklist](docs/RELEASE_CHECKLIST.md) · [Project status](STATE.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for Emerald Tablet and its sibling projects, such as KartPad, BlueWake
and MeleePad. Ask about setup and installing, share how it runs on your device,
and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/emeraldtablet/issues)
with your device, its OS version and the steps that led to it.

## License

Akhenaten and the Emerald Tablet engine modifications are distributed under
the [GNU Affero General Public License v3.0](LICENSE). Each dependency retains
its own copyright and license. See the complete
[rights and licensing boundary](RIGHTS_AND_LICENSES.md) and
[third-party notices](THIRD_PARTY_NOTICES.md).

## Legal

Emerald Tablet is an unofficial community project. It is not affiliated with
or endorsed by Activision, Impressions Games, or the Akhenaten, Julius, or
Augustus projects. Pharaoh, Cleopatra, and related copyrights and trademarks
belong to their respective owners. Nothing in Emerald Tablet grants access to
the original game files or replaces a lawful copy of the original game.
