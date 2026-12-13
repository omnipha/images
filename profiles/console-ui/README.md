# `console-ui` Shared Browser Setup (Moved to `omnipha/deck`)

> [!NOTE]
> The shared `console-ui` mobile Chromium configuration (`60-omnipha-mobile`,
> `50-omnipha-mobile.json`, `omnipha-browser`, `chromium.desktop`,
> `mimeapps.list`, `packages.txt`, GSchema override, and
> `install-console-ui-browser`) moved to
> [**`omnipha/deck` (`contrib/console-ui/`)**](https://github.com/omnipha/deck/tree/main/contrib/console-ui)
> in [omnipha/deck#61](https://github.com/omnipha/deck/issues/61)
> ([PR #62](https://github.com/omnipha/deck/pull/62), commit `a140ddd5c293`).

- Pointers also added in [`omnipha/keel`](https://github.com/omnipha/keel/pull/29) (`e2f7f10ddcb3`) and [`omnipha/rudder`](https://github.com/omnipha/rudder/pull/32) (`2e4fbaa901d4`).
- Install from `deck`:

```sh
sudo apt-get update && sudo apt-get install -y --no-install-recommends chromium
sudo ./contrib/console-ui/install-console-ui-browser
```
