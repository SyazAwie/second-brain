---
jenis: penyelesaian
topik: UI responsif, ujian paparan
dicipta: 2026-10-26
up: "[[CSS dan UI Web]]"
---
# Uji paparan responsif guna iframe bila tetingkap tidak boleh diubah saiz

## Masalah
Semasa menguji paparan telefon/tablet dengan automasi pelayar, arahan mengubah saiz tetingkap berjaya tetapi `window.innerWidth` kekal ~1500px (tetingkap dimaksimumkan/dilekat), jadi media query telefon tidak pernah aktif. Tangkapan skrin juga kadang-kadang tamat masa.

## Punca
Tetingkap Chrome yang dimaksimumkan atau dilekatkan oleh Windows tidak diubah saiz oleh API tetingkap; media query mengikut lebar viewport sebenar.

## Penyelesaian
1. Buka mana-mana halaman dalam domain yang sama (supaya kuki sesi log masuk dikongsi).
2. Gantikan `document.body` dengan satu atau beberapa `<iframe>` berlebar tetap (cth. 390px telefon, 600/768px tablet, 1280px desktop) yang memuatkan halaman sasaran.
3. Media query di dalam iframe mengikut lebar iframe, jadi susun atur telefon dipaparkan dengan tepat.
4. Semak limpahan mendatar: `iframe.contentDocument.documentElement.scrollWidth` mesti <= lebar iframe.
5. Untuk desktop lebar pada skrin kecil, guna `transform: scale(.78)` pada iframe 1280px.

## Arahan yang berjaya
~~~text
document.body.innerHTML = '<iframe id=f1 src="/dashboard" style="width:390px;height:780px;border:0"></iframe>';
await new Promise(r => setTimeout(r, 2500));
const d = document.getElementById('f1').contentDocument;
[d.documentElement.scrollWidth, d.querySelector('.content-panel').scrollHeight]
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Paginasi Laravel Rosak dalam Projek Bootstrap]], [[CSS position sticky tidak melekat kerana lebih tinggi daripada skrin]], [[Semakan Sistem Wedding Amir & Suhailah]]
