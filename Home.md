# RedoSan Authenticity

**A comprehensive, 100% client-side digital authenticity suite** — watermark images, audio, and documents; fingerprint files with 21 hash algorithms; inject pixel data with 23 advanced algorithms; sign media with C2PA Content Credentials; create OpenTimestamps proofs; generate Decentralized Identity (DID) keypairs; produce Digital Passport certificates; analyze forensic tamper signals; convert between file formats; and generate unique identifiers — all without uploading a single byte to any server.

---

## Overview

RedoSan Authenticity is an all-in-one authenticity verification suite designed for journalists, artists, photographers, musicians, forensic analysts, content creators, and developers who need to prove the provenance and integrity of digital media. Unlike SaaS solutions that require uploading your files to third-party servers, every algorithm runs locally in your browser or via the Node.js CLI. The entire processing pipeline — from fingerprint extraction to C2PA signing — happens on your machine with zero network calls (except OpenTimestamps, which contacts timestamp servers).

The project evolved from a Python proof-of-concept into a production-grade JavaScript application with a dual-interface design: a **Simplified Mode** (10-step wizard) for one-click pipeline execution and a **Professional Mode** with per-algorithm control. The browser also features an **MPA (Multi-Page Application)** architecture where each tool has its own standalone page at `Style/pages/{name}/index.html`, allowing direct linking and deep navigation.

The suite includes **21 tools**, **3,500+ passing tests** across **58 unit test files + 37 E2E suites**, **59 CI/CD workflows**, and support for **8 languages**. The repository maintains zero open alerts across CodeQL, Dependabot, and Secret Scanning.

---

## What's New in v1.7

- **Face Biometric (21st tool)** — Register and verify face biometric descriptors for visual rights protection. Detection, registration, and matching all run in-browser — nothing is uploaded.
- **Pixel Injection reliability** — Colors fully restored after embedding; extraction round-trip fixed for all algorithms (DCT/DFT/DWT/Hybrid); secret-file-only input enforced with an embed-capacity guard.
- **Live-site stability** — Production breakdowns fixed (downloads, MPA navigation, i18n, caching); MPA router hides stale results on page swap; wizard lazy-load; MPA drop zones.
- **Security hardening** — nanoid pinned to patched versions, js-yaml upgraded, 10 npm audit vulnerabilities patched, 30 zizmor alerts closed, `npm ci` lockfile enforcement, GitHub Action SHAs pinned to real tag commits.
- **i18n quality** — 68 Arabic mistranslations corrected, i18n value-change detection + automatic sync, LibreTranslate translation backend.
- **CI modernization** — Gemini CLI review workflow; obsolete OpenRouter review removed; dev tooling centralized in `.tools/Developer_Toolkit`.
- **Certificate fix** — didSig object bug and phonecode null-safety.

---

## Feature Matrix

| Feature | Browser | CLI | Description |
|---------|---------|-----|-------------|
| **Fingerprinting** | ✅ | ✅ | 21 hash algorithms (17 cryptographic + 4 perceptual: pHash, aHash, dHash, wHash) |
| **Image Watermarking** | ✅ | ✅ | 9 core algorithms (LSB, DCT, Zero-bit, Fragile, Neural SS, Multi-bit, Patchwork, Adaptive, Statistical) |
| **Audio Watermarking** | ✅ | ✅ | 8 algorithms for WAV files (LSB, Phase Coding, Echo Hiding, DSSS, QIM, DWT, Patchwork, DCT) |
| **Document Watermarking** | ✅ | ✅ | 5 text techniques for DOCX/PDF/TXT (Whitespace, ZWC, Synonym, Line-Shift, Word-Shift) |
| **Pixel Injection** | ✅ | ✅ | 23 algorithms in 4 categories (Spatial 4, Frequency 4, Deep Learning 2, Professional 13) |
| **C2PA Provenance** | ✅ | ✅ | Read/write/verify C2PA manifests, ECDSA signing, JPEG APP11 + PNG c2pa chunk |
| **OpenTimestamps** | ✅ | ✅ | Create/verify/upgrade .ots proofs anchored to Bitcoin blockchain |
| **Metadata Analysis** | ✅ | ✅ | EXIF, XMP, IPTC, PNG chunk parsing, GPS coordinates |
| **Forensic Analysis** | ✅ | ✅ | Error Level Analysis (ELA), noise heatmaps, JPEG structure analysis, difference detection |
| **Decentralized ID (DID)** | ✅ | ✅ | DID:key generation (Ed25519, P-256, RSA), Base58 encoding, signing & verification |
| **Digital Passport** | ✅ | ✅ | PDF/DOCX/EPUB certificate with QR code, fingerprint/watermark/C2PA evidence, user info |
| **File Converter** | ✅ | ✅ | FFmpeg.wasm-based conversion between image/audio/video formats |
| **Face Biometric** | ✅ | ❌ | Register & verify face biometric descriptors for visual rights protection (detection, registration, matching) |
| **ID Forge** | ✅ | ✅ | UUID v4/v7, ULID, NanoID, SWHID generators with bulk mode |
| **AI Pipeline** | ✅ | ❌ | 10-step wizard: Upload → AI Question → User Info → Fingerprint → Timestamp → Watermark → Pixel Injection → C2PA → Certificate → Done |
| **Assistant Chatbot** | ✅ | ❌ | Raido bilingual (AR/EN) chatbot with 80+ intent patterns |

---

## AI Pipeline (Simplified Mode)

The simplified mode provides a guided **10-step wizard** that automates the entire authenticity workflow:

1. **Upload** — Drag-and-drop file with 68-extension blocklist + magic byte validation
2. **AI Question** — Describe what the image should contain (anthropic context)
3. **User Info** — Name, phone (46-country dropdown with auto-detection), email, website, social/music links
4. **Fingerprint** — Computes all 21 hash algorithms automatically
5. **Timestamp** — Creates an OpenTimestamps proof anchored to the Bitcoin blockchain
6. **Watermark** — Invisible watermark embedding with password protection (algorithm selected based on image type)
7. **Pixel Injection** — Injects the timestamp proof into pixel data using enhanced LSB
8. **C2PA Signing** — Final step: wraps watermarked+pixel-injected image with C2PA manifest (C2PA must be LAST because canvas `toBlob()` strips C2PA chunks)
9. **Digital Passport** — Generates PDF certificate with full provenance chain
10. **Done** — Download signed image + Certificate with all evidence

---

## Key Design Decisions

- **100% client-side**: No backend, no server uploads, no third-party authentication. All processing occurs in the browser or local CLI.
- **CLI reuses browser algorithms**: The Node.js CLI loads browser JS files via `vm.runInContext()` with browser API polyfills (canvas, crypto.subtle, ImageData), avoiding code duplication.
- **Dual-mode architecture**: SPA (Single Page App) via `index.html` with hash routing + MPA (Multi-Page App) with 21 standalone pages at `Style/pages/{name}/index.html`. The MPA router (`mpa-router.js`) enables seamless AJAX navigation between standalone pages and hides stale results on page swap.
- **CDN libraries pinned with SRI**: jsPDF, docx, QRious, JSZip, LameJS, FFmpeg.wasm are loaded from CDN with `integrity` hash + `crossorigin` attribute for subresource integrity.
- **C2PA is always the last step**: Because canvas `toBlob()` strips C2PA APP11/c2pa chunks, C2PA signing must be the final operation after all pixel-level modifications.
- **Domain origin self-check**: Every browser JS file wraps its code in an IIFE that verifies `window.location` matches `redo-san.github.io`, `localhost`, or `127.0.0.1`. On untrusted domains, the code silently refuses to execute.
- **Service Worker as security layer**: The SW blocks 68+ dangerous extensions, enforces a ~75-file JS/CSS/YML/HTML/JSON whitelist, detects embedded URLs at 3 encoding levels (plain, single-encoded, double-encoded), and protects logo files from hotlinking.
- **8-language internationalization**: Full UI translation in Arabic, German, English, Spanish, French, Japanese, Korean, and Chinese.

---

## Project Structure

```
RedoSan-Authenticity/
├── cli/                              # Node.js CLI (Commander.js)
│   ├── index.js                      # Entry point, 14+ subcommands
│   ├── menu.js                       # Interactive menu, ANSI colors, readline
│   ├── utils.js                      # Polyfills, file I/O, text extraction, PDF/DOCX helpers
│   ├── commands/                     # CLI command handlers (12 files)
│   │   ├── audio_watermark.js
│   │   ├── c2pa.js
│   │   ├── certificate.js
│   │   ├── converter.js
│   │   ├── did.js
│   │   ├── document_watermark.js
│   │   ├── fingerprint.js
│   │   ├── forensic.js
│   │   ├── id_forge.js
│   │   ├── metadata.js
│   │   ├── pixel_injection.js
│   │   └── watermark.js
│   ├── lib/id_forge.js               # CLI-specific ID generation
│   └── tests/                        # Test suite (58 unit files + 37 E2E suites, 3,500+ tests)
│       ├── did_test.js / fingerprint_test.js / watermark_core_test.js
│       ├── pixel_injection_test.js / advanced_watermarking_test.js
│       ├── audio_watermark_core_test.js / c2pa_cbor_test.js / c2pa_advanced_test.js
│       ├── document_watermark_test.js / document_watermark_ui_test.js
│       ├── forensic_test.js / id_forge_test.js / certificate_test.js
│       ├── converter_test.js / timestamp_test.js / metadata_test.js
│       ├── text_extractor_test.js / remove_watermark_test.js
│       └── e2e/                      # 37 end-to-end test files (incl. MPA suite)
│           ├── e2e_navigation_test.js / e2e_watermark_test.js
│           ├── e2e_audio_test.js / e2e_c2pa_test.js / e2e_did_test.js
│           ├── e2e_certificate_test.js / e2e_docw_test.js
│           ├── e2e_fingerprint_test.js / e2e_features_test.js
│           ├── e2e_metadata_test.js / e2e_timestamp_test.js
│           ├── e2e_pixel_injection_test.js / e2e_forensic_test.js
│           ├── e2e_converter_removal_test.js / e2e_misc_pages_test.js
│           └── e2e_music_persistence_test.js / e2e_hybrid_test.js
├── Watermark/                        # Core watermark algorithms
│   ├── watermark.js                  # 9 algorithms: LSB, DCT, Zero-bit, Fragile, Neural SS, Multi-bit, Patchwork, Adaptive, Statistical
│   ├── watermark_core.js             # Pure algorithm math: DCT8x8, IDCT8x8, YCbCr, embed/extract
│   └── utils.js                      # bits(), xor_bytes(), pw_key(), seededShuffle()
├── Pixel_Injection/                  # 23 pixel algorithms in 4 categories
│   ├── pixel_injection.js            # PixelInjection class
│   ├── watermark_core_advanced.js    # WatermarkCore: spatial, frequency, deep_learning, professional
│   ├── watermark_core_algorithms.js  # Algorithm-specific implementations
│   ├── watermark_core_transforms.js  # DCT/DWT/DFT transforms
│   ├── watermark_advanced_ui.js      # AdvancedWatermarkUI, robustness testing
│   └── advanced_watermarking.js      # Alternative AdvancedWatermarking class
├── Audio_Watermark/                  # Audio watermarking
│   ├── audio_watermark.js            # 8 algorithms, capacity estimation
│   └── audio_watermark_core.js       # WAV I/O, FFT, LSB/Phase/Echo/DSSS/QIM/DWT/Patchwork/DCT
├── Document_Watermark/               # Document/text watermarking
│   ├── document_watermark.js         # UI, embed/extract DOCX/PDF
│   ├── document_watermark_report.js  # PDF/DOCX/HTML report generators
│   ├── document_watermark_pdf.js     # PDF rebuild + export
│   ├── document_watermark_core.js    # Whitespace, ZWC, synonym, line-shift, word-shift
│   └── text_extractor.js             # DOCX/PDF/TXT extraction
├── Face_Biometric/                   # Face biometric rights protection
│   ├── face_engine.js                # Face detection + matching
│   ├── face_registry.js              # Registered face storage
│   └── face_ui.js                    # UI handlers
├── Fingerprint/                      # File hashing
│   ├── hashing.js                    # 17 pure-JS cryptographic hashes
│   ├── hashing_perceptual.js         # 4 perceptual hashes (ahash, dhash, phash, whash)
│   ├── fingerprint_ui.js             # UI handlers, download in 7 formats
│   └── hash_worker.js                # Web Worker
├── C2PA/                             # C2PA provenance
│   ├── c2pa.js                       # Read/write/verify C2PA, ECDSA signing
│   └── cbor.js                       # Minimal CBOR encode/decode for COSE Sign1
├── Decentralized_Identity_DID/
│   └── did.js                        # DID:key, Base58, Ed25519/P-256/RSA key gen
├── Certificate/                      # Digital Passport
│   ├── certificate.js                # Main entry point
│   ├── certificate_pdf.js            # PDF generation
│   ├── certificate_docx.js           # DOCX generation
│   ├── certificate_epub.js           # EPUB generation
│   ├── certificate_ots.js            # OTS integration
│   └── certificate_utils.js          # Shared utilities
├── Timestamp/
│   └── timestamp.js                  # OpenTimestamps create/verify/upgrade
├── Metadata/
│   └── metadata.js                   # EXIF reader, JPEG marker parser
├── Forensic/
│   ├── forensic.js                   # UI: ELA, noise heatmap, difference
│   └── forensic_core.js              # ELA analysis, noise analysis, JPEG markers
├── ID_Forge/
│   └── id_forge.js                   # UUID v4/v7, ULID, NanoID, SWHID generator
├── Converter/
│   ├── converter.js                  # FFmpeg-based conversion (all formats)
│   ├── ffmpeg.min.js                 # ffmpeg.wasm
│   └── ffmpeg-worker.js              # Web Worker
├── Assistant/
│   ├── assistant.js                  # Raido chatbot: 80+ intent patterns (AR+EN)
│   └── assistant_data.js             # Intent data
├── Style/                            # Browser frontend
│   ├── shared.js                     # Helpers, theme, drop zones, bot detection
│   ├── shared_validation.js          # File validation, dangerous content
│   ├── navigation.js                 # SPA routing, SEO titles/descriptions
│   ├── simplified.js                 # 10-step wizard (bootstrap)
│   ├── simplified_countries.js       # Country phone code data
│   ├── simplified_helpers.js         # Step helper functions
│   ├── simplified_renderers.js       # Step renderers
│   ├── search.js                     # Site search index
│   ├── i18n.js                       # Translation engine (8 languages)
│   ├── music-player.js               # Audio player for background music
│   ├── mpa-router.js                 # AJAX router for seamless audio across MPA pages
│   ├── cli-handler.js                # CLI command execution from browser
│   ├── style.css / responsive.css / rtl.css / music-player.css
│   ├── lang/                         # 8 translation files
│   │   ├── i18n-data.js + i18n-data-{ar,de,en,es,fr,ja,ko,zh}.js
│   │   └── en.json, ar.json, fr.json, de.json, es.json, zh.json, ja.json, ko.json
│   └── pages/                        # 21 standalone MPA pages
│       ├── about/ / audio-watermark/ / c2pa/ / certificate/ / contact/
│       ├── converter/ / did/ / document-watermark/ / face-biometric/ / fingerprint/ / forensic/
│       ├── home/ / id_forge/ / metadata/ / pixel-injection/ / privacy/
│       ├── search/ / social/ / timestamp/ / watermark/
│       └── removal-tools/
├── vendor/                           # Vendor libraries
│   ├── jspdf.umd.min.js, qrious.min.js, jszip.min.js
│   ├── pdf-lib.min.js, opentimestamps.min.js
├── sw.js                             # Service Worker (68+ ext blocklist, ~75 JS whitelist, URL detection)
├── 404.html                          # Threat-detection themed 404
├── index.html                        # SPA entry point (hash routing, 20 sections)
└── package.json                      # GPL-2.0, Node 20+
```

---

## Related Resources

- [GitHub Repository](https://github.com/Redo-San/RedoSan-Authenticity)
- [Live Demo](https://redo-san.github.io/RedoSan-Authenticity/)
- [Security Policy](https://github.com/Redo-San/RedoSan-Authenticity/security/policy)
- [Latest Release](https://github.com/Redo-San/RedoSan-Authenticity/releases)
- [Issue Tracker](https://github.com/Redo-San/RedoSan-Authenticity/issues)
