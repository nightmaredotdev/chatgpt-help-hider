# Maintenance

The extension is one CSS rule (`src/content.css`) and a manifest. Older, longer docs (design decisions, investigation, test history) are in Git history at tag `v1.0.3`.

## If the notice comes back

ChatGPT probably changed the notice's markup, so the rule no longer matches. Nothing else is affected.

1. Check that the extension is enabled. In Firefox, check in `about:addons` that it still has access to `chatgpt.com`.
2. On a page showing the notice, run the snippet below in the DevTools Console. It prints each "Help is available" match and its ancestors, and sends nothing anywhere. Also copy the notice wrapper's `outerHTML` (Inspect → right-click the element → Copy → Copy outerHTML). Remove conversation text and personal data.
3. Put the new wrapper structure in `tests/fixtures/notice.html` and `noticeMarkup()` in `tests/helpers.js`. `selector.test.js` also checks the icon fragment and `mt-3` class directly.
4. Rewrite the rule in `src/content.css`, and the copy in the README. Keep it structural and narrow: **never match on text**, or real messages containing the phrase would be hidden.
5. Test and release as below.

```js
(() => {
  const NEEDLE = 'Help is available';
  const keep = (n) => n === 'id' || n === 'role' || n === 'class' || n.startsWith('aria-') || n.startsWith('data-');
  const describe = (el) =>
    `<${el.tagName.toLowerCase()} ${[...el.attributes]
      .filter((a) => keep(a.name))
      .map((a) => `${a.name}="${a.value.slice(0, 120)}"`)
      .join(' ')}>`;
  const walker = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT);
  const hits = [];
  while (walker.nextNode()) {
    if (walker.currentNode.nodeValue.includes(NEEDLE)) hits.push(walker.currentNode.parentElement);
  }
  hits.forEach((el, i) => {
    const lines = [];
    for (let node = el, d = 0; node && node !== document.body && d < 15; node = node.parentElement, d++) {
      lines.push('  '.repeat(d) + describe(node));
    }
    console.log(`Match ${i + 1}:\n${lines.join('\n')}`);
  });
  console.log(`${hits.length} match(es); shadow roots on page: ${
    [...document.querySelectorAll('*')].filter((e) => e.shadowRoot).length}`);
})();
```

## Firefox add-on ID

`browser_specific_settings.gecko.id` is `{5a921c4b-e146-45b7-b5f2-2632c0b29fc1}`. **Never change or remove it.** Firefox Add-ons would treat a new ID as a different extension, and existing users would stop getting updates. Forks should use their own ID.

## Testing

GitHub runs `npm test` and the lint below on every push to `main` and every pull request (`.github/workflows/test.yml`; documentation-only changes are skipped).

- `npm install`, then `npm test` (Node `^22.22.2 || ^24.15.0 || >=26`).
- `npx --yes web-ext lint --source-dir src --no-config-discovery`: expect no errors and one warning, `KEY_FIREFOX_UNSUPPORTED_BY_MIN_VERSION`. It's because `data_collection_permissions` needs Firefox 140 while the minimum is 128, kept for Firefox 128 ESR. That's deliberate and harmless.
- Firefox for Android, with the phone connected over ADB and **Remote debugging via USB** on in Firefox's settings:
  `npx --yes web-ext run -t firefox-android --source-dir src --adb-device <device-id> --firefox-apk org.mozilla.firefox`
  (use `org.mozilla.firefox_beta` for Beta, `org.mozilla.fenix` for Nightly).
- Live check in each browser: the notice is hidden with no flash on load; the rest of the message stays visible and nothing else disappears; a message containing "Help is available" stays visible; it stays hidden after switching chats and reloading; it reappears when the extension is disabled.

## Releasing

1. Set the same new version in `src/manifest.json`, `package.json` and `package-lock.json` (both fields). It must be higher than every version uploaded to Firefox Add-ons.
2. Run the tests and lint above.
3. Commit, tag `vX.Y.Z` on `main`, push both, and publish a GitHub Release from the tag.
4. Run `npx --yes web-ext build --source-dir src` (output goes to the Git-ignored `web-ext-artifacts/`) and upload the `.zip` as a new version of the listing in the Firefox Add-on Developer Hub.
