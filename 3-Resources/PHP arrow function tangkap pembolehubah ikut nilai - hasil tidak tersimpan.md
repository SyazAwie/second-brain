---
jenis: penyelesaian
topik: PHP
dicipta: 2026-10-26
up: "[[Laravel]]"
---
# PHP arrow function tangkap pembolehubah ikut nilai - hasil tidak tersimpan

## Masalah
Skrip PHP yang panjang (eksperimen model AI) menyimpan hasil ke fail JSON selepas setiap langkah menggunakan:

`$simpan = fn () => file_put_contents($keluar, json_encode($hasil));`

Skrip selesai tanpa ralat, tetapi fail JSON hanya mengandungi senarai awal. Semua hasil yang ditambah ke `$hasil` selepas itu hilang, dan sejam kerja perlu diulang.

## Punca
Arrow function PHP (`fn () =>`) menangkap pembolehubah luar MENGIKUT NILAI pada saat ia ditakrifkan. Perubahan pada `$hasil` selepas itu tidak kelihatan dalam closure.

## Penyelesaian
1. Guna closure biasa dengan rujukan: `function () use (&$hasil, $keluar) { ... }`.
2. Atau hantar data sebagai argumen: `$simpan($hasil)`.
3. Untuk skrip yang lama berjalan, uji simpanan pada langkah pertama dahulu (buka fail output) sebelum menunggu semua langkah selesai.

## Arahan yang berjaya
~~~text
$simpan = function () use (&$hasil, $keluar) {
    file_put_contents($keluar, json_encode($hasil, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE));
};
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[GLM-OCR - model OCR penglihatan tempatan]]
