# Frequently Asked Questions

## General

### What is RedoSan Authenticity?
It's a tool for verifying the authenticity of images and videos. It supports watermarking, steganography, C2PA metadata, fingerprinting, digital certification, and timestamping.

### Is it free?
Yes, it's open-source under the MIT license.

### Is it production-ready?
No — it's currently in **beta**. Some features may have bugs or incomplete error handling.

## Technical

### What file formats are supported?

| Format | Watermark | Stegano | Metadata | Fingerprint | C2PA |
|--------|-----------|---------|----------|-------------|------|
| JPEG | ✅ | ✅ | ✅ | ✅ | ✅ |
| PNG | ✅ | ✅ | ✅ | ✅ | ✅ |
| BMP | ✅ | ✅ | ✅ | ✅ | ❌ |
| TIFF | ✅ | ❌ | ✅ | ✅ | ❌ |
| WebP | ❌ | ❌ | ✅ | ❌ | ❌ |
| MP4 | ❌ | ✅ | ✅ | ✅ | ❌ |
| AVI | ❌ | ✅ | ✅ | ✅ | ❌ |

### Why do I see DEBUG messages in the console?
These are leftover debugging prints that will be removed in a future release. You can ignore them.

### The tool crashes with "NameError" in the CLI menu
This is a known bug ([#3](https://github.com/Redo-San/RedoSan-Authenticity/issues/3)). Some menu options call functions that don't exist yet. Use the GUI or the specific command-line arguments instead.

### How do I get help?
- Open a [GitHub Issue](https://github.com/Redo-San/RedoSan-Authenticity/issues)
- Check this wiki for documentation

## Security

### Is my data safe?
The tool processes files locally on your machine. No data is sent to external servers (except for OpenTimestamps, which contacts timestamp servers).

### Are passwords stored securely?
Password-based key derivation currently uses SHA256 without salt ([#12](https://github.com/Redo-San/RedoSan-Authenticity/issues/12)). This is a known limitation that will be improved.

### How do I report a security vulnerability?
See the [Security Policy](https://github.com/Redo-San/RedoSan-Authenticity/security/policy).
