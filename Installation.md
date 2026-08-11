# Installation

This guide covers setting up RedoSan Authenticity for CLI usage, browser development, and GitHub Pages deployment.

---

## Prerequisites

| Dependency | Version | Required For |
|------------|---------|-------------|
| **Node.js** | 20.x or 22.x | CLI execution, testing |
| **npm** | 10+ | Package management |
| **Git** | Any | Cloning the repository |
| **Cairo/Pango/GIF/LibRSVG** | System libraries | `canvas` native addon |

---

## Quick Start (CLI)

### 1. Clone the Repository

```bash
git clone https://github.com/Redo-San/RedoSan-Authenticity.git
cd RedoSan-Authenticity
```

### 2. Install System Dependencies (Linux)

The `canvas` npm package requires native libraries. On Ubuntu/Debian:

```bash
sudo apt-get update
sudo apt-get install -y libcairo2-dev libjpeg-turbo8-dev libpango1.0-dev libgif-dev librsvg2-dev build-essential
```

**Windows**: Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022) with "Desktop development with C++" workload, or use `npm install --ignore-scripts` and use the browser version only.

**macOS**: Xcode Command Line Tools (`xcode-select --install`) and Homebrew packages (`brew install cairo pango giflib librsvg jpeg`).

### 3. Install npm Dependencies

```bash
npm install
```

This installs all dependencies including `canvas` (3.2.3), `commander` (14.0.3), `c8` (dev dependency for coverage), `pdfkit`, `docx`, `qrcode`, and `jszip`.

### 4. Link the CLI Globally (Optional)

```bash
npm link
```

This makes the `redosan` command available anywhere in your terminal.

### 5. Verify Installation

```bash
redosan --help
```

You should see the help menu with 14+ subcommands:

```
Commands:
  fingerprint         Generate cryptographic fingerprints (hashes) for a file
  watermark           Embed or extract invisible watermarks in images
  metadata            Read metadata (EXIF, dimensions, format) from an image
  timestamp           Create or verify OpenTimestamps (.ots) proofs
  c2pa                Sign, read, or verify C2PA provenance metadata
  pixel-injection     Advanced spatial/frequency/DL watermark algorithms (23 algorithms)
  audio-watermark     Embed or extract watermarks in WAV audio files
  forensic            Analyze image tamper signals (ELA, noise, JPEG structure)
  did                 Generate DID keypair or sign a file fingerprint
  certificate         Generate a Digital Passport certificate
  document-watermark  Embed or extract invisible watermarks in text documents
  converter           Convert image/audio files between formats
  upgrade             Upgrade an incomplete .ots timestamp proof
  tools               Check availability of external tools
  menu                Launch interactive numbered menu
  help                Display help for command
```

---

## Running the Browser Version

No installation is required for the browser version. The tool runs entirely in the browser:

### Option A: GitHub Pages (Official)

Visit [https://redo-san.github.io/RedoSan-Authenticity/](https://redo-san.github.io/RedoSan-Authenticity/)

Individual MPA pages are also accessible directly:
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
- (and 8 more: about, contact, home, metadata, privacy, search, social, timestamp)

### Option B: Local Development Server

```bash
# Using Node.js built-in http server
npx http-server . -p 8080 -c-1

# Or using Python
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser. The Service Worker will register on page load and enforce security policies.

---

## Running Tests

The project uses Node.js built-in `node:test` (zero external test dependencies). The full suite includes **58 unit test files + 37 E2E suites** with **3,500+ tests**:

```bash
# Run all tests (sequential, 2-minute timeout per test suite)
npm test

# Run core tests only
npm run test:core

# Run with coverage
npm run coverage

# Run individual test files
node --test cli/tests/did_test.js
node --test cli/tests/fingerprint_test.js
node --test cli/tests/audio_watermark_core_test.js
node --test cli/tests/document_watermark_test.js
```

Test output uses TAP format. Tests run on both Node.js 20 and 22 in CI.

**Test suites**:
- **Core**: did, fingerprint, id_forge, watermark_core, forensic (87 tests)
- **Pixel**: pixel_injection (30 tests)
- **Advanced WM**: advanced_watermarking (29 tests)
- **C2PA**: c2pa_cbor, c2pa_advanced (55 tests)
- **Audio**: audio_watermark_core (16 tests)
- **Document**: document_watermark, document_watermark_ui (49 tests)
- **E2E**: 16 end-to-end test files covering all tools
- **Additional**: converter, timestamp, metadata, certificate, text_extractor

---

## CI/CD Pipeline

The repository includes **58+ GitHub Actions workflows** covering CI, security, quality, maintenance, and community management:

| Category | Workflows |
|----------|-----------|
| **Core** | `ci.yml` (tests on Node 22/24, coverage), `lint.yml` (ESLint + Biome + htmlhint), `deploy-pages.yml` |
| **Security** | `security.yml` (Semgrep + TruffleHog + sonarjs + npm audit), `codeql.yml`, `zizmor.yml`, `scorecards.yml`, `malware-scan.yml`, `dependency-review.yml`, `abom.yml`, `secret-scanner.yml`, `pwn-hunter.yml`, `permissions-sheriff.yml` |
| **Quality** | `a11y.yml` (Pa11y + axe-core), `performance.yml` (Lighthouse CI), `dom-review.yml`, `css-lint.yml`, `prettier-check.yml`, `html-hint.yml`, `js-syntax-check.yml`, `cross-ref-check.yml` |
| **Maintenance** | `broken-links.yml`, `dead-css.yml`, `todo-issues.yml`, `stale.yml`, `translate.yml`, `spell-check.yml`, `cspell-check.yml`, `markdownlint.yml`, `depcheck.yml`, `typedoc-check.yml`, `backstop.yml`, `size-limit.yml`, `madge-check.yml` |
| **PR Management** | `pr-title-lint.yml`, `auto-assign.yml`, `pr-size-label.yml`, `labeler.yml`, `branch-name-lint.yml`, `pr-body-check.yml`, `pr-stats.yml`, `issue-labeler.yml` |
| **AI Review** | `code-review-openrouter.yml`, `gemini-analysis.yml`, `codebase-audit.yml`, `openrouter-analysis.yml`, `ollama-analysis.yml`, `semgrep.yml` |
| **Community** | `welcome.yml`, `a11y-fix.yml`, `copilot-setup-steps.yml`, `console-log-detector.yml` |

Dependabot is configured for weekly npm and GitHub Actions dependency updates.

---

## Browser Security Restrictions

When running locally, the Service Worker requires either `localhost`, `127.0.0.1`, or `redo-san.github.io` as the hostname. All browser JS files include a domain origin self-check that prevents execution on untrusted domains.

The Service Worker maintains whitelists for:
- **~75+ JS files** in the JavaScript whitelist
- **4 CSS files** in the CSS whitelist
- **60+ YML/YAML files** in the workflow/config whitelist
- **19 HTML pages** + index.html + 404.html in the HTML whitelist
- **8 JSON files** in the JSON whitelist
- **12 external CDN URLs** in the external whitelist

If you see a blank page or console errors when running from a different IP or custom domain, check that:
1. You are accessing via `localhost` or `127.0.0.1`
2. The Service Worker is registered (check Application → Service Workers in DevTools)
3. All JS files are in the expected paths

---

## Troubleshooting

### `canvas` Installation Fails

```bash
# Try installing with system libraries path
npm install canvas --build-from-source

# Or skip native module entirely (browser-only usage)
npm install --ignore-scripts
```

### `redosan` Command Not Found

```bash
# Check the global link
npm link

# Or run directly
node cli/index.js <command>
```

### Tests Fail with Timeout

```bash
# Increase timeout (default is 120000ms = 2 minutes)
node --test --test-concurrency=1 --test-timeout=600000
```

### Port Already in Use

```bash
# Kill the process using the port (e.g., 8080)
npx kill-port 8080
```
