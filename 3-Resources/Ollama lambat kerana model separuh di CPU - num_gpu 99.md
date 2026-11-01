---
jenis: penyelesaian
topik: Ollama, GPU, AI tempatan
dicipta: 2026-10-26
up: "[[OCR dan AI Tempatan]]"
---
# Ollama lambat kerana model separuh di CPU - num_gpu 99

## Masalah
Pengekstrakan AI (model 8B melalui Ollama) mengambil 8–55 saat setiap dokumen, dan sekali melebihi had masa HTTP 120 saat (`cURL error 28`). GPU laptop hanya 6GB VRAM.

## Punca
- `ollama ps` menunjukkan `25%/75% CPU/GPU`: model 5.6GB (dengan konteks 4096) tidak dimuat sepenuhnya ke GPU, jadi sebahagian lapisan berjalan pada CPU yang jauh lebih perlahan.
- Ollama membuang model daripada memori selepas 5 minit tanpa digunakan, jadi permintaan pertama perlu memuat semula model (~7 s).
- Tiada had panjang jawapan, jadi jawapan sekali-sekala meleret sehingga tamat masa.

## Penyelesaian
1. Hantar `options.num_gpu: 99` dalam setiap permintaan supaya semua lapisan dimuat ke GPU (100% VRAM).
2. Kekalkan `num_ctx` 4096. Nilai 2048 terlalu kecil: prompt panjang terpotong dan jawapan meleret.
3. Tetapkan `num_predict` (cth. 2048) dan `keep_alive` (cth. 30m).
4. Jika permintaan gagal kerana model tidak muat, ulang sekali tanpa `num_gpu`.
5. Minta JSON padat satu baris dalam prompt supaya bilangan token jawapan berkurang.

Hasil: ~1.7× lebih laju (contoh 55.7 s → 32.5 s), tiada lagi tamat masa.

## Arahan yang berjaya
~~~text
ollama ps
POST /api/generate {"model":"...","prompt":"...","format":"json","stream":false,
  "keep_alive":"30m","options":{"num_gpu":99,"num_ctx":4096,"num_predict":2048,"temperature":0.1}}
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[AI pengekstrakan borang salah tahun 2 digit dan tidak konsisten]], [[Laravel OCR AI segerak gagal Maximum execution time 30 saat]], [[GLM-OCR - model OCR penglihatan tempatan]]
