---
jenis: penyelesaian
topik: MariaDB, MySQL, kunci asing, kekangan CHECK
dicipta: 2026-11-24
up: "[[Pangkalan Data MySQL dan MariaDB]]"
---
# MariaDB 10.5+ tolak CHECK pada lajur kunci asing CASCADE (ralat 1901)

## Masalah
Import dump SQL (phpMyAdmin / `mysql < dump.sql`) berhenti separuh jalan pada MariaDB 10.11 dan 12.x:
`#1901 - Function or expression 'x_id' cannot be used in the CHECK clause of chk_...`
Dump yang sama berjaya pada MariaDB 10.4 (XAMPP) yang digunakan semasa pembangunan, jadi ujian tidak mengesannya. Selepas CHECK dibaiki, ralat sama muncul pada lajur janaan (`GENERATED ALWAYS AS ... STORED`).
MySQL 8.4 pula gagal dengan `#3105 The value specified for generated column ... is not allowed` dan `1215 Cannot add foreign key constraint`.

## Punca
- MariaDB 10.5+ menolak CHECK atau lajur janaan yang merujuk lajur kunci asing bertindakan `ON UPDATE CASCADE / SET NULL` atau `ON DELETE SET NULL` (tindakan FK InnoDB memintas semakan itu). `ON DELETE CASCADE` dibenarkan bagi CHECK.
- MySQL 8 juga menolak `ON DELETE CASCADE` pada lajur asas bagi lajur janaan STORED.
- `mysqldump` MariaDB menulis nilai lajur janaan dalam INSERT (walaupun dengan `--complete-insert`); MySQL 8 menolak nilai itu.
- Satu jadual yang dicipta pada pelayan lama dan kemudian pelayan dinaik taraf: sebarang `ALTER TABLE` pada jadual itu gagal dengan 1901 yang sama.

## Penyelesaian
1. Imbas semua CHECK dan lajur janaan dalam dump: senaraikan yang merujuk lajur FK bertindak (skrip regex atas `CREATE TABLE`).
2. Tukar tindakan FK kepada `RESTRICT` jika kunci primer yang dirujuk tidak pernah berubah (AUTO_INCREMENT) dan aplikasi hanya padam lembut. CHECK dikekalkan.
3. Bagi jadual lama: gugurkan SEMUA FK yang terlibat dalam SATU `ALTER TABLE` (jika satu sahaja digugurkan, MariaDB menolak kerana CHECK masih merujuk FK yang satu lagi), kemudian tambah semula dengan `ON UPDATE RESTRICT`. Jadikan idempotent dengan `information_schema.REFERENTIAL_CONSTRAINTS`.
4. Dump data dengan INSERT bersenarai lajur tanpa lajur janaan (jana sendiri daripada `information_schema.COLUMNS WHERE EXTRA NOT LIKE '%GENERATED%'`).
5. Tambah semakan dalam skrip binaan supaya binaan gagal jika corak ini muncul semula.
6. Uji import pada versi TEPAT pelayan sasaran dengan Docker, bukan hanya versi pembangunan. Uji juga `--lower-case-table-names=1` (lazim di Windows).

## Arahan yang berjaya
~~~text
docker run -d --name m11 -e MARIADB_ROOT_PASSWORD=... -p 33111:3306 mariadb:10.11.14
docker run -d --name m12lc -e MARIADB_ROOT_PASSWORD=... mariadb:12.3.2 --lower-case-table-names=1
docker exec -i m11 mariadb -uroot -p... db < dump.sql

ALTER TABLE t DROP FOREIGN KEY fk_a, DROP FOREIGN KEY fk_b;
ALTER TABLE t ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES users (user_id)
    ON DELETE CASCADE ON UPDATE RESTRICT, ADD CONSTRAINT fk_b ...;

-- Simulasi naik taraf pelayan: volume yang sama, imej lama -> imej baharu
docker run -v vol:/var/lib/mysql mariadb:10.4 ...   (import, stop, rm)
docker run -e MARIADB_AUTO_UPGRADE=1 -v vol:/var/lib/mysql mariadb:12.3.2
~~~
Perangkap ujian: semasa `MARIADB_AUTO_UPGRADE`, entrypoint menjalankan pelayan sementara dahulu (log `port: 0`). Tunggu baris log `port: 3306` sebelum menyambung, jika tidak sambungan terputus di tengah import.

## Berkaitan
- Lihat juga: [[Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel]], [[Skrip SQL naik taraf idempotent untuk MySQL 8 dan MariaDB]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Teknik ujian: [[Uji import SQL pada versi MariaDB tepat dengan Docker]]
- Nota harian: [[2026-11-23]]
- Hab: [[Pangkalan Data MySQL dan MariaDB]]; lihat juga [[Laravel]]
