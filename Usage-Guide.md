# Usage Guide

## Overview

RedoSan Authenticity provides both a **Command Line Interface (CLI)** and a **Graphical User Interface (GUI)**.

## Command Line Interface (CLI)

Run the main script:
```bash
python RedoSan_Authenticity.py
```

You'll see an interactive menu with numbered options. Enter the number of your choice and follow the prompts.

### Main Menu Options

| # | Feature | Description |
|---|---------|-------------|
| 1-9 | Watermarking | Embed/extract 9 watermark types |
| 10-11 | OpenStego | LSB/RandomLSB steganography |
| 12 | Metadata Read | Extract metadata from files |
| 13 | C2PA Read | Read Content Credentials |
| 14 | C2PA Write | Write Content Credentials |
| 15 | Fingerprint | Generate forensic fingerprint |
| 16 | Certification | Digital certification system |
| 17 | Timestamp | Open Timestamps anchoring |
| 18 | Creative Log | Track editing process |

### CLI Commands (Direct)

You can also use command-line arguments:
```bash
# Read metadata
python RedoSan_Authenticity.py --metadata read image.jpg

# Embed watermark (type 1)
python RedoSan_Authenticity.py --watermark embed image.jpg --type 1

# Extract C2PA
python RedoSan_Authenticity.py --c2pa read image.jpg
```

## Graphical Interface (GUI)

Run the GUI:
```bash
python run_gui.py
```

The GUI has multiple tabs:

### Tabs

| Tab | Function |
|-----|----------|
| **Watermark** | Select watermark type, embed/extract with password |
| **Steganography** | Hide/extract data in images using OpenStego |
| **C2PA** | Read/write Content Credentials metadata |
| **Metadata** | View and export EXIF, XMP metadata |
| **Fingerprint** | Generate forensic fingerprints |
| **Certification** | Manage keys and certificates |
| **Setup** | Check dependencies and configure paths |
| **About** | Version and license information |

### GUI Tips

- **Dark/Light Mode:** Toggle via settings
- **File Selection:** Use the Browse buttons
- **Batch Processing:** Select multiple files where supported
- **Drag & Drop:** Supported in most tabs

## Online Mode

The online launchers download the latest code from GitHub and run it in a temporary directory. No files are permanently installed on your system.
