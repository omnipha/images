# samsung-beyond2lte: Debian trixie userspace (Bluetooth, apps, updates, session polish)

Reproducible configuration and live measurements on `mb007` (`Debian GNU/Linux 13 (trixie)`, kernel `7.2.0-rc2-gc08cce262d6c`, `keel` + `deck` + `rudder`).

## 1. Bluetooth (`bluez` + `s10-bt`)

The kernel brings up `hci0` (`BCM4375B1` / `BCM4362A2`) with firmware `brcm/BCM4362A2.samsung,beyond2lte.hcd`, but Debian userspace requires `bluez`, a device-local BD_ADDR in `/etc/bluetooth/beyond2lte-bdaddr` (mode `0600`, never committed), and the `tools/s10-bt` helpers/units from `omnipha/linux-samsung-s10-exynos9820`:

```sh
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y bluez
sudo chmod 0555 /etc/bluetooth
# Copy the device-local BD_ADDR to /etc/bluetooth/beyond2lte-bdaddr (chmod 0600)
sudo make -C /path/to/linux-samsung-s10-exynos9820/tools/s10-bt install
sudo systemctl daemon-reload
sudo systemctl enable --now beyond2lte-bt-setup.service beyond2lte-bt-setup-retry.timer beyond2lte-bt-health.timer bluetooth.service
```

Notes:
- `/etc/bluetooth` uses mode `0555` to match `ConfigurationDirectoryMode=0555` in Debian's `bluetooth.service`, avoiding systemd directory-mode warnings.
- [systemd/10-s10-dbus-resilience.conf](systemd/10-s10-dbus-resilience.conf) installs to `/etc/systemd/system/bluetooth.service.d/10-s10-dbus-resilience.conf` so `bluetoothd` restarts cleanly across D-Bus restarts.
- `s10-bt-bluez-config` sets `AlwaysPairable = true` and `PairableTimeout = 0` in `/etc/bluetooth/main.conf`.

## 2. Mobile Apps & GUI Updates

Installed on Debian `trixie` (`arm64`) with `--no-install-recommends`:

```sh
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
  evince gnome-calendar gnome-contacts gnome-weather gnome-maps \
  gnome-software dconf-cli wl-clipboard
```

- `gnome-software` + `gnome-software-plugin-deb` + `packagekit` provide GUI app discovery and OS updates alongside `unattended-upgrades`.
- `appstream` metadata cache refreshed cleanly (`Metadata cache was updated successfully`).

## 3. Session Drop-In Permissions

Ensure `/etc/systemd/user/deck.service.d` is world-readable (`0755`, drop-in `0644`) so the `debian` (`uid 1000`) systemd user manager loads [systemd/mobi.phosh.Shell-unlocked.conf](systemd/mobi.phosh.Shell-unlocked.conf) directly via `deck.service` (remove any legacy `90-unlocked.conf` pointing to `phosh -U`).

## 4. Measured Baseline on `mb007` (2026-12-09)

- `journalctl -p err` after `greetd` restart: `-- No entries --` (`0` errors; `wireplumber` BlueZ endpoints registered; `spa.bluez5: BlueZ system service is not available` cleared).
- `s10-bt-health`: `adapter=hci0`, `powered=yes`, `power_state=on`, `pairable=yes`, `bdaddr_class=valid-unicast-global`, `matches_target=yes`, `status=healthy`, `exit_code=0`; `bluetoothctl --timeout 5 scan on` discovered nearby devices.
- GPU / Display: `keel` renders via `Mali-G76 (Panfrost)` (`OpenGL ES 3.1 Mesa 25.0.7-2+deb13u1`); `EGL_PLATFORM=gbm debian-s10-gpu-probe` `STATUS=PASS` (`15.729 ms`).
- Brightness: `gsd-power` `StepUp`/`StepDown` verified (`30` -> `35` -> `30`, `/sys/class/backlight/s10-panel/actual_brightness` `78` -> `90` -> `78`).
- OSK & Apps: `grim` screenshots verified `kgx` + `rudder` terminal OSK (`sm.puri.OSK0` `Visible=true`) and `gnome-software --mode=updates` (`Up to Date`).

## 5. Open Kernel Dependencies

- `omnipha/linux-samsung-s10-exynos9820#332`: `CONFIG_SECURITY_LANDLOCK` (`localsearch-3` extraction).
- `omnipha/linux-samsung-s10-exynos9820#333`: `exynos9820-decon` DRM CRTC `GAMMA_LUT` (`gsd-color` Night Light).
- `omnipha/linux-samsung-s10-exynos9820#334`: disable `CONFIG_RT_GROUP_SCHED` (or enable `RT_GROUP_SCHED_DEFAULT_DISABLED`) for `rtkit-daemon` / PipeWire RT scheduling.
