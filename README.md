<div align="center">

<img src="./assets/pythonlibrary-banner.svg" width="100%" alt="PythonLibrary — Modular Python Automation Toolkit and CLI" />

<br />

[![CI](https://github.com/AtakanTas-io/PythonLibrary/actions/workflows/ci.yml/badge.svg)](https://github.com/AtakanTas-io/PythonLibrary/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.9%2B-0B1120?style=flat&logo=python&logoColor=00F5FF&labelColor=060A14)
![Version](https://img.shields.io/badge/Version-0.3.0-0B1120?style=flat&labelColor=060A14&color=00FF9D)
![Tests](https://img.shields.io/badge/Tests-103%20Isolated%20Unit%20Tests-0B1120?style=flat&logo=pytest&logoColor=FF2A85&labelColor=060A14)
![License](https://img.shields.io/badge/License-MIT-0B1120?style=flat&labelColor=060A14&color=A855F7)

**English** · [Türkçe (README.tr.md)](./README.tr.md)

</div>

---

## Overview

**PythonLibrary** is a modular, unit-tested Python automation library and interactive CLI toolkit built to streamline everyday engineering tasks across **documents & PDFs, image/media pipelines, network diagnostics, cryptography, data conversion, and file deduplication**.

Every module can be invoked either through the **interactive/argument-driven CLI** (`python main.py` or `python -m python_library`) or imported directly as a **Python API**.

---

## Modules & Capabilities

| Category | Modules | What They Do |
| :--- | :--- | :--- |
| **Documents & PDF** | `qr_generator`, `pdf_converter`, `pdf_tools`, `ocr_tool` | Generate SVG/PNG QR codes, convert PDF → DOCX, merge/split/images-to-PDF, extract image text via Tesseract OCR |
| **Image & Media** | `background_remover`, `image_tools`, `media_downloader` | AI background removal (`rembg`), single/batch image optimization & WebP conversion, watermarking, video/MP3 download (`yt-dlp`) |
| **Web & Networking** | `network_tools`, `speedtest_tool`, `url_shortener` | External IP & ISP lookup, TCP port scanning, DNS (`A`/`MX`/`TXT`) queries, bandwidth speed tests, URL shortening + QR export |
| **Security & Crypto** | `crypto_tool`, `hasher`, `password_generator` | Password-derived AES-256 (`Fernet` + `PBKDF2`) text/file encryption, MD5/SHA-1/SHA-256/SHA-512 checksums, cryptographic password generator & entropy check |
| **Data & Markup** | `data_converter`, `base64_tool`, `markdown_tool` | Bidirectional JSON ⇄ YAML ⇄ CSV ⇄ Excel (`.xlsx`) conversion, Base64 text/file codec, styled Markdown → HTML export |
| **Search & System** | `content_searcher`, `duplicate_finder`, `batch_renamer`, `water_reminder` | Deep text search across TXT/DOCX/PDF/MD, hash-based duplicate file detection, template batch renaming, desktop break notifications |

---

## Architecture

```text
PythonLibrary/
├── pyproject.toml               # PEP 517/518 package & pytest/ruff config
├── main.py                      # CLI & interactive menu entrypoint
├── examples/                    # Quickstart script & sample inputs
├── src/python_library/          # 20+ modular utilities + cli.py + exceptions.py
├── tests/                       # 103 isolated unit & integration tests
└── .github/workflows/           # Automated CI (pytest + ruff) & Release workflows
```

---

## Quick Start

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate  |  Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

### CLI Usage

Launch the interactive menu with zero arguments:

```bash
python main.py
```

Or run targeted commands directly:

```bash
# Generate a 20-char cryptographic password or check strength
python main.py password -l 20
python main.py password --check "WeakPass123"

# Compute SHA-256 checksum
python main.py hash pyproject.toml

# External IP, DNS & network diagnostics
python main.py net-info
python main.py speedtest

# Shorten URL and export QR code
python main.py shorten "https://github.com/AtakanTas-io" -o github_qr.svg

# Deep content search & hash-based duplicate detection
python main.py search . "PythonLibrary"
python main.py duplicates ./documents

# Merge PDFs & optimize images to WebP
python main.py pdf-merge part1.pdf part2.pdf -o complete.pdf
python main.py img-opt photo.jpg --max-width 1200 --quality 80 --webp
```

### Python API Example

```python
from python_library import (
    calculate_hash,
    check_password_strength,
    decrypt_text,
    encrypt_text,
    generate_password,
    get_network_info,
    json_to_csv,
    markdown_to_html,
)

pwd = generate_password(length=18)
print("Password:", pwd, "| Strength:", check_password_strength(pwd))

token = encrypt_text("Sensitive payload", password="strong-passphrase")
print("Decrypted:", decrypt_text(token, password="strong-passphrase"))

print("SHA-256:", calculate_hash("pyproject.toml", algorithm="sha256"))
json_to_csv("data.json", "data.csv")
markdown_to_html("README.md", "report.html")
print(get_network_info())
```

---

## Testing & Quality

All modules are verified with **103 isolated unit and integration tests** (mocking external OS/network calls):

```bash
pip install -r requirements-dev.txt
python -m pytest
```

---

## License

Released under the [MIT License](LICENSE).
