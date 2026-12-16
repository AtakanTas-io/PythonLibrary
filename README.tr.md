<div align="center">

<img src="./assets/pythonlibrary-banner.svg" width="100%" alt="PythonLibrary — Modüler Python Araç Kütüphanesi ve CLI" />

<br />

[![CI](https://github.com/AtakanTas-io/PythonLibrary/actions/workflows/ci.yml/badge.svg)](https://github.com/AtakanTas-io/PythonLibrary/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.9%2B-0B1120?style=flat&logo=python&logoColor=00F5FF&labelColor=060A14)
![Sürüm](https://img.shields.io/badge/S%C3%BCr%C3%BCm-0.3.0-0B1120?style=flat&labelColor=060A14&color=00FF9D)
![Testler](https://img.shields.io/badge/Testler-103%20Birim%20Testi-0B1120?style=flat&logo=pytest&logoColor=FF2A85&labelColor=060A14)
![Lisans](https://img.shields.io/badge/Lisans-MIT-0B1120?style=flat&labelColor=060A14&color=A855F7)

[English (README.md)](./README.md) · **Türkçe**

</div>

---

Günlük rutin işleri, dosya dönüştürme işlemlerini, veri formatlama süreçlerini, ağ analizlerini ve güvenliği otomatize etmek için geliştirilmiş modüler, test edilmiş ve genişletilebilir Python araç kütüphanesi ve CLI aracı.

---

## 🚀 Özellikler ve Modüller

### 1. 📄 Belge ve PDF Araçları
- **`qr_generator`:** Metin veya URL'den ölçeklenebilir SVG/PNG QR kod üretir.
- **`pdf_converter`:** PDF belgelerini Microsoft Word (`.docx`) formatına dönüştürür.
- **`pdf_tools`:** `merge_pdfs`, `split_pdf`, `images_to_pdf`.
- **`ocr_tool`:** Görsellerdeki metinleri OCR (Tesseract) ile okuyup metin olarak ayıklar.

### 2. 🖼️ Görsel ve Medya Araçları
- **`background_remover`:** Fotoğrafların arka planını yapay zeka tabanlı (`rembg`) temizler.
- **`image_tools`:** `optimize_image`, `batch_optimize_images`, `add_watermark`.
- **`media_downloader`:** Video veya ses (MP3) indirir (`yt-dlp`).

### 3. 🌐 Web ve Ağ Araçları
- **`speedtest_tool`:** İnternet download, upload ve ping hızını anlık test eder.
- **`url_shortener`:** Uzun linkleri kısaltır ve tek komutla QR kodunu oluşturur.
- **`network_tools`:** `get_network_info`, `scan_ports`, `dns_lookup`.

### 4. 🔒 Güvenlik, Kriptografi ve Sistem
- **`hasher`:** MD5, SHA-1, SHA-256 ve SHA-512 hash özetleri, checksum doğrulama.
- **`crypto_tool`:** Metinleri ve dosyaları AES-256 (`Fernet` + `PBKDF2`) ile parolalı şifreler ve çözer.
- **`password_generator`:** Kriptografik güvenli rastgele parola üretimi ve entropi/güç analizi.
- **`batch_renamer` & `water_reminder`:** Şablona göre toplu yeniden adlandırma ve masaüstü mola hatırlatıcısı.

### 5. 🔄 Veri Formatı, Arama ve Çift Dosya Tespiti
- **`data_converter`:** JSON ⇄ YAML ⇄ CSV ⇄ Excel (`.xlsx`) çift yönlü dönüştürme.
- **`base64_tool` & `markdown_tool`:** Base64 kodlama/çözme ve CSS temalı Markdown → HTML.
- **`content_searcher` & `duplicate_finder`:** TXT/DOCX/PDF/MD derin metin araması ve hash tabanlı çift dosya tespiti.

---

## 🛠️ Kurulum ve Kullanım

```bash
python -m venv .venv
pip install -r requirements.txt
pip install -e .

# İnteraktif menü
python main.py

# Örnek CLI komutları
python main.py password -l 20
python main.py hash pyproject.toml
python main.py shorten "https://github.com/AtakanTas-io" -o github_qr.svg
python main.py duplicates ./belgeler
```

## 🧪 Test Paketi

```bash
pip install -r requirements-dev.txt
python -m pytest
```

MIT lisansı ile yayımlanır.
