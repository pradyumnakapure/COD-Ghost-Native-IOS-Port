# Ghosts on iPhone (PDS Native Port)

An unofficial iPhone port of the *Call of Duty: Ghosts* **campaign**, built on
[yassinsolim/ghosts-recomp](https://github.com/yassinsolim/ghosts-recomp) and
made from your own Xbox 360 discs.

For full information and upcoming updates, game files [join my Telegram channel](https://t.me/iloadersupport).


> **No game files here.** This repository holds no game data and no code made
> from it, and there is no IPA to download. A built app contains the game's
> code: **do not share it**. Not affiliated with or endorsed by Activision,
> Infinity Ward, Microsoft or Apple.

## Features

- A launcher with Low end, Balanced and Best presets
- Picture quality (Normal or 2x), 3D resolution (720p to 360p), 30/60 fps,
  shadows, depth of field, anti-aliasing, texture filtering, sharpening
- Stretch to full screen, field of view, FPS counter
- Touch controls with a layout editor (move, resize, hide, opacity, reset)
- Physical controllers: the touch pad steps aside while one is connected
- Optional single-player cheats: unlimited health, no reload

## Tested

Only on an iPhone 16 Pro Max. The app needs iOS 18 or later. The 2x option is
new and has not been measured on a phone. Some objects may appear a moment late
in a new area; **New graphics: Complete** trades that for short freezes.

## Building (on Windows, no Mac)

You need: your two Ghosts discs, LLVM, CMake, Ninja, Python, an iPhoneOS SDK,
SDL 3.5 built for iOS in `third_party/sdl3-ios`, MoltenVK 1.4.1 in
`third_party/moltenvk-ios`, and the signing and packing helpers of an NXNative
release (used by `tools/package_ios.py`). These are not included.

1. Follow the main [README](../README.md) to generate `ppc_ghosts/` from your
   own discs.
2. Make the Apple copy of that code:

       python tools/ios_ppc.py ppc_ghosts ppc_ghosts_ios

3. Configure and build:

       cmake -S . -B out/build-ios -G Ninja -DCMAKE_TOOLCHAIN_FILE=cmake/ios.cmake -DCMAKE_BUILD_TYPE=Release -DMW2_TITLE=ghosts -DIOS_SDK=<path to iPhoneOS.sdk>
       ninja -C out/build-ios mw2

4. Package (the icon folder holds your own `AppIcon*.png` files):

       python tools/package_ios.py --out out/ipa/Ghosts.ipa --icons <icon folder> --nxnative <NXNative release folder>

## Installing

1. Sideload your IPA with your usual tool and your own Apple ID.
2. In the app's folder (Files, or your computer), add `game/` (the game disc's
   files) and `install/` (the install disc's files).
3. Open the app, pick your settings and tap **PLAY**.

## Credits and licence

The runtime is [ghosts-recomp](https://github.com/yassinsolim/ghosts-recomp) by
its authors, itself built on MW2 Recompiled, with
[XenonRecomp](https://github.com/hedge-dev/XenonRecomp) doing the
recompilation. SDL, MoltenVK and FFmpeg have their own licences. GPL-3.0, as
upstream: see [LICENSE](../LICENSE).
