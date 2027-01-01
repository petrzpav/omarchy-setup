# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

## [0.1.79] - 2027-01-01

### Added

- Grok Build (`grok-cli`), xAI's terminal coding agent, is installed with the setup.

## [0.1.78] - 2027-01-01

### Added

- The bar shows an agents widget.

### Changed

- Tray icons show directly on the bar by default, instead of behind the tray arrow.

## [0.1.77] - 2027-01-01

### Changed

- The bar layout is updated.

## [0.1.76] - 2027-01-01

### Added

- Packages grok-bot.

## [0.1.75] - 2026-12-31

### Changed

- The bar layout is updated.

## [0.1.74] - 2026-12-27

### Removed

- The bar no longer shows the Omarchy menu button on the left.

## [0.1.73] - 2026-12-27

### Added

- `hyprlock` screen locker is included in the installed packages.

## [0.1.72] - 2026-12-27

### Changed

- The description of the `flea` file manager in the package list calls it a file manager for Linux.

## [0.1.71] - 2026-12-23

### Changed

- Notifications come from Omarchy itself again; running `./install` switches over a setup that still uses omapager.

### Removed

- The omapager plugin is no longer installed, as it kept notifications from being dismissed.

## [0.1.70] - 2026-12-23

### Added

- The bar indicator settings offer warnings for passwordless sudo, passwordless login and remote sessions.
- The screen recording indicator glows with your microphone level while recording.

### Changed

- The Stay Awake indicator shows a mug without a saucer.
- Bar indicator tooltips follow the system language.

### Removed

- The dictation indicator no longer shows in the bar.

### Fixed

- The bar indicators show again; the widget was shipped empty.

## [0.1.69] - 2026-12-15

### Added

- Packages `gamemode` and `lib32-gamemode` are installed, so games can request temporary performance optimizations.

## [0.1.68] - 2026-12-15

### Changed

- The system tray sits after the keyboard layout indicator on the right side of the bar, and it shows no pinned or hidden icons by default.

## [0.1.67] - 2026-12-15

### Added

- Steam is installed, with 32-bit Intel Vulkan drivers (`lib32-vulkan-intel`) for games.

## [0.1.66] - 2026-12-04

### Removed

- The Hermes desktop app is no longer installed with the setup.

## [0.1.65] - 2026-12-04

### Added

- Hermes Desktop, a native desktop shell for Hermes Agent, is installed with the package list.

## [0.1.64] - 2026-12-04

### Changed

- The bar sits at the bottom of the screen with a transparent background.
- The wallpaper swapper rotates Wallhaven wallpapers only, without the NASA picture of the day.

## [0.1.63] - 2026-12-04

### Changed

- The bar appears at the top by default on screens without their own setting.
- The bar on the laptop screen sits at the top and has a solid background instead of blur.

## [0.1.62] - 2026-12-04

### Changed

- Boot stack is now `omarchy-boot-systemd` (systemd-boot with signed boot images and snapshot entries), replacing `limine`.

## [0.1.61] - 2026-12-04

### Added

- Packages limine.

### Removed

- Packages limine.

## [0.1.60] - 2026-12-04

### Changed

- The bottom bar text is larger.
- The bottom bar background is translucent with a blur instead of solid.

## [0.1.59] - 2026-12-03

### Changed

- The bar on the laptop screen (eDP-1) spans the full screen width instead of 69%.

## [0.1.58] - 2026-12-03

### Changed

- Agents indicator moves ahead of the wallpaper swapper, right after Alerts.
- Superwhisper panel moves from the left end of the right side of the bar to after the keyboard layout.

## [0.1.57] - 2026-12-03

### Changed

- The bar on the laptop screen (eDP-1) has a solid background instead of a blurred one.
- The bar on the laptop screen (eDP-1) is narrower, 69% of the screen width instead of 100%.

## [0.1.56] - 2026-12-02

### Changed

- Bar on the laptop screen (eDP-1) is blurred instead of transparent.
- Wallpaper rotation tries APOD first, then Wallhaven.

## [0.1.55] - 2026-12-01

### Added

- The bar shows an AirPods widget, placed after the tray icons.
- The `pods` package shows AirPods battery, listening modes and microphone.

## [0.1.54] - 2026-12-01

### Changed

- The bar clock shows a short date and time, like "Tue 1 Dec 14:20", instead of the full weekday and time.

## [0.1.53] - 2026-12-01

### Added

- udiskie automounts removable disks.
- sddm display manager is installed.

## [0.1.52] - 2026-11-30

### Changed

- The bar layout is updated.

## [0.1.51] - 2026-11-30

### Added

- Ladybird web browser (`ladybird-bin`) is installed with the packages.

## [0.1.50] - 2026-11-28

### Removed

- The workspaces and monitor widgets are gone from the main bar.

### Added

- A second bar on monitor DP-2 sits at the bottom with a blurred background.

## [0.1.49] - 2026-11-28

### Changed

- The Superwhisper dictation panel sits directly on the bar's right side instead of inside the tray menu.

## [0.1.48] - 2026-11-28

### Added

- The bar shows an MV7+ widget between network and audio.
- Packages antigravity-cli, claude-code, github-cli, openai-codex and opencode are installed for terminal coding agents and the GitHub CLI.

### Removed

- The bar no longer shows the local models widget.

## [0.1.47] - 2026-11-28

### Changed

- The bar layout is updated.
- The herdr setup (config, keybindings, scripts, persistent spaces) is updated.

### Removed

- Packages evince, imv, mpv-mpris, nautilus, nautilus-python, sushi, yaru-icon-theme.

## [0.1.46] - 2026-11-28

### Changed

- The bar layout is updated.

### Added

- Packages base, chromium, evince, google-cloud-cli, imv, libpulse, limine, linux-firmware, moonlight-qt, mpv, mpv-mpris, nautilus, nautilus-python, noto-fonts-cjk, pipewire, pipewire-alsa, pipewire-pulse, sushi, ttf-ia-writer, xorg-xsetroot, yaru-icon-theme.

### Removed

- Packages aur:google-cloud-cli.

## [0.1.45] - 2026-11-25

### Added

- The vault PIN prompt also opens in a herdr pane below the agent that asked, so it can be answered from `herdr --remote` or Drover too; a critical notification announces it and the first answer wins.

## [0.1.44] - 2026-11-23

### Changed

- The bar layout is updated.

## [0.1.43] - 2026-11-19

### Added

- Blender 3D creation suite is installed with the shared packages.

## [0.1.42] - 2026-11-18

### Changed

- The bar layout is updated.

## [0.1.41] - 2026-11-12

### Added

- Fresh text editor is installed with the setup, a fast terminal editor with LSP support and TypeScript plugins.

## [0.1.40] - 2026-11-11

### Removed

- The qmltermwidget package is no longer installed.
- Drover floating agent indicator and its debug symbols package are no longer installed.

## [0.1.39] - 2026-11-11

### Added

- Packages aur:drover, aur:drover-debug, qmltermwidget.

## [0.1.38] - 2026-11-11

### Changed

- Ctrl+P opens the Drover workspace picker while its panel has the keyboard, and herdr-goto in the herdr window as before.

### Fixed

- The package list no longer offers Drover, which is built locally and not in the AUR.

## [0.1.37] - 2026-11-11

### Added

- Packages aur:drover, aur:drover-debug.

## [0.1.36] - 2026-11-11

### Changed

- The bar layout is updated.

## [0.1.35] - 2026-11-11

### Changed

- The bar layout is updated.

## [0.1.34] - 2026-11-11

### Changed

- The bar layout is updated.

## [0.1.33] - 2026-11-10

### Added

- Packages fwupd.

## [0.1.32] - 2026-11-06

### Changed

- The bar layout is updated.

## [0.1.31] - 2026-11-06

### Changed

- The bar layout is updated.

## [0.1.30] - 2026-11-05

### Changed

- The bar layout is updated.
- The bar indicators are updated.

## [0.1.29] - 2026-11-05

### Changed

- The bar layout is updated.
- The bar indicators are updated.

## [0.1.28] - 2026-11-05

### Added

- Super + Alt + P locks the password vault.

## [0.1.27] - 2026-11-05

### Added

- The password vault can be unlocked with a PIN instead of the master password (`vault-pin setup`, needs a TPM 2.0).

## [0.1.26] - 2026-11-05

### Changed

- The bar layout is updated.

## [0.1.25] - 2026-11-05

### Changed

- The bar layout is updated.

## [0.1.24] - 2026-11-05

### Changed

- The bar layout is updated.

## [0.1.23] - 2026-11-05

### Changed

- The bar layout is updated.
- The herdr setup (config, keybindings, scripts, persistent spaces) is updated.

## [0.1.22] - 2026-11-05

### Changed

- The bar layout is updated.

### Removed

- Packages dua-cli, power-profiles-daemon.

## [0.1.21] - 2026-11-05

### Changed

- The bar layout is updated.

### Added

- Packages clang, dua-cli, kdenlive, lazydocker, llvm, obs-studio, owe-lockfeed, power-profiles-daemon, xournalpp.

## [0.1.20] - 2026-11-04

### Added

- The setup skill offers connecting rbw to a Bitwarden or Vaultwarden server.
- Super + Shift + P picks a login from the password vault (rbw, fuzzel) and copies its password for one paste; + Alt copies the username, + Ctrl the TOTP code. It replaces the Google Photos key.

## [0.1.19] - 2026-11-03

### Fixed

- A package that fails to install no longer stops the setup; the rest is applied and the failed ones are listed at the end.
- The flea file manager installs from the Omarchy repo; its AUR package flea-bin no longer exists, and an installed flea-bin is replaced.

### Changed

- The setup agent explains how to find a package that was renamed or moved.

## [0.1.18] - 2026-10-25

### Changed

- The shared Hyprland settings and keybindings are updated.
- The herdr setup (config, keybindings, scripts, persistent spaces) is updated.

## [0.1.17] - 2026-10-24

### Changed

- The bar layout is updated.

## [0.1.16] - 2026-10-24

### Changed

- The bar layout is updated.

## [0.1.15] - 2026-10-24

### Added

- Packages intel-compute-runtime, level-zero-loader.

## [0.1.14] - 2026-10-24

### Changed

- The bar layout is updated.

## [0.1.13] - 2026-10-23

### Changed

- The bar layout is updated.

## [0.1.12] - 2026-10-22

### Changed

- The bar layout is updated.

## [0.1.11] - 2026-10-22

### Added

- Packages aur:google-cloud-cli.

## [0.1.10] - 2026-10-21

### Added

- Packages aur:flea-bin.

## [0.1.9] - 2026-10-07

### Changed

- `app-unhide` puts a window back on its remembered side in the scrolling layout, shifting its column left or placing it above or below its neighbour.

## [0.1.8] - 2026-10-07

### Changed

- `Ctrl+P` switcher in herdr lists running agents first, then spaces, so you can jump straight to an agent.

## [0.1.7] - 2026-10-07

### Added

- Herdr spaces are permanent: closing the last tab or pane, or Ctrl + D, gives the space a fresh shell, and only Prefix, Shift + K deletes it.
- The herdr module brings the herdr setup: tmux-like keys on Ctrl + Space, Ctrl + P to find a space, and sorting and theme switching.

## [0.1.6] - 2026-10-06

### Changed

- Web app keys such as Super + Shift + X bring back the web app hidden with Super + W instead of opening it again.

## [0.1.5] - 2026-10-06

### Fixed

- A hidden window brought back by its launcher returns to its own spot instead of landing next to the focused window.

## [0.1.4] - 2026-10-06

### Changed

- Super + Shift + B and Super + Shift + Return bring back the browser window hidden with Super + W, and open a new one only when none is hidden.

## [0.1.3] - 2026-10-06

### Changed

- Monokai Pro focused-window border is lighter, a pale grey instead of mid grey.

## [0.1.2] - 2026-10-06

### Added

- Super + Q closes the focused window.
- Super + W hides a window instead of closing it; the app keeps running and comes back where it was when it gets focus again, with Super + Z (the last hidden one) or Super + Alt + W (pick one).

### Changed

- The maintainer's sync releases each change as a hotfix with changelog entries, once nothing changed for five minutes.
- Super + Shift + H focuses the open Herdr window instead of opening another one.

## [0.1.1] - 2026-10-06

### Added

- Instructions for AI agents: changes to the repository follow Flow (ig-flow and ig-changelog skills).

## [0.1.0] - 2026-10-06

### Added

- Installer for the shared Omarchy setup, a `curl | bash` bootstrap, an agent setup skill and sync from the live config (`packages.txt`, extras).
- The setup skill asks about lid behaviour and idle locking; lid-switch ships as an extra.
- Restore from an old computer's backup, and automatic local / USB restic backups.
- Optional remote access from the iPhone (Tailscale + Heeler).

[Unreleased]: https://github.com/petrzpav/omarchy-setup/compare/staging...dev
[0.1.79]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.78...v0.1.79
[0.1.78]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.77...v0.1.78
[0.1.77]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.76...v0.1.77
[0.1.76]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.75...v0.1.76
[0.1.75]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.74...v0.1.75
[0.1.74]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.73...v0.1.74
[0.1.73]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.72...v0.1.73
[0.1.72]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.71...v0.1.72
[0.1.71]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.70...v0.1.71
[0.1.70]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.69...v0.1.70
[0.1.69]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.68...v0.1.69
[0.1.68]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.67...v0.1.68
[0.1.67]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.66...v0.1.67
[0.1.66]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.65...v0.1.66
[0.1.65]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.64...v0.1.65
[0.1.64]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.63...v0.1.64
[0.1.63]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.62...v0.1.63
[0.1.62]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.61...v0.1.62
[0.1.61]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.60...v0.1.61
[0.1.60]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.59...v0.1.60
[0.1.59]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.58...v0.1.59
[0.1.58]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.57...v0.1.58
[0.1.57]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.56...v0.1.57
[0.1.56]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.55...v0.1.56
[0.1.55]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.54...v0.1.55
[0.1.54]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.53...v0.1.54
[0.1.53]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.52...v0.1.53
[0.1.52]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.51...v0.1.52
[0.1.51]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.50...v0.1.51
[0.1.50]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.49...v0.1.50
[0.1.49]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.48...v0.1.49
[0.1.48]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.47...v0.1.48
[0.1.47]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.46...v0.1.47
[0.1.46]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.45...v0.1.46
[0.1.45]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.44...v0.1.45
[0.1.44]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.43...v0.1.44
[0.1.43]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.42...v0.1.43
[0.1.42]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.41...v0.1.42
[0.1.41]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.40...v0.1.41
[0.1.40]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.39...v0.1.40
[0.1.39]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.38...v0.1.39
[0.1.38]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.37...v0.1.38
[0.1.37]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.36...v0.1.37
[0.1.36]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.35...v0.1.36
[0.1.35]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.34...v0.1.35
[0.1.34]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.33...v0.1.34
[0.1.33]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.32...v0.1.33
[0.1.32]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.31...v0.1.32
[0.1.31]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.30...v0.1.31
[0.1.30]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.29...v0.1.30
[0.1.29]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.28...v0.1.29
[0.1.28]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.27...v0.1.28
[0.1.27]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.26...v0.1.27
[0.1.26]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.25...v0.1.26
[0.1.25]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.24...v0.1.25
[0.1.24]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.23...v0.1.24
[0.1.23]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.22...v0.1.23
[0.1.22]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.21...v0.1.22
[0.1.21]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.20...v0.1.21
[0.1.20]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.19...v0.1.20
[0.1.19]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.18...v0.1.19
[0.1.18]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.17...v0.1.18
[0.1.17]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.16...v0.1.17
[0.1.16]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.15...v0.1.16
[0.1.15]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.14...v0.1.15
[0.1.14]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.13...v0.1.14
[0.1.13]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.12...v0.1.13
[0.1.12]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.11...v0.1.12
[0.1.11]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.10...v0.1.11
[0.1.10]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/petrzpav/omarchy-setup/compare/v0.1.1...v0.1.2
[0.1.1]: https://https://github.com/petrzpav/omarchy-setup/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/petrzpav/omarchy-setup/releases/tag/v0.1.0
