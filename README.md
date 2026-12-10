# ChatGPT Help Hider

A small, standalone browser extension that hides the **"Help is available"** support notice that ChatGPT sometimes shows in its web interface.

> **Status: v1.0.3.** CSS-only, with no runtime JavaScript. Manually tested on live ChatGPT in Chrome, Firefox, Edge and Firefox for Android (154.0). All 34 automated tests pass. Available on [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/chatgpt-help-hider/) for Firefox and Firefox for Android, and as source through [GitHub Releases](https://github.com/nightmaredotdev/chatgpt-help-hider/releases) for Chrome and Edge. It isn't on the Chrome Web Store or Microsoft Edge Add-ons. v1.0.2 added a permanent Firefox add-on ID, which Mozilla Add-ons (AMO) requires. v1.0.3 declares Firefox for Android compatibility (Firefox for Android 142 or later). It has been manually tested on Firefox for Android 154.0. The extension's behaviour is the same as in v1.0.0.

## Purpose

The extension removes one specific notice from view in ChatGPT, and nothing else. It works automatically once loaded, with no settings, popup or user interaction.

## Behaviour

- Hides **only** the "Help is available" notice on `chatgpt.com`.
- Hides it whenever it appears, including after in-app navigation, a new response or a re-render.
- Leaves everything else alone: the rest of the assistant message, conversations, other safety messages, moderation notices, generic alerts and the rest of the interface.
- Hides the notice visually (CSS `display: none`). It doesn't delete it from the page or change how ChatGPT works.
- Works entirely locally: no network requests, no data collection, no storage, no analytics and no telemetry.

The extension only changes what appears in your own browser. It doesn't change anything on OpenAI's side.

## How it works

The extension is a single stylesheet (`src/content.css`) that the browser injects into `chatgpt.com`. There's no JavaScript. It uses one narrow structural selector, written from the notice's markup as observed in the live ChatGPT page:

```css
.mt-3.flex.flex-col.gap-2:has(> div > div > svg use[href$="#codex-icon-circle-info-light-28"])
```

The rule matches the notice's outer wrapper only when its exact child structure ends in the notice's circle-info icon. It doesn't depend on message IDs or other generated values, or on the icon file's changing name. Because it's plain CSS, it also applies to notices that appear later, after navigating between chats, and after re-renders.

### Limitations

- **ChatGPT markup changes.** If ChatGPT changes the notice's structure, classes or icon, the rule stops matching and the notice simply reappears. Nothing else is affected, but the extension would need an update.
- **Same component, different notice.** The rule identifies the notice by structure and icon, not by its text. If ChatGPT showed a *different* notice with this exact structure and icon, it would be hidden too. No such case has been observed.
- **Other interface languages.** Matching doesn't depend on text, so it's expected to work in any ChatGPT interface language, but only English has been tested.

## Supported browsers

| Browser         | Platform                       | Status |
| --------------- | ------------------------------ | ------ |
| Mozilla Firefox | Manifest V3 (WebExtensions)    | Manually tested (loaded locally): notice hidden; stays hidden after reload and switching chats; rest of UI intact |
| Google Chrome   | Manifest V3                    | Manually tested (loaded unpacked): notice hidden; rest of UI intact |
| Microsoft Edge  | Manifest V3 (Chromium)         | Manually tested: confirmed working |
| Firefox for Android | Manifest V3 (WebExtensions), Firefox for Android 142 or later | Manually tested on Firefox for Android 154.0 (loaded temporarily with `web-ext run`): notice hidden; stays hidden after reload and switching chats; messages and buttons visible and working; the phrase in an ordinary message stays visible; notice reappears when the extension is disabled |

All browsers share one manifest and one stylesheet.

### Firefox for Android

From v1.0.3, the manifest declares Firefox for Android support in `browser_specific_settings.gecko_android`, with a minimum version of 142.0. Without this key, AMO treats an extension as desktop-only. Version 142 is the first Firefox for Android that supports the `data_collection_permissions` declaration, and it also covers the CSS `:has()` selector the rule depends on (Firefox for Android 121). Desktop Firefox keeps its separate minimum of 128.0. It has been manually tested on Firefox for Android 154.0. See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md#firefox-for-android) for how to test it and what the test covered.

### Firefox add-on ID

Starting with v1.0.2, the manifest sets a permanent Firefox (Gecko) add-on ID in `browser_specific_settings.gecko.id`:

```
{5a921c4b-e146-45b7-b5f2-2632c0b29fc1}
```

Mozilla requires an ID for Manifest V3 extensions before they can be signed or submitted to AMO. Firefox uses it to identify the extension across updates, so it **must stay the same in every future release**. v1.0.0 and v1.0.1 didn't set an ID. Chrome and Edge ignore this key.

## Installation

### Firefox and Firefox for Android

Install the extension from Firefox Add-ons:

**https://addons.mozilla.org/firefox/addon/chatgpt-help-hider/**

Open the page and click **Add to Firefox**. This works in desktop Firefox and in Firefox for Android. Firefox keeps the extension after restarts and installs new versions automatically.

### Chrome and Edge

The extension isn't published on the Chrome Web Store or Microsoft Edge Add-ons. In Chrome and Edge you install it from a local copy of the source.

**1. Get the source**, in either of these ways:

- Download the **Source code** archive (`.zip` or `.tar.gz`) from the [Releases page](https://github.com/nightmaredotdev/chatgpt-help-hider/releases) and extract it.
- Clone the repository with Git.

Either way, the extension itself is the `src/` directory inside the downloaded folder. That's the folder you give the browser. Keep it somewhere permanent: browsers load the extension from that folder rather than copying it.

You won't need a userscript manager or any other extension.

**2. Load it into your browser.**

*Chrome*
1. Open `chrome://extensions`.
2. Turn on **Developer mode** (top-right corner).
3. Click **Load unpacked** and select the `src/` directory.

The extension stays loaded across browser restarts as long as the `src/` directory stays where it is.

*Edge*

Follow the Chrome steps at `edge://extensions`: turn on **Developer mode**, click **Load unpacked**, and select the `src/` directory.

*Firefox (for development only)*

To try the source in Firefox without the Firefox Add-ons version, load it as a temporary add-on:
1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…**.
3. Select the `src/manifest.json` file.

A temporary add-on is **removed when Firefox restarts**. For everyday use, install it from Firefox Add-ons instead.

**Updating.** If you installed from Firefox Add-ons, Firefox updates the extension automatically. Extensions loaded from source don't update automatically. To install a newer release:

1. Download the new release.
2. Replace the contents of your existing `src/` directory with the new release's `src/` directory.
3. Reload the extension:
   - **Chrome / Edge:** click the reload icon on the extension's card in `chrome://extensions` (or `edge://extensions`). If you put the new version in a different folder instead, remove the old extension and use **Load unpacked** on the new `src/` directory.
   - **Firefox:** click **Reload** next to the extension in `about:debugging#/runtime/this-firefox`. If Firefox has restarted since, load `src/manifest.json` again as a temporary add-on.

Then reload any open ChatGPT tabs.

## Permissions

- **Access to `https://chatgpt.com/*` only**, through a content stylesheet declaration.
- No `permissions` or `host_permissions` entries (no `storage`, `tabs`, `scripting`, `webRequest`, etc.).
- No background script, no JavaScript, no network requests.

## Development

See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for the development workflow, tests, manual checklist and Git conventions. [docs/INVESTIGATION.md](docs/INVESTIGATION.md) records how the approach was chosen.

## Project status

| Milestone | Scope                                         | Status |
| --------- | --------------------------------------------- | ------ |
| M0        | Repository foundation and investigation       | Done |
| M1        | Core extension (manifest, content stylesheet) | Done |
| M2        | Dynamic UI handling and performance           | Done — CSS-only implementation; no JavaScript or MutationObserver required |
| M3        | Cross-browser compatibility and packaging     | Partially done — Chrome, Firefox and Edge manually tested; permanent Firefox add-on ID added in v1.0.2; Firefox for Android compatibility declared in v1.0.3 (manually tested on Firefox for Android 154.0); signed and listed on Firefox Add-ons; Chrome Web Store and Edge Add-ons packaging not done |
| M4        | Testing and polish                            | Done — 34 automated tests pass, plus manual testing in Chrome, Firefox, Edge and Firefox for Android (154.0) |
| M5        | Release preparation                           | Done — GitHub Releases, and v1.0.3 approved and listed on Firefox Add-ons; Chrome Web Store and Edge Add-ons distribution deferred |

The milestones were planned before the target markup was known, on the assumption that dynamic content might need a JavaScript observer. The notice turned out to be identifiable with CSS alone, so M2's dynamic handling needed no separate work: a stylesheet handles notices that appear later, navigation and re-renders on its own, with nothing to observe or tune. The automated test suite planned for M4 was also built during M1.

v1.0.3 is approved and listed on [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/chatgpt-help-hider/), for desktop Firefox and Firefox for Android. Chrome Web Store and Microsoft Edge Add-ons distribution is deferred.

## License

Released under the [MIT License](LICENSE).
