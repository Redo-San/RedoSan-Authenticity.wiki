# Face Biometric

> New in **v1.7** — the 21st tool of the suite.

**Register and verify face biometric descriptors for visual rights protection** — 100% browser-based, nothing is uploaded.

## Overview

Face Biometric lets creators register a biometric descriptor of their face and later verify whether a presented photo matches the registered descriptor. It is designed for visual rights protection: proving that the person in a photo is (or is not) the registered rights holder.

The entire pipeline — detection, descriptor extraction, registration, and matching — runs locally in your browser via the [@vladmandic/human](https://github.com/vladmandic/human) models (SSD / Tiny Face Detector, facial landmarks, recognition embeddings, WebGL backend). No image, descriptor, or biometric data ever leaves your device.

## Features

| Capability | Description |
|------------|-------------|
| **Face detection** | Detects faces with @vladmandic/human models (SSD for accuracy, Tiny for speed) |
| **Descriptor registration** | Extracts a recognition embedding from a detected face and stores it locally (IndexedDB) |
| **Verification / matching** | Compares a presented photo's embedding against registered descriptors (distance + threshold) |
| **Visual rights protection** | Confirm whether the person in a photo matches the registered rights holder |
| **Privacy-first** | All biometric data stays in your browser — no server, no uploads, no tracking |

## Browser Support

Models are loaded from a CDN and run with a **WebGL backend** when available (CPU fallback included). The tool shows a clear notice when a required capability is unavailable.

## Usage

1. Open the [Face Biometric page](https://redo-san.github.io/RedoSan-Authenticity/Style/pages/face-biometric/)
2. **Register** — upload a photo containing a face; the descriptor is computed and stored locally (IndexedDB)
3. **Verify** — upload the photo to check; the tool compares descriptors and shows the match result

> First run downloads the detection/recognition models (cached afterwards). All processing is local (client-side).

## Architecture

| File | Purpose |
|------|---------|
| `Face_Biometric/face_engine.js` | Face detection (@vladmandic/human) + descriptor extraction + matching |
| `Face_Biometric/face_registry.js` | Persistence of registered descriptors (IndexedDB-backed store) |
| `Face_Biometric/face_ui.js` | UI handlers for register/verify flows |
| `Style/pages/face-biometric/index.html` | Standalone MPA page |

## Testing

Dedicated test files cover the engine, registry, and UI: `cli/tests/face_engine_test.js`, `cli/tests/face_registry_test.js`, `cli/tests/face_ui_test.js` (run with `npm run test:face`).

## Related

- [Home](Home)
- [Architecture](Architecture)
- [Security](Security)
- [FAQ](FAQ)
