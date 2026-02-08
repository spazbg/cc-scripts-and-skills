---
name: Heic2Jpg
description: Convert iPhone HEIC photos to JPG preserving metadata. USE WHEN convert HEIC, heic to jpg, convert photos to jpg, convert iPhone photos, HEIC conversion, image format conversion.
---

# Heic2Jpg

CLI wrapper for `~/.local/bin/heic2jpg` — converts HEIC images to JPG using native macOS `sips`, preserving all EXIF metadata (GPS, date, time, camera info) and file creation dates.

## Usage

The user's preferred default quality is **70** (`-q 70`). Always use this unless they specify otherwise.

### Command Reference

```bash
# Convert all HEIC in current directory (user's preferred quality)
heic2jpg -q 70

# Convert specific files
heic2jpg -q 70 IMG_001.heic IMG_002.heic

# Custom quality (user explicitly asks for different)
heic2jpg -q 90

# Custom output directory
heic2jpg -q 70 -o ~/Desktop/converted

# Place JPGs alongside originals (no subfolder)
heic2jpg -q 70 -r

# Show help
heic2jpg --help
```

### Intent-to-Flag Mapping

| User Says | Flags | Notes |
|-----------|-------|-------|
| "convert my photos", "heic to jpg" | `heic2jpg -q 70` | Default — all HEIC in current dir |
| "convert these photos" + path | `cd PATH && heic2jpg -q 70` | Navigate to folder first |
| "high quality", "best quality", "lossless" | `heic2jpg -q 95` | Override default quality |
| "small files", "compress more" | `heic2jpg -q 50` | Lower quality for smaller size |
| "put them on Desktop" | `heic2jpg -q 70 -o ~/Desktop/photos` | Custom output dir |
| "replace originals", "same folder" | `heic2jpg -q 70 -r` | Output alongside originals |
| "just this one photo" + filename | `heic2jpg -q 70 photo.heic` | Single file conversion |

### Important Notes

- **Default output:** `./jpg/` subfolder in current directory
- **Metadata preserved:** GPS, DateTimeOriginal, camera model, all EXIF tags
- **File dates preserved:** Uses `touch -r` to copy original file timestamps
- **No dependencies:** Uses only macOS built-in `sips`
- **Always ask the user which folder** contains the HEIC files before running

## Examples

**Example 1: Basic batch conversion**
```
User: "convert my HEIC photos to jpg"
→ Ask: "Which folder are the HEIC files in?"
→ cd to that folder
→ Run: heic2jpg -q 70
→ Report: "X/Y converted, output in ./jpg/"
```

**Example 2: Specific quality**
```
User: "convert photos in ~/Downloads to jpg, high quality"
→ Run: cd ~/Downloads && heic2jpg -q 95
→ Report results
```

**Example 3: Single file**
```
User: "convert IMG_4532.heic to jpg"
→ Run: heic2jpg -q 70 IMG_4532.heic
→ Report result with output path
```
