# Security Architecture

RedoSan Authenticity implements defense-in-depth across multiple layers: **Service Worker protection**, **6-layer file validation**, **domain origin self-check**, **XSS prevention**, **prototype pollution filtering**, and **secure coding practices**. This document describes each layer in detail.

---

## 1. Service Worker Security Layer

The Service Worker (`sw.js`) acts as a reverse proxy for all network requests, enforcing three security policies:

### 1.1 Dangerous Extension Blocklist (55 Extensions)

The SW intercepts all `fetch` events and blocks requests whose URL path ends with any of 55 dangerous extensions:

**Windows executables** (6): `.exe`, `.msi`, `.bat`, `.cmd`, `.ps1`, `.vbs`
**Linux executables** (9): `.elf`, `.sh`, `.bin`, `.run`, `.appimage`, `.deb`, `.rpm`, `.flatpak`, `.snap`
**Scripting languages** (12): `.py`, `.pl`, `.rb`, `.lua`, `.tcl`, `.awk`, `.php`, `.asp`, `.aspx`, `.jsp`, `.war`, `.js` (not in whitelist)
**macOS** (2): `.dmg`, `.pkg`
**Compiled/bytecode** (12): `.jar`, `.class`, `.wasm`, `.swf`, `.dll`, `.sys`, `.drv`, `.ocx`, `.cpl`, `.scr`, `.com`, `.pif`
**Documents with macros** (5): `.docm`, `.xlsm`, `.pptm`, `.dotm`, `.xlam`
**Other dangerous** (9): `.htaccess`, `.shtml`, `.cgi`, `.pl`, `.svg` (XSS vector), `.xml` (XXE vector), `.action`, `.gadget`, `.settingcontent-ms`

Any blocked request receives a **403 Forbidden** response with no content.

### 1.2 JavaScript Whitelist (20 Files)

Only the following JS files are allowed to load. Any other `.js` request is blocked with 403:

1. `/RedoSan-Authenticity/sw.js`
2. `/RedoSan-Authenticity/404.html`
3. `/RedoSan-Authenticity/Style_Web_Page/shared.js`
4. `/RedoSan-Authenticity/Style_Web_Page/navigation.js`
5. `/RedoSan-Authenticity/Style_Web_Page/simplified.js`
6. `/RedoSan-Authenticity/Style_Web_Page/professional.js`
7. `/RedoSan-Authenticity/Style_Web_Page/i18n.js`
8. `/RedoSan-Authenticity/Style_Web_Page/fingerprint_ui.js`
9. `/RedoSan-Authenticity/Style_Web_Page/watermark_advanced_ui.js`
10. `/RedoSan-Authenticity/Style_Web_Page/advanced_watermarking.js`
11. `/RedoSan-Authenticity/Style_Web_Page/metadata.js`
12. `/RedoSan-Authenticity/Style_Web_Page/certificate.js`
13. `/RedoSan-Authenticity/Watermark/watermark.js`
14. `/RedoSan-Authenticity/Watermark/watermark_core.js`
15. `/RedoSan-Authenticity/Pixel_Injection/pixel_injection.js`
16. `/RedoSan-Authenticity/Pixel_Injection/watermark_core_advanced.js`
17. `/RedoSan-Authenticity/Fingerprint/hashing.js`
18. `/RedoSan-Authenticity/C2PA/c2pa.js`
19. `/RedoSan-Authenticity/Timestamp/timestamp.js`
20. `/RedoSan-Authenticity/Metadata/metadata.js`

### 1.3 Embedded URL Detection (3 Layers)

The SW scans file content for embedded URLs at three encoding levels:

**Layer 1 — Plain URLs**: Detects `://` in file content (e.g., `https://evil.com`)
**Layer 2 — Single-encoded URLs**: Detects `%3a%2f%2f` (URL-encoded `://`) and `%2f%2f` (URL-encoded `//`)
**Layer 3 — Double-encoded URLs**: Uses `decodeURIComponent()` twice to detect triple-encoded patterns like `%253a%252f%252f`

After decoding, a regex checks for `//domain.` patterns (protocol-relative URLs with a dot after `//`).

The detection order is: `decodeURIComponent → toLowerCase → detect` with a try-catch for non-UTF-8 content.

### 1.4 Logo Hotlink Protection

Navigations to `/RedoSan-Authenticity/logo.png` or `/RedoSan-Authenticity/logo-black.png` are blocked with 403. The logos are only displayed via CSS `background-image` on `<div>` elements, preventing direct URL access.

---

## 2. Six-Layer File Validation (CLI)

Every file processed by the CLI passes through 6 validation layers:

### Layer 1: Extension Check
Checks the file extension against the 55-extension blocklist. Case-insensitive.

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
- PNG: verifies the `IEND` chunk exists (file ends with `00 00 00 00 49 45 4E 44 AE 42 60 82`)
- JPEG: verifies the `EOI` marker `FF D9` exists in the last 4 bytes
- Other formats: passes without verification

### Layer 6: Pooled Buffer Safety
Uses `readFileBytes()` to read the file into a raw Buffer. This prevents pooled-Buffer reuse attacks where a previously freed buffer's contents could leak across requests.

All layers can be bypassed with the `--allow-dangerous` flag.

---

## 3. Domain Origin Self-Check

All 19 browser JavaScript files include an IIFE at the top that performs a domain origin check:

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
- `downloadBlob()` `attrSafe` parameter (was previously a naive `replace(/"/g, '&quot;')` that allowed `onclick=` via HTML entity decoding)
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
In `watermark.js` and `cli/commands/watermark.js`, `parseInt()` is called on user-supplied data length. `parseInt` returns `NaN` for non-numeric input, and `NaN <= 0` is `false`, which would bypass bounds checks:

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
All 30+ `parseInt` calls across 5 files (`watermark_core.js`, `advanced_watermarking.js`, `watermark_core_advanced.js`, `simplified.js`, `watermark.js`) were audited and given explicit radix parameters (2 for binary, 10 for decimal).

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

This was fixed in `pixel_injection.js:785` and 4 instances in `watermark_core_advanced.js`.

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

## 10. Input Validation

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

## 11. Dependency Security

| Measure | Detail |
|---------|--------|
| **Dependabot** | Weekly npm + Actions updates, 5/3 PR limit |
| **npm audit** | Run in CI with `continue-on-error: true` |
| **Tar override** | `tar` overridden to 7.5.15 to fix 6 CVEs |
| **Password derivation** | `crypto.pbkdf2Sync` with 100,000 iterations (was SHA256) |
| **No external secrets** | C2PA test key is embedded (well-known, not for production) |
| **CDN SRI** | All CDN scripts use `integrity` hash + `crossorigin` |

---

## 12. Code Quality

| Metric | Status |
|--------|--------|
| **CodeQL alerts** | 0 open (30 resolved: 13 fixed, 17 dismissed with suppression comments) |
| **Dependabot alerts** | 0 open |
| **Secret Scanning** | 0 open |
| **Unit tests** | 65+ passing (Node 20 + 22) |
| **Coverage** | ~55% (CLI: 88%, commands: 70%) |
| **Linting suppression** | `// codeql[js/rule-id]` format for intentional code patterns |
