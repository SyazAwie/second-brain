---
jenis: penyelesaian
topik: CSS, UI web, Tom Select
dicipta: 2026-12-06
up: "[[CSS dan UI Web]]"
---
# Dropdown Tom Select terlindung di belakang panel backdrop-filter

## Masalah
Senarai pilihan Tom Select (dropdown boleh-taip) terlindung di belakang panel di bawahnya. Selepas itu, warna serlahan padanan Tom Select dalam mod gelap gagal kontras (3.79:1) walaupun CSS baharu sudah ditulis.

## Punca
1. Panel "kaca" menggunakan `backdrop-filter`, yang mencipta stacking context baharu. `z-index` dalam satu panel tidak boleh mengatasi panel lain.
2. CSS Tom Select menggunakan pemilih `.ts-dropdown [data-selectable] .highlight`, yang lebih spesifik daripada `.ts-dropdown .highlight`.

## Penyelesaian
1. Lampirkan senarai pada `<body>` dengan `dropdownParent: 'body'` dan beri `z-index` tinggi.
2. Guna plugin `dropdown_input` supaya kotak carian berada dalam senarai; kawalan utama kekal menunjukkan pilihan semasa.
3. Tindih gaya dengan pemilih yang sama spesifik. Semak nilai sebenar dengan `getComputedStyle()` bila CSS seolah-olah tidak berkesan.

## Arahan yang berjaya
~~~text
new TomSelect(pilih, { allowEmptyOption: true, maxOptions: null,
  dropdownParent: 'body', plugins: ['dropdown_input'], placeholder: 'Taip untuk cari...' });
.ts-dropdown { z-index: 1065; }
.ts-dropdown [data-selectable] .highlight { background: rgba(245, 158, 11, .3); color: inherit; }
~~~

## Pautan berkaitan
- Berkait: [[Subresource Integrity (SRI) untuk fail CDN]], [[Mod gelap Bootstrap 5.3 tanpa kelipan dan semakan kontras WCAG]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-06]]
