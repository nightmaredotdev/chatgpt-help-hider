# ChatGPT Help Hider

A small, standalone browser extension that hides the **"Help is available"** support notice that ChatGPT sometimes shows in its web interface.

> **Status: v1.0.3.** CSS-only, with no runtime JavaScript. Available on [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/chatgpt-help-hider/) for desktop Firefox and Firefox for Android. For Chrome and Edge, install it from the source on [GitHub Releases](https://github.com/nightmaredotdev/chatgpt-help-hider/releases).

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
| Mozilla Firefox | Manifest V3 (WebExtensions)    | Manually tested; on Firefox Add-ons |
| Firefox for Android | Manifest V3 (WebExtensions) | Manually tested (154.0); on Firefox Add-ons |
| Google Chrome   | Manifest V3                    | Manually tested; install from source |
| Microsoft Edge  | Manifest V3 (Chromium)         | Manually tested; install from source |

All browsers share one manifest and one stylesheet. Minimum versions: Firefox 128, Firefox for Android 142, and Chrome or Edge 105 (for the CSS `:has()` selector).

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

See [docs/MAINTENANCE.md](docs/MAINTENANCE.md) for what to do if the notice comes back, how to test, and how to release.

## License

Released under the [MIT License](LICENSE).
