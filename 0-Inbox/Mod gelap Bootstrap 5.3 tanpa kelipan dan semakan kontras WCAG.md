---
jenis: sumber
topik: CSS, aksesibiliti, Bootstrap, mod gelap
dicipta: 2026-12-06
up: "[[CSS dan UI Web]]"
---
# Mod gelap Bootstrap 5.3 tanpa kelipan dan semakan kontras WCAG

## Ringkasan dalam 3 ayat
Mod gelap dibina dengan `data-bs-theme` pada `<html>`, ditetapkan oleh skrip sebaris kecil dalam `<head>` sebelum mana-mana CSS supaya halaman tidak berkelip putih. Pilihan disimpan dalam `localStorage` (dalam `try/catch`, ralat = cerah), dan cetakan sentiasa cerah. Kontras mesti diukur, bukan dianggarkan: axe-core melaporkan banyak nod "tidak pasti" pada latar kecerunan dan lut sinar, jadi penyemak sendiri yang menggabungkan lapisan latar diperlukan.

## Perkara penting
- Warna yang digunakan sebagai latar butang bertulisan putih dan juga sebagai teks perlu dipisahkan: latar kekal gelap (`--brand`), teks guna token sendiri (`--heading`, `--link`) yang lebih cerah dalam mod gelap.
- Warna status yang ditulis terus: `color: #a14a08; color: light-dark(#a14a08, #f6c453);` (pengisytiharan pertama sebagai sandaran pelayar lama). Perlukan `color-scheme` ditetapkan.
- Permukaan putih lut sinar: `rgb(var(--surface-rgb) / .72)` dengan `--surface-rgb: 255 255 255` (cerah) dan nilai gelap.
- Pemilih `:root[data-bs-theme="dark"]` (spesifisiti 0,2,0) mengatasi `:root` halaman dan pemboleh ubah Bootstrap sendiri tanpa bergantung pada susunan fail.
- Cetakan: `beforeprint`/`afterprint` menukar atribut kepada `light`, supaya komponen Bootstrap juga dicetak cerah.
- Penyemak kontras: untuk setiap elemen teks yang kelihatan, gabungkan `background-color` rgba dari akar ke elemen; hentian kecerunan yang legap menggantikan latar di bawahnya; ambil nisbah terburuk; had 4.5 (teks besar 3). Tunggu tamat `transition` warna sebelum mengukur.
- Mod cerah sedia ada juga boleh gagal AA (kelabu `#68798d` 4.3:1, teks mint 2.6:1). Penyelesaian: gelapkan sedikit warna teks, bukan warna butang.
- Logo PNG bertulisan gelap: beri latar putih dalam mod gelap melalui pemilih `img[src*="nama_logo"]`.

## Sumber asal
- Kerja v1.2.0 Phase 3 [[DMS PKINK - Sistem Arkib Digital]], 2026-12-06 (26 halaman, 0 kegagalan dalam kedua-dua mod; Lighthouse aksesibiliti 100).
- Berkait: [[Dropdown Tom Select terlindung di belakang panel backdrop-filter]]
- Nota harian: [[2026-12-06]]
