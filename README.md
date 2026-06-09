# PDF Compressor Agent Skill

A reusable Agent Skill for compressing PDF files to a target size while preserving visual quality.

## What is an Agent Skill?

An Agent Skill is a structured knowledge document that teaches AI agents (like QoderWork, Claude, Cursor, etc.) how to perform specific tasks. Instead of the agent figuring out the approach from scratch each time, it follows a proven, optimized procedure.

## How to Use

### For QoderWork Users

1. Download `SKILL.md`
2. Place it in `~/.qoderwork/skills/pdf-compressor/SKILL.md`
3. Say "compress my PDF to 8MB" and the agent will automatically follow this skill

### For Other AI Agents (Claude, Cursor, etc.)

Include the content of `SKILL.md` in your system prompt or project context. The agent will follow the documented steps to compress PDFs optimally.

### For Manual Use

The skill document contains complete, copy-pasteable Python code. You can extract the functions and use them directly:

```python
# Quick usage example
from the code in SKILL.md:

import fitz, io, os
from PIL import Image

# ... (see SKILL.md for full implementation)
```

## Skill Capabilities

- **Target size mode** — specify max output size (e.g., "8MB"), auto-find best params
- **Preset mode** — choose high/medium/low quality preset
- **Smart parameter search** — ranked candidates from best to worst visual quality
- **Quality guidelines** — different recommendations for portfolios, text docs, photos

## Prerequisites

- Python 3.8+
- `pymupdf` (PyMuPDF)
- `Pillow` (PIL)

```bash
pip3 install pymupdf Pillow
```

## Related

- [pdf-compressor CLI tool](https://github.com/liyin0519-beep/pdf-compressor) — standalone command-line tool based on this skill

## License

MIT
