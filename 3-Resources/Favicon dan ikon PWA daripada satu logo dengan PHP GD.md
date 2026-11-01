---
jenis: sumber
topik: web, ikon, PWA, PHP GD
dicipta: 2026-10-28
up: "[[CSS dan UI Web]]"
---
# Favicon dan ikon PWA daripada satu logo dengan PHP GD

## Ringkasan dalam 3 ayat
Projek Laravel baharu datang dengan `public/favicon.ico` yang **kosong (0 bait)**, jadi pelayar tidak memaparkan ikon sistem pada tab. Semua ikon (favicon 16/32/48, PNG 32, ikon PWA 192/512) boleh dijana daripada satu logo PNG berlatar lutsinar dengan PHP GD, tanpa alat luar. Fail `.ico` moden boleh terus mengandungi entri PNG, jadi ia hanya perlu pengepala ICO ringkas (`pack()`) diikuti data PNG.

## Perkara penting
- Pelayar sentiasa meminta `/favicon.ico` secara automatik, termasuk halaman yang tidak guna layout utama (log masuk, ralat). Tambah juga `<link rel="icon" href="favicon.ico?v=2" sizes="any">` + PNG 32. `?v=` memaksa pelayar meninggalkan ikon lama dalam cache (Ctrl+F5 jika masih lama).
- Favicon: guna simbol logo sahaja (tanpa tulisan), isi ~96% kanvas, latar lutsinar. Tulisan tidak terbaca pada 16–32 px.
- Ikon PWA `purpose: "any maskable"`: latar legap (contoh putih) dan logo dalam **zon selamat** (bulatan 80% di tengah), saya guna ~72% kanvas, kerana Android memotong ikon kepada bulatan/bucu bulat.
- Kekalkan nama fail ikon PWA bila menukar kandungan, jadi manifest, `apple-touch-icon` dan ikon notifikasi Web Push tidak perlu diubah.
- GD: `imagesavealpha(true)` + `imagealphablending(false)` semasa mengisi latar lutsinar, kemudian `true` sebelum `imagecopyresampled` logo.
- Pengepala ICO: `pack('vvv', 0, 1, N)`, kemudian satu entri 16 bait bagi setiap saiz: `pack('CCCCvvVV', w, h, 0, 0, 1, 32, saiz_data, offset)`.

## Sumber asal
- Kerja projek [[DMS PKINK - Sistem Arkib Digital]] (PR #26), 2026-10-28.
- web.dev: "Adaptive icon support in PWAs with maskable icons" (zon selamat 80%).

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Berkait: [[Web Push Laravel di Windows (OPENSSL_CONF)]], [[Tera Air PDF Laravel dengan GD dan FPDF (Windows)]], [[Emel Laravel berjenama dengan logo dibenam (CID)]], [[php -r gagal dalam PowerShell 5.1 kerana petikan berganda dibuang]]
