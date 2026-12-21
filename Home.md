Welcome to the FaceShip-Android wiki!

FaceShip Android is a fork of [FaceShip](https://github.com/tangerineturtle1/FaceShip), the Rust recompilation of Super Mario Galaxy 2. Upstream runs on Windows, Linux and macOS with a desktop launcher. This fork keeps all of it and adds an Android build and an Android app built around the AYN Thor's two screens. Releases: [Releases page](https://github.com/BrianJr03/FaceShip-Android/releases).

**Nothing from the game is in this repo or in the APK.** Every player builds the game from their own disc.

## What the Android port adds

### Running the game on Android

| Feature | Upstream | Android port |
|---|---|---|
| Platforms | Windows, Linux, macOS | Adds Android (arm64, Android 13 or newer) |
| How the game starts | A desktop program | A library (`libmain.so`) started by SDL's Android activity, in its own process |
| Android paths and settings | No | `--android-home`, `--android-env KEY=VALUE`, game files in the app's own folder |
| Adreno driver bugs | Fixed (contributed from this fork) | Same code, shared with upstream |
| Custom Vulkan drivers | No | Mesa Turnip built from source, loaded through libadrenotools |
| Rotated screens | No | Handles a screen the system rotates, like the Thor's top screen |
| `--no-mods` | No | Starts once without mods; the log lists the mods applied |
| Crash reports | Name the faulting file on Linux | Also on Android, with Android's own crash details |
| Frame cap default | Monitor on Linux | Monitor on Android too (measured on the Thor) |
| Frame pacing probes | On for macOS and Linux | A switch on Android, off by default |

### Getting the game onto the phone

| Feature | Upstream | Android port |
|---|---|---|
| Extract a disc image | In the launcher | On the phone too: RVZ and WIA as they are, ISO, WBFS and CISO with your own key file |
| Building the game | On your PC | Same, plus `android/make-game-bundle.sh`: one zip with the game files, the game library and optionally the HD pack |
| Import | Not needed | Import game bundle in one step: checked first, can be canceled, nothing changes if it fails |
| Game library | Not needed | Importable on its own, checked before use, with a version stamp that refuses a library built for another app version |
| First launch | Desktop setup program | A setup checklist with three ways in, and Play reads Set up the game until it's done |
| Files copied over USB or adb | Not an issue | The app takes over saves and settings copied in that way so it can write them |

### The app (instead of the desktop launcher)

| Feature | Upstream launcher | Android port |
|---|---|---|
| Built for | Mouse and keyboard | Gamepad first, touch second |
| Two screens | No | Top screen: the game card, Play, Mods and your mods. Bottom screen: a control deck with Loadout, Discover and Settings (L1 and R1) |
| One screen | One window | The deck docks as a side rail |
| Loadout | Mods list | The game on top with Play and Mods, your mods below, named loadouts, turn on and reorder by gamepad or drag |
| Discover (GameBanana) | Browse and install (same code) | Plus: says when a mod isn't Riivolution before you download it, a Riivolution only filter, picks a mod's main file, updates in place |
| Mod formats | zip, 7z (same code) | Adds rar (libarchive) |
| During play | Desktop window | The bottom screen shows the mods in this run, time played, Report a problem and Quit to mods; with one screen, a pause button |
| After a crash | Crash report | A crash card suggests the likely mod and offers to play once without mods |
| Themes | One look | Observatory, Dawn, Deep space, OLED black, and Galaxy |
| Galaxy theme | No | Its logo, sky, Starship and Star Pointer come from your own game files, on your device only |
| Home ship | No | The Starship on Home: three sizes, drag to move |
| Full screen | Desktop window | System bars hidden |
| Settings | In the launcher | Game files and HD pack status, Vulkan driver, crash reports, themes, second screen, Star Pointer, open source licenses |

### Releases and safety

| Feature | Upstream | Android port |
|---|---|---|
| Releases | Desktop builds | Signed APKs built in CI |
| Release checks | Not needed | The build fails if the APK holds the game library or art from the game; the signature is verified; R8 keeps the APK near 11 MB |
| License notices | Not in the app | 239 components in Settings > About, generated at build time |
| Game art in the repo | Not allowed | Same rule, with ignore rules and a release check |

## Shared with upstream

The recompiled game and renderer, the settings file format, mod installing and GameBanana (the app runs upstream's own code), and the HD pack format. Android-only code sits behind Android checks, so desktop builds behave exactly like upstream's.

## Still only in this fork

Driver loading, the rotated swapchain, the Android build and `--no-mods` wait on upstream's answer in [issue #63](https://github.com/tangerineturtle1/Faceship/issues/63). The Android app itself stays in this fork.
