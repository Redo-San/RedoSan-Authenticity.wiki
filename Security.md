# Security Architecture

RedoSan Authenticity implements defense-in-depth across multiple layers: **Service Worker protection**, **6-layer file validation**, **domain origin self-check**, **XSS prevention**, **prototype pollution filtering**, **bot/automation detection**, **VPN detection**, and **secure coding practices**. This document describes each layer in detail.

---

## 1. Service Worker Security Layer

The Service Worker (`sw.js`) acts as a reverse proxy for all network requests, enforcing security policies across five whitelists:

### 1.1 Dangerous Extension Blocklist (68+ Extensions)

The SW intercepts all `fetch` events and blocks requests whose URL path ends with any dangerous extension:

**Windows executables** (11): `.exe`, `.msi`, `.bat`, `.cmd`, `.com`, `.scr`, `.pif`, `.msu`, `.msp`, `.reg`, `.inf`
**Scripting** (14): `.ps1`, `.psm1`, `.psd1`, `.vbs`, `.vbe`, `.jse`, `.wsf`, `.wsh`, `.hta`, `.ws`, `.vb`, `.vba`, `.sh`, `.bash`
**Linux/Unix executables** (9): `.elf`, `.so`, `.ko`, `.deb`, `.rpm`, `.run`, `.appimage`, `.flatpak`, `.snap`
**macOS** (2): `.app`, `.dmg`
**Compiled/bytecode** (7): `.dll`, `.ocx`, `.sys`, `.drv`, `.jar`, `.swf`, `.class`
**Programming languages** (5): `.py`, `.pl`, `.rb`, `.lua`, `.tcl`, `.awk`
**Documents with macros** (5): `.xls`, `.xlsx`, `.ppt`, `.pptx`, `.rtf`, `.odt`, `.ods`, `.odp`
**Other dangerous** (5): `.gadget`, `.cpl`, `.mst`, `.action`, `.apk`
**Archive** (1): `.zip`

Any blocked request receives a **403 Forbidden** response with a threat-detection themed HTML page.

### 1.2 JavaScript Whitelist (~75+ Files)

Only the following JS files are allowed to load. Any other `.js` request is blocked with 403:

**Service Worker**: `sw.js`
**Style/ (core UI)**: `shared.js`, `shared_validation.js`, `navigation.js`, `i18n.js`, `search.js`, `mpa-router.js`, `music-player.js`, `cli-handler.js`, `simplified.js`, `simplified_countries.js`, `simplified_helpers.js`, `simplified_renderers.js`
**Watermark/**: `watermark.js`, `watermark_core.js`, `utils.js`
**Pixel_Injection/**: `pixel_injection.js`, `watermark_core_advanced.js`, `watermark_core_algorithms.js`, `watermark_core_transforms.js`, `watermark_advanced_ui.js`, `advanced_watermarking.js`
**Audio_Watermark/**: `audio_watermark.js`, `audio_watermark_core.js`
**Document_Watermark/**: `document_watermark.js`, `document_watermark_core.js`, `document_watermark_report.js`, `document_watermark_pdf.js`, `text_extractor.js`
**Fingerprint/**: `hashing.js`, `hashing_perceptual.js`, `fingerprint_ui.js`, `hash_worker.js`
**C2PA/**: `c2pa.js`, `cbor.js`
**Certificate/**: `certificate.js`, `certificate_pdf.js`, `certificate_docx.js`, `certificate_epub.js`, `certificate_ots.js`, `certificate_utils.js`
**Timestamp/**: `timestamp.js`
**Metadata/**: `metadata.js`
**Forensic/**: `forensic.js`, `forensic_core.js`
**ID_Forge/**: `id_forge.js`
**Converter/**: `converter.js`, `ffmpeg-worker.js`, `ffmpeg.min.js`
**Assistant/**: `assistant.js`, `assistant_data.js`
**DID/**: `did.js`
**lang/**: `i18n-data.js`, `i18n-data-ar.js`, `i18n-data-de.js`, `i18n-data-en.js`, `i18n-data-es.js`, `i18n-data-fr.js`, `i18n-data-ja.js`, `i18n-data-ko.js`, `i18n-data-zh.js`
**vendor/**: `jspdf.umd.min.js`, `qrious.min.js`, `jszip.min.js`, `pdf-lib.min.js`, `opentimestamps.min.js`
**config/**: `eslint.config.mjs`, `commitlint.config.mjs`, `madge.config.js`, `workbox-config.js`, `lighthouserc.js`, `jsdom-test-config.js`, `dev-server.js`
**scripts/**: `fix-orphan-labels.js`

### 1.3 CSS Whitelist (4 Files)

Only whitelisted CSS files are allowed:
- `/RedoSan-Authenticity/Style/style.css`
- `/RedoSan-Authenticity/Style/rtl.css`
- `/RedoSan-Authenticity/Style/responsive.css`
- `/RedoSan-Authenticity/Style/music-player.css`

### 1.4 HTML Whitelist (22 Pages)

The SW whitelists all SPA and MPA HTML pages:
- `index.html` — SPA entry point
- `404.html` — Custom error page
- `Style/index.html` — Style directory entry
- 21 standalone MPA pages under `Style/pages/{name}/index.html`

### 1.5 YML/YAML Whitelist (60+ Files)

All GitHub workflow files and configuration files are whitelisted individually.

### 1.6 JSON Whitelist (8 Files)

Configuration files: `package.json`, `package-lock.json`, `.markdownlint.json`, `.stylelintrc.json`, `backstop.json`, `biome.json`, `cspell.json`, `typedoc.json`.

### 1.7 External CDN Whitelist (12 URLs)

Cross-origin requests are only allowed for specific CDN URLs (jsPDF, docx, QRious, JSZip, LameJS, FFmpeg.wasm, C2PA WebAssembly).

### 1.8 Embedded URL Detection (3 Layers)

The SW scans URL paths for embedded URLs at three encoding levels:

**Layer 1 — Plain URLs**: Detects `://` in the URL path
**Layer 2 — Single-encoded URLs**: Detects `%3a%2f%2f` (URL-encoded `://`) and `%2f%2f` (URL-encoded `//`)
**Layer 3 — Double-encoded URLs**: Applies `decodeURIComponent()` twice to detect triple-encoded patterns like `%253a%252f%252f`

After decoding, a regex checks for `//domain.` patterns (protocol-relative URLs with a dot after `//`).

### 1.9 Logo Hotlink Protection

Navigations to `/RedoSan-Authenticity/logo.png` or `/RedoSan-Authenticity/logo-black.png` are blocked with 403. The logos are only displayed via CSS `background-image` on `<div>` elements, preventing direct URL access.

---

## 2. Six-Layer File Validation (CLI + Browser)

Every file processed passes through 6 validation layers:

### Layer 1: Extension Check
Checks the file extension against the 68-extension blocklist. Case-insensitive.

### Layer 2: Magic Bytes
Reads the first 4-8 bytes of the file and compares against known signatures:
- PNG: `89 50 4E 47 0D 0A 1A 0A`
- JPEG: `FF D8 FF`
- Returns `true` for unknown MIME types (allows TIFF, BMP, WebP, etc.)

### Layer 3: Content Scan
Scans the file as UTF-8 text for:
- `<script` tags
- `onerror=`, `onload=`, `onclick=` event handlers
- `javascript:` URLs
- Data URIs: `data:text/html`, `data:application/x-javascript`
- Base64-encoded script tags: `PHNjcmk` (base64 of `<scri`)

### Layer 4: Document Threat Detection
For PDF files (magic bytes `25 50 44 46`):
- Scans for `/JavaScript` and `/JS` entries
- Detects `/OpenAction` auto-execute entries
- Rejects files larger than 10 MB

### Layer 5: File Structure Verification
- PNG: verifies the `IEND` chunk exists
- JPEG: verifies the `EOI` marker `FF D9` exists in the last 4 bytes
- Other formats: passes without verification

### Layer 6: Pooled Buffer Safety
Uses `readFileBytes()` to read the file into a raw Buffer. This prevents pooled-Buffer reuse attacks where a previously freed buffer's contents could leak across requests.

All layers can be bypassed with the `--allow-dangerous` flag on the CLI.

---

## 3. Domain Origin Self-Check

All browser JavaScript files include an IIFE at the top that performs a domain origin check:

```javascript
(function(){
  if (typeof window !== 'undefined' && window.location) {
    var host = window.location.hostname;
    if (!/^https?:\/\/(.*\.)?(redo-san\.github\.io|localhost|127\.0\.0\.1)(:\d+)?(\/|$)/.test(window.location.origin + '/')) {
      return;  // Silently refuse to execute on untrusted domains
    }
  }
  // ... actual module code ...
})();
```

The regex allows:
- `https://redo-san.github.io/` (production)
- `https://*.redo-san.github.io/` (subdomains)
- `http://localhost/` (development)
- `http://127.0.0.1/` (development)
- Any port number
- Any path

On untrusted domains, the code **silently fails** — no console error, no alert, just a no-op. This prevents cloned repositories from being deployed on malicious domains while appearing functional.

In the CLI, `window` is polyfilled to an empty object (`globalThis.window = {}`), so `window.location` is `undefined` and the check is skipped.

---

## 4. XSS Prevention

### 4.1 `sanitizeHtml()` Function
All user-facing text that may contain HTML is sanitized through `sanitizeHtml()`:

**Tag whitelist approach** (not regex removal):
```javascript
var safeTags = /<\/?(h[23]|p|ul|li|a(?: href)?|br|strong|em|b|i|code|pre|blockquote|ol|span|div)\b[^>]*>/gi;
```

Only tags in the whitelist survive. All other tags are stripped.

**Event handler removal** (on whitelisted tags):
```javascript
var eventPattern = /\s+on\w+\s*=\s*(?:"[^"]*"|'[^']*'|[^\s>]+)/gi;
```
Removes `onclick=`, `onerror=`, `onload=`, etc. from allowed tags.

**JavaScript URL removal**:
```javascript
var jsPattern = /\bhref\s*=\s*(?:"javascript:[^"]*"|'javascript:[^']*')/gi;
```
Removes `href="javascript:..."` from `<a>` tags.

### 4.2 `escHtml()` Function
For text content (no HTML intended), `escHtml()` encodes:

| Character | Encoding |
|-----------|----------|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&quot;` |
| `'` | `&#39;` |

Used in:
- `downloadBlob()` `attrSafe` parameter
- Pixel injection detection results (`JSON.stringify` → `escHtml()`)
- Service Worker error messages

### 4.3 JSON Safe Rendering
`pixel_injection.js` wraps `JSON.stringify(result)` in `escHtml()` when setting `innerHTML` to prevent XSS via crafted extraction results.

---

## 5. Prototype Pollution Prevention

The `getAdvancedOptions()` function in `pixel_injection.js` filters out prototype pollution keys:

```javascript
function getAdvancedOptions(form) {
  var opts = {};
  for (var key in form) {
    if (form.hasOwnProperty(key)) {
      var lower = key.toLowerCase();
      if (lower === '__proto__' || lower === 'constructor' || lower === 'prototype') continue;
      // ...
    }
  }
  return opts;
}
```

This prevents an attacker from polluting `Object.prototype` via crafted form field names. The check is case-insensitive (`__Proto__`, `Constructor`).

---

## 6. Integer Overflow / NaN Protection

### 6.1 NaN Bounds Check Bypass (CVE-analog C1)
In `watermark.js` and CLI handlers, `parseInt()` is called on user-supplied data length. `parseInt` returns `NaN` for non-numeric input, and `NaN <= 0` is `false`, which would bypass bounds checks:

```javascript
// Vulnerable: if dlen is NaN, this check passes
if (dlen <= 0 || dlen > 64) throw new Error('...');

// Fixed: NaN is caught first
if (isNaN(dlen) || dlen <= 0 || dlen > 64) throw new Error('...');
```

### 6.2 Key Collision via `| 0` Truncation (CVE-analog H2)
Hash key generation used `| 0` for 32-bit truncation, which could cause key collisions:

```javascript
// Vulnerable: (a*31 + b) | 0 uses signed 32-bit, discarding overflow info
var key = arr.reduce(function(a,b) { return (a*31 + b) | 0; }, 0);

// Fixed: first 4 bytes as unsigned 32-bit integer
var key = ((arr[0] << 24) | (arr[1] << 16) | (arr[2] << 8) | arr[3]) >>> 0;
```

### 6.3 Missing Radix in parseInt (M3)
All 30+ `parseInt` calls across the codebase were audited and given explicit radix parameters (2 for binary, 10 for decimal).

### 6.4 Signed Integer in `unpack32()`
The `unpack32()` function in `shared.js` now uses `>>> 0` to ensure unsigned 32-bit values, preventing negative values from being used as loop bounds or array indices.

---

## 7. Null-Byte Truncation (C3)

Pixel injection extraction previously stopped at null bytes (`charCode === 0`), allowing an attacker to truncate the extracted message:

```javascript
// Vulnerable: stops at first \0 byte
if (charCode === 0) break;

// Fixed: continues reading all bytes, nulls are valid data
```

This was fixed across all pixel injection and advanced watermarking modules.

---

## 8. Blob URL Leak Prevention

Object URLs are revoked before being overwritten to prevent memory leaks:

```javascript
// In C2PA signing
if (window._c2paSignedUrl) URL.revokeObjectURL(window._c2paSignedUrl);
window._c2paSignedUrl = newUrl;

// In watermark operations
if (window._wmLastBlobUrl) URL.revokeObjectURL(window._wmLastBlobUrl);
window._wmLastBlobUrl = newUrl;
```

`clearSimpleData()` also iterates all stored Object URLs and revokes them.

---

## 9. C2PA Race Condition Fix

The `runC2paStep()` function previously dispatched a redundant `change` event on the file input:

```javascript
// Removed: this caused the validation to run twice asynchronously
fileInput.dispatchEvent(new Event('change'));
```

The file is already validated at upload time. Removing the redundant event eliminated a race condition where C2PA would sign an image before watermark/pixel-injection completed.

---

## 10. Bot / Automation Detection

The browser UI includes detection for automated browsers:

- `checkAutomation()` — Detects headless Chrome, Puppeteer, Playwright, Selenium
- `showBotOverlay()` — Displays a warning overlay when automation is detected
- Detection methods: `navigator.webdriver`, `navigator.plugins.length`, `navigator.languages`, `chrome.app`, `window.callPhantom`, `window._selenium`, etc.

---

## 11. VPN Detection

- `detectWebRTCIPs()` — Uses WebRTC to detect local/public IP mismatch
- `startAsyncVPNDetection()` — Asynchronous VPN/proxy detection with timeout
- Results are displayed in the UI for user awareness, not used for blocking

---

## 12. Input Validation

### Phone
- Digits-only enforced with warning on non-digit input
- Per-country `maxlength` via `COUNTRY_CODES[n].len`
- Country auto-detection chain: `Intl.NumberFormat` → `DateTimeFormat` → `Collator` → `navigator.languages` → timezone city map (301 IANA zones) → fallback null

### Email
- Regex: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`
- `maxlength="20"`
- Red warning box displayed on invalid input
- Re-validated at submission time in `simpleNext()`

### Website
- Auto-prefixed with `https://` (avoids double prefix)
- Regex: `/^https?:\/\/[^\s/$.?#].[^\s]*$/i`
- `maxlength="30"`

### Social/Music/C2PA Links
- URL format validated on input with visual indicator
- `maxlength="80"`
- Re-validated at C2PA submission time

---

## 13. Dependency Security

| Measure | Detail |
|---------|--------|
| **Dependabot** | Weekly npm + Actions updates, configurable PR limit |
| **npm audit** | Run in CI with `continue-on-error: true` |
| **Overrides** | `tar` (7.5.15), `serialize-javascript` (7.0.6), `glob` (13.0.6), `got` (11.8.5), `tmp` (0.2.7), `uuid` (14.0.0), `js-yaml` (4.2.0), `markdown-it` (14.2.0), `smol-toml` (1.6.1) |
| **Password derivation** | `crypto.pbkdf2Sync` with 100,000 iterations |
| **No external secrets** | C2PA test key is embedded (well-known, not for production) |
| **CDN SRI** | All CDN scripts use `integrity` hash + `crossorigin` attribute |

---

## 14. Code Quality

| Metric | Status |
|--------|--------|
| **CodeQL alerts** | 0 open (30+ resolved) |
| **Dependabot alerts** | 0 open |
| **Secret Scanning** | 0 open |
| **Unit tests** | 3,500+ passing across 58 unit files + 37 E2E suites (Node 22 + 24) |
| **CI/CD workflows** | 59 active workflows |
| **Linting suppression** | `// codeql[js/rule-id]` format for intentional code patterns |
