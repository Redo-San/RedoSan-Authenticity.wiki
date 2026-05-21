# Frequently Asked Questions

---

## General

### What is RedoSan Authenticity?
A 100% client-side tool for proving the authenticity and provenance of digital images. It combines watermarking, fingerprinting, pixel injection, C2PA Content Credentials, OpenTimestamps, and forensic metadata analysis — all running locally in your browser or via a Node.js CLI. No data is ever uploaded to a server (except OpenTimestamps, which contacts Bitcoin timestamp servers).

### Who is this for?
Journalists verifying photo authenticity, artists proving ownership, photographers establishing provenance, forensic analysts examining image integrity, and anyone who needs to demonstrate that an image has not been tampered with since a known point in time.

### Is it free?
Yes, it is open-source under the MIT license. You can use it, modify it, and distribute it freely.

### Is it production-ready?
The project is in **beta** on the `beta-release` branch. All 65+ tests pass, 30+ CodeQL alerts are resolved, and the core algorithms are functionally complete. However, some edge cases (particularly around JPEG compression survival of DCT-based watermarks) are still being improved.

### Does it work offline?
The browser version requires an internet connection for the initial page load (to load CDN libraries: jsPDF, docx, QRious, JSZip). After that, all processing is local. The CLI version works fully offline once dependencies are installed.

---

## Technical

### What file formats are supported?

| Format | Fingerprint | Watermark | Pixel Inject | C2PA Read | C2PA Write | Metadata | Timestamp |
|--------|-------------|-----------|-------------|-----------|------------|----------|-----------|
| JPEG | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| PNG | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| BMP | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| TIFF | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| WebP | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |

### How do the watermark algorithms differ?
- **Spatial algorithms** (LSB, Random LSB, LSB Parity, Patchwork): Modify pixel values directly. High capacity, low robustness.
- **Frequency algorithms** (DCT, DWT, Spread Spectrum): Transform the image, modify coefficients, inverse-transform. Lower capacity, higher robustness.
- **Redundancy algorithms** (DCT Redundancy, DWT Redundancy): Same as frequency but embed the message 3 times with majority voting for error correction.

### Which watermark algorithm should I use?
- **For maximum capacity**: LSB or Random LSB
- **For best robustness against cropping**: Spread Spectrum
- **For best overall balance**: DCT Redundancy (×3 majority voting, 98.6% accuracy)
- **For PNG-only workflows**: Any algorithm works
- **For JPEG workflows**: DCT-based algorithms survive JPEG compression better, but none are 100% robust

### Why doesn't DCT survive JPEG compression?
DCT-based watermarking modifies frequency coefficients. JPEG compression reapplies its own DCT with quantization, which alters or destroys the watermarked coefficients. Even at JPEG quality 100, some quantization occurs. This is a fundamental limitation of transform-domain watermarking combined with lossy compression.

### Can watermarking and pixel injection be used together?
Spatial algorithms (LSB, Random LSB) share the same bit positions, so they will interfere if used on the same image. Frequency-domain algorithms (DCT, DWT) operate on different transform coefficients and can generally coexist, though capacity is reduced.

### What is C2PA and why must it be last?
C2PA (Coalition for Content Provenance and Authenticity) is an industry standard for embedding provenance metadata in media files. The manifest contains claims about who created the content, when, and with what tools. **C2PA must be the last step** because canvas operations (`toBlob()`, `toDataURL()`, `loadImage()`) strip C2PA chunks from image data. If you watermark after C2PA signing, the C2PA manifest is lost.

### How does the domain origin self-check work?
All 19 browser JavaScript files start with an IIFE that checks `window.location` against a regex allowing only `redo-san.github.io`, `localhost`, and `127.0.0.1`. On untrusted domains, the code silently refuses to execute. This prevents cloned repositories from being deployed on malicious domains while appearing functional.

---

## Security

### Is my data safe?
Yes. The entire tool runs client-side in your browser or locally on your machine. No images, metadata, or personal information is uploaded to any server. The only network call is to the OpenTimestamps calendar (for timestamp creation) and Bitcoin block explorers (for timestamp verification).

### How are passwords handled?
Passwords are used to seed a pseudo-random number generator for algorithms that require randomized pixel selection (Random LSB, Spread Spectrum). The CLI additionally uses `passwordToSeed()` which applies `crypto.pbkdf2Sync` with 100,000 iterations. Passwords are never sent over the network.

### What happens if someone steals the C2PA key?
The embedded C2PA key is a **well-known test key** from the C2PA specification. It is not intended for production use. In a production deployment, you would replace it with your own key pair. Anyone with the test key can create valid C2PA manifests, which is why the tool is designed for transparency (the key is public) rather than cryptographic trust.

### How does the Service Worker protect against malicious files?
The SW intercepts all fetch requests and enforces:
1. **55 dangerous extensions** blocked (exe, sh, py, elf, jar, etc.)
2. **20-file JavaScript whitelist** — any unlisted .js file gets 403
3. **Embedded URL detection** at 3 encoding levels (plain, single-encoded, double-encoded)
4. **Logo hotlink protection** — direct navigation to logo files returns 403

### Can the security layers be bypassed?
The CLI's 6-layer validation can be bypassed with `--allow-dangerous`. The Service Worker's 55-extension blocklist and JS whitelist are enforced at the SW level and cannot be bypassed by client-side JavaScript (though a motivated user could disable the SW in DevTools). The domain origin self-check is trivially patched by removing the IIFE — it is a deterrent, not a cryptographic safeguard.

### What CodeQL alerts were fixed?
30 CodeQL alerts were resolved:
- 13 **fixed**: Incomplete URL sanitization, missing null checks, prototype pollution, XSS via innerHTML, regex denial of service, insecure random number generation, `Math.random` for security contexts, incomplete multi-character sanitization
- 17 **dismissed** with suppression comments (intentional patterns like the tag-whitelist approach in `sanitizeHtml`, which is a design choice over regex-based removal)

### Are there any known vulnerabilities?
Zero open alerts across CodeQL, Dependabot, and Secret Scanning. The `tar` dependency is overridden to 7.5.15 to fix 6 CVEs. `npm audit` runs in CI but is allowed to fail (some transitive dependencies may have low-severity advisories).

---

## Browser

### Why is the page blank when I open it locally?
The domain origin self-check in all JS files blocks execution on any domain other than `redo-san.github.io`, `localhost`, or `127.0.0.1`. Make sure you are accessing via `http://localhost:PORT` or `http://127.0.0.1:PORT`.

### How do I switch between Simplified and Professional modes?
Use the mode toggle buttons in the header. Simplified mode provides a guided 8-step pipeline. Professional mode provides per-algorithm control in individual sections. The mode is persisted in `history.state` for back/forward navigation.

### How do I change the language?
Click the language toggle button (🌐) in the top-right corner to switch between English and Arabic. The setting is applied immediately and all UI text is re-translated. RTL/LTR direction is updated automatically.

### Why does the Digital Passport PDF look different from what I see on screen?
The PDF is generated client-side using jsPDF, which has limitations in layout rendering compared to HTML/CSS. The PDF prioritizes data completeness over visual fidelity. All hash values, timestamps, user info, and C2PA claims are included.

---

## Development

### How do I add a new watermark algorithm?
1. Add the embed/extract functions in `Watermark/watermark_core.js`
2. Add the algorithm entry in `Watermark/watermark.js` (algorithm list + switch case)
3. Add the algorithm number to the CLI handler in `cli/commands/watermark.js`
4. Add tests in `test/watermark.test.js`

### How do I add a new language translation?
1. Copy `Style_Web_Page/lang/en.json` to `Style_Web_Page/lang/{lang-code}.json`
2. Translate all values (keep keys unchanged)
3. Add the language to the list in `Style_Web_Page/i18n.js`
4. Add the hreflang tag in `index.html`

### How do I add a new file to the JS whitelist?
Update both `sw.js` and `404.html` — they maintain identical whitelists. Add the path to the `allowedJsFiles` array in both files.

### Why does the CLI use `vm.runInContext()` instead of `require()`?
The browser JS files use top-level `function` and `var` declarations. In Node.js, `require()` wraps the module in a function scope, making these declarations private. `vm.runInContext()` executes in the global scope of a new V8 context, making all declarations available to subsequent modules.

### How do I run a single test file?
```bash
node --test test/watermark.test.js
```

### How do I debug a CLI command?
```bash
NODE_ENV=debug node cli/index.js fingerprint -i test.png
```
Debug logging can be added via `util.debuglog('redosan')`.

### How do I test the Service Worker locally?
1. Open DevTools → Application → Service Workers
2. Check "Update on reload" to force SW update
3. Use the SW pane to inspect cached requests, blocked URLs, and registered routes
4. The SW only activates on `localhost`, `127.0.0.1`, or `redo-san.github.io`
