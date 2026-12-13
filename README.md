# omnipha/images

> [!IMPORTANT]
> **This repository is obsolete and being phased out.** Its reusable contents need to be reviewed and moved to the project or device repository that owns them, and the move needs to be verified there. Do not add new work here.
>
> Current inventory: the shared Chromium setup moved to [`omnipha/deck` (`contrib/console-ui/`)](https://github.com/omnipha/deck/tree/main/contrib/console-ui) ([deck#61](https://github.com/omnipha/deck/issues/61), [PR #62](https://github.com/omnipha/deck/pull/62)); [`profiles/console-ui/`](profiles/console-ui/README.md) now holds a pointer there. The S10+ configuration and evidence moved to [`omnipha/linux-samsung-s10-exynos9820`](https://github.com/omnipha/linux-samsung-s10-exynos9820/tree/main/Documentation/beyond2lte/debian) ([PR #389](https://github.com/omnipha/linux-samsung-s10-exynos9820/pull/389)) and [`omnipha/deck`](https://github.com/omnipha/deck/blob/main/data/gmobile/display-panels/samsung,beyond2lte.json) ([PR #63](https://github.com/omnipha/deck/pull/63)); [`devices/samsung-beyond2lte/`](devices/samsung-beyond2lte/README.md) now holds a pointer there. Remaining items are tracked in [images#121](https://github.com/omnipha/images/issues/121). Do not delete the repository until all transfers are verified.

Experimental image definitions for Omnipha devices. Each device folder
specifies an intended kernel source, `ports` packages and profile. **There are
no public Omnipha image artifacts yet.** GitHub Actions currently validates
these definitions only; it does not build or publish images. The canonical
availability status is in [ports/DEVICES.md](https://github.com/omnipha/ports/blob/main/DEVICES.md).

## Debian direction

The target base for Omnipha images is **Debian**. The definitions here still list Alpine/postmarketOS-style package names (`device-*`, `openssh`, `linux-postmarketos-*`) and are validated against `ports` APKBUILDs. That is the **old transitional Alpine/postmarketOS path**. No Debian image definition, package set or build exists yet. The builder is a pmbootstrap fork and pmbootstrap cannot build Debian, so a Debian build path in [omnipha/builder](https://github.com/omnipha/builder) is still open. Historical measurements and device evidence are not rewritten.

## Mobile interface stack

Omnipha's own mobile interface source projects are:

- [deck](https://github.com/omnipha/deck) — shell, fork of Phosh v0.59.0
- [keel](https://github.com/omnipha/keel) — Wayland compositor, fork of Phoc v0.59.0
- [rudder](https://github.com/omnipha/rudder) — on-screen keyboard, fork of Stevia v0.59.0

These are the sources for future mobile interface work. Existing device records that mention Phosh, Phoc or Stevia describe software that was actually tested or installed; they are not renamed by these repositories. Binary, package and session names in deck, keel and rudder are still the upstream names until a coordinated rename exists.


- `server` — headless: sshd (key-only), no lockscreen, no UI. Minimal attack surface.
- `agent-host` — server + container runtime + Node/Python toolchains (Claude Code, Codex, OpenClaw, Hermes ready)
- `console-ui` — server + console UI on the phone display. UI stack is deck, keel and rudder only (no upstream phosh, phoc, stevia, squeekboard). Weston remains a separate fallback where a device record says so. Recorded Phosh results are upstream software, not this stack. Shared browser configuration: [`omnipha/deck` (`contrib/console-ui/`)](https://github.com/omnipha/deck/tree/main/contrib/console-ui) (`chromium` sole browser, no fallback; moved from [profiles/console-ui](profiles/console-ui/README.md)).

## Releases and provenance

[BUILD-MANIFEST.md](BUILD-MANIFEST.md) defines the artifact-input provenance
and the device's physical release gate. The previously proposed tag and
SSH-key flows are **not implemented**; this repository publishes no image.
`image.yaml` flash fields are *metadata*, not safe user instructions. Once a
real builder creates validated images, the matching `ports` release entry
must link a SHA-256-verified artifact, manifest and device-specific rollback.

## Status
First planned build target: xiaomi-laurel (server profile). Nothing-asteroids
and oneplus-instantnoodlep have experimental definitions and no successful
Omnipha boot; the OnePlus definition is untested and is not a flashing recipe.
All remain `unreleased` in `ports`. Builder's noninteractive CI mode is still blocked
(see [builder#1](https://github.com/omnipha/builder/issues/1)). A green
"Validate image definitions" workflow does **not** make an image.

For local experimental userspace bring-up on Galaxy S10+ (moved to
`omnipha/linux-samsung-s10-exynos9820` and `omnipha/deck`), see
[devices/samsung-beyond2lte/README.md](devices/samsung-beyond2lte/README.md).

## License
MIT for build definitions; future produced images may combine GPL and device firmware obtained
by the user under its own licensing; no firmware is distributed in this repo.
