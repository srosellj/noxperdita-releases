# Nox Perdita — downloads

This repository only hosts what the launcher downloads. It has no code.

## Install on Windows

1. Download **[`NoxPerdita-Setup.exe`](https://github.com/srosellj/noxperdita-releases/releases/latest/download/NoxPerdita-Setup.exe)**
   (the same file is in the latest `launcher-v…` release as `NoxPerdita-Setup-vX.Y.Z.exe`;
   [all releases](https://github.com/srosellj/noxperdita-releases/releases)).
2. Windows will show "Windows protected your PC" because the executable is not code-signed
   during the Alpha. Click **More info**, then **Run anyway**.
3. Pick the folder (or keep the one proposed) and finish. No administrator rights needed. The
   setup adds a Start-menu entry and, if you leave the box ticked, a desktop shortcut.
4. Start **Nox Perdita**. The launcher downloads the client and the game data (~1.2 GB the first
   time; afterwards only what changed) and the button turns into **Play**.

The launcher keeps itself, the client and the data up to date on every start. There is nothing to
accept: the shard only admits the current build.

### Without the installer

If you prefer a bare executable, download `NoxPerdita.exe` from the same release and run it
from wherever you like; it asks for the folder on first start. The SmartScreen click-through is
the same. This is also the file the launcher uses to update itself, so an installed launcher never
needs a new setup.

### Uninstall

**Settings → Apps → Nox Perdita → Uninstall.** It asks whether to delete the downloaded client and
data too (~1.2 GB); if you keep them, reinstalling into the same folder reuses them.

## Install on Linux

Ubuntu 22.04 or later, Fedora and Arch, x86-64 (Intel/AMD). Steam Deck works in desktop mode, not in game mode.

1. Download **[`NoxPerdita.AppImage`](https://github.com/srosellj/noxperdita-releases/releases/latest/download/NoxPerdita.AppImage)**
   (also in the latest `launcher-v…` release, next to `NoxPerdita.AppImage.sha256`).
2. Make it executable: `chmod +x NoxPerdita.AppImage`, or right-click it in your file manager and
   allow executing it. Then open it.
3. On first run it moves itself to `~/Applications` and adds **Nox Perdita** to your application menu.
   It proposes to install the game in `~/.local/share/Nox Perdita`: press **Continue**, or change the
   folder first. It then downloads the client and the game data (~1.2 GB the first time; afterwards
   only what changed) and the button turns into **Play**.

You do not need to install Mono or `libfuse2`: everything the client needs comes with it. The launcher
keeps itself, the client and the data up to date on every start.

There is no uninstall button yet. To remove everything by hand, delete:

- `~/Applications/NoxPerdita.AppImage`
- `~/.local/share/applications/noxperdita.desktop` (the menu entry)
- `~/.local/share/icons/hicolor/256x256/apps/noxperdita.png` (its icon)
- `~/.local/share/Nox Perdita` (the launcher's settings and log)
- the game folder, if you chose another one than the proposed.

## Something went wrong

Click **Open log** in the launcher and attach `launcher.log` to your report. If the launcher
cannot reach the update server, it still lets you play the version you already have.

On Linux, if the AppImage does not start on a minimal install, install your distribution's `fuse3`
package (it provides `fusermount3`) and try again.
