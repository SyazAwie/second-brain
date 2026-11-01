---
jenis: sumber
topik: CSS
dicipta: 2026-10-25
up: "[[CSS dan UI Web]]"
---
# CSS has untuk paparan bersyarat tanpa JavaScript

## Ringkasan dalam 3 ayat
Pemilih CSS `:has()` membolehkan elemen induk digayakan berdasarkan keadaan elemen anak, contohnya pilihan yang sedang dipilih. Ini membolehkan kotak teks "Lain-lain (nyatakan)" muncul hanya bila pilihan Lain-lain ditanda, tanpa sebarang JavaScript. Ia berguna untuk HTML yang dimuatkan melalui `fetch()`, kerana `<script>` dalam `innerHTML` tidak dijalankan.

## Perkara penting
- Contoh: `.medan:has(option[value="__lain__"]:checked) .lain-wrap { display: block; }`
- Berfungsi untuk `<select>` (`option:checked`), radio dan checkbox (`input:checked`).
- Boleh juga untuk menyerlahkan pilihan: `.label-radio:has(input:checked) { ... }`.
- Disokong pelayar moden (Chrome 105+, Firefox 121+, Safari 15.4+).
- Bagi logik yang bergantung pada medan lain (syarat "tunjuk jika X = Y") atau menyahaktifkan input, JavaScript dengan delegasi acara masih diperlukan.

## Sumber asal
- Digunakan dalam borang medan EAV projek DMS PKINK, 2026-10-25.

## Pautan berkaitan
- Nota harian: [[2026-10-25]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Jadual responsif jadi senarai kad dengan data-label]]
