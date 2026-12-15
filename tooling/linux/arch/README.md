# Arch Linux Packaging (Wayland / Hyprland native)

Builds a native Arch Linux `x86_64` `.pkg.tar.zst` package of **Readest GMod** using Tauri's Wry / WebKitGTK 4.1 runtime (runs natively on Wayland and Hyprland without requiring CEF or XWayland).

## Features
- Registers the Google OAuth reverse-DNS scheme (`x-scheme-handler/com.googleusercontent.apps.<id>`) in `/usr/share/applications/readest-gmod.desktop` so browser redirects route back to `/usr/bin/readest-gmod %U` via D-Bus single-instance (`com.readestgmod.app`).
- Isolated keyring service (`Readest GMod Safe Storage`) via `org.freedesktop.secrets` (`libsecret` / `gnome-keyring`).
- Official in-app updater disabled so upstream Readest cannot overwrite the pacman-managed package.

## Building

1. Prepare and patch a Readest source tree (with `apps/readest-app/out/` built or ready to build via `pnpm`).
2. Run `makepkg`:
   ```bash
   READEST_GMOD_SRC=/path/to/patched/readest \
   READEST_GMOD_SVG_ICON=/path/to/tooling/mod/app-icon.svg \
   makepkg -f
   ```
3. Install with `sudo pacman -U readest-gmod-*.pkg.tar.zst`.

> If using a custom Google OAuth Client ID, update the `x-scheme-handler/com.googleusercontent.apps.<id>` entry in `readest-gmod.desktop` to match your client's reverse-DNS scheme.
