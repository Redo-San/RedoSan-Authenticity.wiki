# Installation

## Requirements

- **Python 3.10** or higher
- **pip** package manager
- **Git** (for source installation)

## Quick Install (pip)

```bash
pip install -r requirements.txt
```

## From Source

1. Clone the repository:
   ```bash
   git clone https://github.com/Redo-San/RedoSan-Authenticity.git
   cd RedoSan-Authenticity
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Run the Tool

**Command Line Interface:**
```bash
python RedoSan_Authenticity.py
```

**Graphical Interface (GUI):**
```bash
python run_gui.py
```

## Online Launcher (No Installation)

You can run the tool without any setup — the launcher downloads and runs the code temporarily:

**CLI Online:**
```bash
python redosan_online.py
```

**GUI Online:**
```bash
python redosan_online_gui.py
```

Or use the batch files:
- `Run_Online.bat` (CLI)
- `Run_Online_GUI.bat` (GUI)

## External Dependencies

Some features require additional tools:

| Tool | Required For | Installation |
|------|-------------|-------------|
| **FFmpeg** | Video processing (stego, fingerprinting) | `winget install FFmpeg` or download from ffmpeg.org |
| **ExifTool** | Advanced metadata analysis | Download from exiftool.org |
| **Java (JRE)** | OpenStego, OpenTimestamps | Download from java.com |
| **OpenStego** | Additional steganography algorithms | Included in dependencies, requires Java |
| **c2patool** | C2PA signing | Included in dependencies |

> **Note:** The tool will work without these, but some features will be disabled.
