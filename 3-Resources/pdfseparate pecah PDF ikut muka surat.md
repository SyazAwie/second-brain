---
jenis: sumber
topik: alat baris arahan
dicipta: 2026-10-25
up: "[[OCR dan AI Tempatan]]"
---
# pdfseparate pecah PDF ikut muka surat

## Ringkasan dalam 3 ayat
`pdfseparate` ialah alat Poppler yang memecahkan satu PDF berbilang muka surat kepada satu fail bagi setiap muka surat. Ia sudah ada bersama `pdftoppm` jika Poppler dipasang untuk OCR. Ia berguna untuk menguji setiap borang dalam satu PDF himpunan secara berasingan.

## Perkara penting
- Arahan: `pdfseparate input.pdf "folder/muka-%d.pdf"`; `%d` diganti dengan nombor muka surat.
- Pilihan `-f` (muka surat pertama) dan `-l` (terakhir) untuk julat tertentu.
- `pdfinfo input.pdf` memaparkan bilangan muka surat dan saiz halaman.
- Di Windows, guna laluan penuh ke `.exe` jika ia tiada dalam PATH (cth. dalam folder `Library/bin` Poppler).

## Sumber asal
- Digunakan untuk menguji 7 borang Bahagian Digital PKINK melalui Imbas & Arkib, 2026-10-25.

## Pautan berkaitan
- Nota harian: [[2026-10-25]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Tesseract salah baca borang huruf dalam kotak - buang garisan dahulu]], [[Laluan OCR hibrid Tesseract dan model penglihatan]]
