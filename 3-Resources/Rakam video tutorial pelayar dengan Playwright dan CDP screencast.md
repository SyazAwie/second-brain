---
jenis: sumber
topik: Playwright, Chrome DevTools Protocol, ffmpeg, video tutorial
dicipta: 2026-11-24
up: "[[Video Tutorial dan Rakaman Pelayar]]"
---
# Rakam video tutorial pelayar dengan Playwright dan CDP screencast

## Ringkasan dalam 3 ayat
Playwright (`playwright-core`, memandu Chrome yang sudah dipasang) menjalankan langkah tutorial secara automatik, manakala `Page.startScreencast` daripada Chrome DevTools Protocol merakam bingkai JPEG berkualiti tinggi tanpa bar alamat. Setiap babak dipegang sehingga narasi TTS babak itu tamat, dan tindakan menunggu ayat yang menyebutnya, jadi suara dan paparan sentiasa selari. ffmpeg kemudian membina video, zum, kad tajuk, sari kata dan audio, dan keseluruhan aliran boleh dijalankan semula jika UI berubah.

## Perkara penting
- `recordVideo` Playwright menghasilkan teks kabur (kadar bit rendah). Bingkai CDP pada viewport 1600x900 dengan `deviceScaleFactor` 1.2 menghasilkan 1920x1080 yang tajam.
- Mod tanpa kepala tiada kursor: suntik penunjuk SVG melalui `addInitScript`, yang mengikut `mousemove` dan memaparkan riak semasa klik. Simpan kedudukan dalam `sessionStorage` supaya kursor kekal selepas pertukaran halaman. Gerakkan tetikus berperingkat (ease in-out), bukan terus melompat.
- Chrome `--lang=ms` menjadikan butang fail "Pilih Fail". Dialog fail dikendalikan dengan `page.waitForEvent('filechooser')`.
- Raptai tanpa menyimpan bingkai, dengan tangkapan skrin halaman penting, sebelum rakaman sebenar. Raptai menemui akaun rekaan yang memegang delegasi, dan tulisan tangan rekaan yang dibaca salah oleh OCR.
- Pangkalan data: pelayan PHP berasingan (`php -S` dengan pemboleh ubah persekitaran `DB_DATABASE`) pada DB rekaan sahaja. `.env` tidak diubah (bandingkan SHA-256), dan DB rekaan dipulihkan daripada sandaran asas selepas rakaman.
- Zum lancar: `zoompan` dengan ungkapan bergantung pada masa (`it`), selepas input dinaikkan 2x supaya tidak bergegar.
- Sari kata dibakar dengan fail ASS (`ass=`); fail `.srt` disediakan berasingan. Semak penyelarasan dengan mengambil bingkai pada masa mula setiap sari kata penting.

## Sumber asal
- Video tutorial DMS PKINK, perintis 04, [[2026-11-24]]
- Berkaitan: [[Narasi TTS Bahasa Melayu dengan Azure AI Speech]], [[ffmpeg concat demuxer memanjangkan video daripada bingkai berkadar berubah]], [[Uji import SQL pada versi MariaDB tepat dengan Docker]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]

## Berkaitan
- Hab: [[Video Tutorial dan Rakaman Pelayar]]; lihat juga [[Ujian Perisian]]
