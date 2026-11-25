---
jenis: sumber
topik: MySQL, MariaDB, naik taraf pangkalan data
dicipta: 2026-11-19
up: "[[Laravel]]"
---
# Skrip SQL naik taraf idempotent untuk MySQL 8 dan MariaDB

## Ringkasan dalam 3 ayat
Skrip naik taraf pangkalan data perlu selamat dijalankan semula jika DBA terhenti di tengah jalan. MariaDB menyokong `ADD COLUMN IF NOT EXISTS`, tetapi MySQL 8 tidak, jadi sintaks itu tidak mudah alih. Penyelesaian yang serasi kedua-duanya ialah menyemak `information_schema` dahulu, kemudian menjalankan `ALTER` melalui pernyataan yang disediakan (*prepared statement*) hanya jika objek belum wujud.

## Perkara penting
- Lajur: semak `information_schema.COLUMNS`; indeks: `information_schema.STATISTICS`; kekangan CHECK: `information_schema.CHECK_CONSTRAINTS` (MySQL tiada lajur `TABLE_NAME` dalam jadual ini, jadi semak `CONSTRAINT_SCHEMA` + `CONSTRAINT_NAME` sahaja).
- Jika objek sudah wujud, jalankan `DO 0` (pernyataan kosong).
- `CREATE TABLE IF NOT EXISTS` dan `INSERT ... SELECT ... WHERE NOT EXISTS` sudah mudah alih.
- Jangan timpa tetapan yang telah diisi pengguna: `UPDATE ... WHERE (lajur IS NULL OR TRIM(lajur) = '')`.
- `DROP CONSTRAINT` perlukan MySQL 8.0.19+ (MariaDB 10.2+).
- Simpan fail SQL dalam ASCII sahaja supaya tidak rosak apabila dihantar melalui klien atau terminal yang berbeza pengekodan.
- Bukti: jalankan skrip dua kali pada salinan skema lama, kemudian bandingkan `information_schema` (lajur, indeks, FK, CHECK) dengan pemasangan baharu.
- `SUM()` atas set kosong memulangkan NULL; dalam skrip semakan guna `COALESCE(SUM(...), 0)`.

## Contoh
~~~sql
SET @ada := (SELECT COUNT(*) FROM information_schema.COLUMNS
    WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'borang' AND COLUMN_NAME = 'versi_kod');
SET @sql := IF(@ada = 0,
    'ALTER TABLE `borang` ADD COLUMN `versi_kod` TINYINT UNSIGNED NOT NULL DEFAULT 1',
    'DO 0');
PREPARE s FROM @sql; EXECUTE s; DEALLOCATE PREPARE s;
~~~

## Sumber asal
- Panduan Naik Taraf DMS PKINK (folder `naik-taraf/`), [[2026-11-19]]

## Berkaitan
- Hab: [[Laravel]], [[Pangkalan Data MySQL dan MariaDB]]
- Lihat juga: [[MySQL TIMESTAMP gagal untuk tarikh selepas 2038]], [[Pakej pemasangan Laravel yang bersih untuk pelanggan]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
