# samsung-beyond2lte: Debian trixie bare-metal one-shot boot (#11)

Status: **Staged for one-shot test boot #1 (not yet booted)** — tracked in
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
