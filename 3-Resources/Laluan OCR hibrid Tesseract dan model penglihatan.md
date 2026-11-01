---
jenis: sumber
topik: OCR, reka bentuk sistem
dicipta: 2026-10-26
up: "[[OCR dan AI Tempatan]]"
---
# Laluan OCR hibrid Tesseract dan model penglihatan

## Ringkasan dalam 3 ayat
Tiada satu enjin OCR yang terbaik untuk semua jenis dokumen: Tesseract pantas dan tepat untuk teks bercetak, manakala model penglihatan (VLM) seperti [[GLM-OCR - model OCR penglihatan tempatan]] lebih baik untuk tulisan tangan. Laluan hibrid menjalankan Tesseract dahulu, dan hanya muka surat dengan skor keyakinan rendah dibaca semula oleh VLM. Dokumen mudah kekal pantas; hanya dokumen sukar menggunakan model yang lebih berat.

## Perkara penting
- Diagnosis dahulu: jika teks OCR sudah rosak, membaiki prompt atau menggunakan LLM teks yang lebih besar tidak membantu — masalahnya di peringkat membaca imej.
- Ambang awal ditentukan daripada data: tulisan tangan ~77% keyakinan, dokumen bertaip 81–92% → ambang 80% (boleh dikonfigurasi, perlu lebih sampel).
- Sediakan butang manual "Baca semula" supaya manusia boleh memaksa VLM bila ambang terlepas.
- Jika VLM gagal, kekalkan teks Tesseract (jangan gagalkan seluruh proses).
- Dua model dalam satu GPU kecil tidak muat serentak; Ollama menukar model (+~10 s).
- Ukur sebelum/selepas dengan set dokumen yang sama (berlabel) untuk setiap perubahan.
- Langkah seterusnya yang dirancang: templat zon (baca setiap medan daripada petaknya sendiri) dan pengesan kotak ✓ melalui kiraan piksel.

## Sumber asal
- Eksperimen sendiri dalam projek DMS PKINK (7 dokumen ujian, 2026-10-26)

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[AI pengekstrakan borang salah tahun 2 digit dan tidak konsisten]], [[Tesseract salah baca borang huruf dalam kotak - buang garisan dahulu]], [[pdfseparate pecah PDF ikut muka surat]]
