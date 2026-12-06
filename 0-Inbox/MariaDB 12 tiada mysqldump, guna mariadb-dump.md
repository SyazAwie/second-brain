---
jenis: penyelesaian
topik: MariaDB, sandaran, Linux
dicipta: 2026-12-06
up: "[[Pangkalan Data MySQL dan MariaDB]]"
---
# MariaDB 12 tiada mysqldump, guna mariadb-dump

## Masalah
Sandaran harian memanggil `mysqldump` secara lalai. Pada imej rasmi MariaDB 12.3.2, arahan itu tidak wujud:

~~~text
sh: 1: mysqldump: not found
~~~

## Punca
MariaDB 11 ke atas menamakan semula binari kepada `mariadb-dump` dan `mariadb`. MariaDB 10.11.14 masih ada symlink `mysqldump -> mariadb-dump`, tetapi pakej 12.3.2 tidak lagi memasang nama lama secara lalai (perlu pakej compat).

## Penyelesaian
1. Jika tetapan laluan binari diisi, guna seperti biasa.
2. Jika kosong, cari `mysqldump` dalam PATH dahulu (MySQL, MariaDB lama), kemudian `mariadb-dump`.
3. Klien pemulihan diambil dari folder yang sama: `mysqldump` dengan `mysql`, `mariadb-dump` dengan `mariadb`.
4. `MYSQL_PWD` (kata laluan melalui persekitaran, bukan baris arahan) masih berfungsi dengan `mariadb-dump` dan `mariadb` 12.3.2. Amaran `--ssl-verify-server-cert` hanya keluar di stderr dan tidak mengubah kod keluar.

## Arahan yang berjaya
~~~text
docker run --rm --entrypoint sh mariadb:12.3.2 -c "ls -l /usr/bin | grep dump"
MYSQL_PWD=... mariadb-dump --host=127.0.0.1 --user=root --single-transaction --result-file=/tmp/d.sql nama_db
~~~

## Pautan berkaitan
- Berkait: [[Uji import SQL pada versi MariaDB tepat dengan Docker]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-06]]
