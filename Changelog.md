# Changelog

Release history of RedoSan Authenticity. Full release notes and assets are published on the [GitHub Releases page](https://github.com/Redo-San/RedoSan-Authenticity/releases); a generated `CHANGELOG.md` (git-cliff) is attached to each release. Milestone tracking lives in the repository's [Milestones](https://github.com/Redo-San/RedoSan-Authenticity/milestones).

---

## v2.1.1 — 2026-11-04

The release-tooling correctness release.

- **CLI version** — `redosan --version` reads `package.json` at runtime instead of printing a hardcoded `1.0.0`; a regression test fails when the two drift
- **Release guards** — `npm run check` and `prepack` verify `package-lock.json`, `Cargo.toml`, `Cargo.lock`, `tauri.conf.json`, the CLI output, the README heading and the git tag
- **npm README** — the publish workflow regenerates the package README from the tag changelog before staging, so the registry page announces the current release
- **Packaging** — the published file list names the eight vendored libraries explicitly; a local `npm pack` now produces the same 66-file, 1.69 MB tarball as CI instead of 42 MB

---

## v2.1.0 — 2026-11-03

The browser-extension and desktop-distribution release.

- **Browser extension** — Manifest V3 inspector for Chrome/Edge and Firefox built on the shared fingerprint code: right-click an image for SHA-2/SHA-3/BLAKE hashes, perceptual hashes and a C2PA presence check, with no network call; context-menu panel, popup and options page included
- **Off-store distribution** — release packaging for the extension (`ext-v*` assets: Chrome zip, Firefox XPI, sources zip) plus an unsigned Windows installer that installs both builds and opens the browser extension pages; no store submission
- **Desktop (Tauri)** — offline vendored runtime assets, CSP fixes for blob workers and inline handlers, an in-app download manager with opener link handling, and a `tauri-release.yml` pipeline for `desktop-v*` tags
- **Security and fixes** — patched `glob`, `qs`, `hono`, `markdown-it`, `toml` and `ip-address` advisories; corrected Keccak padding/round constants; C2PA PNG manifests now use the `caBX` chunk
- **Release automation** — npm trusted publishing through OIDC, GHCR site/CLI images with deployment records, draft-publish hardening, and the 2.1.0 version alignment across manifests

---

## v2.0.0 — 2026-10-07

The npm-readiness and hardening release.

- **npm-ready CLI** — package fully prepared for npm publication (bin wiring, metadata, `staged.yml` publish workflow with tag/version verification, OIDC staging + human 2FA approval), version aligned to 2.0.0
- **Security hardening** — CLI tool names no longer pass through a shell (command-injection fix), perceptual hashes (pHash/aHash/dHash/wHash) wired into the fingerprint CLI, patched dependencies, Scorecard advisories cleared, two-tier npm-audit policy (`npm audit --omit=dev --audit-level=high` gate + weekly full audit)
- **Contribution readiness** — full GPL-2.0 license text, Code of Conduct, issue/PR templates, discovery labels, 12 curated `good first issue` tasks; listed on up-for-grabs.net, CodeTriage, and goodfirstissue.org
- **Community** — first external contributions merged, fork-safe PR bots, issue-hygiene automation
- **Quality** — 107 unit test files + 59 E2E suites (6,200+ tests), 77 CI workflows, knip/depcheck ignore-policy alignment, two-phase release workflow (changelog + SBOM assets)

---

## v1.9.0 — 2026-09-27

Voice Biometric and documentation automation.

- **Voice Biometric** — 23rd tool: 3-minute in-browser recorder with VAD, ECAPA ONNX + WavLM embeddings, anti-spoof + liveness, encrypted template protection, C2PA audio provenance; cross-origin isolation with proxy-worker fallback
- **README auto-update bot** — generated sections (testing stats, workflow tables, release summaries) refreshed automatically
- **Website SEO** — social image, llms.txt, humans.txt, root pages

---

## v1.8.0 — 2026-09-07

Iris i18n, quality gates, and release automation.

- **Iris Biometric i18n** — full 8-language support for the iris tool plus standalone-page translation loading
- **Quality gates** — Lighthouse CI with performance category gates, Stryker mutation testing, c8 coverage gate, two-tier npm-audit policy
- **Release automation** — release-drafter, git-cliff changelogs, SBOM generation, slash-command bot, uptime monitoring
- **Tooling** — oxlint pre-commit gate, husky hooks (whitespace / large-file / pre-push / deps refresh), dev tooling centralized in `.tools/Developer_Toolkit`

---

## v1.7.1

Face Biometric hardening, i18n resilience, SEO, and security.

- **Face Biometric hardening** — WebAuthn PRF vault replacing passphrase storage, session-scoped consent, anti-spoof + liveness detection, ArcFace ONNX recognition, auto-register passkey flow
- **i18n keyless fallback** — Google Web Translate + MyMemory fallback for missing translation keys (no API key required)
- **SEO** — canonical URLs, followable MPA links, sitemap + robots.txt for all 23 pages
- **Security** — CodeQL XSS fix, SECURITY.md disclosure policy, remaining npm vulnerabilities cleared

---

## v1.7

Face Biometric — the 21st tool of the suite.

- **Face Biometric** — in-browser face detection and descriptor registration via @vladmandic/human (SSD / Tiny Face Detector, WebGL backend), matching with distance + threshold, IndexedDB persistence ([[Face Biometric]])
- Wiki rewritten for the release

---

## v1.6

MPA architecture migration.

- **Multi-Page Application** — every tool moved to a standalone page at `Style/pages/{name}/index.html` with an AJAX router (`mpa-router.js`) preserving audio player and sidebar state
- **Service Worker security layer** — extension blocklist, JS/CSS/HTML/YML/JSON/CDN whitelists, URL encoding detection
- Wiki first published and rewritten for v1.6

---

## See also

- [[Home]] — overview and feature matrix
- [[Usage Guide]] — CLI and browser usage
- [[FAQ]] — common questions
