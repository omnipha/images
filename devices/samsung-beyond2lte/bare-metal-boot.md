# samsung-beyond2lte: Debian trixie bare-metal boot (#11)

Status: **Boot #3 completed persistent non-failsafe bare-metal verification: 12 min stable (`T+660s`), `keel` (`greetd`) + `deck` (`phosh`) + `rudder` (`phosh-osk-stevia`) on `DSI-1`, Mali-G76 (Panfrost) GLES2, synthetic `uinput` touch (`GDK_TOUCH_BEGIN`/`GDK_TOUCH_END`/`BUTTON_CLICKED`), `kgx` launched, clean return to Nura** — tracked in
[omnipha/images#11](https://github.com/omnipha/images/issues/11).

> [!NOTE]
> This documents staging the existing `/var/lib/machines/debian-s10` Debian
> `trixie` (`arm64`) rootfs (see [README.md](README.md) and
> [headless-session.md](headless-session.md)) for bare-metal booting beside
> Nura using kernel `7.2.0-rc2-gc08cce262d6c`. Nura remains the default boot
> entry; `/boot/loader/loader.conf` and `safemode.conf` are untouched.

## 1. Chosen root path

**Option chosen:** Subdirectory root (`pmos_rootsubdir=var/lib/machines/debian-s10`)
via a dedicated temporary initramfs `/boot/initramfs-debian-s10-fw`.

Rationale (smallest reversible change without repartitioning or risking Nura):
- `pmOS_root` (`/dev/sda32`) hosts Nura at `/` and the Debian rootfs at
  `/var/lib/machines/debian-s10`.
- Nura's `/boot/initramfs-7.2.0-rc2-gc08cce262d6c-fw` only bind-mounts
  `.stowaways/pmos` if `.stowaways/pmos/usr/lib/os-release` exists.
- Rather than modifying Nura's initramfs or repartitioning `sda32`, a copy
  `/boot/initramfs-debian-s10-fw` (packed with `xz --check=crc32`) adds
  `pmos.rootsubdir` / `pmos_rootsubdir` parsing in `init_functions.sh` and
  bind-mounts `/stowaway/$rootsubdir/` to `/sysroot` when
  `/sysroot/$rootsubdir/usr/lib/os-release` exists.

## 2. Bare-metal staging inside `/var/lib/machines/debian-s10`

- **Kernel modules & firmware:** Staged `/lib/modules/7.2.0-rc2-gc08cce262d6c`
  (`depmod -a 7.2.0-rc2-gc08cce262d6c`, verified `panfrost.ko.zst` and
  `brcmfmac.ko.zst`) and `/lib/firmware/` from the running Nura baseline.
- **`/etc/fstab`:** Mounts the `vfat` `pmOS_boot` partition (`UUID=<PMOS_BOOT_UUID>`) at
  `/boot` (`nodev,nosuid,noexec,umask=0077,nosymfollow,codepage=437,iocharset=ascii`);
  root is already mounted `rw` by the initramfs bind-mount.
- **Key-only SSH over WLAN & USB:** Installed `openssh-server`,
  `wpasupplicant`, `iw`, `rfkill`, and `dnsmasq-base`. Enforced key-only SSH
  (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`,
  `AuthenticationMethods publickey`, `PermitRootLogin no`) via
  `/etc/ssh/sshd_config.d/99-key-only.conf`. Configured `NetworkManager` for
  WLAN (`wlan0`) and USB gadget (`usb0` NCM via initramfs configfs +
  `mb007-udc-rebind.service` + `dnsmasq-usb0.service`).
- **UI session (`keel` + `deck` + `rudder`), seat, and touch:** Installed
  `greetd`, `polkitd`, `libinput-tools`, `evtest`, `lsof`, and `dosfstools`.
  Configured `greetd` (`vt = 7`, `logind` seat0 PAM session) launching
  `/usr/local/libexec/omnipha-ui-session` (`WLR_BACKENDS=drm,libinput`,
  `phoc -v -S --no-xwayland -C /usr/local/share/phosh/phoc.ini` with
  `[output:DSI-1] scale = 3`, `phosh -U`, `phosh-osk-stevia --allow-replacement`).
  Staged `90-beyond2lte-touchscreen.rules` (`s6sy761` calibration) and
  `99-beyond2lte-touch-output.rules` (`ENV{WL_OUTPUT}="DSI-1"`).
- **Watchdog & fail-safe:** Enabled `RuntimeWatchdogSec=60s` in
  `/etc/systemd/system.conf.d/90-watchdog.conf` and `debian-s10-failsafe.timer`
  (`OnBootSec=8min`) to reboot back to Nura unless `/run/debian-s10-confirmed`
  is created over SSH.

## 3. Loader entry & one-shot mechanism

- Added `/boot/loader/entries/debian-s10.conf` (kept in the `systemd-boot` menu;
  default remains `pmos-s10-prod-c08cce262.conf`) referencing
  `vmlinuz-7.2.0-rc2-gc08cce262d6c`, `initramfs-debian-s10-fw`, and
  `dtbs/exynos/7.2.0-rc2-gc08cce262d6c.dtb` with
  `pmos_rootsubdir=var/lib/machines/debian-s10`.
- Verified `/boot` usage at `12%` (`248.7M / 2.0G`) and `bootctl list` parsing.
- Note on `bootctl set-oneshot`: on `beyond2lte` (Das U-Boot UEFI), `efivarfs`
  runtime `SetVariable` returns `Read-only file system`; one-shot selection is
  injected via `LoaderEntryOneShot` in `/boot/ubootefi.var` (with backup at
  `/boot/ubootefi.var.orig`), which `systemd-boot` consumes on boot so any
  subsequent reboot returns to the untouched Nura default.

## 4. Measured result — test boot #1 (2026-12-08 20:38–20:46 UTC)

The one-shot `debian-s10.conf` entry booted `/var/lib/machines/debian-s10` on
the real display (`DSI-1`) via `/boot/initramfs-debian-s10-fw` with
`pmos_rootsubdir=var/lib/machines/debian-s10`:

- **System & systemd:** `Debian GNU/Linux 13 (trixie)` (`DEBIAN_VERSION_FULL=13.8`),
  kernel `7.2.0-rc2-gc08cce262d6c`, hostname `debian-s10`; `systemd` state
  `running`, `0` failed units.
- **Display & GPU:** DRM output `DSI-1` enabled at `1440x3040` @ `60 Hz`
  (preferred and current, scale `3.0`); `/dev/dri/card0`, `/dev/dri/card1`, and
  `/dev/dri/renderD128` present; `panfrost` `1.6.0` initialized on `18500000.gpu`
  (`mali-g76`, id `0x7211`).
- **UI stack (`keel` + `deck` + `rudder`):** `greetd` active on `vt 7` with a
  `debian` (`uid 1000`) session running `phoc -v -S --no-xwayland` (PID `5923`,
  `204000` KiB RSS), `phosh -U` (PID `5937`, `152624` KiB RSS), and
  `phosh-osk-stevia --allow-replacement` (PID `5938`, `65280` KiB RSS).
- **Touch & synthetic probe:** `s6sy761` (`i2c-0` `0-0048`) probed as `input1`
  (`/dev/input/event1`, tagged `ID_INPUT_TOUCHSCREEN=1`, `WL_OUTPUT=DSI-1`).
  The GTK3 touch probe window (`omnipha-uinput-touch-probe`) logged `started`
  and `READY`, and `phosh-osk-stevia` opened via D-Bus (`SetVisible b true`),
  though no `TOUCH_EVENT` was recorded by the GTK probe window.
- **Watchdog:** `S3C2410 Watchdog` (`10050000.watchdog`, `/dev/watchdog0`),
  `timeout: 60` s, `state: active`, managed by `systemd` (`RuntimeWatchdogSec=60s`).
- **SSH & network:** `sshd` listened on port `22` (`0.0.0.0:22` and `[::]:22`)
  with key-only authentication enforced (`PasswordAuthentication no`,
  `KbdInteractiveAuthentication no`, `AuthenticationMethods publickey`,
  `PermitRootLogin no`). During boot #1, `usb0` was up with `NO-CARRIER` (no
  USB host attached) and `wlp1s0` (renamed from `wlan0`) remained `disconnected`
  because the NetworkManager Wi-Fi profile was pinned to `interface-name=wlan0`.
- **Screenshots:** Captured boot #2 screenshots [bare-metal-boot.png](bare-metal-boot.png)
  (initial `deck` overview on `DSI-1` with Wi-Fi connected) and
  [bare-metal-touch-osk.png](bare-metal-touch-osk.png) (`Omnipha Debian Touch Probe`
  showing `Touch Event Received!` and `rudder` QWERTY OSK).
- **Fail-safe & incomplete stability interval:** Because no SSH confirmation
  path was reachable during boot #1, `/run/debian-s10-confirmed` was not
  created. `mb007-udc-rebind.service` (`Type=oneshot`) also waited `~280` s for
  USB gadget enumeration before `debian-s10-verify.service` started at `20:43:50Z`,
  so `debian-s10-failsafe.timer` (`OnBootSec=8min`) fired at `20:46:29Z` (~21 s
  before the `T+180s` stability check finished). As a result, `screen-3-stable.png`,
  `STATUS`, and the `journalctl -p err` section in `report.txt` were not written
  in boot #1.
- **Return to Nura:** The fail-safe rebooted cleanly back to Nura (`mb007`) on
  kernel `7.2.0-rc2-gc08cce262d6c` with `0` failed systemd units, `/boot` at
  `12%` (`248.7M / 2.0G`), empty `pstore`, and `/boot/ubootefi.var` byte-identical
  to `/boot/ubootefi.var.orig` (one-shot consumed, Nura default preserved).

## 5. Measured result — test boot #2 (2026-12-08 21:10–21:19 UTC)

After applying the boot #2 fixes (`interface-name=wlan0` removed from the Wi-Fi
profile, `mb007-udc-rebind.service` switched to `Type=simple`, `WL_OUTPUT=DSI-1`
added for `omnipha-uinput-touch-probe`, and `OnBootSec=10min` on the temporary
fail-safe timer):

- **System & systemd:** `Debian GNU/Linux 13 (trixie)` (`DEBIAN_VERSION_FULL=13.8`),
  kernel `7.2.0-rc2-gc08cce262d6c`, `systemd` state `running`, `0` failed units.
- **Network & SSH:** `wlp1s0` reached `wifi:connected` (NM + `wpa_supplicant`)
  and `sshd` listened on port `22` (`0.0.0.0:22`, `[::]:22`) with key-only
  authentication enforced.
- **Display & UI stack (`keel` + `deck` + `rudder`):** `phoc` (`207256` KiB RSS at
  `T+180s`), `phosh -U` (`154288` KiB RSS), and `phosh-osk-stevia` (`70012` KiB RSS)
  ran on `DSI-1` (`1440x3040 @ 60 Hz`, scale `3.0`, `Mali-G76 (Panfrost)` /
  `OpenGL ES 3.1 Mesa 25.0.7-2+deb13u1`, `libseat` `logind` backend).
- **Touch & OSK probe:** `s6sy761` (`/dev/input/event1`, `ID_INPUT_TOUCHSCREEN=1`,
  `LIBINPUT_CALIBRATION_MATRIX=1 0 0 0 1 0`, `WL_OUTPUT=DSI-1`) and the
  synthetic `uinput` probe (`/dev/input/event5`, opened by `phoc`) delivered
  `GDK_TOUCH_BEGIN`, `GDK_TOUCH_END`, and `BUTTON_CLICKED` (`Touch Event Received!`)
  while `phosh-osk-stevia` rendered on screen.
- **Stability (`T+180s`) & journal:** Reached `T+180s` (`STATUS: DONE` at
  `21:14:34Z`) with `0` failed units and `-- No entries --` from
  `journalctl -b -p err`.
- **Return to Nura:** `debian-s10-failsafe.timer` rebooted back to Nura at
  `21:19:10Z` (`10 min` from kernel boot); Nura verified `0` failed units,
  empty `pstore`, `/boot` at `12%`, and `/boot/ubootefi.var == .orig`.

![Debian trixie bare-metal boot #2 on DSI-1 showing deck overview](bare-metal-boot.png)

![Debian trixie bare-metal boot #2 showing Touch Event Received and rudder OSK](bare-metal-touch-osk.png)

## 6. Persistent menu & non-failsafe configuration (boot #3, 2026-12-08 21:36–21:48 UTC)

Per updated direction (`2026-12-08 21:25`) to keep `debian-s10.conf` in the boot
menu as a usable Debian system rather than a short one-shot test:

- **Persistent menu entry:** Kept `/boot/loader/entries/debian-s10.conf` in the
  `systemd-boot` menu with title `S10 Debian trixie arm64 (7.2.0-rc2-gc08cce262d6c)`
  (4 menu entries total: `pmos-s10-prod-c08cce262.conf` default, `pmos-mb007.conf`,
  `debian-s10.conf`, and untouched `safemode.conf`). `/boot/loader/loader.conf`,
  `safemode.conf`, and Nura's kernel/initramfs/DTB remain untouched.
- **Fail-safe removed; hardware watchdog kept:** Removed
  `debian-s10-failsafe.timer`, `debian-s10-failsafe.service`,
  `timers.target.wants/debian-s10-failsafe.timer`, and
  `/usr/local/sbin/debian-s10-failsafe-reboot` so Debian stays booted during active
  use, relying on `S3C2410 Watchdog` (`/dev/watchdog0`, `RuntimeWatchdogSec=60s`)
  for hang recovery.
- **Userspace completeness & permissions:** Installed `upower` (battery status in
  `deck`), `systemd-timesyncd` (NTP clock sync), and `gnome-console` (`kgx`
  terminal app); disabled suspend/hibernate triggers
  (`/etc/systemd/logind.conf.d/90-beyond2lte.conf`, `enable-suspend=false`,
  `favorites=['org.gnome.Console.desktop']`, `auto-maximize=true`,
  `event-sounds=false`); fixed `0644` permissions on `81-beyond2lte-sx9330.rules`
  and `90-beyond2lte-touchscreen.rules`.
- **Self-disabling one-time boot #3 verification:** Staged
  `debian-s10-verify.service`, which disabled itself immediately on first run
  (removing its `graphical.target.wants/` link) so subsequent boots of
  `debian-s10.conf` remain in Debian without running automated probes or rebooting.

### Measured result — test boot #3

Boot #3 passed the full `T+660s` (`12 min` uptime) persistent non-failsafe
verification (`STATUS: DONE` at `2026-12-08T21:48:09Z`):

- **Identity & `systemd`:** `PRETTY_NAME="Debian GNU/Linux 13 (trixie)"`,
  `DEBIAN_VERSION_FULL=13.8`, kernel `7.2.0-rc2-gc08cce262d6c`, hostname
  `debian-s10`; `systemd` state `running`, `0` failed units (`0 loaded units listed`),
  `journalctl -b -p err` empty (`-- No entries --`).
- **Display, GPU & UI stack (`keel` + `deck` + `rudder`):** DRM output `DSI-1`
  at `1440x3040` @ `60 Hz`, scale `3.0`. `phoc` (`PID 6004`, `202588` -> `219832` KiB
  RSS), `phosh -U` (`PID 6027`, `153196` -> `155540` KiB RSS), and
  `phosh-osk-stevia --allow-replacement` (`PID 6028`, `65036` -> `65612` KiB RSS)
  ran via `greetd` (`vt 7`, `libseat` `logind` backend) smoothly through `T+660s`
  (`12 min` uptime). GPU `Mali-G76 (Panfrost)` initialized with Mesa GLES2 renderer
  (`OpenGL ES 3.1 Mesa 25.0.7-2+deb13u1`, `/dev/dri/card1` and `/dev/dri/renderD128`).
- **Touch & OSK probe (synthetic `uinput`):** `s6sy761` (`/dev/input/event1`,
  `ID_INPUT_TOUCHSCREEN=1`, `LIBINPUT_CALIBRATION_MATRIX=1 0 0 0 1 0`,
  `WL_OUTPUT=DSI-1`) and `omnipha-uinput-touch-probe` (`/dev/input/event5`, opened
  by `phoc`) delivered `GDK_TOUCH_BEGIN`, `GDK_TOUCH_END`, and `BUTTON_CLICKED`
  (`Touch Event Received!`) while `phosh-osk-stevia` rendered on screen. Note:
  only synthetic `uinput` touch injection was tested during the automated check;
  physical human finger input on the touchscreen panel was not measured.
- **`kgx`, `upower` & `systemd-timesyncd`:** `gnome-console` (`kgx`, `PID 6431`,
  `156000` KiB RSS) launched cleanly with the `rudder` terminal layout. `upower`
  reported `max170xx_battery` (`97%`, `fully-charged`) and `max77705-usbc` online;
  `systemd-timesyncd` was active (`NTP service: active`).
- **Network, SSH & Watchdog:** `wlp1s0:wifi:connected`, `sshd` listening on `:22`
  with key-only authentication (`PasswordAuthentication no`,
  `AuthenticationMethods publickey`, `PermitRootLogin no`). `S3C2410 Watchdog`
  (`/dev/watchdog0`, `RuntimeWatchdogSec=60s`) active.
- **Fail-safe removal & return to Nura:** Verified `debian-s10-failsafe.timer` and
  `/usr/local/sbin/debian-s10-failsafe-reboot` absent, and `debian-s10-verify.service`
  removed from `graphical.target.wants/`. After rebooting back to Nura (`mb007`):
  `uname -r` = `7.2.0-rc2-gc08cce262d6c`, `systemctl --failed` = `0` failed units,
  `/boot/ubootefi.var` byte-identical to `/boot/ubootefi.var.orig` (one-shot
  consumed), `/boot` usage `12%` (`248.7M / 2.0G`), and `debian-s10.conf` preserved
  in `/boot/loader/entries/` with `pmos-s10-prod-c08cce262.conf` as default and
  `safemode.conf` untouched.

![Debian trixie bare-metal boot #3 initial deck overview with upower battery and Console favorite](bare-metal-boot3-overview.png)

![Debian trixie bare-metal boot #3 showing synthetic Touch Event Received and rudder OSK](bare-metal-boot3-touch-osk.png)

![Debian trixie bare-metal boot #3 showing kgx Console and rudder terminal OSK](bare-metal-boot3-console.png)

![Debian trixie bare-metal boot #3 at T+660s stability check](bare-metal-boot3-stable.png)

### Staged finger-verify touch window (#13)

- The staged finger-verify window is now `1800` s (was `300` s) and re-runs on
  each Debian boot until `STATUS=done`, with `>= 1` real tap on `s6sy761`
  sufficient.
- On timeout, the unit still returns to the Nura default (blind reboot
  self-heals).
- The widened path has **not** yet been exercised on a real boot: no human
  finger tap has occurred, so touch on the physical panel remains unverified
  (synthetic `uinput` only).

## 7. Pre-staged Debian default switch and Nura rollback (#15)

> [!IMPORTANT]
> **The live switch has NOT been executed.** No reboot was performed, live
> `/boot/ubootefi.var` was not mutated, and `/boot/loader/loader.conf` and
> `/boot/loader/entries/*` remain untouched (`pmos-s10-prod-c08cce262.conf` is
> still the default; `/boot/ubootefi.var` remains `1336` bytes armed with
> `LoaderEntryOneShot=debian-s10.conf` for the pending #13 finger-tap test).

To remove scripting work from the critical path once #13 physical finger-tap
verification is recorded, the default-entry switch and one-command Nura
rollback are pre-staged inside `/var/lib/machines/debian-s10` (tracked in
[omnipha/images#15](https://github.com/omnipha/images/issues/15)):

- `/usr/local/lib/debian_s10_ubootefi.py`: U-Boot EFI variable store parser and
  serializer (`UbEfiVa\x01` 24-byte header with total byte length at offset `16`
  and IEEE `CRC32` over `bytes[24:]` at offset `20`; 8-byte-aligned entries with
  UTF-16LE NUL-terminated variable names and values).
- `/usr/local/sbin/debian-s10-make-default`:
  1. Performs read-only validation of `/boot/loader/loader.conf` and
     `/boot/loader/entries/` (requires `debian-s10.conf`,
     `pmos-s10-prod-c08cce262.conf`, and `safemode.conf` to exist; refuses
     `safemode.conf` as target; never edits `/boot/loader/*` or
     `safemode.conf` kernel/initramfs/DTB).
  2. Parses `/boot/ubootefi.var` and writes a verified dated backup
     `/boot/ubootefi.var.bak-<YYYYMMDDTHHMMSSZ>` before any mutation.
  3. Sets `LoaderEntryDefault` (`4a67b082-0a4c-41cf-b6c7-440b29bb8c4f`,
     `attr=0x7`) to UTF-16LE `debian-s10.conf\0`, preserving all existing
     variables verbatim.
  4. Re-serializes, re-parses in memory to verify header length, `CRC32`,
     `LoaderEntryDefault`, and all unchanged variables, writes atomically, and
     re-parses from disk. Because `/boot/loader/loader.conf` (`timeout 30`,
     `default pmos-s10-prod-c08cce262.conf`) and all 4 `/boot/loader/entries/*.conf`
     files are untouched, Nura and Safe Mode stay selectable in the menu.
- `/usr/local/sbin/debian-s10-rollback-nura`:
  1. Locates the newest valid `/boot/ubootefi.var.bak-*` backup made by
     `debian-s10-make-default` (whose `LoaderEntryDefault` is not
     `debian-s10.conf`).
  2. Parses the backup's UTF-16LE variable store, ensures
     `LoaderEntryDefault` is cleared, re-serializes, re-parses in memory,
     writes atomically to `/boot/ubootefi.var`, and re-parses from disk so
     `loader.conf`'s `pmos-s10-prod-c08cce262.conf` default is restored.

### Procedure (to run only after #13 finger-tap evidence is complete)

From a root shell in Debian (with `/boot` mounted):

```bash
# Switch default loader entry to debian-s10.conf (creates dated backup first):
/usr/local/sbin/debian-s10-make-default

# One-command rollback to Nura default from the make-default backup:
/usr/local/sbin/debian-s10-rollback-nura
```

### Dry-run verification evidence (temp copy only)

Verified against copies of `/boot/ubootefi.var` (`1336` bytes, live armed
one-shot state) and `/boot/ubootefi.var.orig` (`1232` bytes, post-oneshot
consumed state) inside a temporary `/tmp/debian-s10-dryrun.*` directory with
read-only references to `/boot/loader/loader.conf` and `/boot/loader/entries`:

- **Syntax check inside `/var/lib/machines/debian-s10`:**
  `chroot /var/lib/machines/debian-s10 python3 -m py_compile` passed for
  `debian_s10_ubootefi.py`, `debian-s10-make-default`, and
  `debian-s10-rollback-nura` (Python `3.13.5`).
- **Live checksums before dry run:**
  - `/boot/ubootefi.var`: `7aeb485e79de437098365ab235a9b722` (`1336` B)
  - `/boot/ubootefi.var.orig`: `3d85559fa46e64a5a2c44edee7cbbab5` (`1232` B)
  - `/boot/loader/loader.conf`: `81d64989ce41b16d6b9bcf80d8256b7c`
  - `/boot/loader/entries/debian-s10.conf`: `8b9766dd8d5faa832fec81784051efd2`
  - `/boot/loader/entries/pmos-mb007.conf`: `5f16f791f4bd5ebae114b14592def533`
  - `/boot/loader/entries/pmos-s10-prod-c08cce262.conf`: `2a916458013012642660872258d48794`
  - `/boot/loader/entries/safemode.conf`: `51fb0408a791aa6c96e8a050e6105fbd`
- **`debian-s10-make-default` on temp copy (`1336` B -> `1440` B):**
  - Created backup `ubootefi.var.bak-20261209T002744Z` (`7aeb485e79de437098365ab235a9b722`).
  - Mutated temp copy (`5fb41721574e984907a1be395854edec`, `1440` B), re-parsed
    `reparse_ok=True`, `LoaderEntryDefault='debian-s10.conf'` (`32` UTF-16LE bytes),
    `effective_default=debian-s10.conf`, `fallback_default=pmos-s10-prod-c08cce262.conf`,
    `timeout=30`, unchanged 4-entry set: `debian-s10.conf`, `pmos-mb007.conf`,
    `pmos-s10-prod-c08cce262.conf`, `safemode.conf`.
- **`debian-s10-rollback-nura` on temp copy (`1440` B -> `1336` B):**
  - Selected `ubootefi.var.bak-20261209T002744Z`, cleared `LoaderEntryDefault`,
    re-serialized and re-parsed to `7aeb485e79de437098365ab235a9b722` (`1336` B),
    `matches_backup: True`, `resulting_default: pmos-s10-prod-c08cce262.conf`,
    `timeout: 30`, byte-identical (`cmp -s`) to live `/boot/ubootefi.var`.
- **Additional `.orig` (`1232` B) post-oneshot dry run:**
  - `make-default`: `3d85559fa46e64a5a2c44edee7cbbab5` (`1232` B) ->
    `c9e9d904eae5f593dbe5621390ccee12` (`1336` B, `LoaderEntryDefault='debian-s10.conf'`).
  - `rollback-nura`: restored `3d85559fa46e64a5a2c44edee7cbbab5` (`1232` B,
    `matches_backup: True`, byte-identical to `/boot/ubootefi.var.orig`).
- **Live checksums after dry run:** all 7 files above remained byte-identical
  (`md5sum` unchanged; `/boot/ubootefi.var` remained `7aeb485e79de437098365ab235a9b722`).

## 8. Remaining out-of-scope gaps

Not implemented or verified in this issue:

- Audio
- Camera
- Modem / cellular
- Sensors
- Suspend / resume
- Physical human finger touch (only synthetic `uinput` touch injection was verified)
