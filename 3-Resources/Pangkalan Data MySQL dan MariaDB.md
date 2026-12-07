---
jenis: sumber
topik: MySQL, MariaDB, pangkalan data, indeks
dicipta: 2026-11-25
up: "[[Laman Utama]]"
---
# Pangkalan Data MySQL dan MariaDB

## Ringkasan dalam 3 ayat
Nota ini ialah indeks kepada masalah dan teknik pangkalan data MySQL dan MariaDB, kebanyakannya daripada projek [[DMS PKINK - Sistem Arkib Digital]] (skema diurus manual dengan skrip SQL, pembangunan pada XAMPP MariaDB 10.4). Pengajaran utama: versi pelayan pembangunan jarang sama dengan pelayan pelanggan, jadi uji import dan naik taraf pada versi tepat pelayan sasaran. Tambah pautan baharu di bawah setiap kali ada nota pangkalan data baharu.

## Perkara penting
- **Keserasian versi dan kekangan**
  - [[MariaDB 10.5+ tolak CHECK pada lajur kunci asing CASCADE (ralat 1901)]]: XAMPP 10.4 menerima, 10.11 dan 12.x menolak.
  - [[MySQL TIMESTAMP gagal untuk tarikh selepas 2038]]
  - [[Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel]]: ujian SQLite tidak menjamin lulus di MySQL.
- **Skrip SQL, import dan naik taraf**
  - [[Skrip SQL naik taraf idempotent untuk MySQL 8 dan MariaDB]]
  - [[Ralat tersuai dalam fail SQL tanpa prosedur melalui sql_mode]]: pengadang dan semakan dalam fail dump biasa.
  - [[Uji import SQL pada versi MariaDB tepat dengan Docker]]: beberapa versi serentak dan simulasi naik taraf pelayan.
  - [[Import phpMyAdmin melalui curl gagal senyap di Git Bash]]: automasi import melalui phpMyAdmin sebenar.
- **XAMPP di Windows**
  - [[XAMPP MariaDB tersangkut kerana multi-master.info rosak]]
  - [[XAMPP MariaDB gagal start kerana jadual sistem mysql.db rosak]]: jalankan `mysqld --console` untuk ralat sebenar.
- **Sandaran dan carian (2026-12-06)**
  - [[MariaDB 12 tiada mysqldump, guna mariadb-dump]]
  - [[LIKE escape garis bawah berbeza antara SQLite dan MySQL]]
- Lihat juga: [[Laravel]], [[Ujian Perisian]], [[PowerShell dan Windows]], [[Rajah dan ERD]]

## Sumber asal
- Dokumentasi MariaDB (CHECK constraints, generated columns, upgrading) dan MySQL 8.4 Reference Manual
