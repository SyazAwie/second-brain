---
jenis: sumber
topik: Docker, MariaDB, MySQL, ujian pangkalan data
dicipta: 2026-11-23
up: "[[Pangkalan Data MySQL dan MariaDB]]"
---
# Uji import SQL pada versi MariaDB tepat dengan Docker

## Ringkasan dalam 3 ayat
Pelayan pangkalan data pembangunan (contohnya XAMPP) jarang sama versinya dengan pelayan pelanggan, jadi dump yang lulus di komputer sendiri boleh gagal di pelayan sebenar. Docker membolehkan beberapa versi tepat (contohnya `mariadb:10.11.14`, `mariadb:12.3.2`, `mysql:8.4`) dijalankan serentak pada port berbeza untuk ujian import dan ujian aplikasi hujung ke hujung. Volume yang sama juga boleh dibuka dengan imej yang lebih baharu untuk mensimulasikan naik taraf pelayan.

## Perkara penting
- Satu bekas bagi setiap versi, dengan port hos berbeza. Klien dalam bekas: `mariadb` (MariaDB 11+ tiada `mysql`), `mysql` bagi imej MySQL.
- `lower_case_table_names=1` (lazim di Windows) diuji dengan argumen `--lower-case-table-names=1` semasa bekas dicipta kali pertama; tetapan ini tidak boleh ditukar selepas data dicipta.
- Simulasi naik taraf: import pada imej lama dengan volume bernama, hentikan bekas, kemudian jalankan imej baharu dengan volume yang sama dan `MARIADB_AUTO_UPGRADE=1`.
- Semasa naik taraf automatik, entrypoint menjalankan pelayan sementara dahulu (log `port: 0`). Tunggu baris log `port: 3306` sebelum menyambung.
- Ujian aplikasi (PHPUnit Laravel) boleh dihalakan ke bekas dengan menukar `database.connections.mysql` dalam `setUp()`. Import semula dump sebelum setiap larian kerana tiada transaksi yang di-rollback.
- Banding skema dua DB dengan `SHOW CREATE TABLE` (buang `AUTO_INCREMENT=` dan isih baris; MariaDB 12 memaparkan kunci asing mengikut urutan ia dicipta).
- Memori komputer terhad: hentikan bekas yang sudah selesai diuji.

## Sumber asal
- Hotfix pakej DMS PKINK v1.1.0, [[2026-11-23]]
- Berkaitan: [[MariaDB 10.5+ tolak CHECK pada lajur kunci asing CASCADE (ralat 1901)]], [[Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]

## Berkaitan
- Hab: [[Pangkalan Data MySQL dan MariaDB]]; lihat juga [[Ujian Perisian]]
