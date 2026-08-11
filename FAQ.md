# Frequently Asked Questions

---

## General

### What is RedoSan Authenticity?
A 100% client-side suite for proving the authenticity and provenance of digital media. It combines image watermarking (9 algorithms), audio watermarking (8 algorithms), document watermarking (5 techniques), fingerprinting (21 hash algorithms), pixel injection (23 algorithms), C2PA Content Credentials, OpenTimestamps, forensic analysis, Decentralized Identity (DID), Digital Passport certificates, file conversion, ID generation, and metadata analysis — all running locally in your browser or via a Node.js CLI. No data is ever uploaded to a server (except OpenTimestamps, which contacts Bitcoin timestamp servers).

### Who is this for?
Journalists verifying photo authenticity, artists proving ownership of digital artwork, photographers establishing provenance, musicians protecting audio content, forensic analysts examining image integrity, content creators documenting their workflow, developers integrating authenticity checks, legal professionals needing evidentiary documentation, and anyone who needs to demonstrate that a digital file has not been tampered with since a known point in time.

### Is it free?
Yes, it is open-source under the **GPL-2.0 license**. You can use it, modify it, and distribute it freely, provided you comply with the license terms.

### Is it production-ready?
The project is stable. All **3,500+ tests** pass across **58 unit test files + 37 E2E suites**, 59 CI/CD workflows enforce code quality, 30+ CodeQL alerts are resolved (0 open), and all core algorithms are functionally complete. The tool is actively maintained with regular updates.

### Does it work offline?
The browser version requires an internet connection for the initial page load (to load CDN libraries: jsPDF, docx, QRious, JSZip, LameJS, FFmpeg.wasm). After that, all processing is local. The CLI version works fully offline once dependencies are installed.

---

## Technical

### What file formats are supported?

| Format | Fingerprint | Watermark | Pixel Inject | C2PA Read | C2PA Write | Audio WM | Doc WM | Metadata | Timestamp |
|--------|-------------|-----------|-------------|-----------|------------|----------|--------|----------|-----------|
| JPEG | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| PNG | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| BMP | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| TIFF | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| WebP | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| WAV | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| DOCX | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| PDF | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| TXT | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |

### How many algorithms does each tool offer?

| Tool | Algorithms |
|------|-----------|
| **Image Watermark** | 9 (LSB, DCT, Zero-bit, Fragile, Neural SS, Multi-bit, Patchwork, Adaptive, Statistical) |
| **Audio Watermark** | 8 (LSB, Phase Coding, Echo Hiding, DSSS, QIM, DWT, Patchwork, DCT) |
| **Document Watermark** | 5 (Whitespace, ZWC, Synonym, Line-Shift, Word-Shift) |
| **Pixel Injection** | 23 across 4 categories (Spatial 4, Frequency 4, Deep Learning 2, Professional 13) |
| **Fingerprint** | 21 (17 cryptographic + 4 perceptual) |
| **ID Forge** | 5 (UUID v4, UUID v7, ULID, NanoID, SWHID) |
| **DID** | 3 key types (Ed25519, P-256, RSA) |
| **Certificate** | 3 output formats (PDF, DOCX, EPUB) |

### How do the image watermark algorithms differ?
- **Spatial algorithms** (LSB, Zero-bit, Fragile, Patchwork, Adaptive): Modify pixel values directly. High capacity, low robustness.
- **Frequency algorithms** (DCT, Multi-bit): Transform the image, modify coefficients, inverse-transform. Lower capacity, higher robustness.
- **Hybrid algorithms** (Neural SS, Statistical): Combine approaches for balanced performance.

### Which watermark algorithm should I use?
- **For maximum capacity**: LSB or Adaptive
- **For best robustness against cropping**: Multi-bit or Statistical
- **For best overall balance**: DCT (Frequency domain)
- **For tamper detection**: Fragile
- **For PNG-only workflows**: Any algorithm works
- **For JPEG workflows**: DCT-based algorithms survive JPEG compression better, but none are 100% robust

### Why doesn't DCT survive JPEG compression perfectly?
DCT-based watermarking modifies frequency coefficients. JPEG compression reapplies its own DCT with quantization, which alters or destroys the watermarked coefficients. Even at JPEG quality 100, some quantization occurs. This is a fundamental limitation of transform-domain watermarking combined with lossy compression.

### Can watermarking and pixel injection be used together?
Spatial algorithms share the same bit positions, so they can interfere if used on the same image. Frequency-domain algorithms operate on different transform coefficients and can generally coexist, though capacity is reduced. The Simplified Mode pipeline handles this automatically by using different algorithm families for watermarking vs. pixel injection.

### What is C2PA and why must it be last?
C2PA (Coalition for Content Provenance and Authenticity) is an industry standard for embedding provenance metadata in media files. The manifest contains claims about who created the content, when, and with what tools. **C2PA must be the last pixel operation** because canvas operations (`toBlob()`, `toDataURL()`, `loadImage()`) strip C2PA chunks from image data. If you watermark after C2PA signing, the C2PA manifest is lost.

### What is DID and how is it used?
DID (Decentralized Identifier) provides a way to create self-sovereign digital identities. RedoSan Authenticity supports DID:key method with Ed25519, P-256, and RSA key types. DIDs can be used to sign file fingerprints, creating a cryptographic link between the file and the identity. The signature can be verified independently.

### How does the domain origin self-check work?
All browser JavaScript files start with an IIFE that checks `window.location` against a regex allowing only `redo-san.github.io`, `localhost`, and `127.0.0.1`. On untrusted domains, the code silently refuses to execute. This prevents cloned repositories from being deployed on malicious domains while appearing functional.

### How does the MPA architecture work?
Each tool has its own standalone HTML page at `Style/pages/{name}/index.html`. The MPA router (`mpa-router.js`) intercepts internal link clicks, fetches the target page via AJAX, swaps only the content area, and updates the URL via `pushState`. This preserves the audio player, sidebar state, and all JS state across navigations. The SPA entry point (`index.html`) remains fully functional with hash-based routing.

---

## Security

### Is my data safe?
Yes. The entire tool runs client-side in your browser or locally on your machine. No images, metadata, or personal information is uploaded to any server. The only network calls are:
1. CDN library loading (initial page load)
2. OpenTimestamps calendar (for timestamp creation)
3. Bitcoin block explorers (for timestamp verification)
4. FFmpeg.wasm core (loaded once from CDN)

### How are passwords handled?
Passwords are used to seed a pseudo-random number generator for algorithms that require randomized pixel selection. The CLI additionally uses `crypto.pbkdf2Sync` with **100,000 iterations** for key derivation. Passwords are never sent over the network.

### What happens if someone steals the C2PA key?
The embedded C2PA key is a **well-known test key** from the C2PA specification. It is not intended for production use. In a production deployment, you would replace it with your own key pair. Anyone with the test key can create valid C2PA manifests, which is why the tool is designed for transparency (the key is public) rather than cryptographic trust.

### How does the Service Worker protect against malicious files?
The SW intercepts all fetch requests and enforces:
1. **68+ dangerous extensions** blocked (exe, sh, py, elf, jar, dll, etc.)
2. **~75-file JavaScript whitelist** — any unlisted .js file gets 403
3. **4 CSS files** whitelisted
4. **22 HTML pages** whitelisted
5. **60+ YML/YAML files** whitelisted (workflow files)
6. **8 JSON config files** whitelisted
7. **12 external CDN URLs** whitelisted
8. **Embedded URL detection** at 3 encoding levels (plain, single-encoded, double-encoded)
9. **Logo hotlink protection** — direct navigation to logo files returns 403

### What protection exists against automated bots?
The browser UI includes `checkAutomation()` which detects headless Chrome, Puppeteer, Playwright, Selenium, and other automation frameworks. When detected, a warning overlay is displayed. Detection methods include checking `navigator.webdriver`, `navigator.plugins.length`, and several other automation-specific properties.

### Can the security layers be bypassed?
The CLI's 6-layer validation can be bypassed with `--allow-dangerous`. The Service Worker's whitelists are enforced at the SW level and cannot be bypassed by client-side JavaScript (though a motivated user could disable the SW in DevTools). The domain origin self-check is trivially patched by removing the IIFE — it is a deterrent, not a cryptographic safeguard.

### What CodeQL alerts were fixed?
30+ CodeQL alerts were resolved:
- **13+ fixed**: Incomplete URL sanitization, missing null checks, prototype pollution, XSS via innerHTML, regex denial of service, insecure random number generation, `Math.random` for security contexts, incomplete multi-character sanitization, unsigned integer handling
- **17+ dismissed** with suppression comments (intentional patterns like the tag-whitelist approach in `sanitizeHtml`)

### Are there any known vulnerabilities?
Zero open alerts across CodeQL, Dependabot, and Secret Scanning. Multiple npm dependencies are overridden to patched versions: `tar` (7.5.15), `serialize-javascript` (7.0.6), `glob` (13.0.6), `got` (11.8.5), `tmp` (0.2.7), `uuid` (14.0.0), `js-yaml` (4.2.0), `markdown-it` (14.2.0), and `smol-toml` (1.6.1). `npm audit` runs in CI but is allowed to fail (some transitive dependencies may have low-severity advisories).

---

## Browser

### Why is the page blank when I open it locally?
The domain origin self-check in all JS files blocks execution on any domain other than `redo-san.github.io`, `localhost`, or `127.0.0.1`. Make sure you are accessing via `http://localhost:PORT` or `http://127.0.0.1:PORT`.

### How do I switch between Simplified and Professional modes?
Use the mode toggle buttons in the header. Simplified mode provides a guided 10-step pipeline. Professional mode provides per-algorithm control in individual sections. The mode is persisted in `history.state` for back/forward navigation.

### How do I change the language?
Click the language toggle button (🌐) in the top-right corner to switch between **8 languages**: Arabic, German, English, Spanish, French, Japanese, Korean, and Chinese. The setting is applied immediately and all UI text is re-translated. RTL/LTR direction is updated automatically.

### Can I access individual tools directly?
Yes! Each tool has its own standalone MPA page:
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/watermark/`
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/audio-watermark/`
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/fingerprint/`
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/pixel-injection/`
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/c2pa/`
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/did/`
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/certificate/`
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/forensic/`
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/converter/`
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/id_forge/`
- `https://redo-san.github.io/RedoSan-Authenticity/Style/pages/document-watermark/`
- (and more: metadata, timestamp, about, contact, privacy, social, search)

### Why does the Digital Passport PDF look different from what I see on screen?
The PDF is generated client-side using jsPDF, which has limitations in layout rendering compared to HTML/CSS. The PDF prioritizes data completeness over visual fidelity. All hash values, timestamps, user info, C2PA claims, and watermark data are included.

---

## Development

### How do I add a new watermark algorithm?
1. Add the embed/extract functions in `Watermark/watermark_core.js`
2. Add the algorithm entry in `Watermark/watermark.js` (algorithm list + switch case)
3. Add the algorithm to the CLI handler in `cli/commands/watermark.js`
4. Add tests in `cli/tests/watermark_core_test.js`

### How do I add a new language translation?
1. Copy `Style/lang/i18n-data-en.js` to `Style/lang/i18n-data-{code}.js`
2. Translate all values (keep keys unchanged)
3. Add the language to `Style/i18n.js` language list
4. Add the language file path to `sw.js` JS whitelist

### How do I add a new file to the JS whitelist?
Update both `sw.js` and `404.html` — they maintain identical whitelists. Add the path to the `JS_WHITELIST` array in both files.

### How do I add a new MPA page?
1. Create `Style/pages/{name}/index.html` using `_page_template.html`
2. Add the page content section (extracted from `index.html`)
3. Add the path to `sw.js` HTML whitelist
4. Update `404.html` HTML whitelist
5. Update `Style/navigation.js` for standalone mode detection

### Why does the CLI use `vm.runInContext()` instead of `require()`?
The browser JS files use top-level `function` and `var` declarations. In Node.js, `require()` wraps the module in a function scope, making these declarations private. `vm.runInContext()` executes in the global scope of a new V8 context, making all declarations available to subsequent modules.

### How do I run a single test file?
```bash
node --test cli/tests/did_test.js
node --test cli/tests/fingerprint_test.js
node --test cli/tests/audio_watermark_core_test.js
node --test cli/tests/document_watermark_test.js
```

### How do I run end-to-end tests?
```bash
# All E2E tests
node --test cli/tests/e2e/e2e_navigation_test.js
```

### How do I debug a CLI command?
```bash
NODE_ENV=debug node cli/index.js fingerprint image.png
```

### How do I test the Service Worker locally?
1. Open DevTools → Application → Service Workers
2. Check "Update on reload" to force SW update
3. Use the SW pane to inspect cached requests, blocked URLs, and registered routes
4. The SW only activates on `localhost`, `127.0.0.1`, or `redo-san.github.io`

### How do I check code quality before committing?
The project has local check commands:
```bash
npm run check         # Lint + Biome + Stylelint + Madge + core tests
npm run check:quick   # Quick auto-fix + core tests
npm run check:full    # Full audit (lint, biome, stylelint, markdownlint, cspell, madge, depcheck, tests)
npm run check:fix     # Auto-fix all lint/format/style issues
```

### What pre-commit hooks are configured?
Husky runs lint-staged on every commit:
- JS files → `eslint --fix`
- CSS files → `stylelint --fix`
- JSON/YAML/MD files → `biome check --write`
- Commit messages → `commitlint` (Conventional Commits)
