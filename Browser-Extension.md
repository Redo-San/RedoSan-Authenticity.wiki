# Browser Extension

The **RedoSan Authenticity Inspector** is a companion browser extension that
inspects an image locally and reports cryptographic and perceptual
fingerprints plus a C2PA presence check. Version 0.1.0 is inspection only:
no embedding, no network calls, no host permissions, and nothing runs on page
load.

- Chrome/Edge build: Manifest V3 (unpacked)
- Firefox build: Manifest V2 (temporary or AMO-unlisted signed XPI)
- Shared fingerprint code with the web app, so hashes match the CLI and browser

The extension is distributed **off-store** as GitHub Release assets. There is
no store listing and no store account.

---

## What it does

| Surface       | Behaviour                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------- |
| Context menu  | Right-click any image, choose **Inspect with RedoSan**; the report panel opens in the page's shadow DOM |
| Toolbar popup | Drop, paste, or choose a file; the report can be copied as JSON                                         |
| Options page  | Pick the UI language (English/Arabic) and which hashes are computed                                     |
| C2PA          | Reports whether a C2PA manifest is present (read-only presence check)                                   |
| Fingerprints  | Cryptographic hashes plus the four perceptual hashes (pHash, aHash, dHash, wHash)                       |

Access is granted through `activeTab` only when the user opens the popup or
picks the context-menu entry. The extension does not inject scripts on page
load, does not read browsing history, and makes no network requests.

---

## Install

### Windows installer

Download `RedoSan-Inspector-Setup-0.1.0.exe` from the
[`ext-v0.1.0` release](https://github.com/Redo-San/RedoSan-Authenticity/releases/tag/ext-v0.1.0).

- Installs per user under `%LOCALAPPDATA%\RedoSan\AuthenticityInspector` — no
  elevation prompt, no registry policy.
- Copies the Chrome/Edge build, the Firefox build, the XPI and `INSTALL.txt`.
- Registers a normal uninstaller in **Apps & features**.
- Does **not** force-install anything: the remaining step is always
  **Load unpacked** in the browser.

The installer is not code-signed, so SmartScreen can warn on first run. Verify
the download against `SHA256SUMS.txt` before running it, then choose
**More info → Run anyway** if you trust the hash.

### Chrome or Edge (unpacked)

1. Unzip `redosan-authenticity-inspector-0.1.0-chrome.zip`, or use the folder
   the installer created at
   `%LOCALAPPDATA%\RedoSan\AuthenticityInspector\chrome`.
2. Open `chrome://extensions` (or `edge://extensions`).
3. Turn on **Developer mode**.
4. Choose **Load unpacked** and select the unzipped folder.
5. Pin the extension from the puzzle-piece menu.

Chrome keeps the extension across restarts. It may show a developer-mode
notice; dismiss it. Remove it with the usual **Remove** button.

### Firefox

Release Firefox refuses permanently installed unsigned add-ons. Two options:

**A. Temporary (any build, lost on restart)**

1. Open `about:debugging#/runtime/this-firefox`.
2. Choose **Load Temporary Add-on** and select `manifest.json` inside the
   unzipped Firefox build (or the XPI).

**B. Permanent (free, unlisted)**

1. Create a free AMO account and upload
   `redosan-authenticity-inspector-0.1.0-firefox.zip` (rename it to `.xpi`)
   through the **unlisted** channel.
2. Attach `redosan-authenticity-inspector-0.1.0-sources.zip` as the source
   archive.
3. AMO returns a signed XPI that is not listed publicly. Open
   `about:addons` → gear icon → **Install Add-on From File**.

Firefox ESR, Developer Edition and Nightly accept
`xpinstall.signatures.required=false` in `about:config` instead (the build carries a
fixed add-on ID, `inspector@redo-san.github.io`, which that route requires).

---

## Release assets

All five files below are attached to the [`ext-v0.1.0` release](https://github.com/Redo-San/RedoSan-Authenticity/releases/tag/ext-v0.1.0) and mirrored, byte for byte, onto every main release from [`v2.1.0`](https://github.com/Redo-San/RedoSan-Authenticity/releases/tag/v2.1.0) onward; the latest [`v2.1.1`](https://github.com/Redo-San/RedoSan-Authenticity/releases/tag/v2.1.1) carries the complete set.

| Asset                                              | Contents                                                |
| -------------------------------------------------- | ------------------------------------------------------- |
| `redosan-authenticity-inspector-0.1.0-chrome.zip`  | MV3 build for Chrome and Edge                           |
| `redosan-authenticity-inspector-0.1.0-firefox.zip` | MV2 build for Firefox (rename to `.xpi` for AMO)        |
| `redosan-authenticity-inspector-0.1.0-sources.zip` | Source archive for AMO review or a reproducible rebuild |
| `RedoSan-Inspector-Setup-0.1.0.exe`                | Per-user Windows installer for both builds              |
| `SHA256SUMS.txt`                                   | Checksums for every binary asset; verify with `sha256sum -c SHA256SUMS.txt`    |

---

## Why there is no store listing

- **Chrome Web Store** requires a one-time registration fee. Without it the
  only Windows path left is a local CRX, and Chrome has blocked external
  installs from a local CRX on Windows since Chrome 33. The registry
  `update_url` route points at the Web Store, and the enterprise
  `ExtensionSettings` route only auto-installs off-store extensions on
  domain-joined machines.
- **Firefox AMO** is free, but release and beta builds refuse unsigned
  extensions with no override. The `xpinstall.signatures.required` switch is
  honored only in ESR, Developer Edition and Nightly, so it does not help with a
  regular release or beta install. The free **unlisted** signing channel above does.
- **Edge Add-ons and Opera add-ons** are free but add accounts, review cycles
  and listing maintenance for a ~90 KB inspector that makes no network calls.
  The Chrome build already loads in Edge.

---

## Build from source

```bash
cd extension
npx -y npm@11.20.0 install       # installs WXT and runs `wxt prepare`
npx -y npm@11.20.0 run dev       # Chrome dev build with hot reload
npx -y npm@11.20.0 run build     # production build in .output/chrome-mv3
npx -y npm@11.20.0 run build:firefox
npx -y npm@11.20.0 test          # node:test suite (no browser needed)
npx -y npm@11.20.0 run zip       # release package
npx -y npm@11.20.0 run verify:release
```

Release builds are produced by the **Extension Release** workflow
(`workflow_dispatch`): it runs the unit tests, builds both packages, verifies
that every archive has a root `manifest.json` and matches the v1 scope,
compiles the NSIS installer, writes `SHA256SUMS.txt`, and publishes from
`main`. The default tag is `ext-v<extension/package.json version>`.

---

## See also

- [[Installation]] — CLI and web app setup
- [[Security]] — threat model and defense layers
- [[FAQ]] — common questions
- [`extension/`](https://github.com/Redo-San/RedoSan-Authenticity/tree/main/extension) — source, distribution and store-listing notes
