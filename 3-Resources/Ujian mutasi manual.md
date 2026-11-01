---
jenis: sumber
topik: ujian perisian
dicipta: 2026-10-25
up: "[[Ujian Perisian]]"
---
# Ujian mutasi manual

## Ringkasan dalam 3 ayat
Ujian mutasi menyemak sama ada ujian automatik benar-benar mengesan pepijat, dengan sengaja merosakkan kod dan melihat sama ada ada ujian yang gagal. Jika kod dirosakkan tetapi semua ujian masih lulus, ujian itu tidak melindungi bahagian tersebut. Versi manual cukup dengan skrip kecil yang membuang satu baris perlindungan pada satu masa, menjalankan ujian, kemudian memulihkan fail.

## Perkara penting
- Pilih baris "perlindungan" yang penting, contohnya semakan pemilik, pemadaman fail bila transaksi gagal, atau semakan tamat tempoh.
- Untuk setiap mutasi: ganti baris itu (hapus atau tukar syarat kepada `false`), jalankan ujian berkaitan, dan catat **DIKESAN** atau **TIDAK DIKESAN**.
- Sentiasa pulihkan fail asal dalam blok `finally`, walaupun skrip gagal.
- Mutasi yang tidak dikesan bermakna ujian perlu diperbaiki. Contoh: ujian "dua klik" berjalan secara berurutan, jadi ia tidak menguji tuntutan atomik. Penyelesaiannya ujian yang memeriksa keadaan semasa transaksi berjalan.
- Ia juga membuktikan ujian baharu "gagal tanpa pembaikan", bukan sekadar lulus.

## Sumber asal
- Digunakan dalam projek DMS PKINK (Peringkat 3 Imbas & Arkib dan K-12), 2026-10-25.

## Pautan berkaitan
- Nota harian: [[2026-10-25]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Ujian cuba semula Laravel tidak kesan fail yatim kerana hashName dicache]]
