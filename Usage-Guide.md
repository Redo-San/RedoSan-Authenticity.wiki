# Usage Guide

RedoSan Authenticity provides three interfaces: a **Node.js CLI**, a **Simplified Browser Mode** (8-step wizard), and a **Professional Browser Mode** (per-algorithm control). All three share the same underlying algorithms.

---

## 1. Command Line Interface (CLI)

### Interactive Menu

```bash
redosan menu
```

Launches a numbered interactive menu with 10 options:

```
[1]  Fingerprint
[2]  Metadata
[3]  Watermark
[4]  Pixel Injection
[5]  Timestamp
[6]  C2PA
[7]  Directory File Picker (select images from a folder)
[8]  Algorithm Picker (browse by algorithm category)
[9]  Help
[10] Exit
```

The menu supports directory browsing: select a folder and pick individual files. Algorithm picker categorizes by type (spatial, frequency, hybrid).

### Direct Subcommands

All operations are available as direct CLI commands:

#### Fingerprint

```bash
# All default algorithms
redosan fingerprint -i image.png

# Specific algorithm
redosan fingerprint -i image.png -a pHash

# JSON output
redosan fingerprint -i image.png --json

# Save to file
redosan fingerprint -i image.png -o output.json

# All algorithms
redosan fingerprint -i image.png -a all
```

Available algorithms: `MD5`, `SHA1`, `SHA256`, `SHA384`, `SHA512`, `RIPEMD160`, `BLAKE2b256`, `BLAKE2b512`, `BLAKE2s256`, `SHA3_256`, `SHA3_512`, `SHAKE128_256`, `SHAKE256_512`, `SM3`, `WHIRLPOOL`, `xxHash32`, `xxHash64`, `pHash`, `aHash`, `dHash`, `wHash`.

#### Metadata

```bash
# Read all metadata
redosan metadata -i image.jpg

# JSON output
redosan metadata -i image.jpg --json

# Save to file
redosan metadata -i image.jpg -o metadata.json
```

Extracts EXIF, XMP, IPTC, PNG chunk data, file statistics, and GPS coordinates.

#### Watermark

```bash
# List available algorithms
redosan watermark --list

# Embed watermark
redosan watermark embed -i image.png -o output.png -a 1 -m "Hidden message" -p password

# Extract watermark
redosan watermark extract -i output.png -a 1 -p password

# With advanced options (JSON string)
redosan watermark embed -i image.png -o output.png -a 1 -m "Message" -p password --advanced '{"quality":85}'
```

9 core algorithms: `LSB`, `Random LSB`, `DCT`, `DWT`, `Patchwork`, `Spread Spectrum`, `LSB with parity`, `DCT with redundancy`, `DWT with redundancy`.

#### Pixel Injection

```bash
# Embed using enhanced_lsb
redosan pixel-injection embed -i image.png -o output.png -m "Data" -p password -a enhanced_lsb

# Embed using dct
redosan pixel-injection embed -i image.png -o output.png -m "Data" -p password -a dct

# Extract
redosan pixel-injection extract -i image.png -p password

# Analyze image capacity
redosan pixel-injection analyze -i image.png
```

3 algorithms: `enhanced_lsb`, `dct`, `dwt`.

#### Timestamp

```bash
# Create timestamp
redosan timestamp create -i image.png -o timestamp.ots

# Verify timestamp
redosan timestamp verify -i image.png -t timestamp.ots

# Upgrade timestamp
redosan timestamp upgrade -i timestamp.ots -o upgraded.ots
```

Uses the OpenTimestamps protocol with Bitcoin blockchain anchoring.

#### C2PA

```bash
# Read C2PA manifest
redosan c2pa read -i image.jpg

# Write C2PA manifest
redosan c2pa write -i image.png -o signed.png
```

Supports JPEG (APP11 marker) and PNG (c2pa chunk before IDAT).

### File Validation

All CLI commands pass through a **6-layer file validation** pipeline:

| Layer | Check | Bypass |
|-------|-------|--------|
| 1. Extension | Blocks 55 dangerous extensions (.exe, .sh, .py, .elf, etc.) | `--allow-dangerous` |
| 2. Magic Bytes | Validates PNG (89 50 4E 47) and JPEG (FF D8 FF) headers | `--allow-dangerous` |
| 3. Content Scan | Detects `<script>`, `onerror=`, `javascript:` in file content | `--allow-dangerous` |
| 4. Document Threats | Scans PDF for embedded JS, OpenAction, oversized files (10MB limit) | `--allow-dangerous` |
| 5. File Structure | Checks PNG IEND and JPEG EOI markers | `--allow-dangerous` |
| 6. Pooled Buffer | Uses `readFileBytes()` that returns raw Buffer (prevents pooled-Buffer reuse attacks) | Always enforced |

---

## 2. Simplified Browser Mode

The simplified mode provides a guided 8-step pipeline:

### Step 1: Upload
- Drag-and-drop or click to select an image
- Smart validation: 55 dangerous extensions blocked, magic bytes verified
- Visual feedback (green border on valid, red on invalid)

### Step 2: AI Question
- Describe what the image should contain (for human verification context)
- Optional, can be skipped

### Step 3: Fill User Info
- **Name**: max 25 characters
- **Phone**: 46-country dropdown with auto-detection via Intl APIs → timezone city map (301 IANA zones); digits-only with warning; per-country `maxlength`
- **Email**: regex `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`, max 20 characters, red warning on invalid
- **Website**: auto-prefixed `https://`, regex `/^https?:\/\/[^\s/$.?#].[^\s]*$/i`, max 30 characters
- **Social/Music links**: URL validated on input, max 80 characters each

### Step 4: Fingerprint
- Automatically runs all 17 hash algorithms + 4 perceptual hashes
- Results displayed in a formatted list

### Step 5: Timestamp
- Creates OpenTimestamps proof
- Progress bar displayed during operation

### Step 6: Watermark
- Invisible watermark embedding with password
- Algorithm auto-selected based on image properties
- Progress bar with status updates

### Step 7: Pixel Injection
- Injects timestamp data into pixel values
- Progress bar displayed during operation

### Step 8: Done
- View and download the final signed image
- Download **Digital Passport**: PDF certificate containing:
  - QR code with verification URL
  - All fingerprint hashes
  - Timestamp evidence
  - User-provided info (name, phone, email, website)
  - Social/music links
  - C2PA claim information
- Click result image to open in **lightbox** overlay
- **Clear data** button (🗑️) resets all state with confirmation dialog

---

## 3. Professional Browser Mode

The professional mode provides per-algorithm control in separate sections:

### Fingerprinting
- Select individual algorithms from the full list of 21
- View results in formatted output

### Watermark
- Choose from 9 core algorithms via numbered picker
- Configure advanced options (password visibility toggle, quality settings)
- Embed with custom message and password
- Extract hidden messages

### Pixel Injection
- Choose algorithm (enhanced LSB, DCT, DWT)
- Set password and message
- Embed/extract/analyze
- Extract map visualization for enhanced LSB

### C2PA
- Upload an image and sign it with C2PA manifest
- Read existing C2PA manifests from signed images
- Add social/music links to the manifest

### Digital Passport
- Generate and download PDF certificates independently

---

## Internationalization

The browser interface supports **English** and **Arabic** (العربية) via a language toggle. All UI text, validation messages, and the Digital Passport PDF are localized. Scientific names in algorithm selectors remain in English regardless of language setting.

Translation files are in `Style_Web_Page/lang/`:
- `en.json` — English (default)
- `ar.json` — Arabic

The i18n system uses `__('key', 'English fallback')` pattern. Text that includes HTML uses `sanitizeHtml()` with a tag whitelist to prevent XSS.

---

## Digital Passport Certificate

The Digital Passport is a PDF certificate generated client-side using jsPDF. It includes:

- **Header**: Tool logo, certificate title, generation timestamp
- **Section 1 — File Information**: Original filename, file size, image dimensions, MIME type, upload timestamp
- **Section 2 — User Information**: Name, phone, email, website
- **Section 3 — Links**: Social media and music platform URLs
- **Section 4 — AI Pipeline**: AI question/answer context
- **Section 5 — Fingerprints**: All 17 hash values and 4 perceptual hashes in a table
- **Section 6 — Timestamp**: OTS hash, timestamp file (basename), verification status
- **Section 7 — C2PA**: C2PA claim information
- **Footer**: Verification QR code pointing to the GitHub Pages URL

The PDF is downloaded automatically when the pipeline completes.
