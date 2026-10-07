# Iris Biometric

> Introduced in **v1.7.x**, full 8-language i18n in **v1.8**.

**In-browser iris capture with quality assessment, liveness/anti-spoof, encrypted template protection, and on-device storage** — nothing is uploaded.

## Overview

Iris Biometric lets users capture an iris image with the device camera, assess its quality, extract a template, and later match a new capture against stored templates. Like every tool in the suite, the whole pipeline runs locally: camera frames are processed in the browser, templates are encrypted before storage, and no image or template ever leaves the device.

The tool implements the standard iris-workflow stages: **acquisition → segmentation/quality → feature extraction → template protection → matching**, with anti-spoof (contact-lens and replay signals) and liveness gating.

## Features

| Capability | Description |
|------------|-------------|
| **Camera capture** | Guided capture with eye-tracking overlay and single-frame selection (`iris_camera.js`) |
| **Quality assessment** | Contrast/sharpness/occlusion metrics with multi-stage scoring (`iris_quality.js`, `iris_quality_full.js`) |
| **Eye presence + phase detection** | Eye-in-frame and capture-phase gating so templates are extracted from the right frame |
| **Liveness / anti-spoof** | Contact-lens and presentation-attack signals (`iris_liveness.js`) |
| **Standards alignment** | ISO/IEC 19794-6-inspired formatting helpers (`iris_standards.js`) |
| **Template protection** | Encrypted, non-invertible template storage (`iris_template_protection.js`) |
| **On-device storage** | Templates persisted locally (IndexedDB), never uploaded (`iris_storage.js`) |
| **Matching** | Distance-based matching against registered templates (`iris_matcher.js`) |
| **Performance budgets** | Latency guards on extraction/matching paths (`iris_performance.js`) |
| **8-language UI** | Full i18n (ar, de, en, es, fr, ja, ko, zh) since v1.8 |

## Usage

1. Open the [Iris Biometric page](https://redo-san.github.io/RedoSan-Authenticity/Style/pages/iris-biometric/)
2. **Register** — allow camera access, position the eye in the guide, capture; quality and liveness checks must pass; the protected template is stored locally
3. **Verify** — capture again; the new template is matched against your stored templates and a match score is shown

> Camera access requires `localhost`, `127.0.0.1`, or `https://` (GitHub Pages qualifies). First run may download helper models (cached afterwards).

## Architecture

| File | Purpose |
|------|---------|
| `Iris_Biometric/iris_camera.js` | Camera acquisition and frame selection |
| `Iris_Biometric/iris_engine.js` | Orchestration of the capture → template → match pipeline |
| `Iris_Biometric/iris_quality.js` / `iris_quality_full.js` | Quality metrics and scoring |
| `Iris_Biometric/iris_liveness.js` | Liveness and contact-lens detection |
| `Iris_Biometric/iris_matcher.js` | Template matching (distance + threshold) |
| `Iris_Biometric/iris_template_protection.js` | Encrypted template derivation |
| `Iris_Biometric/iris_storage.js` | On-device persistence (IndexedDB) |
| `Iris_Biometric/iris_standards.js` | Standards-oriented encoding helpers |
| `Iris_Biometric/iris_performance.js` | Latency/performance budgets |
| `Iris_Biometric/iris_ui.js` | Page UI handlers |
| `Style/pages/iris-biometric/index.html` | Standalone MPA page |

## Testing

Phase-based unit suites in `cli/tests/`: `test-iris-phase1.js`, `test-iris-phase2.js`, `test-iris-phase3.js`, `test-iris-quality-contrast.js`, `test-iris-eye-presence.js`, `test-iris-contact-lens.js`, `test-iris-coverage.js`, `test-iris-performance-pad.js`.

```bash
node --test --test-timeout=120000 cli/tests/test-iris-phase1.js
```

## Related

- [[Home]]
- [[Face Biometric]]
- [[Voice Biometric]]
- [[Architecture]]
- [[Security]]
- [[FAQ]]
