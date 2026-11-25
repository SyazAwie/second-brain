---
jenis: sumber
topik: MySQL, MariaDB, skrip SQL, phpMyAdmin
dicipta: 2026-11-24
up: "[[Pangkalan Data MySQL dan MariaDB]]"
---
# Ralat tersuai dalam fail SQL tanpa prosedur melalui sql_mode

## Ringkasan dalam 3 ayat
Fail SQL biasa (contohnya dump yang diimport melalui phpMyAdmin) tidak boleh menggunakan `SIGNAL` atau `IF ... THEN` kerana kedua-duanya hanya sah dalam prosedur tersimpan. Teknik ini membangkitkan ralat bermesej sendiri dengan cuba menetapkan `sql_mode` kepada teks mesej apabila syarat gagal; pelayan menolak nilai itu dan import berhenti dengan mesej tersebut dipaparkan. Jika syarat lulus, `sql_mode` ditetapkan kepada nilai asalnya, jadi tiada apa-apa berubah dan tiada objek dicipta.

## Perkara penting
- Corak: `SET SESSION sql_mode = IF(<syarat gagal>, '<mesej>', @@SESSION.sql_mode);`
- Ralat yang terhasil: `#1231 Variable 'sql_mode' can't be set to the value of '<mesej>'` (MariaDB dan MySQL). Mesej dipaparkan sehingga 200 aksara; gunakan ASCII sahaja.
- Kenapa bukan prosedur + `SIGNAL`: prosedur sementara tertinggal dalam pangkalan data jika import berhenti sebelum `DROP PROCEDURE` (prosedur tidak boleh memadam dirinya), dan `MESSAGE_TEXT` MySQL dihadkan 128 aksara. Tiada `DELIMITER` diperlukan, jadi serasi phpMyAdmin, HeidiSQL dan baris arahan.
- Pengadang di awal fail (sebelum sebarang `DROP`): semak `DATABASE() IS NULL` dan kewujudan jadual melalui `information_schema.TABLES`.
- Semakan di hujung: kumpul semakan yang gagal dengan `CONCAT_WS(', ', IF(ok, NULL, 'label'), ...)`. **Perangkap:** `CONCAT_WS` memulangkan rentetan kosong, bukan NULL, apabila semua argumen NULL; balut dengan `NULLIF(..., '')`.
- Elakkan `LIKE 'a\_b'` dalam skrip yang diimport: maksud garis condong bergantung pada `NO_BACKSLASH_ESCAPES`. Guna senarai nama tepat (`IN (...)`).
- Uji setiap laluan: berjaya, dibatalkan (bandingkan `CHECKSUM TABLE` sebelum dan selepas), dan fail sengaja dirosakkan.

## Sumber asal
- Fail pemasangan pangkalan data DMS PKINK (Pembetulan v1.1.0), [[2026-11-24]]
- Berkaitan: [[MariaDB 10.5+ tolak CHECK pada lajur kunci asing CASCADE (ralat 1901)]], [[Skrip SQL naik taraf idempotent untuk MySQL 8 dan MariaDB]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]

## Berkaitan
- Hab: [[Pangkalan Data MySQL dan MariaDB]]
