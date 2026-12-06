---
jenis: penyelesaian
topik: SQL, Laravel, ujian perisian
dicipta: 2026-12-06
up: "[[Pangkalan Data MySQL dan MariaDB]]"
---
# LIKE escape garis bawah berbeza antara SQLite dan MySQL

## Masalah
Carian nama fail `invois_hotel` lulus pada MariaDB tetapi memberi 0 hasil dalam ujian SQLite.

## Punca
Kata kunci di-escape dengan `addcslashes($kata, '%_\\')` supaya `_` dan `%` dicari sebagai aksara biasa. MySQL dan MariaDB menggunakan `\` sebagai aksara escape lalai untuk LIKE. SQLite tiada aksara escape lalai (perlu klausa `ESCAPE '\'`), jadi `\_` dibaca sebagai dua aksara.

## Penyelesaian
1. Kod produksi kekal (betul untuk MySQL/MariaDB). Disahkan pada MariaDB: `Pohon_Peralatan` = 3 hasil, `PohonXPeralatan` = 0 (garis bawah bukan wildcard).
2. Ujian SQLite guna kata tanpa `_`; kes garis bawah diuji dalam ujian asap MariaDB.
3. Alternatif mudah alih: tambah `ESCAPE '\\'` melalui `whereRaw`, jika ujian SQLite mesti meliputi kes ini.

## Arahan yang berjaya
~~~text
$like = '%'.addcslashes($kata, '%_\\').'%';
$q->where('nama_fail', 'like', $like);   // MySQL/MariaDB: \_ = garis bawah literal
~~~

## Pautan berkaitan
- Berkait: [[Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-06]]
