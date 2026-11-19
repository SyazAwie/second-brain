---
jenis: penyelesaian
topik: Laravel, JavaScript
dicipta: 2026-11-17
up: "[[Laravel]]"
---
# Polling fetch tanpa X-Requested-With merosakkan url previous Laravel

## Masalah
Selepas validasi GET gagal (contohnya julat tarikh "Dari" lebih lewat daripada "Hingga" dalam penapis senarai), pengguna dihantar ke halaman JSON mentah endpoint polling (contohnya `{"belum_dibaca":0,"terkini":[]}`), bukan kembali ke halaman borang.

## Punca
- `redirect()->back()` (dan validasi gagal) menggunakan `url()->previous()` yang disimpan dalam sesi.
- Middleware `StartSession` menyimpan setiap permintaan GET sebagai "URL sebelumnya" **kecuali** permintaan AJAX. Laravel mengenal AJAX melalui header `X-Requested-With: XMLHttpRequest`, bukan `Accept: application/json`.
- `fetch()` tidak menghantar header itu secara lalai. Polling setiap 30 saat (contohnya loceng notifikasi) menimpa URL sebelumnya dengan URL JSON.

## Penyelesaian
1. Tambah `'X-Requested-With': 'XMLHttpRequest'` pada SEMUA `fetch()` GET yang berjalan di latar (polling loceng, status OCR, giliran).
2. Ujian: buat permintaan polling dengan header itu, kemudian pastikan validasi gagal kembali ke halaman asal.

## Arahan yang berjaya
~~~text
fetch(url, { headers: { Accept: 'application/json', 'X-Requested-With': 'XMLHttpRequest' }, credentials: 'same-origin' })
~~~

Berkait: [[DMS PKINK - Sistem Arkib Digital]]

## Berkaitan
- Hab: [[Laravel]]
- Nota harian: [[2026-11-17]]
