# ai-setup-guide-generator

Python script that generates a **professional 13-page PDF guide** for setting up local AI on Mac, Windows, and Raspberry Pi using Ollama + Open WebUI.

## What This Does

Generates a fully formatted PDF guide covering:
- Installing Ollama on Mac, Windows, and Raspberry Pi
- Setting up Open WebUI (browser-based chat interface)
- Downloading and running local AI models (llama3.2, mistral, phi3, deepseek-r1)
- Troubleshooting common setup issues
- Tips for getting the best results from local AI

## Output

The generated PDF is available as a digital product on Gumroad:
**[Your Own AI Setup Guide — $47](https://daoist67.gumroad.com/l/your-own-ai-guide)**

## Tech Stack

- Python 3.11
- ReportLab (PDF generation)
- Custom PageTemplates for cover vs. content pages
- Brand colors: Navy `#1a2d4f`, Teal `#00b4d8`

## Usage

```bash
pip install reportlab
python build_guide.py
```

Output: `Your_Own_AI_Setup_Guide.pdf`

---

*Built by [@jorgeortizdev](https://github.com/jorgeortizdev) for J2DAO Automation*
