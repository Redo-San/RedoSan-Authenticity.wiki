# API Reference

## Modules

### `modules/watermark_types.py`
Watermark embedding and extraction (9 types).

| Function | Description |
|----------|-------------|
| `embed_watermark(image, data, password, wtype)` | Embed watermark into image |
| `extract_watermark(image, password, wtype)` | Extract watermark from image |
| `list_watermarks()` | List all available watermark types |
| `describe_watermark(wtype)` | Get description of a watermark type |

### `modules/metadata.py`
Metadata reading and writing.

| Function | Description |
|----------|-------------|
| `read_metadata(filepath)` | Extract all metadata from a file |
| `write_metadata(filepath, metadata)` | Write metadata to a file |
| `read_exif(filepath)` | Extract EXIF data |
| `read_xmp(filepath)` | Extract XMP data |

### `modules/c2pa_utils.py`
C2PA Content Credentials.

| Function | Description |
|----------|-------------|
| `c2pa_read(manifest_path)` | Read C2PA manifest |
| `c2pa_write(manifest_data, output_path)` | Write C2PA manifest |
| `c2pa_verify(manifest_path)` | Verify C2PA signature |

### `modules/fingerprint.py`
Forensic fingerprinting.

| Function | Description |
|----------|-------------|
| `fingerprint_image(img_path)` | Generate image fingerprint |
| `fingerprint_document(file_path)` | Generate document fingerprint |
| `create_forensic_fingerprint(file_path)` | Complete forensic analysis |

### `modules/certification.py`
Digital certification.

| Function | Description |
|----------|-------------|
| `init_certification_system()` | Initialize keys and certificates |
| `certify_file(file_path)` | Certify a file |
| `verify_certification(file_path)` | Verify a file certification |

### `modules/video.py`
Video steganography.

| Function | Description |
|----------|-------------|
| `video_lsb_embed(video_path, data, password)` | Embed data in video |
| `video_lsb_extract(video_path, password)` | Extract data from video |

### `modules/audio.py`
Audio steganography.

| Function | Description |
|----------|-------------|
| `audio_lsb_embed(audio_path, data, password)` | Embed data in audio |
| `audio_lsb_extract(audio_path, password)` | Extract data from audio |

## GUI Modules

### `gui_parts/`

| Module | Description |
|--------|-------------|
| `tab_watermark.py` | Watermark tab |
| `tab_openstego.py` | OpenStego tab |
| `tab_c2pa.py` | C2PA tab |
| `tab_metadata.py` | Metadata tab |
| `tab_fingerprint.py` | Fingerprint tab |
| `tab_certification.py` | Certification tab |
| `tab_setup.py` | Setup/configuration tab |
| `mixins.py` | Shared GUI utilities |
