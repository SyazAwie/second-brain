---
jenis: penyelesaian
topik: MySQL, Laravel, ujian perisian
dicipta: 2026-10-28
up: "[[Laravel]]"
---
# MySQL TIMESTAMP gagal untuk tarikh selepas 2038

## Masalah
Untuk mengunci akaun "selama-lamanya", lajur `dikunci_hingga` dikemas kini dengan tarikh jauh ke hadapan:

~~~text
SQLSTATE[22007]: Invalid datetime format: 1292 Incorrect datetime value: '2099-12-31 23:59:59' for column `users`.`dikunci_hingga`
~~~

Ujian automatik (SQLite) lulus, ralat hanya muncul pada MariaDB/MySQL sebenar.

## Punca
Lajur jenis **TIMESTAMP** di MySQL/MariaDB disimpan sebagai saat sejak 1970 (32-bit), jadi julatnya terhad **1970-01-01 hingga 2038-01-19 03:14:07 UTC**. SQLite tidak mempunyai had ini, sebab itu ujian tidak mengesannya. `DATETIME` tidak mempunyai had ini (hingga tahun 9999).

## Penyelesaian
1. Untuk "kunci tanpa had", guna tarikh sebelum 2038, cth. `2037-12-31 23:59:59`, dan tulis komen sebabnya.
2. Untuk lajur baharu yang mungkin menyimpan tarikh jauh (tamat tempoh panjang, arkib), pilih `DATETIME` dan bukan `TIMESTAMP`.
3. Ingat: lulus ujian SQLite tidak menjamin lulus di MySQL bagi had jenis data.

## Arahan yang berjaya
~~~text
->update(['dikunci_hingga' => '2037-12-31 23:59:59']) // TIMESTAMP MySQL terhad sehingga 2038-01-19
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Mod demo Laravel dengan fail penanda dan pangkalan data salinan]], [[Ujian cuba semula Laravel tidak kesan fail yatim kerana hashName dicache]]
- Hab: [[Pangkalan Data MySQL dan MariaDB]]
