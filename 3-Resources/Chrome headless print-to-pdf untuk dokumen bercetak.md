---
jenis: sumber
topik: PDF, HTML, CSS cetakan
dicipta: 2026-11-02
up: "[[CSS dan UI Web]]"
---
# Chrome headless print-to-pdf untuk dokumen bercetak

## Ringkasan dalam 3 ayat
Google Chrome boleh menukar HTML + CSS kepada PDF tanpa membuka tetingkap, jadi manual dan dokumen rasmi boleh ditulis sebagai HTML dan dijana semula bila-bila masa. Chrome versi baharu menyokong kotak margin `@page` (nombor halaman, pengepala) dan halaman bernama (campuran A4 menegak, A4 melintang dan A3). Kandungan yang dilukis oleh JavaScript (Mermaid, viz.js) boleh dicetak dengan memberi masa maya untuk skrip selesai.

## Perkara penting
- Arahan: `chrome --headless=new --no-pdf-header-footer --allow-file-access-from-files --virtual-time-budget=30000 --print-to-pdf=hasil.pdf file:///.../dokumen.html`
- Nombor halaman: `@page { @bottom-center { content: "Halaman " counter(page) " daripada " counter(pages); } }`; `@page :first` untuk kulit tanpa nombor.
- Halaman campuran: `@page landskap { size: A4 landscape; }` kemudian `.bab { page: landskap; }`. Kotak margin perlu ditakrif semula dalam setiap halaman bernama.
- `target-counter()` untuk nombor halaman senarai kandungan **tidak** disokong. Penyelesaian dua laluan: jana PDF, cari halaman setiap tajuk dengan `pdftotext -f N -l N`, masukkan nombor ke HTML, jana semula.
- Markdown boleh ditukar dahulu dengan League CommonMark (sudah ada dalam projek Laravel), kemudian dibalut dengan templat HTML berkulit.
- Semak hasil secara visual: `pdftoppm -r 40 -png` kemudian cantum menjadi lembaran kontak dengan PHP GD.
- Elemen sementara yang ditambah ke `body` oleh pustaka JS boleh menghasilkan halaman kosong; sembunyikan dengan `@media print { body > :not(section):not(script) { display: none } }`.

## Sumber asal
- https://developer.chrome.com/docs/chromium/headless
- https://developer.mozilla.org/en-US/docs/Web/CSS/@page

Berkaitan: [[Mermaid dalam tag pre kehilangan baris baharu br]], [[Graphviz dalam pelayar dengan viz.js untuk ERD]]
