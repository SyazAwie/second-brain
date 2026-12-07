---
jenis: penyelesaian
topik: powershell, mysql, mariadb
dicipta: 2026-12-07
up: "[[PowerShell dan Windows]]"
---
# PowerShell 5.1 memecah argumen -h127.0.0.1 untuk arahan mysql

## Masalah
Arahan `mysql -uroot -h127.0.0.1 nama_db < skrip.sql` berjalan dalam PowerShell 5.1 tetapi klien mysql gagal: ia cuba menyambung ke hos yang salah atau menganggap `.0.0.1` sebagai nama pangkalan data. Skrip SQL tidak dijalankan.

## Punca
PowerShell 5.1 memecah argumen arahan luaran yang bermula dengan `-` dan mengandungi titik. `-h127.0.0.1` dihantar sebagai dua argumen: `-h127` dan `.0.0.1`. Dalam Bash atau cmd, argumen yang sama sampai sebagai satu argumen.

## Penyelesaian
1. Guna bentuk panjang dengan `=`: `--host=127.0.0.1`. PowerShell tidak memecahnya.
2. Atau letak argumen dalam petikan: `'-h127.0.0.1'`.
3. Jika arahan gagal separuh jalan pada pangkalan data sebenar, berhenti dan semak keadaan dahulu. Ambil sandaran baharu sebelum mencuba lagi.

## Arahan yang berjaya
~~~text
mysql --host=127.0.0.1 --user=root nama_db -e "source skrip.sql"
~~~

## Berkaitan
- [[PowerShell dan Windows]]
- [[PowerShell 5.1 merosakkan petikan dalam arahan docker exec]]
- Nota harian: [[2026-12-07]]
