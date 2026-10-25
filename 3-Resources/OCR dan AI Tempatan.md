---
jenis: sumber
topik: OCR dan AI
dicipta: 2026-10-25
---
# OCR dan AI Tempatan

## Ringkasan dalam 3 ayat
OCR (Tesseract, dengan Poppler untuk menukar PDF kepada imej) membaca teks daripada dokumen yang diimbas. Model AI tempatan melalui Ollama kemudian cuba mengisi medan borang daripada teks OCR, tanpa API berbayar. Hasilnya hanya cadangan; semakan manusia tetap wajib sebelum disimpan.

## Perkara penting
- **Alat**
  - [[pdfseparate pecah PDF ikut muka surat]]: pecah PDF himpunan untuk diuji satu demi satu.
- **Masalah yang pernah ditemui**
  - [[Laravel OCR AI segerak gagal Maximum execution time 30 saat]]: OCR + AI segerak boleh melebihi had masa PHP.
  - [[AI tempatan menyalin teks panduan prompt sebagai nilai medan]]: prompt mesti berbentuk arahan, dan output mesti dibersihkan.
- **Pemerhatian**
  - Borang kosong menghasilkan hingar (label borang, tarikh rekaan); ketepatan perlu diuji dengan borang yang sudah diisi.
- Digunakan dalam: [[DMS PKINK - Sistem Arkib Digital]]
- Lihat juga: [[Laravel]]

## Sumber asal
- https://github.com/tesseract-ocr/tesseract
- https://poppler.freedesktop.org
- https://ollama.com
