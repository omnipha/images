# `libcamera` `simple` Pipeline & SoftISP for Galaxy S10+ (`samsung,beyond2lte`)

Debian `trixie` packages `libcamera` `0.4.0-7` (`LGPL-2.1-or-later`). The upstream `SimplePipelineHandler` (`src/libcamera/pipeline/simple/simple.cpp`) uses an explicit `supportedDevices[]` list, so `exynos9820-csis` (`/dev/media0`–`/dev/media3`) was ignored and `cam`, `libcamerasrc`, PipeWire (`libspa-0.2-libcamera`), and GNOME `snapshot` saw zero cameras.

## Patch (`libcamera-exynos9820-beyond2lte.patch`)

1. **`src/libcamera/pipeline/simple/simple.cpp`**:
   - Registers `{ "exynos9820-csis", {}, true }` in `supportedDevices[]` with `swIspEnabled = true`, enabling CPU SoftISP (`debayer_cpu` + `IPASoftSimple` AE/AWB/BLC) over `/dev/udmabuf` (accessible to the active seat user via Debian's `70-uaccess.rules`).
2. **`src/ipa/libipa/camera_sensor_helper.cpp`**:
   - Adds `CameraSensorHelperS5kCis` (`blackLevel_ = 4096` for 10-bit black pedestal `64`, `AnalogueGainLinear{ 1, 0, 0, 32 }` matching `S5K_GAIN_MIN = 0x20` `1.0x` in `s5k-cis.c`) and registers all five `s5k-cis` sensors (`s5k2l4`, `s5k3j1`, `s5k3m3`, `s5k3p9`, `s5k4ha`).
3. **`src/libcamera/sensor/camera_sensor_properties.cpp`**:
   - Adds `unitCellSize` and `sensorDelays` (`{ 2, 2, 2, 2 }`) for `s5k2l4`, `s5k3j1`, `s5k3m3`, `s5k3p9`, and `s5k4ha`.
4. **`s5k-simple-ipa.yaml`**:
   - Baseline SoftISP IPA tuning file (`BlackLevel`, `Awb`, `Lut`, `Agc`, matching `uncalibrated.yaml`) installed as `s5k2l4.yaml`, `s5k3j1.yaml`, `s5k3m3.yaml`, `s5k3p9.yaml`, and `s5k4ha.yaml` under `/usr/local/share/libcamera/ipa/simple/` so `IPAProxy` does not emit `Configuration file '<sensor>.yaml' not found` warnings.
5. **`52-beyond2lte-camera.conf`**:
   - WirePlumber `monitor.libcamera.rules` drop-in installed to `/etc/wireplumber/wireplumber.conf.d/52-beyond2lte-camera.conf` so all five sensors carry distinct descriptions (`Rear Camera (Main)`, `Rear Camera (Ultrawide)`, `Rear Camera (Telephoto)`, `Front Camera`, `Front Camera (Secondary)`) and `s5k2l4` (`Rear Camera (Main)`) is selected as the default PipeWire camera (`priority.session = 900`).

## Apply, Build & Install

Built against Debian `trixie` `libcamera` `0.4.0-7` (`libyaml-dev`, `libgnutls28-dev`, `python3-jinja2`, `python3-ply`, `libdrm-dev`, `libjpeg-dev`, `libtiff-dev`, `libyuv-dev`, `libevent-dev`, `libgstreamer-plugins-base1.0-dev`):

```sh
patch -p1 < libcamera-exynos9820-beyond2lte.patch
meson setup _build --prefix=/usr/local --libdir=lib/aarch64-linux-gnu \
  -Dgstreamer=enabled -Dlibunwind=disabled -Dpycamera=disabled \
  -Dqcam=disabled -Dtest=false -Dv4l2=false -Ddocumentation=disabled \
  -Dpipelines=simple -Dipas=simple
ninja -C _build -j6
sudo ninja -C _build install
for s in s5k2l4 s5k3j1 s5k3m3 s5k3p9 s5k4ha; do
  sudo install -m 0644 s5k-simple-ipa.yaml "/usr/local/share/libcamera/ipa/simple/${s}.yaml"
done
sudo ldconfig
sudo dpkg-divert --local --rename \
  --divert /usr/lib/aarch64-linux-gnu/gstreamer-1.0/libgstlibcamera.so.distrib \
  --add /usr/lib/aarch64-linux-gnu/gstreamer-1.0/libgstlibcamera.so
sudo ln -sfn /usr/local/lib/aarch64-linux-gnu/gstreamer-1.0/libgstlibcamera.so \
  /usr/lib/aarch64-linux-gnu/gstreamer-1.0/libgstlibcamera.so
```
