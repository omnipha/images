# `callaudiod` Split Playback/Capture Card Fix for Galaxy S10+ (`samsung,beyond2lte`)

Debian `trixie` packages `callaudiod` `0.1.10-1+b2` (`GPL-3.0-or-later` / `LGPL-3.0-or-later`).
On Exynos 9820 `beyond2lte`, ALSA registers the playback codec (`S10`, `snd_soc_s10_abox`) and digital microphones (`S10Mic`, `snd_soc_s10_mic`) as two separate sound cards:

- `S10` (`card 0`): speaker + earpiece ports only (no capture source).
- `S10Mic` (`card 1`): internal digital microphone capture source only.

Upstream `src/cad-pulse.c` required the capture source to belong to the exact same PulseAudio card index as the playback card (`info->card == self->card_id`), leaving `self->source_id = -1`, `MicState = 0` (`CALL_AUDIO_MIC_UNKNOWN`), and `org.mobian_project.CallAudio.MuteMic` returning `false`.

## Fix (`callaudiod-split-mic-card.patch`)

- Track an internal fallback mic card (`self->mic_card_id`) during `init_card_info()` and `PA_SUBSCRIPTION_EVENT_CARD` (`PA_PROP_DEVICE_FORM_FACTOR == "internal"` with a `PA_DEVICE_PORT_TYPE_MIC` port, excluding modem cards) and defer sink/source list queries until `init_card_info()` finishes (`eol != 0`).
- Allow `process_new_source()` to accept a non-monitor `"sound"` source on `self->mic_card_id` when the primary card `self->card_id` provides no capture source (while still preferring `self->card_id` if one appears).
- Subscribe to `PA_SUBSCRIPTION_EVENT_SOURCE` `CHANGE` and `REMOVE` events and `self->source_card_id` card changes, syncing `MicState` when `info->mute` changes externally.
- Downgrade initial `init_card_info()` empty/waiting state (`self->card_id < 0`) to `g_debug` so D-Bus activation ahead of `wireplumber` ALSA card probing does not emit a spurious `CRITICAL` before `PA_SUBSCRIPTION_EVENT_CARD` binds `S10` and `S10Mic`, and avoid logging a skip message for `S10Mic` once `self->mic_card_id` is already bound.

## Apply & Install

Built against Debian `trixie` `callaudiod` `0.1.10` (`libasound2-dev`, `libpulse-dev`, `libglib2.0-dev`):

```sh
patch -p1 < callaudiod-split-mic-card.patch
meson setup _build --prefix=/usr/local -Dgtk_doc=false
ninja -C _build src/callaudiod
sudo install -d -m 0755 /usr/local/bin
sudo install -m 0755 _build/src/callaudiod /usr/local/bin/callaudiod
sudo dpkg-divert --local --rename \
  --divert /usr/bin/callaudiod.distrib \
  --add /usr/bin/callaudiod
sudo ln -sfn /usr/local/bin/callaudiod /usr/bin/callaudiod
```
