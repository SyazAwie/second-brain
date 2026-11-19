---
jenis: sumber
topik: PDF dokumentasi, Chrome headless
dicipta: 2026-11-19
up: "[[Laravel]]"
---
# Semakan lebar blok kod PDF dengan Chrome dump-dom

## Ringkasan dalam 3 ayat
Arahan dalam PDF panduan disalin-tampal oleh pentadbir, jadi kotak kod tidak boleh memutuskan baris di tengah perkataan (`word-break: break-all` merosakkan arahan). Penyelesaiannya: kotak kod tidak dibalut (`white-space: pre`), arahan panjang dipecah secara manual, dan penjana PDF gagal jika mana-mana baris melebihi lebar kotak. Lebar diukur oleh Chrome sendiri dengan fon dan CSS yang sama, menggunakan `--dump-dom` dan skrip yang disuntik.

## Perkara penting
- Suntik `<style>` (lebar `body` = lebar kandungan halaman A4, contohnya 174 mm) dan `<script>` yang mengukur setiap baris `<pre>` dengan `<span>` tersembunyi berfon sama.
- Jalankan `chrome --headless=new --virtual-time-budget=10000 --dump-dom fail.html`, kemudian baca hasil daripada DOM.
- Tulis hasil ke `textarea.textContent`, bukan `.value`: `value` tidak disirikan oleh `--dump-dom`.
- Kod sebaris: `white-space: nowrap` supaya ia berpindah baris sebagai satu unit, dan semak ia tidak melimpah lebar halaman.
- Kod dalam jadual: putuskan hanya selepas `_` (setiap segmen dalam `<span>` nowrap, disambung `<wbr>`). Kod yang mengandungi ruang atau sempang tidak diputuskan langsung, kerana pelayar memutuskan selepas sempang.
- Pengesahan bebas: `pdftotext -layout`, dan setiap baris kod dalam sumber Markdown mesti muncul utuh pada satu baris teks PDF.

## Sumber asal
- Skrip `skrip/dev/jana_pdf_dokumen.php` projek DMS PKINK, [[2026-11-19]]

## Berkaitan
- Hab: [[Laravel]]
- Lihat juga: [[Chrome headless print-to-pdf untuk dokumen bercetak]], [[Pakej pemasangan Laravel yang bersih untuk pelanggan]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
