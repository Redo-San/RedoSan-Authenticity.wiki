# RedoSan Authenticity

**A comprehensive, 100% client-side digital authenticity tool** — watermark, fingerprint, timestamp, inject pixel data, and sign images with C2PA Content Credentials, all without uploading a single byte to any server.

---

## Overview

RedoSan Authenticity is an all-in-one authenticity verification suite designed for journalists, artists, photographers, and forensic analysts who need to prove the provenance and integrity of digital imagery. Unlike SaaS solutions that require uploading your media to third-party servers, every algorithm runs locally in your browser or via the Node.js CLI. The entire processing pipeline — from fingerprint extraction to C2PA signing — happens on your machine with zero network calls (except OpenTimestamps, which contacts timestamp servers).

The project evolved from a Python proof-of-concept into a production-grade JavaScript application with a dual-interface design: a **Simplified Mode** for one-click pipeline execution and a **Professional Mode** with per-algorithm control. Both interfaces share the same underlying 17 fingerprint algorithms, 9 core watermark algorithms, 14+ advanced watermark algorithms, pixel injection, C2PA read/write, OpenTimestamps integration, and full EXIF/XMP/IPTC metadata analysis.

All 70 tests pass on Node.js 20 and 22, all 30+ CodeQL alerts are resolved (0 open), and the repository has zero Dependabot and zero Secret Scanning alerts.

---

## Feature Matrix

| Feature | Browser | CLI | Description |
|---------|---------|-----|-------------|
| **Fingerprinting** | ✅ | ✅ | 17 hash algorithms + 4 perceptual hashes (pHash, aHash, dHash, wHash) |
| **Watermarking** | ✅ | ✅ | 9 core algorithms (LSB, DCT, DWT, random LSB, etc.) + 14+ advanced |
| **Pixel Injection** | ✅ | ✅ | Enhanced LSB, DCT-based, DWT-based embed/extract/analyze |
| **C2PA Signing** | ✅ | ✅ | JPEG APP11 and PNG c2pa chunk signing with test key |
| **C2PA Reading** | ✅ | ✅ | Extract and verify Content Credentials manifests |
| **Metadata** | ❌ | ✅ | EXIF, XMP, IPTC, PNG chunk analysis |
| **Timestamps** | ❌ | ✅ | OpenTimestamps create/verify/upgrade |
| **Digital Passport** | ✅ | ❌ | PDF certificate with QR code, watermark metrics, user info |
| **AI Pipeline** | ✅ | ❌ | Upload → AI question → fingerprint → timestamp → watermark → PI → C2PA |

---

## AI Pipeline (Simplified Mode)

The simplified mode provides a guided 8-step wizard that automates the entire authenticity workflow:

1. **Upload** — Drag-and-drop file with 55-extension blocklist + magic byte validation
2. **AI Question** — Describe what the image should contain (anthropic context)
3. **Fingerprint** — Computes all 17 hash algorithms + 4 perceptual hashes automatically
4. **Timestamp** — Creates an OpenTimestamps proof anchored to the Bitcoin blockchain
5. **Watermark** — Invisible watermark embedding with password protection (algorithm selected based on image type)
6. **Pixel Injection** — Injects the timestamp proof into pixel data using enhanced LSB
7. **C2PA Signing** — Final step: wraps watermarked+pixel-injected image with C2PA manifest (C2PA must be LAST because canvas `toBlob()` strips C2PA chunks)
8. **Done** — Download signed image + Digital Passport PDF with full provenance chain

The pipeline includes smart field validation for phone (46-country dropdown with auto-detection via Intl APIs → timezone city map), email, website, social links, and music links, with per-field visual warnings.

---

## Key Design Decisions

- **100% client-side**: No backend, no server uploads, no third-party authentication. All processing occurs in the browser or local CLI.
- **CLI reuses browser algorithms**: The Node.js CLI loads browser JS files via `vm.runInContext()` with browser API polyfills (canvas, crypto.subtle, ImageData), avoiding code duplication.
- **CDN libraries pinned with SRI**: jsPDF, docx, QRious, and JSZip are loaded from CDN with `integrity` hash + `crossorigin` attribute for subresource integrity.
- **C2PA is always the last step**: Because canvas `toBlob()` strips C2PA APP11/c2pa chunks, C2PA signing must be the final operation after all pixel-level modifications.
- **Domain origin self-check**: Every browser JS file wraps its code in an IIFE that verifies `window.location` matches `redo-san.github.io`, `localhost`, or `127.0.0.1`. On untrusted domains, the code silently refuses to execute.
- **Service Worker as security layer**: The SW blocks 55 dangerous extensions, enforces a 20-file JS whitelist, detects embedded URLs at 3 encoding levels (plain, single-encoded, double-encoded), and protects logo files from hotlinking.

---

## Project Structure

```
RedoSan-Authenticity/
├── cli/                    # Node.js CLI (Commander.js)
│   ├── index.js            # Entry point with 11 subcommands
│   ├── utils.js            # Shared utilities (6-layer validation, stripC2PA, etc.)
│   ├── menu.js             # Interactive numbered menu
│   └── commands/           # CLI command handlers
│       ├── fingerprint.js
│       ├── metadata.js
│       ├── watermark.js
│       ├── timestamp.js
│       ├── c2pa.js
│       └── pixel_injection.js
├── Fingerprint/            # Image hashing algorithms
│   └── hashing.js          # 17 hash algos + 4 perceptual hashes
├── Metadata/               # EXIF/XMP/IPTC reader
│   └── metadata.js         # Metadata extraction
├── Watermark/              # Core watermark algorithms
│   ├── watermark.js        # Algorithm picker + common logic
│   └── watermark_core.js   # 9 core algorithms
├── Pixel_Injection/        # Pixel injection + advanced watermarking
│   ├── pixel_injection.js  # Enhanced LSB, DCT, DWT + analysis
│   ├── watermark_core_advanced.js  # 14+ advanced algorithms
│   └── advanced_watermarking.js     # Advanced embedding
├── C2PA/                   # Content Credentials
│   └── c2pa.js             # Sign + read JPEG/PNG C2PA
├── Timestamp/              # OpenTimestamps integration
│   └── timestamp.js        # OTS create/verify/upgrade
├── Style_Web_Page/         # Browser frontend
│   ├── navigation.js       # SPA routing, SEO titles/descriptions
│   ├── simplified.js       # Simplified mode 8-step wizard
│   ├── professional.js     # Professional mode per-algorithm UI
│   ├── fingerprint_ui.js   # Fingerprint UI handlers
│   ├── watermark_advanced_ui.js  # Advanced watermark UI
│   ├── advanced_watermarking.js  # Browser advanced watermark
│   ├── metadata.js         # Browser metadata viewer
│   ├── certificate.js      # Digital Passport PDF generation
│   ├── shared.js           # Common utilities (SW register, escHtml, validation)
│   ├── i18n.js             # Internationalization (AR/EN) + sanitizeHtml
│   ├── style.css           # All styling
│   └── lang/               # Translation files
│       ├── en.json
│       └── ar.json
├── cli/tests/               # Test suite (node:test)
│   ├── utils.test.js       # CLI utility tests (validation, stripC2PA)
│   ├── fingerprint.test.js
│   ├── metadata.test.js
│   ├── watermark.test.js
│   ├── pixel_injection.test.js
│   └── c2pa.test.js
├── .github/                # CI/CD + security automation
│   ├── workflows/
│   │   ├── ci.yml          # Test + coverage + npm audit
│   │   ├── deploy-pages.yml# GitHub Pages deploy
│   │   ├── stale.yml       # Auto-close stale issues/PRs
│   │   └── labeler.yml     # Auto-label PRs
│   ├── dependabot.yml      # Weekly npm + actions updates
│   └── labeler.yml         # PR label rules
├── sw.js                   # Service Worker (55 ext blocklist, JS whitelist, URL detection)
├── 404.html                # Enhanced 404 with same threat detection as SW
├── index.html              # Main SPA entry point
├── package.json
└── start.bat / start.sh    # Quick-start scripts
```

---

## Related Resources

- [GitHub Repository](https://github.com/Redo-San/RedoSan-Authenticity)
- [Security Policy](https://github.com/Redo-San/RedoSan-Authenticity/security/policy)
- [Latest Release](https://github.com/Redo-San/RedoSan-Authenticity/releases)
- [Issue Tracker](https://github.com/Redo-San/RedoSan-Authenticity/issues)
