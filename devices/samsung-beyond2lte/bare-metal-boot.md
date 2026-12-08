# samsung-beyond2lte: Debian trixie bare-metal one-shot boot (#11)

Status: **Test boot #1 succeeded on `DSI-1` (fail-safe returned to Nura); test boot #2 staged** — tracked in
[omnipha/images#11](https://github.com/omnipha/images/issues/11).

> [!NOTE]
> This documents staging the existing `/var/lib/machines/debian-s10` Debian
> `trixie` (`arm64`) rootfs (see [README.md](README.md) and
> [headless-session.md](headless-session.md)) for a temporary one-shot bare-metal
> boot beside Nura using kernel `7.2.0-rc2-gc08cce262d6c`. Nura remains the
> default boot entry; `/boot/loader/loader.conf` and `safemode.conf` are
> untouched.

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

## 3. Temporary loader entry & one-shot mechanism

- Added temporary `/boot/loader/entries/debian-s10.conf` referencing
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
- **Screenshots:** Captured [bare-metal-boot.png](bare-metal-boot.png) (initial
  `deck` overview on `DSI-1`) and [bare-metal-touch-osk.png](bare-metal-touch-osk.png)
  (`Omnipha Debian Touch Probe` window with `rudder` QWERTY OSK visible).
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

![Debian trixie bare-metal boot #1 on DSI-1 showing deck overview](bare-metal-boot.png)

![Debian trixie bare-metal boot #1 showing touch probe window and rudder OSK](bare-metal-touch-osk.png)

## 5. Remediation staged for test boot #2 (2 of max 3)

To allow WLAN SSH reachability and complete the `T+180s` stability check,
`journalctl -p err`, and `STATUS` capture:

- Removed `interface-name=wlan0` from the Debian NetworkManager Wi-Fi profile so
  `wlp1s0` associates on boot.
- Changed `mb007-udc-rebind.service` from `Type=oneshot` to `Type=simple` so
  waiting on USB host attachment does not delay `graphical.target` or
  `debian-s10-verify.service`.
- Increased `debian-s10-failsafe.timer` from `OnBootSec=8min` to
  `OnBootSec=10min` (within the 15-minute maximum).
- Added `omnipha-uinput-touch-probe` to `99-beyond2lte-touch-output.rules`,
  captured `/tmp/phoc.log` in `omnipha-ui-session`, and waited for `udevadm
  settle` / `phoc` FD open before injecting the synthetic tap.

## 6. Remaining out-of-scope gaps

Not implemented or verified in this issue:

- Audio
- Camera
- Modem / cellular
- Sensors
- Suspend / resume
