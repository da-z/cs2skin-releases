# CS2 Skin Tester

Try any CS2 skin on any weapon before buying it. CS2 Skin Tester is a desktop app for **Linux x86_64 only** and works
with the native Linux version of CS2. There is no Windows or macOS version.

The app is written in [Blood](https://blood-lang.org). You pick weapon skins, knives, gloves, agents and their patches,
stickers, charms, and a music kit in the app. While CS2 is running, the app writes your choices into the game's memory.
Only you see them, on your own computer.

![CS2 Skin Tester listing AK-47 skins, with Fire Serpent selected](screenshot.png)

## Read this first

This app is **only for testing, on local servers and workshop maps**.

Using a skin changer is **against Valve's rules**. You risk a VAC ban or an account ban. The app does not prevent you
from joining other servers.

This project is not affiliated with or endorsed by Valve. You use it at your own risk.

Valve's terms:

- [Steam Subscriber Agreement](https://store.steampowered.com/subscriber_agreement/)
- [Steam Online Conduct rules](https://store.steampowered.com/online_conduct/)

The app does not modify any game files on disk. It writes into the running game's memory and runs a small piece of
injected code inside the game process. Starting CS2 with the `-insecure` launch option disables VAC for that session and
keeps you off VAC-secured servers, but it is not a guarantee against a ban.

## Screenshots

| Loadout | Finish and stickers |
| --- | --- |
| ![Loadout with Desert Eagle Printstream, AK-47 Fire Serpent and AWP Gunnir](screenshots/loadout.png) | ![Finish page for AK-47 Fire Serpent with wear, seed, StatTrak, name tag and sticker slots](screenshots/stickers.png) |
| **Agent patches** | **Music kit previews** |
| ![Agent (CT) Customize screen with three patch slots](screenshots/agent-patches.png) | ![Music kit browser with MVP 1/MVP 2 and MVP 1/MVP 2/MVP 3 listen buttons, MVP 2 playing](screenshots/music-previews.png) |
| **Dark theme** | |
| ![AK-47 skin browser in the dark theme](screenshots/dark.png) | |

## Install

1. Download the `.AppImage` file from the [releases page](https://github.com/da-z/cs2skin-releases/releases/latest).
2. Make it executable and run it:

   ```sh
   chmod +x CS2_Skin_Tester-*-x86_64.AppImage
   ./CS2_Skin_Tester-*-x86_64.AppImage
   ```

There is no installer: the AppImage file is the whole app. To uninstall it, delete that file. To also remove your saved
loadout and cached data, delete `~/.config/cs2skin` and `~/.cache/cs2skin`.

## Requirements

- **Linux on x86_64** with glibc 2.38 or newer (Ubuntu 24.04 or newer, Debian 13 or newer, Fedora 39 or newer, or Arch
  Linux).
- **A Wayland session.** The app has no X11 support. On X11, it prints `the window could not be made` and exits.
- **The native Linux version of CS2**, not the Windows version running under Proton.
- **A working Vulkan driver** for the bundled wgpu renderer.
- **FUSE** (`fusermount3` or `fusermount`), which AppImages need to mount. Without FUSE, run the AppImage with
  `--appimage-extract-and-run`. That option unpacks the app into your temporary folder and may leave it there.
- **Standard Linux desktop libraries:** Wayland client, xkbcommon, XCB (with xcb-randr), Fontconfig, FreeType, HarfBuzz,
  and their usual dependencies (libpng, zlib, GLib, expat, ffi, Xau, Xdmcp, graphite2, bzip2, brotli). The AppImage
  bundles wgpu-native, the a2x files, and the item lists.
- **For the MVP anthem preview:** one of `mpg123`, `mpv`, or `ffplay` on your PATH. Without one, the warning line says
  what is missing.
- **An internet connection (optional)** for downloading preview images as you browse and refreshing item lists; keep
  `curl` on your PATH for that. Offline, the app still works using bundled item lists, but rows show empty image
  frames. Downloads use HTTPS and connect only to `community.akamai.steamstatic.com` and `cdn.steamstatic.com`
  (images) and `raw.githubusercontent.com` (item lists and some images).

### Permission to write to the game

The app writes to CS2 through `/proc/<pid>/mem` as the same user running the game. A Linux security setting called Yama
(`kernel.yama.ptrace_scope`) can block this. If the status line reports `open /proc/…/mem: Permission denied`, check the
current value:

```sh
sysctl kernel.yama.ptrace_scope
```

To allow memory access until the next reboot, run `sudo sysctl kernel.yama.ptrace_scope=0`. Because this lets any
program under your user account read and write the memory of your other programs, restore the previous value when you
are done.
