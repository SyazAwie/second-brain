---
jenis: sumber
topik: OCR, AI tempatan, Ollama
dicipta: 2026-10-26
up: "[[OCR dan AI Tempatan]]"
---
# GLM-OCR - model OCR penglihatan tempatan

## Ringkasan dalam 3 ayat
GLM-OCR ialah model penglihatan-bahasa kecil (0.9B parameter, lesen MIT) yang membaca teks terus daripada imej, termasuk tulisan tangan huruf blok. Ia boleh dijalankan secara tempatan melalui Ollama (`glm-ocr:q8_0`, ~1.8GB) tanpa kos API. Dalam ujian, ia membaca borang tulisan tangan yang Tesseract baca sebagai sampah, dalam ~2 saat setiap muka surat pada GPU 6GB.

## Perkara penting
- Panggil melalui `/api/generate` Ollama dengan `prompt: "Text Recognition:"` dan imej dalam `images` (base64).
- Kecilkan imej ke ~1240px lebar (A4 150dpi) supaya token & masa tidak membazir.
- Tiada skor keyakinan; perlu enjin lain (cth. Tesseract) sebagai penunjuk.
- Lebih lemah daripada Tesseract bagi huruf dalam kotak (huruf dijarakkan, kadang-kadang direka), kepala surat berwarna (dilangkau) dan medan kosong — sebab itu digunakan dalam [[Laluan OCR hibrid Tesseract dan model penglihatan]], bukan sebagai pengganti.
- Pada CPU terlalu perlahan (~100 s/dokumen).
- Qwen3-VL 4B (varian "thinking") gagal dalam ujian yang sama: jawapan kosong selepas ~50 s.

## Sumber asal
- https://ollama.com/library/glm-ocr
- https://vdf.ai/blog/best-local-ocr-models/

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Ollama lambat kerana model separuh di CPU - num_gpu 99]], [[Tesseract salah baca borang huruf dalam kotak - buang garisan dahulu]], [[PHP arrow function tangkap pembolehubah ikut nilai - hasil tidak tersimpan]]
