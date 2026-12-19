# NVazen Installer

![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Arch Linux](https://img.shields.io/badge/Arch%20Linux-1793D1?logo=archlinux&logoColor=white)
![UEFI](https://img.shields.io/badge/Boot-UEFI-4B8BBE)
![License](https://img.shields.io/badge/License-LGPL--2.1-blue)

The official installer for **NVazen Linux** — a lightweight, Windows 11-inspired
desktop distribution built on Arch Linux.

This repository contains the components that run inside the NVazen live ISO:

| File | Edition | Description |
| --- | --- | --- |
| `nvazen-install` | Rolling | Core installation engine (Bash, runs as root). Supports the bundled offline payload and online Arch mirrors. |
| `nvazen-gui` | Rolling | Windows 11 OOBE-style graphical front end (Python + PyQt6). |
| `nvazen-install-ltsc` | LTSC | Core engine for the LTSC edition (2026.12.12+). Online-only; installs a complete KDE base desktop, not just the Azen apps. |
| `nvazen-gui-ltsc` | LTSC | OOBE wizard for the LTSC edition (LTSC branding, network page retries automatically). |
| `nvazen-doctor-ltsc` | LTSC | Read-only diagnostic helper, installed as `/usr/local/bin/nvazen-doctor`. Writes one report covering home ownership, icon themes, file indexing, browsers, failed units and key package versions. |
| `nvazen-installer.desktop` | both | KDE autostart entry used by the live ISO. |

## Two editions

| | Rolling | LTSC |
| --- | --- | --- |
| Files | `nvazen-install`, `nvazen-gui` | `nvazen-install-ltsc`, `nvazen-gui-ltsc` |
| Network | Offline payload, or online mirrors as a fallback | **Online only** (probes 6 mirrors, drops stale ones, rotates on failure, retries 3x) |
| Software | Full NVazen payload + complete Plasma layout | **Complete KDE base desktop** (Plasma, Dolphin, Konsole, Kate, Ark, Gwenview, Okular, kcalc, kio-extras, Firefox, fonts, printing/Bluetooth/audio) + Azen apps |
| Login manager | SDDM | **Plasma Login** (`plasmalogin`) |
| Desktop setup | Random wallpaper, full Plasma layout | Current wallpaper, 9 desktop shortcuts, 7 taskbar pins and 7 start-menu favorites, each filtered against what is actually installed |
| Base | Arch `linux` | Arch `linux-lts` |

## Features

- **UEFI only** — GPT layout with a 512 MiB EFI system partition, a 4 GiB swap
  partition, and a root partition that fills the rest of the disk.
- **ext4 or btrfs** — btrfs installs use separate `@` / `@home` subvolumes with
  zstd:3 compression and `noatime`.
- **Offline-first** — when the ISO ships a bundled pacman repository and payload,
  the system is installed without any network access. Otherwise the installer
  falls back to online Arch Linux mirrors (official, Australian, and Chinese).
- **Azen application suite** — deploys the bundled apps to `/opt/nvazen`,
  generates desktop entries, icons, launchers, shell profiles, and the
  `nvazen_update` command-line updater.
- **Full Plasma layout** — restores the complete KDE Plasma configuration,
  color schemes, themes, plasmoids, cursors, sounds, and wallpapers.
- **Random wallpaper** — one of three wallpapers is picked for every installation
  (rolling installer only; the LTSC installer keeps the current wallpaper).
- **Bilingual wizard** — English and Simplified Chinese, with Wi-Fi setup,
  disk selection, an installation summary, a live log, and a reboot action.
- **Guarded upgrades** (rolling installer) — pins the kernel, glibc, pacman, and other base packages
  in `pacman.conf`, so regular updates cannot break the installed system.
- **Logging** — the full installation transcript is written to
  `/tmp/nvazen-install.log`. The LTSC installer also copies it to the target
  as `/var/log/nvazen-install.log` so it survives a reboot.

## LTSC edition (2026.12.12+)

The LTSC (Long-Term Servicing Channel) edition is the slow-moving, "install it and
forget it" variant of NVazen. Its installer is a separate file because the target
system is different from the rolling one:

- **Online-only installation.** No bundled offline repository; the installer
  probes six Arch mirrors (Australia + global), throws away mirrors whose package
  database is more than three days behind, sorts the rest by latency and lets
  pacman rotate on failure. `pacstrap` is retried up to three times.
- **A real base desktop.** `plasma-meta` plus Dolphin, Konsole, Kate, Ark,
  Gwenview, Okular, kcalc, kio-extras, Firefox, Noto fonts (incl. CJK and emoji),
  cups, BlueZ and PipeWire — the previous LTSC build only installed the Azen
  components, so a fresh desktop looked empty.
- **Plasma Login instead of SDDM.** `plasma-login-manager` is enabled via
  `systemctl enable plasmalogin`; SDDM is no longer installed.
- **Desktop ready on first boot.** The installer writes `user-dirs.dirs`, pre-places
  nine desktop shortcuts, and rewrites the taskbar pins and start-menu favorites
  so that only applications that really exist on the target are referenced.
- **No host leftovers.** The build step strips monitor layouts, desktop icon
  positions, screen mappings and menu history that belong to the developer's
  machine, so the LTSC layout is identical everywhere.
- **Verification output.** The installer prints the final dependency check,
  the login-manager target, the missing base apps and the desktop shortcut count
  to `/tmp/nvazen-install.log`.

## 2026-12-19 fixes

- **Home ownership (critical).** Both installers used to `chown` the new user's
  home from the **live** environment, where that user does not exist. The error
  was swallowed by `2>/dev/null || true`, so every installed home stayed owned
  by root. Browsers could not create profiles (Firefox prints
  `Could not find profile folder`, QtWebEngine fails to create its cache and
  exits without a window), Baloo could not write its index, and KDE could not
  write caches. The chown now runs inside the chroot after `useradd`, followed
  by owner and writability assertions that abort the install on failure.
- **Icon theme.** The LTSC payload now bundles the `Fluent` theme next to
  `Fluent-dark`. `Fluent-dark`'s `scalable`, `256` and several size/category
  directories are symlinks into `Fluent`; without it most application icons
  disappear on the target machine.
- **Payload permissions.** Payload files are normalised to world-readable before
  packaging (some source files are 0600, which left the installed apps
  unreadable to the target user), and the installers re-apply `chmod -R a+rX`
  after deployment.
- **File indexing.** The LTSC installer now explicitly enables Baloo
  (`baloofilerc` with `Indexing-Enabled=true`, `krunnerrc` with
  `baloosearchEnabled=true`, and `kde-baloo.service` enabled in the user session)
  and lists `baloo`, `baloo-widgets` and `krunner` in the package set.
- **Diagnostics.** `nvazen-doctor-ltsc` is deployed as `/usr/local/bin/nvazen-doctor`.
  It only writes the report file and is safe to run on an installed system.

`nvazen-gui-ltsc` is the matching wizard: same three-step flow (language →
network → disk), but the network page keeps retrying every six seconds and the
wizard cannot continue until the machine is online.

## How it works

`nvazen-gui` walks the user through the OOBE-style wizard and then exports the
chosen options as `NV_*` environment variables and runs `nvazen-install`.
The core engine then:

1. Checks for UEFI boot, a valid target disk, and the built-in payload.
2. Optionally connects to Wi-Fi through NetworkManager (skipped for offline ISOs).
3. Partitions and formats the target disk, then mounts the new system on `/mnt`.
4. Installs the base system with `pacstrap` — from the bundled offline repository
   when available, otherwise from the fastest reachable Arch mirror.
5. Deploys the bundled Azen applications to `/opt/nvazen`.
6. Applies the full Plasma layout and a random wallpaper.
7. Configures the system inside `arch-chroot` (locale, users, sudo, services,
   initramfs, GRUB).
8. Verifies application dependencies and cleans up.

## Requirements

NVazen is installed **from the NVazen live ISO**. Running the installer from a
normal desktop is not supported: it partitions and formats the selected disk.

The live environment must provide: `bash`, `sgdisk`, `wipefs`, `partprobe`,
`mkfs.fat`, `mkfs.ext4` / `mkfs.btrfs`, `mkswap`, `pacstrap`, `genfstab`,
`arch-chroot`, `grub-install`, `grub-mkconfig`, `curl`, `ping`, and `nmcli`.
The GUI additionally needs Python 3 and PyQt6.

### Expected payload layout

```text
/usr/local/share/nvazen/
├── payload/
│   ├── apps/            # Azen application bundles (deepterminal, azenium, ...)
│   ├── plasma/          # Plasma config, themes, plasmoids, icons, cursors, sounds
│   ├── wallpapers/      # new-wave.png, nvazen11.png, ultra.png
│   └── etc/os-release   # NVazen branding
└── offline-repo/        # optional pacman repo: nvazen.db + *.pkg.tar.zst
```

## Usage

### Graphical installer (default on the live ISO)

```bash
sudo /usr/local/bin/nvazen-gui
```

The wizard starts automatically in the live session through
`nvazen-installer.desktop`. Wi-Fi is required unless the ISO contains an offline
repository, in which case the network step can be skipped.

### Command line

```bash
sudo NV_TARGET_DISK=/dev/nvme0n1 \
     NV_USERNAME=nvazen \
     NV_USER_PASS='change-me' \
     NV_YES=1 \
     /usr/local/bin/nvazen-install
```

Without `NV_YES=1` the installer asks for confirmation. Without `NV_USER_PASS`
it prompts for the password interactively.

### Environment variables

| Variable | Default | Description |
| --- | --- | --- |
| `NV_TARGET_DISK` | *(required)* | Block device to erase and install to, e.g. `/dev/sda` or `/dev/nvme0n1`. |
| `NV_HOSTNAME` | `nvazen` | Hostname of the new system. |
| `NV_USERNAME` | `nvazen` | Primary user account. |
| `NV_USER_PASS` | *(prompted)* | Password for the user. |
| `NV_ROOT_PASS` | same as user | Root password. |
| `NV_FS_TYPE` | `ext4` | `ext4` or `btrfs`. |
| `NV_TIMEZONE` | `UTC` | Time zone, e.g. `Australia/Sydney`. |
| `NV_LOCALE` | `en_US.UTF-8` | System locale. |
| `NV_KEYMAP` | `us` | Console keymap. |
| `NV_YES` | `0` | Set to `1` to skip the destructive-action confirmation. |

## Integrating into an archiso profile

Copy the files into your archiso profile and register their permissions:

```bash
PROFILE=/path/to/archiso/profile
sudo install -Dm755 nvazen-install "$PROFILE/airootfs/usr/local/bin/nvazen-install"
sudo install -Dm755 nvazen-gui     "$PROFILE/airootfs/usr/local/bin/nvazen-gui"
sudo install -Dm644 nvazen-installer.desktop \
     "$PROFILE/airootfs/etc/xdg/autostart/nvazen-installer.desktop"
```

Then add both binaries to `file_permissions` in `profiledef.sh`:

```bash
["/usr/local/bin/nvazen-install"]="0:0:755"
["/usr/local/bin/nvazen-gui"]="0:0:755"
```

The ISO must also carry the payload (and, optionally, the offline repository)
described above.

## Safety

⚠️ The installer erases the **entire selected disk**. Double-check the device
name in the GUI or in `NV_TARGET_DISK` — there is no undo. NVazen currently
supports UEFI boot only.

## Related repositories

- [nvazen-iso](https://github.com/AzenDev2026/nvazen-iso) — ISO releases and build assets
- [nvazen-update](https://github.com/AzenDev2026/nvazen-update) — in-system updater
- [AzenDev](https://github.com/AzenDev2026/AzenDev) — main NVazen / Azen repository

## License

GNU Lesser General Public License v2.1 — see [LICENSE](LICENSE).

---

*NVazen is an independent hobby distribution. Arch Linux and KDE Plasma are
trademarks of their respective owners.*
