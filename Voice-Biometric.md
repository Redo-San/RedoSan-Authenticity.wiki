# Voice Biometric

> New in **v1.9** — the 23rd tool of the suite.

**3-minute voice recorder with VAD, ECAPA/WavLM ONNX embeddings, anti-spoof + liveness, encrypted template protection, and C2PA audio provenance** — 100% browser-based, nothing is uploaded.

## Overview

Voice Biometric lets users record a short voice sample, extract a speaker embedding, and later verify whether a new sample matches a registered voiceprint. The pipeline runs entirely in the browser: audio is captured through a `AudioWorklet` with voice-activity detection (VAD), embeddings are computed with **ECAPA** (ONNX) and **WavLM** models, and templates are encrypted before storage.

Because ONNX inference is model-heavy, the tool runs inside a **cross-origin isolated** worker setup, with a proxy-worker fallback when cross-origin isolation is unavailable. Verification is protected by anti-spoof and liveness checks, and provenance of recordings can be attested with a C2PA audio hash.

## Features

| Capability | Description |
|------------|-------------|
| **3-minute recorder** | Guided microphone recording with level meter and duration limits (`voice_microphone.js`) |
| **Voice Activity Detection** | Segment selection so embeddings use speech, not silence/noise (`voice_vad.js`) |
| **ECAPA ONNX embeddings** | ONNX speaker-embedding extractor (`voice_embed_onnx.js`, `voice_embed_worklet` paths) |
| **WavLM embeddings** | Secondary embedding model for robustness (`voice_embed_wavlm.js`) |
| **Feature pipeline** | Mel/feature extraction helpers (`voice_features.js`) |
| **Anti-spoof** | Replay/injection signals gate registration and verification (`voice_antispoof.js`) |
| **Liveness** | Challenge/liveness checks (`voice_liveness.js`) |
| **Template protection** | Encrypted non-reversible templates (`voice_template_protection.js`, `voice_crypto.js`) |
| **Registry** | On-device persistence of voiceprints (`voice_registry.js`) |
| **Matching** | Embedding distance + threshold matching (`voice_matcher.js`) |
| **C2PA audio provenance** | C2PA-style audio hash + provenance record for recordings (`voice_provenance.js`, `c2pa_audio_hash.js`, `audio_embed.js`) |
| **Standards alignment** | Formatting/evaluation helpers (`voice_standards.js`) |
| **Performance budgets** | Latency guards (`voice_performance.js`) |
| **Cross-origin isolation** | Dedicated worker path with proxy-worker fallback (`voice_capture_worklet.js`) |

## Usage

1. Open the [Voice Biometric page](https://redo-san.github.io/RedoSan-Authenticity/Style/pages/voice-biometric/)
2. **Register** — allow microphone access, read/confirm the prompt; the recorder captures up to 3 minutes; VAD segments speech, embeddings are extracted and the protected voiceprint is stored locally
3. **Verify** — record a new sample; anti-spoof + liveness run first, then the embedding is matched against your stored voiceprints and a score is shown

> Microphone access requires `localhost`, `127.0.0.1`, or `https://` (GitHub Pages qualifies). First run downloads the ONNX models (cached afterwards). Cross-origin isolation headers are provided by the GitHub Pages/Service Worker setup; when unavailable the proxy-worker fallback is used.

## Architecture

| File | Purpose |
|------|---------|
| `Voice_Biometric/voice_engine.js` | Pipeline orchestration |
| `Voice_Biometric/voice_microphone.js` | Microphone acquisition |
| `Voice_Biometric/voice_capture_worklet.js` | AudioWorklet capture path |
| `Voice_Biometric/voice_vad.js` | Voice activity detection |
| `Voice_Biometric/voice_features.js` | Feature extraction |
| `Voice_Biometric/voice_embed_onnx.js` / `voice_embed_wavlm.js` | ECAPA ONNX + WavLM embeddings |
| `Voice_Biometric/voice_antispoof.js` / `voice_liveness.js` | Anti-spoof and liveness checks |
| `Voice_Biometric/voice_matcher.js` | Similarity matching (distance + threshold) |
| `Voice_Biometric/voice_crypto.js` / `voice_template_protection.js` | Template encryption |
| `Voice_Biometric/voice_registry.js` | On-device voiceprint store |
| `Voice_Biometric/voice_provenance.js` / `c2pa_audio_hash.js` / `audio_embed.js` | C2PA-style audio provenance |
| `Voice_Biometric/voice_standards.js` / `voice_performance.js` | Standards helpers + performance budgets |
| `Voice_Biometric/voice_ui.js` | Page UI handlers |
| `Style/pages/voice-biometric/index.html` | Standalone MPA page |

## Testing

16 unit suites in `cli/tests/` (`voice_engine_test.js`, `voice_vad_test.js`, `voice_features_test.js`, `voice_embed_onnx_test.js`, `voice_embed_wavlm_test.js`, `voice_matcher_test.js`, `voice_antispoof_test.js`, `voice_liveness_test.js`, `voice_crypto_test.js`, `voice_template_protection_test.js`, `voice_registry_test.js`, `voice_microphone_test.js`, `voice_provenance_test.js`, `voice_standards_test.js`, `voice_performance_test.js`, `voice_ui_test.js`) plus the MPA E2E suite:

```bash
npm run test:voice
npm run test:e2e-voice-biometric
```

## Related

- [[Home]]
- [[Face Biometric]]
- [[Iris Biometric]]
- [[Architecture]]
- [[Security]]
- [[FAQ]]
