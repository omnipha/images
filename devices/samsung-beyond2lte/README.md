# `samsung-beyond2lte` Userspace & Evidence (Moved)

> [!NOTE]
> The Galaxy S10+ (`samsung,beyond2lte`) Debian `trixie` userspace tooling,
> configs, patches, tests, and bring-up evidence previously kept here moved to
> their owning repositories ([omnipha/images#121](https://github.com/omnipha/images/issues/121)):

- **Device tools, boot/session/power/keyring/audio/Wi-Fi configs, patches, and evidence**:
  Moved to [`omnipha/linux-samsung-s10-exynos9820`](https://github.com/omnipha/linux-samsung-s10-exynos9820) ([PR #389](https://github.com/omnipha/linux-samsung-s10-exynos9820/pull/389), commit `c4b6c2e90d75`):
  - [`Documentation/beyond2lte/debian/`](https://github.com/omnipha/linux-samsung-s10-exynos9820/tree/main/Documentation/beyond2lte/debian) — Debian `trixie` `systemd-nspawn` guide, bare-metal boot/session logs, `debian-userspace.md`, and screenshots.
  - [`tools/s10-audio/`](https://github.com/omnipha/linux-samsung-s10-exynos9820/tree/main/tools/s10-audio) — ALSA UCM2/ACP profiles, `beyond2lte-audio-route`, PipeWire/WirePlumber configs, and `callaudiod` split-card patch/tests.
  - [`tools/s10-wifi/`](https://github.com/omnipha/linux-samsung-s10-exynos9820/tree/main/tools/s10-wifi) — `beyond2lte-wifi-watchdog`, NetworkManager conf, systemd units, installer, and tests.
  - [`tools/s10-phosh/`](https://github.com/omnipha/linux-samsung-s10-exynos9820/tree/main/tools/s10-phosh) — updated `81-beyond2lte-sx9330.rules` (`90-beyond2lte-touchscreen.rules` was already there).
  - [`tools/s10-haptics/`](https://github.com/omnipha/linux-samsung-s10-exynos9820/tree/main/tools/s10-haptics) — `10-beyond2lte-haptic.conf` and `samsung,beyond2lte.json` (already identical there).
  - [`tools/s10-debian/`](https://github.com/omnipha/linux-samsung-s10-exynos9820/tree/main/tools/s10-debian) — `arm-oneshot`, `boot-verify`, `completion-pipeline`, `kiosk-session`, `systemd`, `udev`, `power`, `portals`, `polkit`, `apt`, `upower`, `wsdd`, `gpu`, `gstreamer`, `libcamera`, `megapixels`, `mobile-settings`, `lib/debian_s10_ubootefi.py`.
- **Display panel cutout profile (`gmobile`)**:
  Moved to [`omnipha/deck`](https://github.com/omnipha/deck/blob/main/data/gmobile/display-panels/samsung,beyond2lte.json) ([PR #63](https://github.com/omnipha/deck/pull/63), commit `a4e6595afdce`).
- **Shared `console-ui` browser setup**:
  Moved to [`omnipha/deck`](https://github.com/omnipha/deck/tree/main/contrib/console-ui) ([PR #62](https://github.com/omnipha/deck/pull/62), commit `a140ddd5c293`).
- **Reference `systemd-boot` config (`loader.conf`)**:
  Tracked in [`loader.conf`](loader.conf) (`timeout 5`, `default pmos-s10-prod-c08cce262.conf`, `console-mode max`; [omnipha/linux-samsung-s10-exynos9820#447](https://github.com/omnipha/linux-samsung-s10-exynos9820/issues/447), [#450](https://github.com/omnipha/linux-samsung-s10-exynos9820/issues/450)). After any ESP reimage, `/boot/loader/loader.conf` on the device must contain `timeout 5` (default boot selection `LoaderEntryDefault=debian-s10.conf` stays in `/boot/ubootefi.var`); apply on the device with `sudo /usr/local/sbin/debian-s10-loader-timeout --timeout 5` from [`tools/s10-debian/loader/`](https://github.com/omnipha/linux-samsung-s10-exynos9820/tree/main/tools/s10-debian/loader).
