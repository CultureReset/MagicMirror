## About this copy (CultureReset)

This is CultureReset's fork of [MagicMirrorOrg/MagicMirror](https://github.com/MagicMirrorOrg/MagicMirror). MagicMirror² is an open source modular smart mirror platform. With a growing list of installable modules, the MagicMirror² allows you to convert your hallway or bathroom mirror into your personal assistant.

- **Why it is here:** The base for the NODE TV board. Branch `feat/node-display-20261109` adds a large calendar and App Store cards for the family display.
- **Does anything run from it:** `master` is upstream. The TV board branch is built and tested but is not the live screen yet.
- **License:** MIT, from upstream.

### What this fork changes

Compared with upstream `master` (checked 2026-12-07), the default branch `master` has 2 CultureReset commits and is 0 upstream commits behind:

- `5f836f6` (2026-11-11) "docs: add a clear README of what this repo is and how it works". This added an 11-line banner at the top of this README. This section replaces that banner.
- `adf61fb` (2026-11-29) "Add MMM-JarvisDisplay, a read-only MQTT display module". It adds `modules/MMM-JarvisDisplay/` and its tests, and edits `.gitignore` so that this one module is tracked. Upstream ignores everything under `modules/`. Details are below.

#### `modules/MMM-JarvisDisplay` (draft, not deployed)

A MagicMirror² module that only **subscribes** to MQTT. It shows a list of Jarvis/Paperclip tasks and a bridge-health line on the mirror. It never publishes and sends no commands.

| File | What it does |
|---|---|
| `MMM-JarvisDisplay.js` | The front-end module. Default topics are `gcr/display/v1/tasks` and `gcr/display/v1/bridge`, with `maxItems` 8. It renders a status line (`mqtt:<state> · bridge:<state> · err:<code>`) and the task list (title, status, summary, updated time). It talks to the helper through socket notifications (`MMM_JARVIS_DISPLAY_CONNECT/DISCONNECT/TASKS/BRIDGE/STATUS/ERROR`). |
| `node_helper.js` | The server side. It loads `mqtt`, starts the read-only subscriber, runs each message through the payload parser and forwards only clean payloads to the browser. |
| `lib/mqttSubscriber.js` | `resolveBrokerConfig()` takes the broker from module config or env and accepts only `mqtt:`, `mqtts:`, `ws:`, `wss:` or `tcp:` URLs. `createReadOnlySubscriber()` exposes start/stop/status only, with no publish API. Defaults: reconnect every 5 s, connect timeout 10 s. |
| `lib/displayPayload.js` | `parseTasksPayload()` and `parseBridgePayload()` check payloads against the schemas `gcr.display.tasks.v1` and `gcr.display.bridge.v1`. They reject any payload with approval, command, password, token, secret, credential, auth, database or api-key fields. They also trim strings, normalise timestamps and map status to Paperclip's set (`backlog`, `todo`, `in_progress`, `in_review`, `blocked`, `done`, `cancelled`, otherwise `unknown`). |
| `MMM-JarvisDisplay.css` | Styles for the list and the status line. |
| `docs/proposed-display-contract-v1.md` | The **proposed** topic and schema contract. It says no MQTT bridge exists yet and that the contract is not live until the owner approves a bridge. |
| `README.md`, `package.json`, `package-lock.json` | Install notes. The only dependency is `mqtt` ^5.14.1, and it needs Node >= 22. |
| `tests/unit/modules/MMM-JarvisDisplay/*_spec.js` | Vitest specs for the payload parser, the subscriber and the node helper. The commit message says 14 tests passed. This README review did not re-run them. |

- **Config (env var names only):** `MMM_JARVIS_DISPLAY_MQTT_URL`, `MMM_JARVIS_DISPLAY_MQTT_USERNAME`, `MMM_JARVIS_DISPLAY_MQTT_PASSWORD`. The same values can also go in the module config as `mqttUrl`, `mqttUsername` and `mqttPassword`.
- **Run tests:** `npx vitest run tests/unit/modules/MMM-JarvisDisplay` from the repo root, after `npm install` in the module folder.
- **Gaps:** No MQTT bridge publishes these topics yet, so the module shows "Waiting for proposed display payloads…" until one exists.

#### Other branches

- `draft/mmm-jarvis-display-v1`: 1 commit (`ad67a24`, 2026-11-06) with the first draft of the same module. `master` now carries it.
- `feat/node-display-20261109`: 4 CultureReset commits (2026-11-06 to 2026-11-10). It holds the NODE family TV board: `NODE-DISPLAY.md`, a real `config/config.js` and `config/custom.css`, a `defaultmodules/weather/providers/nodeos.js` weather provider, a vendored `modules/MMM-CalendarExt3`, a calendar-hero layout and App Store cards that show only the selected apps. It is not merged into `master`.
- `develop` and `v1.0.0` are upstream branches.

**Last month (since 2026-11-07):** `5f836f6` 2026-11-11 docs: add a clear README of what this repo is and how it works; `adf61fb` 2026-11-29 Add MMM-JarvisDisplay, a read-only MQTT display module.

For updates and issues, use [upstream](https://github.com/MagicMirrorOrg/MagicMirror). The upstream README follows unchanged.

---

# ![MagicMirror²: The open source modular smart mirror platform.](.github/header.png)

<p style="text-align: center">
  <a href="https://choosealicense.com/licenses/mit">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License">
 </a>
 <img src="https://img.shields.io/github/actions/workflow/status/magicmirrororg/magicmirror/automated-tests.yaml" alt="GitHub Actions">
 <img src="https://img.shields.io/github/check-runs/magicmirrororg/magicmirror/master" alt="Build Status">
 <a href="https://github.com/MagicMirrorOrg/MagicMirror">
  <img src="https://img.shields.io/github/stars/magicmirrororg/magicmirror?style=social" alt="GitHub Stars">
 </a>
</p>

**MagicMirror²** is an open source modular smart mirror platform. With a growing list of installable modules, the **MagicMirror²** allows you to convert your hallway or bathroom mirror into your personal assistant. **MagicMirror²** is built by the creator of [the original MagicMirror](https://michaelteeuw.nl/tagged/magicmirror) with the incredible help of a [growing community of contributors](https://github.com/MagicMirrorOrg/MagicMirror/graphs/contributors).

MagicMirror² focuses on a modular plugin system and uses [Electron](https://www.electronjs.org/) as an application wrapper. So no more web server or browser installs necessary!

![Animated demonstration of MagicMirror²](https://magicmirror.builders/img/demo.gif)

## Documentation

For the full documentation including **[installation instructions](https://docs.magicmirror.builders/getting-started/installation.html)**, please visit our dedicated documentation website: [https://docs.magicmirror.builders](https://docs.magicmirror.builders).

## Links

- Website: [https://magicmirror.builders](https://magicmirror.builders)
- Documentation: [https://docs.magicmirror.builders](https://docs.magicmirror.builders)
- Forum: [https://forum.magicmirror.builders](https://forum.magicmirror.builders)
  - Technical discussions: <https://forum.magicmirror.builders/category/11/core-system>
- Discord: [https://discord.gg/J5BAtvx](https://discord.gg/J5BAtvx)
- Blog: [https://michaelteeuw.nl/tagged/magicmirror](https://michaelteeuw.nl/tagged/magicmirror)
- Donations: [https://magicmirror.builders/#donate](https://magicmirror.builders/#donate)

## Contributing Guidelines

Contributions of all kinds are welcome, not only in the form of code but also with regards to

- bug reports
- documentation
- translations

For the full contribution guidelines, check out: [https://docs.magicmirror.builders/about/contributing.html](https://docs.magicmirror.builders/about/contributing.html)

## Enjoying MagicMirror? Consider a donation!

MagicMirror² is Open Source and free. That doesn't mean we don't need any money.

Please consider a donation to help us cover the ongoing costs like webservers and email services.
If we receive enough donations we might even be able to free up some working hours and spend some extra time improving the MagicMirror² core.

To donate, please follow [this](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=G5D8E9MR5DTD2&source=url) link.

<p style="text-align: center">
  <a href="https://forum.magicmirror.builders/topic/728/magicmirror-is-voted-number-1-in-the-magpi-top-50">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://magicmirror.builders/img/magpi-best-watermark.png">
      <img src="https://magicmirror.builders/img/magpi-best-watermark-custom.png" width="150" alt="MagPi Top 50">
    </picture>
  </a>
</p>
