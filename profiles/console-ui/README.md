# `console-ui` Shared Browser Setup (`chromium`)

Shared mobile-ready browser configuration for every device running the
Omnipha `console-ui` stack (`deck` + `keel` + `rudder`), tracked in
[omnipha/images#106](https://github.com/omnipha/images/issues/106) and
[omnipha/images#109](https://github.com/omnipha/images/issues/109).

`deck`, `keel`, and `rudder` ship no browser; devices on the `console-ui`
profile install `chromium` from Debian (`trixie`) as the sole browser (no
fallback browser), then apply this shared setup.

## Files
- [packages.txt](packages.txt) — Debian package list (`chromium` only; no fallback browser).
- [chromium/60-omnipha-mobile](chromium/60-omnipha-mobile) -> `/etc/chromium.d/60-omnipha-mobile`:
  - Native Wayland + `zwp_text_input_v3` OSK integration when `WAYLAND_DISPLAY` is set (`--ozone-platform=wayland --enable-wayland-ime --wayland-text-input-version=3`).
  - Touch-friendly chrome and touch events (`--top-chrome-touch-ui=enabled --touch-events=enabled`).
  - `--password-store=basic` so passwordless `greetd` autologin sessions do not block on a `"Choose password for new keyring"` modal.
  - `--renderer-process-limit=3 --process-per-site` to bound multi-tab RAM usage across lower-memory mobile devices without `--enable-low-end-device-mode` (which degrades tile rasterization to 16-bit banding).
- [chromium/50-omnipha-mobile.json](chromium/50-omnipha-mobile.json) -> `/etc/chromium/policies/recommended/50-omnipha-mobile.json`:
  - Sets `BookmarkBarEnabled: false` by default (user-overridable) to preserve vertical viewport height on portrait phone screens.
- [chromium/omnipha-browser](chromium/omnipha-browser) -> `/usr/local/bin/omnipha-browser`:
  - Quotes `--user-agent="Mozilla/5.0 (X11; Linux <arch>; Mobile) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/<major>.0.0.0 Mobile Safari/537.36"` cleanly before delegating to `/usr/bin/chromium` (Debian's `/usr/bin/chromium` wrapper expands `$CHROMIUM_FLAGS` unquoted, so spaced User-Agent strings cannot go into `/etc/chromium.d/`).
- [chromium/chromium.desktop](chromium/chromium.desktop) -> `/usr/local/share/applications/chromium.desktop`:
  - Invokes `/usr/local/bin/omnipha-browser %U`, sets `X-Purism-FormFactor=Workstation;Mobile;` for `deck`'s adaptive app filter, and preserves `StartupWMClass=chromium` + HTTP/HTTPS/HTML MIME handlers.
- [mimeapps.list](mimeapps.list) -> merged into `/etc/xdg/mimeapps.list` (`text/html`, `application/xhtml+xml`, `x-scheme-handler/http`, `x-scheme-handler/https` -> `chromium.desktop`).
- [gschema/80_omnipha_console_ui_browser.gschema.override](gschema/80_omnipha_console_ui_browser.gschema.override) -> `/usr/local/share/glib-2.0/schemas/` (`chromium.desktop` in `favorites` / `force-adaptive`, `scale-to-fit=true`).
- [install-console-ui-browser](install-console-ui-browser) — non-interactive installer for all files above.

## Mobile Linux Sources Reused
- **Debian `/etc/chromium.d/` & `/usr/bin/chromium` launcher**: standard Debian Chromium drop-in directory (`man chromium`, `/etc/chromium.d/README`) and `/etc/chromium/policies/recommended/` policy mechanism.
- **Phosh / Mobian / postmarketOS Wayland & OSK flags**: `--ozone-platform=wayland --enable-wayland-ime --wayland-text-input-version=3` (Chromium Ozone Wayland IME / `zwp_text_input_v3` protocol alignment for Squeekboard/Stevia/`rudder`), `--top-chrome-touch-ui=enabled`, `--touch-events=enabled`, and `X-Purism-FormFactor=Workstation;Mobile;` (`sm.puri.phoc` `scale-to-fit=true`, per Phosh/Mobian mobile app guidelines).
- **postmarketOS `mobile-config-firefox` User-Agent pattern**: preserves `Linux <arch>` while adding the `Mobile` token (`https://gitlab.postmarketos.org/postmarketOS/mobile-config-firefox`) instead of masking the host OS as Android.
- **Mobian / PinePhone Chromium memory tuning**: `--renderer-process-limit=3 --process-per-site` (caps per-tab renderer processes on mobile RAM budgets while retaining full 24-bit rendering).

## Install
```sh
sudo apt-get update && sudo apt-get install -y --no-install-recommends chromium
sudo ./profiles/console-ui/install-console-ui-browser
```
