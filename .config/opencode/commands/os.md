---
description: Context about this Ubuntu + Nix hybrid workstation (stacks, ABI, audio, Wayland, GPU)
---

<context>
## Machine
- Ubuntu 22.04.5 LTS (jammy), kernel 6.8, x86_64. There is no NixOS: no `/etc/nixos`, `/run/current-system`, or `nixos-rebuild`; Nix is only a package manager and per-user profile on top of Ubuntu.
- Corporate laptop: Azure AD joined via SSSD. The user is `gmi4hc` (uid 1956446726, groups include sudo/docker/libvirt); there is no `/etc/passwd` entry. Use `getent passwd "$(id -u)"`, not `/etc/passwd` parsing.
- Display: GDM -> `/usr/share/wayland-sessions/hyprland.desktop` -> `~/.local/bin/wrapped-hyprland` -> `nixGL` -> `~/.nix-profile/bin/start-hyprland` -> Hyprland 0.56.2. Session is Wayland (`XDG_SESSION_TYPE=wayland`, `WAYLAND_DISPLAY=wayland-1`, `XDG_CURRENT_DESKTOP=Hyprland`).
- Network: `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY` point to the local OSD proxy `http://127.0.0.1:3128` (set by `~/.zshenv` sourcing `/opt/osd/proxy2/osd-proxy2-start-stop.sh`). `NO_PROXY` covers localhost, RFC1918 ranges, and `*.bosch.com`. Corporate CAs are in `/usr/local/share/ca-certificates` and `/etc/ssl/certs`; `NIX_SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt`.
- Nix: Determinate Nix 3.15.1 (Nix 2.33). PATH puts `~/.nix-profile/bin` before `/usr/bin`; `gcc` resolves to Nix GCC 15.2 while `ld`/`objcopy` resolve to `/usr/bin`. A separate profile `~/.local/state/nix/profiles/pipewire` runs the audio stack.

## Software stacks
- **System (Ubuntu .deb)** — `/usr/bin` and `/opt`; glibc 2.35, GLib 2.72, GTK 3.24/4.6, Mesa 23.2, iHD VA-API 22.3. Chrome, VS Code, Nautilus.
- **Nix profile** — `~/.nix-profile` plus `/nix/store`; glibc 2.44, GLib 2.86/2.88, Mesa 25/26, intel-media-driver. Hyprland, Zen, Ghostty, Dolphin, and most CLI tools.
- **Flatpak** — `/var/lib/flatpak`; sandbox runtime with its own glibc/GLib/Mesa/VA-API. Spotify, Teams, and a Flatpak DBeaver.
- **AppImage** — `~/AppImages`; host glibc plus a bundled Electron/app, with host or bundled Mesa. T3 Code, Paseo, Orca, DBX. It is a host-stack process, not sandboxed.

## ABI and subsystem boundaries
- **libc / loader** — system binaries use `/lib64/ld-linux-x86-64.so.2` (glibc 2.35); current Nix binaries use the Nix-store glibc (2.44 in this profile). Keep `LD_LIBRARY_PATH` scoped to the wrapper that needs it; a system process that sees Nix libs fails with `GLIBC_x.y not found`, `symbol lookup error`, or Mesa `DRI_Mesa` mismatches. Keep each loader on its own libc and the two library paths separate.
- **GLib / GIO / GTK** — system GLib is 2.72; Nix GLib is 2.86/2.88 with matching GIO modules such as `libdconfsettings.so`. A system GTK app that inherits `GIO_EXTRA_MODULES`, `GIO_MODULE_DIR`, or `GDK_PIXBUF_MODULE_FILE` from a Nix shell loads a Nix module into system GLib and crashes. Launch through `system-gui-app` or strip those variables, as `~/.local/bin/ghostty` and `t3-code.local.desktop` do.
- **`system-glib` is not GLib** — the command is a build wrapper: it prepends `/usr/bin` and sets `CC=/usr/bin/gcc CXX=/usr/bin/g++`. Nix GCC 15.2's `liblto_plugin.so` needs glibc 2.38; the system linker runs against glibc 2.35 and prints `version 'GLIBC_2.38' not found`. Use `system-glib <build command>` for .NET NativeAOT/ILCompiler and any build that resolves plain `gcc`/`ld`/`objcopy`.
- **Audio** — user systemd units are Ubuntu unit files with Nix drop-ins: `pipewire`, `pipewire-pulse`, and `wireplumber` run PipeWire 1.6.8 + WirePlumber 0.5.15 from `~/.local/state/nix/profiles/pipewire`; `filter-chain.service` runs system `/usr/bin/pipewire` 1.0.7. `pactl` talks to PipeWire-Pulse at `$XDG_RUNTIME_DIR/pulse/native`; `wpctl` controls the same graph. `command -v pipewire` returns the system 1.0.7 binary and `command -v wireplumber` returns main-profile 0.5.13, so inspect the running service, not the CLI name, when versions matter.
- **Wayland / display** — Wayland is the working protocol. Xwayland `:0` is running, but no `XAUTHORITY` is exported: `xeyes` and `glxinfo` fail with `Authorization required, but no authorization protocol specified`. Use Wayland flags: Electron/Chromium `--ozone-platform-hint=wayland` (or `ELECTRON_OZONE_PLATFORM_HINT=wayland`), Qt `QT_QPA_PLATFORM=wayland`, GTK `GDK_BACKEND=wayland`, Firefox/Zen `MOZ_ENABLE_WAYLAND=1`.
- **GPU / acceleration** — Intel Iris Xe (RPL-U, `i915`). Hyprland is launched through `nixGL`, so every child inherits Nix Mesa 25.0.5 and intel-media-driver paths by default: `LD_LIBRARY_PATH`, `LIBGL_DRIVERS_PATH`, `GBM_BACKENDS_PATH`, `LIBVA_DRIVERS_PATH`, `__EGL_VENDOR_LIBRARY_FILENAMES`. `eglinfo -B` reports Mesa 25.0.5 / OpenGL 4.6 on GBM and Wayland. System apps expect system Mesa 23.2/iHD 22.3; Flatpak uses its runtime; AppImages may use host or bundled Mesa. System apps need `system-gui-app` (or an explicit `env -u`) to drop the Nix paths; Nix GUI apps inherit these paths from the session, and need `nixGL` only when launched outside Hyprland or from a clean environment.

## Launching GUI apps
- **`system-gui-app <cmd> [args]`** — clean-env launcher for system GUI binaries. It runs `env -i` and re-adds an allowlist: HOME/USER/SHELL, a PATH without `~/.nix-profile/bin` (`~/.local/bin:/usr/...`), Wayland/XDG/DBus/cursor variables, proxy and CA variables, and LANG. Use it when launching `/usr/bin` or `/opt` GUI apps from a Nix-heavy shell. `system-gui-app-zsh <cmd>` keeps the zsh/fnm PATH (Node tooling) while still clearing the ABI-risk variables.
- **Google Chrome** — `google-chrome`/`google-chrome-stable` -> `system-gui-app /usr/bin/google-chrome-stable --password-store=gnome-libsecret --ozone-platform-hint=wayland --ignore-gpu-blocklist --disable-features=UseSkiaRenderer --enable-features=VaapiVideoDecodeLinuxGL`. Chrome is the Ubuntu .deb, system stack; `system-gui-app` is the correct launcher and keeps it on system Mesa. The stock `google-chrome.desktop` uses `zsh -l -c ...`, which inherits the Nix-loaded session environment; prefer the wrapper.
- **Zen** — `zen` -> `~/.nix-profile/bin/zen` (zen-browser-flake 1.24b), Nix stack with glibc 2.44, libpulseaudio 17, and mesa-libgbm 26.1.3. Nix desktop entry `~/.nix-profile/share/applications/zen.desktop` is visible because `XDG_DATA_DIRS` includes `~/.nix-profile/share`; the current default browser is `userapp-Zen-OEWDJ3.desktop`, which also calls `~/.nix-profile/bin/zen`. `zen-x11` forces `MOZ_ENABLE_WAYLAND=0` and hits the Xwayland auth problem. `zen-system` and `zen-old` point to missing `~/.tarball-installations/zen`; stale. PWA entries `zen.webapp-*.desktop` call the same Nix binary with `-taskbar-tab` and `-profile`.
- **T3 Code** — `~/AppImages/t3_code_nightly.appimage`, an Electron AppImage with data in `~/.t3` and CLI shim `~/.t3/bin/t3` (not on PATH). It is system stack: use `t3-code.local.desktop`, the clean-env variant that strips the Nix variables; the plain `t3_code_nightly.desktop` only sets `DESKTOPINTEGRATION=1` and still inherits the session's Nix paths. From a shell: `system-gui-app env DESKTOPINTEGRATION=1 ~/AppImages/t3_code_nightly.appimage`, or strip `LD_LIBRARY_PATH LIBGL_DRIVERS_PATH GBM_BACKENDS_PATH LIBVA_DRIVERS_PATH __EGL_VENDOR_LIBRARY_FILENAMES GIO_EXTRA_MODULES GDK_PIXBUF_MODULE_FILE` before launching. A Nix-polluted shell produces Mesa `did not find extension DRI_Mesa version 1` / `failed to bind extensions`.
- **Ghostty** — call `ghostty` (`~/.local/bin/ghostty`), not `~/.nix-profile/bin/ghostty`. The wrapper strips `GIO_EXTRA_MODULES`/`GIO_MODULE_DIR`, then runs the real Nix binary through `nixGL` to avoid the Nix `libdconfsettings.so` vs host GLib ABI mismatch.
- **Other wrappers** — `system-nautilus` = system Nautilus via `system-gui-app` with GTK theme/cursor; `code` = system VS Code with `--password-store=gnome-libsecret --enable-wayland-ime`. `dbeaver-wayland` sets `GDK_BACKEND=wayland`/`SWT_GTK3=1` but points at missing `/usr/bin/dbeaver`; the working DBeaver is the Flatpak entry `io.dbeaver.DBeaverCommunity.desktop`. System wrappers stay on the system stack; `nixGL` is for Nix GUI apps.

## Reference points
- OS/identity: `/etc/os-release`, `ldd --version`, `id`, `getent passwd "$(id -u)"`.
- Nix: `nix --version`, `nix profile list`, `nix profile list --profile ~/.local/state/nix/profiles/pipewire`, `readlink -f "$(command -v <tool>)"`, `~/.nix-profile`, `/nix/store`.
- Launchers: `~/.local/bin/`, `~/.local/share/applications/*.desktop`, `~/.nix-profile/share/applications/`, `~/.config/mimeapps.list`.
- Session/config: `/usr/share/wayland-sessions/hyprland.desktop`, `~/.config/hypr/hyprland.lua` (`hl.env` at the top, keybinds, `hl.on("hyprland.start")` startup list), `~/.config/hypr/scripts/`, `~/.config/systemd/user/{pipewire,pipewire-pulse,wireplumber}.service.d/20-nix.conf`.
- Runtime: `systemctl --user status pipewire pipewire-pulse wireplumber filter-chain`, `wpctl status`, `pactl info`, `hyprctl clients`, `ps -eo pid,args | grep -E 'Hyprland|pipewire|wireplumber|Xwayland'`.
- Graphics: `eglinfo -B` (GBM and Wayland reports; use it instead of `glxinfo`, which needs XAUTHORITY), `ls /usr/lib/x86_64-linux-gnu/dri`, `ls /nix/store/*-mesa-*/lib/dri`.
- Versions: `hyprctl version` (Hyprland 0.56.2), `~/.nix-profile/bin/zen --version` (Mozilla Zen 1.24b), `/usr/bin/google-chrome-stable --version` (Chrome 144), `nix profile list`.

## Failure signatures
- `version 'GLIBC_2.38' not found` while linking -> Nix GCC/liblto_plugin against system ld; rerun under `system-glib`.
- `Authorization required, but no authorization protocol specified` -> X11 client without XAUTHORITY; use the Wayland path.
- `symbol lookup error` / `undefined symbol` in a GTK app -> Nix GIO module in system GLib; strip `GIO_EXTRA_MODULES`/`GIO_MODULE_DIR`/`GDK_PIXBUF_MODULE_FILE` or use `system-gui-app`.
- `did not find extension DRI_Mesa version 1` / `failed to bind extensions` -> system/Electron app sees Nix Mesa paths; strip `LD_LIBRARY_PATH`, `LIBGL_DRIVERS_PATH`, `GBM_BACKENDS_PATH`, `LIBVA_DRIVERS_PATH`, `__EGL_VENDOR_LIBRARY_FILENAMES`.
- `GLIBC_2.xx not found` when running a Nix binary -> wrapper/store libs were bypassed; run it through `~/.nix-profile/bin/<tool>` or `nix run`.
- No audio device -> check `systemctl --user status pipewire wireplumber` and `wpctl status`; the running services are Nix 1.6.8 via drop-ins, not `command -v pipewire`.

## Default decision
Resolve first: `readlink -f "$(command -v <app>)"`. `/usr/bin` or `/opt` -> system stack (`system-gui-app`); `~/.nix-profile` or `/nix/store` -> its Nix wrapper (add `nixGL` when it needs GL/EGL/VA-API outside the session); `~/AppImages` -> clean env; Flatpak app id -> `flatpak run`. Keep Nix environment variables scoped to the process that needs them and pass the compositor's Wayland flags.
</context>

$ARGUMENTS
