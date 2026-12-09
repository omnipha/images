# Megapixels 2.0 camera configuration for Galaxy S10+ (`samsung,beyond2lte`)

Debian `trixie` packages `libmegapixels1` (`0.2.1-1`, `pkg-config` `1.1.0`), `libdng1` (`0.2.1-2`), and `libraw-bin` (`0.21.4-2+deb13u1`), which match `Megapixels 2.0.0-alpha2` (GPL-3.0, upstream `megapixels-org/Megapixels` tag `2.0.0-alpha2`, commit `46ada9c17f5475626d11fdab4818be5a3499b90b`). Debian's packaged `megapixels` (`1.8.3-1`) only supports 8-bit / packed 10-bit Bayer formats (`GRBG8`/`GRBG10P`), whereas `exynos9820-csis` outputs unpacked 16-bit `V4L2_PIX_FMT_SGRBG10` (`GRBG10` / `BA10`).

## Local fixes applied on `Megapixels 2.0.0-alpha2` (`/usr/local/bin/megapixels`)

See [megapixels-beyond2lte.patch](megapixels-beyond2lte.patch) for the exact diff applied on top of `2.0.0-alpha2` (`46ada9c17f5475626d11fdab4818be5a3499b90b`):

1. `src/camera.h`: set `MAX_VIDEO_BUFFERS` to `4` (down from `20`) so `vb2_dma_contig` allocations for full-res `4032x3024` / `4608x3456` frames fit within the `192 MiB` CMA pool.
2. `src/io_pipeline.c`:
   - Initialize preview mode score to `-1e9f` and use floating-point area ratio so preview selects the lower-resolution `>=30 fps` mode (`2016x1512`) instead of falling back to full-resolution `4032x3024`.
   - Set `pipeline_changed = true` before `update_process_pipeline()` on both capture-mode entry and preview-mode return so `process_pipeline` updates its `mode` and `burst_length`.
   - Release blank-frame buffers (`mp_io_pipeline_release_buffer(buffer.index)`) before returning from `on_frame()` during pipeline flush.
3. `meson.build` & `src/dcp.c`:
   - Set `SYSCONFDIR` with a leading `/` (`join_paths('/', get_option('sysconfdir'))`) so `/etc/megapixels/config/%s,%s.dcp` is searched cleanly.
   - Fix `find_calibration_by_model()` (upstream checked `%s.conf` in `XDG_CONFIG_HOME` and incremented `const char *fmt++` instead of indexing `paths[i]`, which walked to `"/"`, matched `access("/", F_OK)`, and left `forward_matrix_1` zeroed, disabling GLES2 viewfinder AWB in `gles2_debayer_set_shading()` and writing zero `ForwardMatrix1` into DNGs). Also add lowercase sensor-name lookup and guard `tone_curve_length == 0` in `parse_calibration_file()`.

## Install

```sh
sudo install -d -m 0755 /etc/megapixels/config
sudo install -m 0644 samsung,beyond2lte.conf /etc/megapixels/config/samsung,beyond2lte.conf
sudo install -m 0644 ../udev/90-beyond2lte-camera-flash.rules /etc/udev/rules.d/
sudo udevadm control --reload
sudo udevadm trigger --subsystem-match=leds --action=change
megapixels-configlint /etc/megapixels/config/samsung,beyond2lte.conf
```

`Rear`, `Wide`, and `Tele` configure `FlashPath: "/sys/class/leds/s2mpb02:strobe";`, which requires `CONFIG_LEDS_CLASS_FLASH=y` and `devm_led_classdev_flash_register()` in `s10-s2mpb02` plus `90-beyond2lte-camera-flash.rules` so users in the `video` group can write `flash_strobe`.
