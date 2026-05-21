# API Reference

## CLI Commands Reference

The CLI is built with **Commander.js** v14 and provides 6 top-level commands plus an interactive menu.

---

### `redosan fingerprint`

Compute cryptographic and perceptual hashes of image files.

```
Usage: redosan fingerprint [options]

Options:
  -i, --image <file>       Input image file (required)
  -a, --algorithm <algo>   Algorithm name or "all" (default: all default algorithms)
  --json                   Output as JSON
  -o, --output <file>      Save output to file
  -h, --help               Display help
```

**Algorithms:**
- Cryptographic (17): `MD5`, `SHA1`, `SHA256`, `SHA384`, `SHA512`, `RIPEMD160`, `BLAKE2b256`, `BLAKE2b512`, `BLAKE2s256`, `SHA3_256`, `SHA3_512`, `SHAKE128_256`, `SHAKE256_512`, `SM3`, `WHIRLPOOL`, `xxHash32`, `xxHash64`
- Perceptual (4): `pHash`, `aHash`, `dHash`, `wHash`

**Perceptual hash details:**
| Algorithm | Method | Output |
|-----------|--------|--------|
| **pHash** | DCT-based perceptual hash | 64-bit hex string |
| **aHash** | Average hash (resize → grayscale → average) | 64-bit hex string |
| **dHash** | Difference hash (horizontal gradient) | 64-bit hex string |
| **wHash** | Wavelet hash (Haar wavelet transform) | 64-bit hex string |

---

### `redosan metadata`

Extract EXIF, XMP, IPTC, and PNG chunk metadata from image files.

```
Usage: redosan metadata [options]

Options:
  -i, --image <file>       Input image file (required)
  --json                   Output as JSON
  -o, --output <file>      Save output to file
  -h, --help               Display help
```

**Output fields:**
- `fileStats`: Size, dimensions, MIME type, modification date
- `exif`: EXIF tags (camera make/model, ISO, aperture, shutter speed, GPS, etc.)
- `xmp`: XMP metadata (description, rights, creator, etc.)
- `iptc`: IPTC fields (headline, caption, keywords, etc.)
- `pngChunks`: List of all PNG chunk types and their data sizes
- `gps`: Parsed GPS coordinates (latitude/longitude in decimal degrees)

---

### `redosan watermark`

Embed and extract invisible watermarks using 9 core algorithms.

```
Usage: redosan watermark <command> [options]

Commands:
  embed     Embed a watermark into an image
  extract   Extract a watermark from an image

Options (embed):
  -i, --image <file>       Input image file (required)
  -o, --output <file>      Output image file (required for embed)
  -a, --algorithm <n>      Algorithm number 1-9 (default: 1)
  -m, --message <text>     Message to embed
  -p, --password <pwd>     Password for watermark
  --advanced <json>        Advanced options as JSON string
  --list                   List available algorithms
  -h, --help               Display help

Options (extract):
  -i, --image <file>       Input image file (required)
  -a, --algorithm <n>      Algorithm number 1-9 (default: 1)
  -p, --password <pwd>     Password for watermark
  --advanced <json>        Advanced options as JSON string
  -h, --help               Display help
```

**Algorithm Reference (9 Core):**

| # | Name | Domain | Description |
|---|------|--------|-------------|
| 1 | **LSB** | Spatial | Least Significant Bit replacement; embeds in blue channel LSBs |
| 2 | **Random LSB** | Spatial | LSB with pseudo-random pixel selection via password seed |
| 3 | **DCT** | Frequency | Discrete Cosine Transform; embeds in mid-frequency coefficients |
| 4 | **DWT** | Frequency | Discrete Wavelet Transform; embeds in LL subband coefficients |
| 5 | **Patchwork** | Spatial | Statistical patchwork; biases pairs of pixels |
| 6 | **Spread Spectrum** | Frequency | Spread spectrum modulation across frequency bands |
| 7 | **LSB Parity** | Spatial | LSB with parity-based encoding for error detection |
| 8 | **DCT Redundancy** | Frequency | DCT with ×3 redundancy and majority voting |
| 9 | **DWT Redundancy** | Frequency | DWT with ×3 redundancy and majority voting |

**Algorithm 8 (DCT Redundancy)** uses coefficient pair comparison (`c[5,2]` vs `c[4,3]`) with K=15 threshold and ×3 redundancy with majority voting, achieving 98.6% triplet accuracy.

---

### `redosan pixel-injection`

Advanced pixel-level data injection using enhanced LSB, DCT, and DWT algorithms.

```
Usage: redosan pixel-injection <command> [options]

Commands:
  embed      Embed data into image
  extract    Extract data from image
  analyze    Analyze image for data capacity

Options:
  -i, --image <file>       Input image file (required for embed/extract)
  -o, --output <file>      Output image file (required for embed)
  -m, --message <text>     Data to embed (required for embed)
  -p, --password <pwd>     Password (required for embed/extract)
  -a, --algorithm <algo>   Algorithm: enhanced_lsb, dct, dwt (default: enhanced_lsb)
  --advanced <json>        Advanced options as JSON string
  -h, --help               Display help
```

**Algorithm Details:**

| Algorithm | Capacity | Robustness | Survives |
|-----------|----------|------------|----------|
| **enhanced_lsb** | ~12.5% of pixels | Low | PNG only |
| **dct** | ~6% of blocks | Medium | PNG; partial JPEG |
| **dwt** | ~3% of coefficients | Medium | PNG |

---

### `redosan timestamp`

Create, verify, and upgrade OpenTimestamps proofs.

```
Usage: redosan timestamp <command> [options]

Commands:
  create    Create a timestamp for a file
  verify    Verify a timestamp against a file
  upgrade   Upgrade a timestamp to a newer block

Options:
  -i, --image <file>       Input image file (required for create/verify)
  -t, --timestamp <file>   Timestamp .ots file (required for verify/upgrade)
  -o, --output <file>      Output .ots file (required for create/upgrade)
  -h, --help               Display help
```

The `create` command computes SHA256 of the input file, then contacts the OpenTimestamps calendar to anchor the hash in the Bitcoin blockchain. The resulting `.ots` file contains the Merkle path proof.

---

### `redosan c2pa`

Read and write C2PA Content Credentials manifests.

```
Usage: redosan c2pa <command> [options]

Commands:
  read      Read C2PA manifest from an image
  write     Write C2PA manifest to an image

Options:
  -i, --image <file>       Input image file (required)
  -o, --output <file>      Output image file (required for write)
  -h, --help               Display help
```

**Format support:**
- **JPEG**: C2PA manifest stored in APP11 marker (0xFF 0xEB)
- **PNG**: C2PA manifest stored in `c2pa` chunk inserted before `IDAT` chunk

The C2PA library automatically handles `stripC2PA()` before re-signing to avoid nested manifests.

---

### `redosan menu`

Launch interactive numbered menu.

```
Usage: redosan menu [options]

Options:
  -h, --help               Display help
```

The menu provides 10 numbered options with directory browsing, algorithm picker, and contextual help.

---

## Browser JavaScript Module Reference

### `shared.js` — Common Utilities

| Function | Description |
|----------|-------------|
| `escHtml(str)` | Escape HTML special characters (`<>`, `&`, `"`, `'`) |
| `downloadBlob(blob, filename, attrSafe)` | Download blob as file; `attrSafe` is escaped with `escHtml()` |
| `unpack32(buffer, offset)` | Read 4 bytes as unsigned 32-bit integer (`>>> 0`) |
| `pack32(value, buffer, offset)` | Write unsigned 32-bit integer to 4 bytes |
| `validateFileInput(file)` | Check file is non-null, valid type, within size limit |
| `initDropZones()` | Initialize drag-and-drop file upload zones |
| `showProgress(text)` | Show animated progress bar with message |
| `hideProgress()` | Hide progress bar |

### `simplified.js` — Simplified Mode Pipeline

| Function | Description |
|----------|-------------|
| `initSimplified()` | Initialize simplified mode UI and state |
| `simpleNext()` | Advance to next pipeline step with validation |
| `runFingerprintStep()` | Compute all hashes and display results |
| `runTimestampStep()` | Create OpenTimestamps proof |
| `runWatermarkStep()` | Embed watermark with progress bar |
| `runPixelInjectStep()` | Inject pixel data with progress bar |
| `runC2paStep()` | Sign with C2PA (last step) |
| `generateDigitalPassport()` | Generate and download PDF certificate |
| `clearSimpleData()` | Reset all state and revoke Object URLs |
| `openLightbox(src)` | Open image preview lightbox |
| `closeLightbox()` | Close image preview lightbox |
| `prefixHttps(input)` | Auto-prefix `https://` to URL input |
| `saveSimpleUserInfo()` | Validate and save user info form |
| `validateEmailInput(input, warnSpan)` | Real-time email validation |
| `validatePhoneInput(input, warnSpan)` | Real-time phone validation |
| `validateUrlInput(input, warnSpan)` | Real-time URL validation |
| `validateSocialInput(input, warnSpan)` | Real-time social URL validation |

### `navigation.js` — SPA Router

| Function | Description |
|----------|-------------|
| `showPage(pageId)` | Navigate to page, update title/meta/history |
| `initSPA()` | Initialize popstate listener and hash routing |
| `PAGE_TITLES` | Map of page → document title for SEO |
| `PAGE_DESCS` | Map of page → meta description for SEO |

### `i18n.js` — Internationalization

| Function | Description |
|----------|-------------|
| `__(key, fallback)` | Get translation for key (English fallback if missing) |
| `setLanguage(lang)` | Switch language (`en`/`ar`), update RTL/LTR |
| `initI18n()` | Detect browser language and load translations |
| `sanitizeHtml(text)` | Sanitize HTML with tag whitelist + event handler stripping |

### `watermark.js` — Watermark Core Interface

| Function | Description |
|----------|-------------|
| `embedWatermark(ctx_or_canvas, message, password, algorithm, advancedOpts)` | Embed watermark |
| `extractWatermark(ctx_or_canvas, password, algorithm, advancedOpts)` | Extract watermark |
| `getWatermarkAlgorithms()` | Return list of 9 algorithm names |

### `watermark_core.js` — Watermark Core Algorithms

| Function | Algorithm |
|----------|-----------|
| `lsb_embed(data, width, ctx)` / `lsb_extract(width, height, ctx)` | LSB |
| `random_lsb_embed(data, width, ctx, password)` / `...extract(...)` | Random LSB |
| `dct_embed(data, width, ctx)` / `...extract(...)` | DCT |
| `dwt_embed(data, width, ctx)` / `...extract(...)` | DWT |
| `patchwork_embed(data, width, ctx)` / `...extract(...)` | Patchwork |
| `spread_spectrum_embed(data, width, ctx, password)` / `...extract(...)` | Spread Spectrum |
| `lsb_parity_embed(data, width, ctx)` / `...extract(...)` | LSB Parity |
| `dct_redundancy_embed(data, width, ctx)` / `...extract(...)` | DCT Redundancy |
| `dwt_redundancy_embed(data, width, ctx)` / `...extract(...)` | DWT Redundancy |

### `hashing.js` — Fingerprint Algorithms

| Function | Description |
|----------|-------------|
| `computeFingerprint(data, algorithm)` | Compute single algorithm hash |
| `computeAllFingerprints(data, algorithms)` | Compute multiple algorithms |
| `pHash(data, width, height)` | Perceptual DCT hash |
| `aHash(data, width, height)` | Average hash |
| `dHash(data, width, height)` | Difference hash |
| `wHash(data, width, height)` | Wavelet hash |

### `pixel_injection.js` — Pixel Injection

| Function | Description |
|----------|-------------|
| `embedMessage(ctx, message, password, algorithm, advancedOpts)` | Embed data into pixels |
| `extractMessage(ctx, password, algorithm, advancedOpts)` | Extract data from pixels |
| `analyzeCapacity(ctx)` | Analyze image data capacity |
| `getAdvancedOptions(form)` | Parse advanced options with prototype pollution protection |
| `extractMessageFromImageData(imageData, password, algorithm, advancedOpts)` | Low-level extraction |
| `showDetectionResults(results, container)` | Display results with `escHtml()` |

### `c2pa.js` — C2PA Content Credentials

| Function | Description |
|----------|-------------|
| `handleC2paWrite(file)` | Sign file with C2PA manifest; returns `{ ok, url }` or `{ ok, error }` |
| `handleC2paRead(file)` | Read and display C2PA manifest |
| `stripC2PA(buffer)` | Remove existing C2PA chunks from JPEG/PNG buffer |

### `certificate.js` — Digital Passport

| Function | Description |
|----------|-------------|
| `generateCertificate(data)` | Generate and download PDF certificate with all pipeline data |
| Uses jsPDF, docx, QRious libraries (CDN with SRI) | |
