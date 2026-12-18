# FreeSpace — Tab Session Manager

[简体中文](README_zh.md) · [MIT license](LICENSE)

FreeSpace is a Chrome extension inspired by OneTab. It saves lists of tabs from the open windows in your browser profile, groups their links by site or category, and closes eligible unpinned tabs. Search the saved sessions by title, URL, or keyword, then reopen individual links or a group.

## Install from source

Use Chrome 116 or later, as specified in [manifest.json](manifest.json). This repository documents unpacked installation. It does not link to a verified Chrome Web Store listing or a packaged release.

```bash
git clone https://github.com/shengdabai/FreeSpace.git
cd FreeSpace
```

In a separate Chrome profile for testing, open `chrome://extensions/`, enable **Developer mode**, choose **Load unpacked**, and select the directory containing `manifest.json`. No npm install or build is required to load the extension. See [Chrome's extension documentation](https://developer.chrome.com/docs/extensions/).

The current manifest uses a Chrome background service worker and does not include a Firefox background script. The Gecko metadata alone does not make this build work in Firefox. See [MDN's background compatibility notes](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/background#browser_support).

## First collection

1. In the test profile, open a few disposable pages, with one pinned and one unpinned. Save any work first. Clicking the toolbar icon starts collection across open windows in that profile, not just the current window. The manifest also suggests `Cmd+Shift+M` on macOS or `Ctrl+Shift+M` elsewhere, if Chrome assigns that shortcut.
2. FreeSpace tries to detect forms that might contain unsaved work. If it prompts, cancel, dismiss, or let it time out to keep tabs open. That path can still save a session. An audio notification is only a warning and does not hold the tabs open. Detection is incomplete and cannot tell whether every form is saved.
3. On the close path, the session is saved before FreeSpace attempts to close unpinned tabs and open its dashboard. Pinned tabs can appear in the saved session without being closed. Internal pages such as `chrome://` are skipped. If the initial session write fails, tabs are not closed.

## Undo, reopen, and storage

- **Undo:** Use the dashboard banner within five seconds of the latest recorded collection. It targets only tabs that were actually closed and tries their original windows and positions where possible. If a window is gone, the tab can open elsewhere. Undo is a short-lived browser-session record, not a permanent backup.
- **Reopen:** After the timer expires, select a saved session in the dashboard. Click a link or choose **Restore this group** to open new tabs at those URLs. This can create duplicates, especially for pinned tabs or tabs that were not closed. Neither Undo nor reopening brings back unsaved forms, page history, or other live page state.
- **Storage:** Sessions, including titles, URLs and window grouping, use local IndexedDB. Settings use the extension's local storage. FreeSpace has no session export or cloud sync. Deleting sessions, clearing extension data, uninstalling, or losing the profile can remove the only saved copy. Reopening a link and loading a site's icon may contact that site.

## Directory Structure

```text
FreeSpace/
├── manifest.json       # Chrome Manifest V3 extension manifest
├── background.js       # Service worker handling tab collection & shortcuts
├── dashboard/          # Saved session dashboard UI (index.html, app.js, style.css)
├── lib/                # Classifier, IndexedDB storage, undo, summarizer, i18n, utils
├── _locales/           # Extension localization bundles (en/, zh/)
├── icons/              # Extension icons (16/48/128 PNG & SVG)
├── tab-merge-design/   # Architecture notes and design diagrams
├── tests/              # Vitest unit tests with mocked browser/storage APIs
├── package.json        # Test scripts and devDependencies (package-lock.json)
├── README_zh.md        # Simplified Chinese documentation
├── SECURITY.md         # Security reporting policy
└── LICENSE             # MIT License
```

## Develop and test

Use Node.js 22.12+ on the Node 22 release line, or Node.js 24. From the repository root:

```bash
npm ci
npm test
```

The [tests](tests/) use browser/storage mocks to check classification, title cleanup, dashboard rendering, and saving a session before closing tabs. They do not verify live Chrome permissions, notifications, or restore behavior in a real profile.

Code entry points are the [background worker](background.js), [dashboard](dashboard/app.js), [session storage](lib/storage.js), and [Undo implementation](lib/undo.js). Report general issues in [GitHub Issues](https://github.com/shengdabai/FreeSpace/issues) and use [SECURITY.md](SECURITY.md) for security reports. Do not include private session URLs.

## License

Distributed under the [MIT License](LICENSE).
