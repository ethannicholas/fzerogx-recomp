# Installing F-Zero GX Recomp on Apple Vision Pro

A static recompilation of F-Zero GX (GameCube, 2003) to native code, playing standalone on the headset in a full immersive space. It's built on [gcn-recomp](https://github.com/ethannicholas/gcn-recomp), with OpenGL ES on Metal through ANGLE.

## Requirements

- A Mac with Apple silicon and Xcode 26 (with the visionOS SDK) installed at `/Applications/Xcode.app`
- Homebrew tools: `brew install cmake ninja sdl2 python`
- Apple Vision Pro on visionOS 26 or later, paired with the Mac (Xcode → Window → Devices and Simulators) and in developer mode (Settings → Privacy & Security → Developer Mode)
- An Apple developer account signed in to Xcode, and your team ID (Xcode → Settings → Accounts, or Membership on developer.apple.com). A paid Apple Developer Program membership is the safe choice: the app uses the Extended Virtual Addressing capability, which a free account may not be able to sign. If a free account does sign it, the app has to be reinstalled every 7 days.
- Your own copy of F-Zero GX for the GameCube, and its disc image (see Game files)
- A gamepad (Xbox, PlayStation or MFi) or PlayStation VR2 Sense controllers
- A few GB free on the Mac for the build and ANGLE's sources

## Game files

You need to supply your own game files, legally obtained from a copy you own. This repository contains none.

- A disc image of the North American release, disc ID `GFZE01`, as an uncompressed `.iso` or a `.ciso`. No other region or version builds.
- Put it in `rom/` at the root of the checkout (for example `rom/game.iso`). The build uses the first `.iso` or `.ciso` it finds there. It must be there before the first build (see Build, step 3).
- The build checks the executable inside the image against SHA-1 `421c88106697d3275a3fc26fb7a01bf6d816b271` and stops with an error if it doesn't match.
- Don't share the image, anything the build extracts from it (`build/main.dol`, `build/rels/`), the generated code (`build/gen/`), built apps or memory cards: all of them contain or derive from the game.

## Build

Start from a checkout of this repository. (The AVP Ports Index gives players a command that clones this repo at the exact commit it scanned, with submodules, so these steps should work from any existing checkout.)

1. If the `gcn-recomp` folder is empty, run `git submodule update --init` (the build scripts also do this).
2. Build the desktop version first, from the repository root:

   ```sh
   ./build.sh
   ```

   The game assembles one of its modules in memory at boot, and the first desktop build runs the game briefly to capture it. The Vision Pro build takes it from there.
3. Use a bundle ID of your own. `com.ethannicholas.fzerogx` is registered to the developer's team, so Xcode can't make a profile for it on yours. Change it in two places to the same value, for example `com.yourname.fzerogx`:
   - `CMakeLists.txt`: the `VISIONOS_BUNDLE_ID` line
   - `build-visionos.sh`: the `BUNDLE=` line (used to copy the disc image into the app)
4. Make sure Xcode has the visionOS platform for its SDK:

   ```sh
   xcodebuild -downloadPlatform visionOS
   ```

5. With the headset paired, unlocked and nearby, build, install and copy the disc image in one go:

   ```sh
   GCN_APPLE_TEAM=<your team id> ./build-visionos.sh --install --push-image
   ```

   The first run builds ANGLE from WebKit's sources (a few minutes) and configures the project with the team you give it. Set `GCN_APPLE_TEAM` on that first run: without it the script falls back to the developer's own team, and a later run doesn't reconfigure. To change team or bundle ID afterwards, delete the `build-visionos/` folder and run it again. If more than one device is paired, name the headset with `GCN_DEVICE=<device id>`.

## Install on Apple Vision Pro

1. `--install` installs the app on the paired headset. Without a paid team, trust your developer profile first under Settings → General → VPN & Device Management.
2. `--push-image` copies the disc image into the app's Documents folder. It runs at about 3 MB/s over Wi-Fi, so it takes several minutes. Instead, you can skip it and choose the image from the Files app in the app's launcher window.
3. Open **F-Zero GX Recomp**. The game runs in a full immersive space; leaving the space closes the app.

The memory card, the shader cache, `vr.txt` and `log.txt` live in the app's folder, which the Files app shows under *On My Apple Vision Pro*. Never pass `--remove-existing-content true` to `devicectl device copy to` for this app: it empties the whole app folder, your disc image and memory card included.

## Controls and known issues

- Gamepad: the desktop layout (left stick steers, triggers are L/R, right shoulder is Z). Clicking the right stick in a race switches the cockpit view on and off.
- PlayStation VR2 Sense: as on the Quest. The two face buttons on each hand are A and B (right) and X and Y (left), the right grip is Z, the triggers are L and R, the left menu button is Start, and the left stick with the left grip held is the D-pad.
- Menus and course flyovers show on a flat screen in front of you; a race is all around you in stereo.
- `vr.txt` in the app's folder tunes the view (see the README's "Tuning the VR view"); `render_quality` (0 to 1) sets the pixels per eye.
- A console reset ends the app, since visionOS gives it no way to relaunch itself. Open it again.
- If a disc image copy is stopped part way, later copies can hang until you run `killall CoreDeviceService` on the Mac.
