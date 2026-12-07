---
jenis: sumber
topik: ujian, docker, dokumentasi
dicipta: 2026-12-07
---
# Uji arahan panduan naik taraf daripada teks PDF dalam Docker

## Ringkasan dalam 3 ayat
Arahan dalam panduan naik taraf diuji dengan menjalankannya tepat seperti yang tertulis dalam PDF, dalam bekas Docker PHP + MariaDB. Setiap baris arahan dalam skrip ujian disemak wujud dalam output `pdftotext` (ruang putih dinormalkan), jadi panduan dan ujian tidak boleh berbeza. Arahan yang tidak boleh berjalan dalam bekas (sudo, systemctl, kata laluan `-p`) ditangani oleh skrip shim dalam PATH, bukan dengan mengubah teks arahan.

## Perkara penting
- Ekstrak teks: `pdftotext -enc UTF-8 PANDUAN.pdf naik_taraf.txt`, kemudian semak setiap baris antara penanda `# --- PDF ---` dan `# --- /PDF ---` dalam skrip ujian wujud dalam teks PDF.
- Shim dalam `/shim` (didahulukan dalam PATH):
  - `sudo`: buang `-u <pengguna>` kemudian `exec "$@"` (bekas berjalan sebagai root);
  - `systemctl`: cetak mesej sahaja (tiada systemd dalam bekas);
  - `mariadb` / `mariadb-dump`: buang argumen `-p` tanpa nilai, tambah `-h <bekas DB> -p<katalaluan>` (elak gesaan kata laluan tanpa TTY).
- Imej `php:*-cli` sudah ada folder `/app` (WORKDIR): `ln -s X /app` mencipta pautan DI DALAM `/app`. Guna `rmdir /app; ln -sfn X /app`.
- Data contoh versi lama dibuat melalui HTTP (Guzzle + CookieJar), kemudian semakan selepas naik taraf: bilangan baris setiap jadual tidak berkurang, slip lama masih sah, fail lama boleh dibuka dengan hash sama.
- Token CSRF halaman log masuk Laravel mungkin hanya dalam `<input name="_token">` (tiada meta `csrf-token`); baca kedua-duanya atau ujian dapat 419.

## Sumber asal
- Sesi DMS PKINK 2026-12-07 (ujian naik taraf v1.1.0 ke v1.2.0). Projek: [[DMS PKINK - Sistem Arkib Digital]].
