---
jenis: penyelesaian
topik: phpMyAdmin, curl, Git Bash, Docker
dicipta: 2026-11-24
up: "[[Pangkalan Data MySQL dan MariaDB]]"
---
# Import phpMyAdmin melalui curl gagal senyap di Git Bash

## Masalah
Untuk menguji import melalui phpMyAdmin sebenar (bekas Docker `phpmyadmin`), log masuk dan muat naik fail diautomasikan dengan curl. Tiada apa-apa diimport, dan tiada mesej ralat dipaparkan:
- percubaan pertama: log masuk tidak berkesan (halaman import kembali ke borang log masuk);
- percubaan kedua: log masuk berjaya, tetapi respons import kosong (1 bait).

## Punca
1. Borang log masuk phpMyAdmin 5.2 memerlukan medan tersembunyi `set_session` selain `token`, dan data dihantar sebagai borang biasa (urlencoded), bukan multipart.
2. curl dalam Git Bash ialah program Windows: laluan `@/c/Users/...` dalam `-F "fail=@..."` tidak ditemui, dan dengan `-s` ralat itu tidak dipaparkan.

## Penyelesaian
1. Ambil `token` dan `set_session` daripada halaman utama, kemudian log masuk dengan `--data-urlencode` dan fail kuki (`-c`/`-b`).
2. Ambil `token` baharu daripada halaman import pangkalan data, kemudian hantar borang import (multipart) ke `index.php?route=/import`.
3. Tukar laluan fail kepada laluan Windows dengan `cygpath -w`.
4. Baca keputusan daripada HTML: "Import has been successfully finished" atau `#NNNN - <mesej ralat>`.

## Arahan yang berjaya
~~~text
docker run -d --name pma --link <bekas-db>:db -e PMA_HOST=db -p 8088:80 phpmyadmin:5.2.2

curl -s -c kuki -b kuki --data-urlencode pma_username=root --data-urlencode pma_password=... \
  --data-urlencode server=1 --data-urlencode token=$T --data-urlencode set_session=$SS \
  "http://localhost:8088/index.php?route=/"

curl -s -c kuki -b kuki --form-string token=$T --form-string db=<db> \
  --form-string import_type=database --form-string format=sql --form-string charset_of_file=utf-8 \
  -F "import_file=@$(cygpath -w fail.sql);filename=fail.sql" \
  "http://localhost:8088/index.php?route=/import"
~~~

## Berkaitan
- Lihat juga: [[Uji import SQL pada versi MariaDB tepat dengan Docker]], [[Ralat tersuai dalam fail SQL tanpa prosedur melalui sql_mode]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-11-24]]
- Hab: [[Pangkalan Data MySQL dan MariaDB]]; lihat juga [[Ujian Perisian]]
