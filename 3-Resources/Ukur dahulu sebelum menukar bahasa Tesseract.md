---
jenis: sumber
topik: OCR, Tesseract
dicipta: 2026-11-02
up: "[[OCR dan AI Tempatan]]"
---
# Ukur dahulu sebelum menukar bahasa Tesseract

## Ringkasan dalam 3 ayat
Menambah pek bahasa Melayu (`msa`) kepada Tesseract tidak semestinya meningkatkan ketepatan sistem OCR + AI. Dalam projek DMS PKINK, `msa+eng` memberi 38/52 medan betul berbanding 45/52 dengan `eng` sahaja, dan OCR menjadi dua kali lebih perlahan. Penapis, templat dan ambang keyakinan yang ditala atas output satu bahasa boleh terjejas apabila bahasa ditukar.

## Perkara penting
- Semak pek yang benar-benar dipasang: `tesseract --list-langs`. Jika pek dalam `-l msa+eng` tiada, Tesseract tetap berjalan dengan pek yang ada, jadi ukuran lama mungkin dibuat dengan konfigurasi berbeza daripada yang disangka.
- Uji pek baharu tanpa mengubah pemasangan sistem: salin `*.traineddata` ke folder lain dan tetapkan `TESSDATA_PREFIX` untuk sesi itu sahaja.
- Pilih varian yang sama dengan pek sedia ada (saiz `eng.traineddata` ~4 MB = tessdata_fast).
- Ukur dengan dokumen berlabel, sekurang-kurangnya dua larian setiap konfigurasi (AI tidak sepenuhnya deterministik), kemudian pilih yang terbaik dan dokumenkan sebabnya.
- Keyakinan OCR yang berubah boleh mencetuskan laluan lain (contohnya model penglihatan bagi keyakinan bawah 80%), jadi masa pemprosesan juga perlu dibandingkan.

## Sumber asal
- https://github.com/tesseract-ocr/tessdata_fast

Berkaitan: [[OCR dan AI Tempatan]], [[Laluan OCR hibrid Tesseract dan model penglihatan]]
