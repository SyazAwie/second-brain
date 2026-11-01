---
jenis: penyelesaian
topik: CSS, Bootstrap
dicipta: 2026-10-26
up: "[[CSS dan UI Web]]"
---
# CSS position sticky tidak melekat kerana lebih tinggi daripada skrin

## Masalah
Panel pratonton PDF di sebelah borang (Bootstrap `row` dengan dua lajur, Laravel Blade) diberi `position: sticky; top: 16px`, tetapi ia tetap terskrol bersama borang. Bahagian atas iframe hilang semasa skrol.

Percubaan pertama: lajur hanya bersebelahan pada skrin `xl` (≥1200px), jadi pada skrin 1124px pratonton tersusun di bawah borang.

## Punca
- Elemen sticky (pratonton + panel status + panel teks OCR) setinggi ~846px, lebih tinggi daripada tetingkap (763px). Elemen sticky yang lebih tinggi daripada viewport tidak boleh "melekat"; ia terskrol seperti biasa.
- Nilai `top` juga terlalu kecil: topbar sticky 80px menutup bahagian atas panel.

## Penyelesaian
1. Lajur bersebelahan bermula `lg` (`col-lg-6 col-xxl-7` / `col-lg-6 col-xxl-5`).
2. Lajur kanan hanya mengandungi panel pratonton; panel lain (status, teks OCR) dipindah ke lajur kiri.
3. Tinggi iframe diikat pada viewport: `calc(100vh - 190px)`.
4. `top: 96px` (tinggi topbar 80px + 16px ruang).
5. Semak dengan JS: tinggi elemen sticky mesti < `innerHeight`.

## Arahan yang berjaya
~~~text
@media (min-width: 992px) {
    .pratonton-lekat { position: sticky; top: 96px; }
    iframe.pratonton-fail { height: calc(100vh - 190px); }
}

// Semakan dalam konsol pelayar
const p = document.querySelector('.pratonton-lekat');
[getComputedStyle(p).position, p.getBoundingClientRect().height, innerHeight]
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Uji paparan responsif guna iframe bila tetingkap tidak boleh diubah saiz]], [[Paginasi Laravel Rosak dalam Projek Bootstrap]]
