# API Reference

## CLI Commands Reference

The CLI is built with **Commander.js** v14 and provides **14+ subcommands** plus an interactive menu.

---

### `redosan fingerprint`

Compute cryptographic and perceptual hashes of files.

```
Usage: redosan fingerprint [options] <file>

Arguments:
  file                   Input file path

Options:
  -a, --algo <type>     Algorithm: sha1, sha256, sha384, sha512, sha3, blake2b, blake3, md5, ripemd160, whirlpool, all (default)
  -j, --json            Output as JSON
  -o, --output <file>   Save output to file
  -h, --help            Display help
```

**Algorithms (21 total):**
- **Cryptographic (17)**: `MD5`, `SHA1`, `SHA256`, `SHA384`, `SHA512`, `RIPEMD160`, `BLAKE2b256`, `BLAKE2b512`, `BLAKE2s256`, `SHA3_256`, `SHA3_512`, `SHAKE128_256`, `SHAKE256_512`, `WHIRLPOOL`
- **Perceptual (4)**: `pHash` (DCT-based), `aHash` (average hash), `dHash` (difference hash), `wHash` (wavelet hash)

---

### `redosan metadata`

Extract EXIF, XMP, IPTC, and PNG chunk metadata from image files.

```
Usage: redosan metadata [options] <file>

Arguments:
  file                   Input image file

Options:
  -j, --json            Output as JSON
  -o, --output <file>   Save output to file
  -h, --help            Display help
```

**Output fields:** `fileStats`, `exif`, `xmp`, `iptc`, `pngChunks`, `gps` (parsed GPS coordinates in decimal degrees).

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
  -s, --secret <file>      Secret file to embed
  -o, --output <file>      Output image file (required)
  -p, --password <pass>    Password
  -a, --algo <type>        Algorithm (default: lsb)

Options (extract):
  -i, --image <file>       Watermarked image (required)
  -o, --output <file>      Extracted data output path
  -p, --password <pass>    Password
  -a, --algo <type>        Algorithm (default: lsb)
```

**Algorithm Reference (9 Core):**

| # | Name | Domain | Description |
|---|------|--------|-------------|
| 1 | **LSB** | Spatial | Least Significant Bit replacement in blue channel |
| 2 | **DCT** | Frequency | Discrete Cosine Transform in mid-frequency coefficients |
| 3 | **Zero-bit** | Detection | Detection-based watermark (no message payload) |
| 4 | **Fragile** | Spatial | Tamper-sensitive embedding |
| 5 | **Neural SS** | Hybrid | Neural-inspired spread spectrum |
| 6 | **Multi-bit** | Frequency | Multi-bit per coefficient |
| 7 | **Patchwork** | Spatial | Statistical pair bias |
| 8 | **Adaptive** | Spatial | Content-adaptive embedding |
| 9 | **Statistical** | Statistical | Statistical feature modulation |

---

### `redosan audio-watermark`

Embed and extract watermarks in WAV audio files using 8 algorithms.

```
Usage: redosan audio-watermark <action> <file> [options]

Arguments:
  action                 Action: embed, extract
  file                   Path to audio file (WAV)

Options:
  -s, --secret <file>    Secret file to embed (embed only)
  -o, --output <file>    Output file path
  -p, --password <pass>  Password
  -a, --algo <type>      Algorithm: lsb, phase_coding, echo_hiding, dsss, qim, dwt, patchwork, dct (default: lsb)
  -j, --json             Output as JSON (extract only)
  -h, --help             Display help
```

**Algorithm Details:**

| Algorithm | Domain | Robustness | Capacity |
|-----------|--------|------------|----------|
| **LSB** | Temporal | Low | High (~12.5% of samples) |
| **Phase Coding** | Frequency | Medium | Low |
| **Echo Hiding** | Temporal | Medium | Medium |
| **DSSS** | Spread Spectrum | High | Low |
| **QIM** | Quantization | Medium | Medium |
| **DWT Haar** | Wavelet | Medium | Medium |
| **Patchwork** | Statistical | Medium | Low |
| **DCT** | Frequency | Medium | Medium |

---

### `redosan pixel-injection`

Advanced pixel-level data injection using 23 algorithms in 4 categories.

```
Usage: redosan pixel-injection <action> [options]

Arguments:
  action                 Action: embed, extract

Options:
  -i, --image <file>       Input image (required)
  -s, --secret <file>      Secret file to embed
  -o, --output <file>      Output file path
  -p, --password <pass>    Password
  -a, --algo <type>        Algorithm (default: enhanced_lsb)
  -h, --help               Display help
```

**Algorithm Categories:**

| Category | Algorithms | Description |
|----------|------------|-------------|
| **Spatial (4)** | enhanced_lsb, adaptive_lsb, multi_channel_lsb, random_lsb | Direct pixel modification |
| **Frequency (4)** | dct, dwt, dft, hybrid_dct_dwt | Transform domain embedding |
| **Deep Learning (2)** | vine, pixel_seal | Adversarial / JND-based masking |
| **Professional (13)** | nullguard, shallow_diffuse, diffusion_based, imagewmark, meta_seal, stardustmark, invisimark, elevenlikes, and more | Specialized implementations |

---

### `redosan timestamp`

Create, verify, and upgrade OpenTimestamps proofs.

```
Usage: redosan timestamp <action> <file> [options]

Arguments:
  action                 Action: create or verify
  file                   Path to the file

Options:
  -o, --output <file>    Output .ots file (create) or .ots proof file (verify)
  -f, --file2 <file>     Original file (verify mode)
  -h, --help             Display help
```

Also available as a standalone upgrade command:

```
Usage: redosan upgrade <file> [options]

Arguments:
  file                   Path to .ots proof file

Options:
  -o, --output <file>    Output file path
  -h, --help             Display help
```

---

### `redosan c2pa`

Sign, read, and verify C2PA Content Credentials manifests.

```
Usage: redosan c2pa <action> <file> [options]

Arguments:
  action                 Action: sign, read, verify
  file                   Path to the file

Options:
  -o, --output <file>    Output file path
  --claim <text>         Claim (e.g. "Created by XYZ")
  --title <text>         Content title
  --author <text>        Author name
  -h, --help             Display help
```

**Format support:**
- **JPEG**: C2PA manifest stored in APP11 marker (0xFF 0xEB)
- **PNG**: C2PA manifest stored in `c2pa` chunk inserted before `IDAT` chunk

---

### `redosan forensic`

Analyze image tamper signals using forensic techniques.

```
Usage: redosan forensic [options] <file>

Arguments:
  file                   Image file to analyze

Options:
  -j, --json            Output as JSON
  -o, --output <file>   Save results to a file
  -h, --help            Display help
```

**Analysis techniques:**
- **Error Level Analysis (ELA)**: Detects regions with different compression levels
- **Noise Inconsistency**: Detects areas with abnormal noise patterns
- **JPEG Structure Analysis**: Examines quantization tables, DCT coefficients
- **Metadata Anomalies**: Flags missing or inconsistent EXIF data

---

### `redosan did`

Generate DID keypairs and sign file fingerprints.

```
Usage: redosan did <action> [file] [options]

Arguments:
  action                 Action: generate, sign
  file                   File to sign (sign mode)

Options:
  --algo <type>          Key algorithm: Ed25519, P-256 (generate mode)
  -o, --output <file>    Output path
  -h, --help             Display help
```

**Key types:**
- **Ed25519**: 32-byte private key, 32-byte public key
- **P-256** (ECDSA): 32-byte private key, 65-byte uncompressed public key

Output includes DID:key identifier, key material in JWK format, and DID document.

---

### `redosan certificate`

Generate Digital Passport certificates with full provenance chain.

```
Usage: redosan certificate [options] <file>

Arguments:
  file                   Image file to certify (or fingerprint JSON)

Options:
  -o, --output <file>      Output file path
  --format <type>          Output format: pdf, docx, epub (default: pdf)
  --name <text>            Owner name
  --email <text>           Owner email
  --phone-code <text>      Country code (e.g., +1)
  --phone <text>           Phone number
  --website <url>          Website URL
  --social-tiktok <url>    TikTok URL
  --social-facebook <url>  Facebook URL
  --social-instagram <url> Instagram URL
  --social-youtube <url>   YouTube URL
  --music-spotify <url>    Spotify URL
  --music-applemusic <url> Apple Music URL
  --music-ytmusic <url>    YouTube Music URL
  --music-soundcloud <url> SoundCloud URL
  --watermark <file>       Watermark result file
  --pixel-injection <file> Pixel injection result file
  --fingerprint <file>     Fingerprint JSON file
  --did <file>             DID identity JSON file
  --timestamp <file>       Timestamp .ots file
  -h, --help               Display help
```

Certificate includes: QR verification code, file fingerprints, timestamps, watermark data, DID signature, and user identity — in PDF, DOCX, or EPUB format.

---

### `redosan document-watermark`

Embed and extract invisible watermarks in text documents.

```
Usage: redosan document-watermark <action> [options]

Arguments:
  action                 Action: embed, extract

Options:
  -i, --input <file>       Input text file (required)
  -s, --secret <file>      Secret message file (embed mode)
  -m, --message <text>     Secret message text (embed mode)
  -o, --output <file>      Output file path
  -p, --password <pass>    Password
  -a, --algo <type>        Algorithm: 1=ZWC, 2=Homoglyph, 3=Whitespace, 0=Auto (default: 1)
  -h, --help               Display help
```

**Techniques:**
| # | Technique | Description |
|---|-----------|-------------|
| 1 | **ZWC** | Zero-Width Character embedding (invisible Unicode characters) |
| 2 | **Homoglyph** | Character substitution with visually identical Unicode variants |
| 3 | **Whitespace** | Whitespace manipulation (trailing spaces, tab variants) |
| 4 | **Line-Shift** | Vertical line position shifting (DOCX/PDF only) |
| 5 | **Word-Shift** | Horizontal word spacing (DOCX/PDF only) |

---

### `redosan converter`

Convert image and audio files between formats.

```
Usage: redosan converter [options] <file>

Arguments:
  file                   Input file path

Options:
  -f, --format <type>    Target format (png, jpg, webp, mp3, etc.)
  -o, --output <file>    Output file path
  -h, --help             Display help
```

**Supported conversions:** PNG, JPEG, WebP, BMP, GIF (images); WAV, MP3, OGG, FLAC (audio); via FFmpeg.

---

### `redosan id-forge`

Generate unique identifiers (CLI-specific helper).

```
Usage: redosan id-forge [options]

Options:
  --type <type>          ID type: uuidv4, uuidv7, ulid, nanoid, swhid
  --count <n>            Number of IDs to generate (default: 1)
  --nanoid-len <n>       NanoID length (default: 21)
  --swhid-file <file>    File for SWHID content-based hash
  --swhid-text <text>    Text for SWHID content-based hash
  --swhid-url <url>      URL for SWHID content-based hash
  -h, --help             Display help
```

---

### `redosan menu`

Launch interactive numbered menu.

```
Usage: redosan menu [options]

Options:
  -h, --help             Display help
```

Provides 14+ numbered options with directory browsing, algorithm picker, and contextual help.

### `redosan tools`

Check availability of external tools (exiftool, sox, ImageMagick, FFmpeg).

### `redosan upgrade`

Upgrade an incomplete OpenTimestamps proof via calendar aggregator.

---

## Browser JavaScript Module Reference

### `Style/shared.js` — Common Utilities

| Function | Description |
|----------|-------------|
| `escHtml(str)` | Escape HTML special characters (`<>`, `&`, `"`, `'`) |
| `downloadBlob(blob, filename, attrSafe)` | Download blob as file; `attrSafe` is escaped with `escHtml()` |
| `downloadBlobSimple(blob, filename)` | Simplified blob download |
| `unpack32(buffer, offset)` | Read 4 bytes as unsigned 32-bit integer (`>>> 0`) |
| `pack32(value, buffer, offset)` | Write unsigned 32-bit integer to 4 bytes |
| `getFile(id)` | Get file from file input element |
| `getVal(id)` | Get value from input element |
| `setStatus(id, msg, type)` | Set element status text |
| `showResult(id, content)` | Display HTML content in result area |
| `setOutput(id, content)` | Set element innerHTML with escHtml |
| `setText(id, text)` | Set element textContent |
| `spinner(show)` | Show/hide loading spinner |
| `loadImage(url)` | Load image and return Promise<HTMLImageElement> |
| `canvasToBlob(canvas, type, quality)` | Convert canvas to Blob |
| `getRGB(ctx, x, y)` | Get RGBA values at pixel position |
| `sha256Hex(data)` | Compute SHA-256 hex digest |
| `validateFileInput(file)` | Check file is non-null, valid type, within size limit |
| `initDropZones()` | Initialize drag-and-drop file upload zones |
| `showProgress(text)` | Show animated progress bar with message |
| `hideProgress()` | Hide progress bar |
| `checkAutomation()` | Detect browser automation tools |
| `showBotOverlay()` | Show warning overlay for automated browsers |
| `detectWebRTCIPs()` | Detect VPN/proxy via WebRTC |
| `startAsyncVPNDetection()` | Start async VPN detection |

### `Style/shared_validation.js` — File Validation

| Constant/Function | Description |
|-------------------|-------------|
| `BLOCKED_EXTS` | Array of 68+ dangerous file extensions |
| `MAGIC_BYTES` | Map of format → magic byte signatures |
| `DANGEROUS_PATTERNS` | Array of dangerous content patterns (script tags, event handlers, etc.) |
| `DOC_THREAT_PATTERNS` | Document threat patterns (PDF JavaScript, OpenAction) |
| `DANGEROUS_MAGIC` | Magic bytes for dangerous file types |
| `isDangerousFile(file)` | Check if file extension is blocked |
| `matchesMagicBytes(file, callback)` | Validate magic bytes against header |
| `hasDangerousContent(text)` | Scan text for dangerous patterns |
| `checkDangerousContent(file, callback)` | Check file content for threats |
| `checkDocumentThreats(buffer)` | Check PDF for embedded threats |
| `checkFileStructure(buffer)` | Verify PNG/JPEG structural integrity |
| `validateFileInput(file, callback)` | Full validation pipeline |

### `Style/simplified.js` — Simplified Mode Pipeline

| Function | Description |
|----------|-------------|
| `initSimplified()` | Initialize simplified mode UI and state |
| `simpleNext()` | Advance to next pipeline step with validation |
| `runFingerprintStep()` | Compute all hashes and display results |
| `runTimestampStep()` | Create OpenTimestamps proof |
| `runWatermarkStep()` | Embed watermark with progress bar |
| `runPixelInjectStep()` | Inject pixel data with progress bar |
| `runC2paStep()` | Sign with C2PA (last pixel step) |
| `runPassportStep()` | Generate Digital Passport |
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

### `Style/navigation.js` — SPA Router

| Function | Description |
|----------|-------------|
| `showPage(pageId)` | Navigate to page, update title/meta/history |
| `initSPA()` | Initialize popstate listener and hash routing |
| `PAGE_TITLES` | Map of page → document title for SEO |
| `PAGE_DESCS` | Map of page → meta description for SEO |

### `Style/mpa-router.js` — MPA AJAX Router

| Function | Description |
|----------|-------------|
| `navigateTo(url, pushState)` | AJAX-navigate to another MPA page |
| `cachePage(name, html)` | Cache page HTML in sessionStorage |
| `getCachedPage(name)` | Retrieve cached page HTML |
| Detects `data-standalone` attribute to enable MPA mode |

### `Style/i18n.js` — Internationalization (8 languages)

| Function | Description |
|----------|-------------|
| `__(key, fallback)` | Get translation for key (English fallback if missing) |
| `setLanguage(lang)` | Switch language, update RTL/LTR, re-translate page |
| `initI18n()` | Detect browser language and load translations |
| `sanitizeHtml(text)` | Sanitize HTML with tag whitelist + event handler stripping |
| `detectLang()` | Detect browser language from navigator.languages |

Languages: `ar` (Arabic RTL), `de` (German), `en` (English), `es` (Spanish), `fr` (French), `ja` (Japanese), `ko` (Korean), `zh` (Chinese).

### `Style/search.js` — Site Search

| Function | Description |
|----------|-------------|
| `buildSearchIndex()` | Build searchable index from page content |
| `searchSite(query)` | Search the index and return results |
| `highlightResults(results, query)` | Highlight matching terms in results |

### `Style/music-player.js` — Background Music Player

| Function | Description |
|----------|-------------|
| `initMusicPlayer()` | Initialize audio player with playlist |
| `playTrack(index)` | Play track by index |
| `nextTrack()` | Skip to next track |
| `prevTrack()` | Go to previous track |
| `togglePlay()` | Play/pause toggle |
| Persists state across MPA navigations |

### `Watermark/watermark.js` — Watermark Core Interface

| Function | Description |
|----------|-------------|
| `watermarkEmbed(algo, imgData, msg)` | Embed watermark into image data |
| `watermarkExtract(algo, imgData)` | Extract watermark from image data |
| `detectWatermarkAlgorithm()` | Auto-detect best algorithm for image |
| `downloadWatermark(format)` | Download results in PDF/DOCX/JSON/CSV/TXT/XML/HTML |

### `Watermark/watermark_core.js` — Watermark Core Algorithms

| Function | Algorithm |
|----------|-----------|
| `wm1_embed/wm1_extract` | LSB |
| `wm2_embed/wm2_extract` | DCT |
| `wm3_embed/wm3_extract` | Zero-bit |
| `wm4_embed/wm4_extract` | Fragile |
| `wm5_embed/wm5_extract` | Neural SS |
| `wm6_embed/wm6_extract` | Multi-bit |
| `wm7_embed/wm7_extract` | Patchwork |
| `wm8_embed/wm8_extract` | Adaptive |
| `dct8x8(block)` / `idct8x8(block)` | DCT/IDCT transform |
| `rgbToYcbcr(r, g, b)` | Color space conversion |

### `Watermark/utils.js` — Watermark Utilities

| Function | Description |
|----------|-------------|
| `bits(n)` | Get bits of a number |
| `from_bits(b)` | Reconstruct number from bits |
| `xor_bytes(a, b)` | XOR two byte arrays |
| `pw_key(password)` | PBKDF2 password derivation |
| `seededShuffle(arr, seed)` | Seeded Fisher-Yates shuffle |

### `Audio_Watermark/audio_watermark.js` / `audio_watermark_core.js`

| Function | Description |
|----------|-------------|
| `awReadWav(buffer)` | Parse WAV file into sample array |
| `awWriteWav(wav)` | Write WAV buffer from sample data |
| `awEmbed(algo, wav, msg, password)` | Embed watermark in audio samples |
| `awExtract(algo, wav, password)` | Extract watermark from audio samples |
| `fft(samples)` | Radix-2 FFT implementation |
| `awCapacity(wav)` | Estimate data capacity |

### `Document_Watermark/document_watermark.js` / `document_watermark_core.js`

| Function | Description |
|----------|-------------|
| `switchDocwTab(tab)` | Switch between embed/extract tabs |
| `handleDocwEmbed()` | Embed watermark into document |
| `handleDocwExtract()` | Extract watermark from document |
| `buildWatermarkedDocx(text, msg, algo)` | Build DOCX with embedded watermark |
| `buildWatermarkedPdfDoc(text, msg, algo)` | Build PDF with embedded watermark |
| `whitespace_embed(text, msg)` | Whitespace watermarking |
| `zwc_embed(text, msg)` | Zero-Width Character watermarking |
| `synonym_embed(text, msg)` | Synonym substitution watermarking |
| `line_shift_embed(text, msg)` | Line-shift watermarking (DOCX) |
| `word_shift_embed(text, msg)` | Word-shift watermarking (DOCX) |
| `downloadDocw(format)` | Download results in various formats |

### `Document_Watermark/document_watermark_report.js`

| Function | Description |
|----------|-------------|
| `_docwBuildReportPdf(data)` | Build PDF report with all watermark data |
| `_docwBuildReportDocx(data)` | Build DOCX report |
| `_docwBuildReportHtml(data)` | Build HTML report |

### `Document_Watermark/document_watermark_pdf.js`

| Function | Description |
|----------|-------------|
| `_decompressRaw(data)` | Decompress PDF stream data |
| `_pdfBuildCMap(chars)` | Build character map for PDF |
| `_pdfReplaceInStream(stream, replacements)` | Replace text in PDF stream |

### `Document_Watermark/text_extractor.js`

| Function | Description |
|----------|-------------|
| `extractTextFromFile(file)` | Extract text from DOCX/PDF/TXT |
| `extractTextFromDOCX(buffer)` | Parse DOCX ZIP and extract XML text |
| `extractTextFromPDF(buffer)` | Parse PDF and extract text content |

### `Pixel_Injection/pixel_injection.js` — Pixel Injection Class

| Function | Description |
|----------|-------------|
| `PixelInjection.embed(ctx, msg, password, algo, opts)` | Embed data into pixels |
| `PixelInjection.extract(ctx, password, algo, opts)` | Extract data from pixels |
| `PixelInjection.analyzeCapacity(ctx)` | Analyze image data capacity |
| `PixelInjection.extractFromImageData(imageData, password, algo, opts)` | Low-level extraction |
| `showDetectionResults(results, container)` | Display results with `escHtml()` |

### `Pixel_Injection/watermark_core_advanced.js` — Advanced Watermark Core

| Function | Description |
|----------|-------------|
| `WatermarkCore.embed(imgData, msg, algo)` | Embed using specified algorithm |
| `WatermarkCore.extract(imgData, algo)` | Extract using specified algorithm |
| `enhancedLSB` / `adaptiveLSB` / `multiChannelLSB` / `randomLSB` | Spatial algorithms |
| `dct` / `dwt` / `dft` / `hybridDCTDWT` | Frequency algorithms |
| `vine` / `pixelSeal` | Deep learning-inspired algorithms |
| Robustness testing: compression, cropping, rotation, scaling |
| Quality metrics: PSNR, SSIM, LPIPS, BER |

### `Pixel_Injection/watermark_advanced_ui.js` — Advanced Watermark UI

| Function | Description |
|----------|-------------|
| `AdvancedWatermarkUI.initialize()` | Set up advanced algorithm UI |
| `AdvancedWatermarkUI.runRobustnessTest()` | Run robustness tests on watermarked image |
| `AdvancedWatermarkUI.displayResults()` | Show algorithm comparison results |

### `Pixel_Injection/advanced_watermarking.js`

Alternative `AdvancedWatermarking` class with additional embed/extract implementations for all algorithm categories.

### `Fingerprint/hashing.js` — Fingerprint Algorithms

| Function | Description |
|----------|-------------|
| `fingerprintFile(data)` | Compute all default hash algorithms |
| `fastFingerprint(data)` | Quick fingerprint (SHA-256 + MD5 + SHA-1) |
| `computeRemainingHashes(data, done)` | Compute remaining hashes after defaults |
| `sha1(data)` / `sha256(data)` / `sha512(data)` / etc. | Individual hash functions |
| `blake2b(data)` / `blake2s(data)` / `blake3(data)` | BLAKE family |
| `sha3_256(data)` / `sha3_512(data)` / `shake128(data)` / `shake256(data)` | SHA-3 family |
| `md5(data)` / `ripemd160(data)` / `whirlpool(data)` | Other hashes |

### `Fingerprint/hashing_perceptual.js` — Perceptual Hashes

| Function | Description |
|----------|-------------|
| `pHash(data, width, height)` | Perceptual DCT hash (64-bit) |
| `aHash(data, width, height)` | Average hash (64-bit) |
| `dHash(data, width, height)` | Difference hash (64-bit) |
| `wHash(data, width, height)` | Wavelet hash (64-bit) |

### `Fingerprint/fingerprint_ui.js` — Fingerprint UI

| Function | Description |
|----------|-------------|
| `handleFingerprint()` | Main fingerprint handler |
| `downloadFingerprint(format)` | Download in PDF/DOCX/JSON/CSV/TXT/XML/HTML |

### `C2PA/c2pa.js` — C2PA Content Credentials

| Function | Description |
|----------|-------------|
| `handleC2paRead(file)` | Read and display C2PA manifest |
| `handleC2paWrite(file)` | Sign file with C2PA manifest |
| `handleC2paVerify(file)` | Verify C2PA signature |
| `downloadC2pa()` | Download C2PA manifest |
| `stripC2PA(buffer)` | Remove existing C2PA chunks from JPEG/PNG buffer |

### `C2PA/cbor.js` — CBOR Encode/Decode

| Function | Description |
|----------|-------------|
| `cborEncode(value)` | Encode JS value to CBOR binary |
| `cborDecode(buffer)` | Decode CBOR binary to JS value |

### `Decentralized_Identity_DID/did.js` — DID Identity

| Function | Description |
|----------|-------------|
| `generateEd25519KeyPair()` | Generate Ed25519 key pair |
| `generateP256KeyPair()` | Generate ECDSA P-256 key pair |
| `generateRSAKeyPair()` | Generate RSA key pair |
| `base58Encode(data)` | Base58 encode (Bitcoin alphabet) |
| `base58Decode(string)` | Base58 decode |
| `createDIDDoc(publicKey, type)` | Create DID document |
| `signData(data, privateKey)` | Sign data with private key |
| `verifySignature(data, signature, publicKey)` | Verify signature |

### `Certificate/certificate.js` — Digital Passport

| Function | Description |
|----------|-------------|
| `generateCertificatePdf(data)` | Generate PDF certificate |
| `generateCertificateDocx(data)` | Generate DOCX certificate |
| `generateCertificateEpub(data)` | Generate EPUB certificate |
| `generateVerificationQR(data)` | Generate verification QR code |
| `makeCertDataURL(data)` | Create data URL for certificate preview |

### `Timestamp/timestamp.js` — OpenTimestamps

| Function | Description |
|----------|-------------|
| `otsBuildDetached(hash)` | Build detached OTS proof |
| `otsParse(data)` | Parse OTS binary format |
| `upgradeOts(hash)` | Upgrade OTS via calendar aggregator |
| `handleOtsCreate(file)` | Create OTS from file |
| `handleOtsVerify(file, otsFile)` | Verify OTS proof |

### `Metadata/metadata.js` — EXIF Reader

| Function | Description |
|----------|-------------|
| `readMetadata(file)` | Read all metadata from file |
| `parseJPEGExif(buffer)` | Parse JPEG EXIF segments |
| `handleReadMetadata()` | UI handler for metadata reading |

### `Forensic/forensic.js` — Forensic UI

| Function | Description |
|----------|-------------|
| `handleForensic()` | Main forensic analysis handler |
| `forensicDiffImageData(data1, data2)` | Compute difference between images |
| `forensicNoiseHeatmap(data, width, height)` | Generate noise inconsistency heatmap |
| `downloadForensic(format)` | Download forensic report |

### `Forensic/forensic_core.js` — Forensic Core

| Function | Description |
|----------|-------------|
| `analyzeForensic(imageData, width, height)` | Full forensic analysis |
| Error Level Analysis (ELA) | Detect compression level inconsistencies |
| Noise analysis | Detect unnatural noise patterns |
| JPEG marker analysis | Detect missing/reordered JPEG markers |
| Metadata anomaly detection | Flag suspicious metadata patterns |

### `ID_Forge/id_forge.js` — ID Generator

| Function | Description |
|----------|-------------|
| `uuidv4()` | Generate UUID v4 (random) |
| `uuidv7()` | Generate UUID v7 (time-ordered) |
| `ulid()` | Generate ULID |
| `nanoid(len)` | Generate NanoID with custom length |
| `swhid(input)` | Generate SWHID (Software Heritage ID) |
| `handleIdForgeGenerate()` | UI handler for ID generation |
| `idForgeCopy()` | Copy to clipboard |
| `idForgeDownload(format)` | Download in PDF/DOC/JSON/CSV/TXT/XML |

### `Converter/converter.js` — File Converter

| Function | Description |
|----------|-------------|
| `convertFile(file, targetFormat)` | Convert file to target format |
| `detectFormat(file)` | Auto-detect input file format |
| `handleConverter()` | UI handler for conversion |
| Uses FFmpeg.wasm for audio/video in browser |

### `Assistant/assistant.js` — Raido Chatbot

| Function | Description |
|----------|-------------|
| `raiseQuery(query)` | Process user query and return response |
| Intent matching: 80+ patterns (AR + EN) |
| Context-aware conversation state |

### `vendor/` — Vendor Libraries

| Library | Version | Purpose |
|---------|---------|---------|
| `jspdf.umd.min.js` | 2.5.1 | PDF generation |
| `qrious.min.js` | 4.0.2 | QR code generation |
| `jszip.min.js` | 3.10.1 | ZIP/DOCX file handling |
| `pdf-lib.min.js` | Latest | PDF modification |
| `opentimestamps.min.js` | Latest | OpenTimestamps verification |
