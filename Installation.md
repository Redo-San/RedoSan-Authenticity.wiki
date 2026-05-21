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

This installs all dependencies including `canvas` (3.2.3), `commander` (14.0.3), and `c8` (dev dependency for coverage).

### 4. Link the CLI Globally (Optional)

```bash
npm link
```

This makes the `redosan` command available anywhere in your terminal.

### 5. Verify Installation

```bash
redosan --help
```

You should see the help menu with 11 subcommands: `fingerprint`, `metadata`, `watermark`, `timestamp`, `c2pa`, `pixel-injection`, and the interactive `menu`.

---

## Running the Browser Version

No installation is required for the browser version. The tool runs entirely in the browser:

### Option A: GitHub Pages (Official)

Visit [https://redo-san.github.io/RedoSan-Authenticity/](https://redo-san.github.io/RedoSan-Authenticity/)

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

The project uses Node.js built-in `node:test` (zero external test dependencies):

```bash
# Run all tests (sequential, 5-minute timeout)
npm test

# Run with coverage
npm run coverage

# Generate coverage report
npm run coverage:report
```

Test output uses TAP format. All 65+ tests run on both Node.js 20 and 22 in CI.

---

## CI/CD Pipeline

The repository includes four GitHub Actions workflows:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| **CI** | Push/PR to `beta-release` | Run tests on Node 20+22, upload coverage to Codecov, npm audit |
| **Deploy Pages** | Push to `beta-release` | Deploy to GitHub Pages from `beta-release` branch |
| **Stale** | Weekly schedule | Close issues/PRs inactive for 60 days |
| **Labeler** | PR to `beta-release` | Auto-label PRs by changed file paths |

Dependabot is configured for weekly npm and GitHub Actions dependency updates with a limit of 3-5 open PRs.

---

## Browser Security Restrictions

When running locally, the Service Worker requires either `localhost`, `127.0.0.1`, or `redo-san.github.io` as the hostname. All 19 browser JS files include a domain origin self-check that prevents execution on untrusted domains.

If you see a blank page or console errors when running from a different IP or custom domain, check that:
1. You are accessing via `localhost` or `127.0.0.1`
2. The Service Worker is registered (check Application → Service Workers in DevTools)
3. All JS files are in the expected paths (the SW enforces a 20-file whitelist)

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
# Increase timeout (default is 300000ms = 5 minutes)
node --test --test-concurrency=1 --test-timeout=600000
```

### Port Already in Use

```bash
# Kill the process using the port (e.g., 8080)
npx kill-port 8080
```
