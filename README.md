# NVazen Installer

![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Arch Linux](https://img.shields.io/badge/Arch%20Linux-1793D1?logo=archlinux&logoColor=white)
![UEFI](https://img.shields.io/badge/Boot-UEFI-4B8BBE)
![License](https://img.shields.io/badge/License-LGPL--2.1-blue)

The official installer for **NVazen Linux** — a lightweight, Windows 11-inspired
desktop distribution built on Arch Linux — and for the **nvkzen** terminal-only
live installer variant.

This repository contains the components that run inside the NVazen live ISO:

| File | Edition | Description |
| --- | --- | --- |
| `nvazen-install` | Rolling | Core installation engine (Bash, runs as root). Supports the bundled offline payload and online Arch mirrors. |
| `nvazen-gui` | Rolling | Windows 11 OOBE-style graphical front end (Python + PyQt6). |
| `nvazen-install-ltsc` | LTSC | Core engine for the LTSC edition (2026.12.12+). Online-only; installs a complete KDE base desktop, not just the Azen apps. Supports choosing `linux` or `linux-lts` and either automatic whole-disk partitioning or existing partitions. |
| `nvazen-gui-ltsc` | LTSC | OOBE wizard for the LTSC edition (LTSC branding, network page retries automatically, kernel and partition-mode selection, complete Chinese UI). |
| `nvazen-doctor-ltsc` | LTSC | Read-only diagnostic helper, installed as `/usr/local/bin/nvazen-doctor`. Writes one report covering home ownership, icon themes, file indexing, browsers, failed units and key package versions. |
| `nvkzen-install` | nvkzen | Plain-terminal forward prompts, Linux-only/Btrfs-only installation engine. English/Chinese prompts; installs the same KDE desktop payload without Baloo indexing or Akonadi. |
| `nvkzen-live` | nvkzen | Live-console launcher: runs `nvkzen-install` on tty1 and offers retry/reboot/shell when it exits. |
| `nvazen-installer.desktop` | both | KDE autostart entry used by the live ISO. |

## Rolling and LTSC editions

| | Rolling | LTSC |
| --- | --- | --- |
| Files | `nvazen-install`, `nvazen-gui` | `nvazen-install-ltsc`, `nvazen-gui-ltsc` |
| Network | Offline payload, or online mirrors as a fallback | **Online only** (probes 6 mirrors, drops stale ones, rotates on failure, retries 3x) |
| Software | Full NVazen payload + complete Plasma layout | **Complete KDE base desktop** (Plasma, Dolphin, Konsole, Kate, Ark, Gwenview, Okular, kcalc, kio-extras, Firefox, fonts, printing/Bluetooth/audio) + Azen apps |
| Login manager | SDDM | **Plasma Login** (`plasmalogin`) |
| Desktop setup | Random wallpaper, full Plasma layout | `new-wave.png` wallpaper, desktop shortcuts and start-menu favorites filtered against what is actually installed; panel contains only NVazenMenu + Azen Search |
| Base | Arch `linux` | Arch `linux` or `linux-lts` (selectable) |

## Features

- **UEFI only** — automatic mode creates a GPT layout with a 512 MiB EFI system
  partition, a 4 GiB swap partition and a root partition that fills the rest of
  the disk; existing-partition mode formats only the chosen root (and optional
  swap) and keeps the EFI partition and all other data.
- **Kernel choice (LTSC)** — install either the latest `linux` kernel or
  `linux-lts` (long-term support).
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
  (rolling installer only; the LTSC installer defaults to `new-wave.png`).
- **Bilingual wizard** — complete English and Simplified Chinese UI (including
  dialogs, tooltips and the installed system locale), with Wi-Fi setup, disk and
  kernel selection, an installation summary, a live log, and a reboot action.
- **English installer output** — the core script / downloader progress is always
  printed in English, regardless of the wizard language.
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
  desktop shortcuts, and rewrites the start-menu favorites so that only
  applications that really exist on the target are referenced. The panel contains
  only **NVazenMenu** and **Azen Search**; no task manager is shipped, which also
  avoids empty taskbar icons.
- **Kernel and partition choices.** The wizard lets you install `linux` or
  `linux-lts`, and either erase a whole disk or pick existing EFI/root/swap
  partitions. The latter preserves the EFI partition and all partitions you do
  not select.
- **No host leftovers.** The build step strips monitor layouts, desktop icon
  positions, screen mappings and menu history that belong to the developer's
  machine, so the LTSC layout is identical everywhere.
- **Verification output.** The installer prints the final dependency check,
  the login-manager target, the missing base apps and the desktop shortcut count
  to `/tmp/nvazen-install.log`.

## nvkzen terminal edition (2026.12.22+)

`nvkzen` is a terminal-first live variant built from the same KDE desktop
payload as LTSC, installed by `nvkzen-install`:

- **No desktop on the live medium.** The live ISO uses a kmscon console on tty1
  with the `WenQuanYi Micro Hei Mono` font, so English and Chinese text both
  render. `nvkzen-live` starts the installer automatically and offers
  retry/reboot after it exits.
- **Simple question flow.** The prompts are:
  language → hostname → username → password → root password → install mode/disk
  → timezone → keymap → network → summary → `start to install?`. Pressing Enter accepts the
  shown defaults (`nvazen` for hostname/username, `Australia/Sydney` timezone,
  `us` keymap, `auto` mode when only one usable disk exists). System passwords
  are shown while typing to match the terminal design; the Wi-Fi password is
  hidden.
- **Wi-Fi before info checking.** If there is no Ethernet, the installer lists
  nearby Wi-Fi networks by number; the user enters only the number (so Chinese
  SSIDs never have to be typed), then the password. The connection is verified
  before the `info checking!` summary.
- **Linux only, Btrfs only.** The installed system always gets the `linux`
  kernel and a Btrfs root with `@`/`@home` subvolumes; there is no `linux-lts`
  or ext4 choice.
- **Lighter desktop session.** Baloo file indexing is disabled
  (`Indexing-Enabled=false`, KRunner's `baloosearch` runner off) and Akonadi/PIM
  packages are excluded/removed. Dolphin still depends on the Baloo library, so
  the package itself remains, but no indexing service is started. The rest of
  the KDE payload and NVazen component names are unchanged, but the installed
  system's `/etc/os-release` uses the nvkzen resource (by default
  `NAME`/`PRETTY_NAME` = `nvkzen 1`, `ID=nvkzen`), so the installed system also
  identifies itself as nvkzen.
- **Existing-partition support is kept.** `auto` erases a whole internal disk;
  `manual` lets the user choose existing EFI/root/swap partitions. Live, USB and
  Ventoy disks are excluded/refused as in the LTSC installer.
- **Automation.** With `NV_NONINTERACTIVE=1` the prompt flow is skipped and the
  existing `NV_*` environment variables (plus `NV_YES=1`) can drive an unattended
  install.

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

## 2026-12-21 changes

- **Kernel choice.** `NV_KERNEL=linux|linux-lts` selects the kernel package
  installed by `pacstrap`. The wizard exposes the choice on the configuration
  page; `linux-lts` remains the default.
- **Existing-partition installation.** `NV_PART_MODE=manual` with
  `NV_ROOT_PART`, `NV_EFI_PART` and an optional `NV_SWAP_PART` installs onto
  existing partitions. Only the root and swap partitions are formatted; the
  EFI partition is mounted as-is so other boot entries survive. The wizard lists
  existing FAT32 ESP candidates and Linux partitions and validates that the
  chosen partitions are distinct and that the root partition is at least 8 GiB.
- **Simpler panel.** The LTSC layout now contains only NVazenMenu and Azen
  Search; the task manager, system tray, clock, weather, notification center,
  panel colorizer and spacers are removed from the panel configuration (and from
  the look-and-feel layout used when resetting a theme). This removes the
  empty-icon taskbar problem at its source.
- **Default wallpaper.** LTSC uses `new-wave.png` (copied from
  `~/Desktop/wpp/`) for the desktop and lock screen; all wallpapers in that
  folder are bundled.
- **Complete Chinese UI.** All wizard pages, new kernel/partition controls,
  tooltips, window titles, standard dialog buttons and the installed system
  locale default are localised. The Live autostart entry also has a Chinese name.
- **English downloader/installer output.** The core engine's progress, warning,
  error and prompt messages are now English-only; the wizard translates its own
  labels. This keeps the live log consistent with pacman/pacstrap output.

`nvazen-gui-ltsc` is the matching wizard: same three-step flow (language →
network → location), but the network page keeps retrying every six seconds and
the wizard cannot continue until the machine is online.

## How it works

`nvazen-gui` walks the user through the OOBE-style wizard and then exports the
chosen options as `NV_*` environment variables and runs `nvazen-install`.
The core engine then:

1. Checks for UEFI boot, a valid target disk/partition set, and the built-in payload.
2. Optionally connects to Wi-Fi through NetworkManager (skipped for offline ISOs).
3. In automatic mode partitions and formats the target disk; in manual mode
   formats only the chosen root/swap partitions, then mounts the new system on `/mnt`.
4. Installs the base system with `pacstrap` (using `linux` or `linux-lts`) — from
   the bundled offline repository when available, otherwise from the fastest
   reachable Arch mirror.
5. Deploys the bundled Azen applications to `/opt/nvazen`.
6. Applies the Plasma layout and wallpapers (LTSC defaults to `new-wave.png`;
   the rolling installer still picks one of its wallpapers at random).
7. Configures the system inside `arch-chroot` (locale, users, sudo, services,
   initramfs, GRUB).
8. Verifies application dependencies and cleans up.

## Requirements

NVazen is installed **from the NVazen live ISO**. Running the installer from a
normal desktop is not supported: it partitions and formats the selected disk.

The live environment must provide: `bash`, `sgdisk`, `wipefs`, `partprobe`,
`mkfs.fat`, `mkfs.ext4` / `mkfs.btrfs`, `mkswap`, `pacstrap`, `genfstab`,
`arch-chroot`, `grub-install`, `grub-mkconfig`, `curl`, `ping`, `nmcli`,
`lsblk`, `findmnt`, `udevadm`, `blockdev`, and `losetup`.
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
| `NV_TARGET_DISK` | *(required in auto mode)* | Block device to erase and install to, e.g. `/dev/sda` or `/dev/nvme0n1`. |
| `NV_ALLOW_USB_TARGET` | `0` | Set to `1` only when intentionally installing to a removable/USB disk; the installer refuses those targets by default. |
| `NV_KERNEL` | `linux-lts` | `linux` or `linux-lts` (LTSC). |
| `NV_PART_MODE` | `auto` | `auto` (erase disk) or `manual` (use existing partitions). |
| `NV_ROOT_PART` | *(manual mode)* | Existing partition to format and use as `/`. |
| `NV_EFI_PART` | *(manual mode)* | Existing FAT32 EFI system partition to keep and mount at `/boot/efi`. |
| `NV_SWAP_PART` | *(optional)* | Existing partition to format as swap; empty disables swap. |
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

⚠️ In automatic mode the installer erases the **entire selected disk**. In
manual mode it formats the selected root partition and the optional swap
partition; the EFI partition and all other partitions are preserved. Double-check
the device names in the GUI or environment variables — there is no undo. NVazen
currently supports UEFI boot only.

Additional guards:

- The installer detects the live boot medium from the kernel command line and
  `/run/archiso` mounts and refuses to install to that disk.
- Removable/USB disks are refused in automatic mode (override with
  `NV_ALLOW_USB_TARGET=1`); the GUI hides live and USB disks from the disk list.
- Before erasing, the live desktop's automounter (`udisks2`) is stopped, target
  partitions are unmounted, and the installer aborts if the disk is still in
  use. After partitioning it waits for the kernel/udev partition table to match
  the new GPT entries and retries `mkfs.fat` if a partition briefly appears
  busy. This avoids the old `mkfs.fat: unable to open /dev/sdX1: Device or
  resource busy` failure.

## Related repositories

- [nvazen-iso](https://github.com/AzenDev2026/nvazen-iso) — ISO releases and build assets
- [nvazen-update](https://github.com/AzenDev2026/nvazen-update) — in-system updater
- [AzenDev](https://github.com/AzenDev2026/AzenDev) — main NVazen / Azen repository

## License

GNU Lesser General Public License v2.1 — see [LICENSE](LICENSE).

---

*NVazen is an independent hobby distribution. Arch Linux and KDE Plasma are
trademarks of their respective owners.*
