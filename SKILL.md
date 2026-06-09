---
name: pdf-compressor
description: Compress PDF files to a target size while preserving visual quality. Use when the user wants to reduce PDF file size, compress a PDF to fit upload limits, or mentions "PDF压缩", "compress PDF", "shrink PDF".
version: 1.0.0
---

# PDF Compressor

Compress PDF files to a specified target size with intelligent parameter tuning. Supports quality presets and automatic binary-search for optimal compression parameters.

## Prerequisites

- Python 3.8+
- Libraries: `pymupdf` (fitz), `Pillow` (PIL)

Install if missing:
```bash
pip3 install pymupdf Pillow
```

## Core Algorithm

The compressor rasterizes each PDF page to JPEG and rebuilds a new PDF. It uses binary search over quality/scale parameters to hit the target file size.

**Two modes:**
1. **Target size mode** — specify max output size (e.g., "8MB"), auto-find best params
2. **Preset mode** — choose high/medium/low quality preset

## Steps

### 1. Gather Parameters

Ask user for:
- Input PDF path
- Target size in MB (default: 10MB) OR quality preset (high/medium/low)
- Output path (default: same directory, `_compressed` suffix)

### 2. Inspect Source File

```python
import fitz, os
doc = fitz.open(input_path)
original_size = os.path.getsize(input_path)
page_count = len(doc)
page_size = doc[0].rect  # typically 1920x1080 for presentations
print(f"Pages: {page_count}, Size: {original_size/1e6:.1f} MB, Page: {page_size.width}x{page_size.height}")
```

### 3. Compression Function

```python
import fitz, io, os
from PIL import Image

def compress_pdf(input_path, output_path, scale=1.0, quality=85, subsampling=0):
    """
    Compress PDF by rasterizing pages to JPEG.
    
    Args:
        input_path: Source PDF
        output_path: Destination PDF
        scale: Resolution multiplier (1.0 = native, 1.5 = 150%)
        quality: JPEG quality 1-95 (higher = better quality, larger file)
        subsampling: 0 = 4:4:4 (best color), 2 = 4:2:0 (smaller file)
    
    Returns: output file size in bytes
    """
    doc = fitz.open(input_path)
    new = fitz.open()
    for page in doc:
        pix = page.get_pixmap(matrix=fitz.Matrix(scale, scale), alpha=False)
        img = Image.frombytes("RGB", (pix.width, pix.height), pix.samples)
        buf = io.BytesIO()
        img.save(buf, format="JPEG", quality=quality, 
                 optimize=True, progressive=True, subsampling=subsampling)
        rect = page.rect
        new.new_page(width=rect.width, height=rect.height).insert_image(rect, stream=buf.getvalue())
    new.save(output_path, deflate=True, garbage=4, clean=True)
    new.close(); doc.close()
    return os.path.getsize(output_path)
```

### 4. Target Size Mode — Binary Search

```python
def compress_to_target(input_path, output_path, target_bytes):
    """Find best scale+quality combo that fits under target_bytes."""
    
    # Parameter candidates: (scale, quality) - ordered from best to worst visual quality
    candidates = [
        (1.5, 92), (1.5, 88), (1.5, 85), (1.5, 82),
        (1.4, 88), (1.4, 85), (1.4, 82),
        (1.35, 86), (1.35, 83),
        (1.3, 88), (1.3, 85), (1.3, 82),
        (1.25, 85), (1.25, 82), (1.25, 80),
        (1.2, 85), (1.2, 82), (1.2, 80),
        (1.15, 85), (1.15, 82),
        (1.0, 85), (1.0, 80), (1.0, 75), (1.0, 70),
    ]
    
    best = None
    for scale, quality in candidates:
        size = compress_pdf(input_path, output_path, scale, quality)
        if size <= target_bytes:
            best = (scale, quality, size)
            break  # First match is highest quality that fits
    
    if best is None:
        # Fallback: aggressive compression
        size = compress_pdf(input_path, output_path, 0.8, 65)
        best = (0.8, 65, size)
    
    return best
```

### 5. Preset Mode

| Preset | Scale | Quality | Subsampling | Typical ratio |
|--------|-------|---------|-------------|---------------|
| high   | 1.5   | 90      | 0 (4:4:4)  | ~5-6%         |
| medium | 1.25  | 82      | 0 (4:4:4)  | ~3%           |
| low    | 1.0   | 70      | 2 (4:2:0)  | ~1.5%         |

### 6. Execute and Report

After compression, report:
- Original size → Compressed size (ratio)
- Parameters used (scale, quality)
- Resolution per page (e.g., "2400×1350")
- Warn: rasterized PDFs lose selectable text and vector graphics

## Quality Guidelines

- **Design portfolios / presentations**: scale ≥ 1.25, quality ≥ 80, subsampling=0
- **Text-heavy documents**: prefer scale ≥ 1.5, quality ≥ 85 for text sharpness
- **Photo albums**: scale=1.0 is fine, quality ≥ 75, subsampling=2 acceptable
- **Maximum compression**: scale=0.75, quality=60, subsampling=2

## Pitfalls

- Always use `subsampling=0` (4:4:4) for design/UI work — chroma subsampling causes color fringing on sharp edges
- `progressive=True` adds ~2% size but enables faster web preview
- `garbage=4` in fitz removes unused PDF objects; always include it
- File size calculation: some platforms use decimal MB (1MB = 1,000,000 bytes), others use binary MiB (1MiB = 1,048,576 bytes). Always verify both
- If pymupdf is not installed, try `pip3 install pymupdf` (the import name is `fitz`)
- On macOS without brew, `ghostscript` is usually unavailable — pymupdf approach works without external binaries

## Verification

1. Check output file size meets target (both decimal and binary)
2. Open first and last page visually (or render to PNG) to confirm no corruption
3. Verify page count matches original
