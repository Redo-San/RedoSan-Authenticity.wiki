# Architecture

This document describes the internal architecture of RedoSan Authenticity, covering the dual-interface design, the CLI's polyfill layer, the data pipeline, and how browser and Node.js environments share code.

---

## High-Level Design

```
┌─────────────────────────────────────────────────────────────┐
│                    User Interfaces                          │
│  ┌──────────────┐  ┌────────────────┐  ┌────────────────┐  │
│  │ CLI (Node.js) │  │ Simplified     │  │ Professional   │  │
│  │ Commander.js  │  │ Mode (Browser) │  │ Mode (Browser) │  │
│  └──────┬───────┘  └───────┬────────┘  └───────┬────────┘  │
└─────────┼──────────────────┼──────────────────┼────────────┘
          │                  │                  │
┌─────────▼──────────────────▼──────────────────▼────────────┐
│                    Shared Algorithm Layer                   │
│  ┌──────────┐ ┌──────────┐ ┌─────────┐ ┌───────────────┐  │
│  │ Watermark│ │ Fingerpr.│ │ Pixel   │ │ C2PA          │  │
│  │ Core (9) │ │ (17+4)   │ │Inject   │ │ Sign/Read     │  │
│  └──────────┘ └──────────┘ └─────────┘ └───────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌─────────┐                    │
│  │ Advanced │ │ Metadata │ │ Timestmp│                    │
│  │ WMark(14)│ │ EXIF/XMP │ │ OTS     │                    │
│  └──────────┘ └──────────┘ └─────────┘                    │
└────────────────────────────────────────────────────────────┘
          │
┌─────────▼──────────────────────────────────────────────────┐
│              Polyfill Layer (CLI only)                     │
│  crypto.subtle │ document.createElement('canvas') │        │
│  ImageData     │ globalThis.window │ Buffer I/O            │
└────────────────────────────────────────────────────────────┘
```

---

## The Polyfill Architecture (CLI)

The CLI runs browser-original JavaScript files using `vm.runInContext()`. This is necessary because the browser code uses top-level `function` and `var` declarations that are module-scoped in Node.js — `require()` would fail.

The polyfills are defined in `cli/utils.js` and injected into the V8 context before each module is loaded:

### Polyfills Provided

| Browser API | Node.js Implementation |
|-------------|----------------------|
| `crypto.subtle.digest()` | `crypto.createHash()` for SHA family; custom implementations for SM3, WHIRLPOOL, xxHash |
| `crypto.subtle.importKey()` | No-op stub (not used in CLI context) |
| `crypto.subtle.deriveBits()` | `crypto.pbkdf2Sync()` with 100,000 iterations |
| `document.createElement('canvas')` | `new canvas.Canvas()` from the `canvas` npm package |
| `HTMLCanvasElement.getContext('2d')` | `canvas.CanvasRenderingContext2D` |
| `CanvasRenderingContext2D.getImageData()` | Returns `{ data: Buffer, width, height }` |
| `CanvasRenderingContext2D.putImageData()` | Writes pixel data back to canvas |
| `globalThis.ImageData` | Constructor that accepts `(data, width, height)` |
| `globalThis.window` | Empty object (for `window.location` checks that always pass in CLI) |
| `atob` / `btoa` | Standard Node.js Buffer encoding |

### Why `vm.runInContext()` Instead of `require()`?

The browser JavaScript files are written with browser conventions:

```javascript
// Browser file structure (top-level declarations)
function embedWatermark(ctx, message, password) { ... }
function extractWatermark(ctx, password) { ... }
```

In Node.js, `require()` wraps the module in a function scope, so these top-level declarations would be private. `vm.runInContext()` executes the code in the global scope of a new V8 context, making all declarations available to subsequent modules.

### Module Loading Order

```
cli/utils.js ──→ Polyfills ──→ cli/context.js (shared context)
                ↓
     ┌─────────────────────┐
     │ Browser JS File 1   │ ← vm.runInContext(src, context)
     │                     │
     │ var fingerprint;     │
     │ function pHash() {} │
     │ ...                  │
     └─────────────────────┘
                ↓
     ┌─────────────────────┐
     │ Browser JS File 2   │ ← can call fingerprint, pHash, etc.
     │                     │
     │ ...                  │
     └─────────────────────┘
```

---

## Data Pipeline (Simplified Mode)

The simplified mode orchestrates an 8-step pipeline. Each step produces data that is consumed by subsequent steps:

```
Step 1: Upload
  Output: File object, ArrayBuffer, Object URL
  Stored: window._simpleFile, window._simpleArrayBuffer,
          window._simpleObjectUrl

Step 2: AI Question
  Output: Question string, Answer string
  Stored: window._simpleAIQuestion, window._simpleAIAnswer

Step 3: User Info
  Output: { name, phone, email, website, social, music }
  Stored: window._simpleUserInfo

Step 4: Fingerprint
  Input: ArrayBuffer → hashing.js
  Output: { md5, sha1, sha256, ..., phash, ahash, dhask, whash }
  Stored: window._simpleFingerprint
  Visual: Progress bar, results table

Step 5: Timestamp
  Input: ArrayBuffer → timestamp.js
  Output: OTS file (Uint8Array), timestamp hash
  Stored: window._simpleOtsData, window._simpleOtsHash
  Visual: Progress bar "Creating timestamp..."

Step 6: Watermark
  Input: canvas, message (includes timestamp hash), password
  Algorithm: watermark_core.js (auto-selected)
  Output: watermarked canvas/blob
  Stored: window._simpleWmBlobUrl
  Visual: Progress bar "Embedding watermark..."

Step 7: Pixel Injection
  Input: watermarked canvas, OTS data, password
  Algorithm: pixel_injection.js (enhanced_lsb)
  Output: pixel-injected canvas/blob
  Stored: window._simplePiBlobUrl
  Visual: Progress bar "Injecting pixel data..."

Step 8: C2PA Signing (LAST)
  Input: pixel-injected blob, user info, social links
  Process: c2pa.js → adds C2PA manifest to JPEG APP11 or PNG c2pa chunk
  Output: C2PA-signed blob
  Stored: window._c2paSignedUrl
  Visual: Progress bar "Signing with C2PA..."

Step 9: Done
  Input: final signed blob, all stored data
  Output: Download button, Digital Passport PDF
  Visual: Lightbox preview, clear button
```

**Critical constraint**: C2PA signing must be the **last** step because canvas's `toBlob()` and `toDataURL()` strip C2PA chunks from the image data. Any operation after C2PA signing would lose the Content Credentials.

---

## State Management

The browser uses a global state object pattern (properties on `window`) rather than a framework like React or Vue:

| Property | Type | Purpose |
|----------|------|---------|
| `window._simpleFile` | File | Uploaded file reference |
| `window._simpleArrayBuffer` | ArrayBuffer | Raw file data for hashing |
| `window._simpleObjectUrl` | string | Object URL for image preview |
| `window._simpleAIQuestion` | string | AI question text |
| `window._simpleAIAnswer` | string | AI answer text |
| `window._simpleUserInfo` | object | { name, phone, email, website, social, music } |
| `window._simpleFingerprint` | object | All hash results |
| `window._simpleOtsData` | Uint8Array | OTS file bytes |
| `window._simpleOtsHash` | string | Timestamp hash hex |
| `window._simpleWmBlobUrl` | string | Watermarked image URL |
| `window._simplePiBlobUrl` | string | Pixel-injected image URL |
| `window._c2paSignedUrl` | string | Final C2PA-signed image URL |
| `window._wmLastBlobUrl` | string | Watermark blob URL tracker (for cleanup) |

State is cleared by `clearSimpleData()` which nullifies all properties, revokes Object URLs, and calls `initSimplified()` to reset the UI.

---

## Navigation System

The browser uses the **History API** for SPA routing:

```javascript
// Navigation is state-based
history.pushState(
  { modeOverlay: 'simplified', modeSet: true, page: 'simple-page' },
  '',
  '?mode=simplified'
)
```

The `popstate` event listener restores UI state:

| History State | Effect |
|---------------|--------|
| `{ modeOverlay: null, modeSet: false, page: 'home' }` | Show landing page |
| `{ modeOverlay: 'simplified', modeSet: true, page: 'simple-page' }` | Show simplified mode |
| `{ modeOverlay: 'professional', modeSet: true, page: 'prof-page' }` | Show professional mode |
| `{ modeOverlay: null, modeSet: false, page: 'about' }` | Show about page |

SEO is handled via `PAGE_TITLES` and `PAGE_DESCS` maps in `navigation.js`. On every `showPage()` call, `document.title` and the `<meta name="description">` tag are updated.

---

## CLI Architecture

The CLI uses **Commander.js** v14 for command parsing:

```
cli/index.js
├── program.version() / .description()
├── program.command('fingerprint')
│   ├── .option('-i, --image <file>')
│   ├── .option('-a, --algorithm <algo>')
│   ├── .option('--json')
│   └── .option('-o, --output <file>')
├── program.command('metadata')
│   └── ...
├── program.command('watermark')
│   ├── .command('embed')
│   └── .command('extract')
├── program.command('pixel-injection')
│   ├── .command('embed')
│   ├── .command('extract')
│   └── .command('analyze')
├── program.command('timestamp')
│   ├── .command('create')
│   ├── .command('verify')
│   └── .command('upgrade')
├── program.command('c2pa')
│   ├── .command('read')
│   └── .command('write')
└── program.command('menu')
    └── Interactive numbered menu (inquirer-style)
```

Each command handler:
1. Validates the input file through the 6-layer validation pipeline
2. Loads the required browser JS modules via `vm.runInContext()`
3. Calls the relevant function with CLI-provided parameters
4. Formats and outputs results (text or JSON)

---

## Internationalization Architecture

The i18n system in `Style_Web_Page/i18n.js`:

```
i18n.js
├── let currentLang = 'en'
├── const translations = { en: {...}, ar: {...} }
├── function __(key, fallback)
│   └── Returns translation or fallback
├── function setLanguage(lang)
│   ├── Updates currentLang
│   ├── Sets dir="rtl" / dir="ltr" on <html>
│   └── Re-translates all [data-i18n] elements
├── function initI18n()
│   └── Detects browser language, loads translations
└── function sanitizeHtml(text)
    ├── Tag whitelist: h2, h3, p, ul, li, a, br, strong, em, b, i, code, pre, blockquote, ol, span, div
    ├── Strips event handlers (onclick=, onerror=, etc.)
    ├── Strips javascript: URLs from href/src
    └── Returns safe HTML string
```

The `sanitizeHtml()` function is applied to 5 known-safe i18n keys that contain HTML: `page.about`, `page.privacy`, `page.contact`, `page.social`, and `shared.drop_file`.
