---
jenis: sumber
topik: Laravel, pemasangan, penghantaran projek
dicipta: 2026-11-02
up: "[[Laravel]]"
---
# Pakej pemasangan Laravel yang bersih untuk pelanggan

## Ringkasan dalam 3 ayat
Projek Laravel boleh dihantar kepada pelanggan sebagai satu zip yang terus boleh dipasang, tanpa fail pembangunan, rahsia atau fail alat AI. Pakej dibina oleh skrip yang boleh diulang daripada commit git, kemudian disemak secara automatik dan diuji dengan pemasangan baharu sebelum diserahkan. Dokumentasi (manual pengguna, panduan pemasangan, ERD) dijana ke PDF daripada sumber dalam repositori.

## Perkara penting
- Sumber: `git archive HEAD` (hanya fail yang dijejak git), kemudian buang senarai fail pembangun (`tests/`, `phpunit.xml`, skrip dev, migration stok, fail alat AI).
- `composer install --no-dev --optimize-autoloader` dalam folder pakej; buang juga `CLAUDE.md`, `AGENTS.md` dan `.github` yang dibawa oleh sesetengah pustaka dalam `vendor/`.
- Tiada `.env` dalam zip; sediakan `.env.example` sebagai templat pelayan dengan setiap tetapan diterangkan.
- Semakan automatik selepas bina: corak terlarang (nama alat, nama pembangun, data ujian), tiada log/kunci/imbasan dalam `storage/`, PDF wajib wujud. Gagal = zip tidak dibina.
- Zip + `SHA256SUMS.txt` (hujung baris LF). Kata laluan akaun UAT diserahkan berasingan, bukan dalam zip.
- Fail yang dibaca oleh aplikasi semasa berjalan (contohnya dokumen Markdown yang dipaparkan dalam halaman) mesti dikekalkan; uji setiap halaman selepas pemasangan baharu.
- Uji ikut panduan secara literal: ekstrak ke folder baharu, DB baharu, `.env` daripada templat, log masuk setiap peranan, satu aliran utama hujung ke hujung, sandaran dan pemulihan.
- Tag versi git (`v1.0.0`, `v1.0.1`) supaya zip boleh dikesan kepada commit tertentu.

## Sumber asal
- https://git-scm.com/docs/git-archive
- https://laravel.com/docs/deployment

Berkaitan: [[Laravel]], [[SHA256SUMS dengan CRLF gagal disemak sha256sum di Linux]], [[Chrome headless print-to-pdf untuk dokumen bercetak]]
