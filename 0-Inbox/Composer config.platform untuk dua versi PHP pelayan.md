---
jenis: sumber
topik: Composer, PHP, keserasian pelayan
dicipta: 2026-12-06
up: "[[Laravel]]"
---
# Composer config.platform untuk dua versi PHP pelayan

## Ringkasan dalam 3 ayat
Bila satu pakej mesti berjalan pada dua pelayan dengan versi PHP berbeza (contohnya Linux 8.3 dan Windows 8.4), lock Composer yang dibina pada PHP lebih tinggi boleh menarik pakej yang hanya menyokong versi itu, dan `vendor/composer/platform_check.php` akan menghentikan aplikasi pada pelayan lebih rendah. `config.platform.php` memaksa Composer menyelesaikan lock seolah-olah PHP versi tersebut, walaupun Composer berjalan pada versi lain. Pilih patch paling rendah (`8.3.0`) supaya lock sah untuk mana-mana 8.3.x.

## Perkara penting
- Tetapkan dalam `composer.json`: `"config": { "platform": { "php": "8.3.0" } }`, kemudian `composer update --lock` (hanya hash dan `platform-overrides` berubah jika versi pakej sudah sah).
- Pakej yang versi terbarunya perlukan PHP lebih tinggi akan tersekat pada versi lama (contoh: OpenSpout v5.3.0 kerana v5.15 perlukan PHP 8.4). Semak dengan `composer require pakej --dry-run` sebelum memilih pustaka.
- Pengadang binaan: semak `config.platform.php`, `platform-overrides` dalam lock, `composer validate`, kemudian baca `PHP_VERSION_ID >= N` dalam `platform_check.php` selepas `composer install`; gagal jika N melebihi sasaran.
- `composer check-platform-reqs --lock --no-dev` menyemak extension pada mesin sasaran.
- Kemas kini keselamatan bersasar: `composer update pakej --with-dependencies`; jalankan suite penuh pada kedua-dua versi PHP selepas itu (Laravel 13.45 mengubah jenis objek emel teks).

## Sumber asal
- Kerja v1.2.0 Phase 1 [[DMS PKINK - Sistem Arkib Digital]], 2026-12-06.
- Berkait: [[Laravel abaikan deprecation semasa ujian]], [[Ujian Laravel gagal dengan .env produksi]], [[Penomboran versi semantik MAJOR.MINOR.PATCH]]
- Nota harian: [[2026-12-06]]
