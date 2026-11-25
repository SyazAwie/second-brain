---
jenis: penyelesaian
topik: XAMPP, MariaDB, MySQL, Windows
dicipta: 2026-11-09
up: "[[PowerShell dan Windows]]"
---
# XAMPP MariaDB tersangkut kerana multi-master.info rosak

Berkaitan: [[PowerShell dan Windows]] · [[Laravel]] · [[Herd nginx 504 selepas 60 saat untuk permintaan PHP yang lama]]

## Masalah
Laman Laravel (Herd/nginx) keluar **504 Gateway Timeout**. Proses `mysqld` hidup dan port 3306 mendengar, tetapi semua sambungan baharu tersangkut:

```text
ERROR 2013 (HY000): Lost connection to MySQL server at 'handshake: reading initial communication packet'
[ERROR] Master '...': Slave I/O: Fatal error: Invalid (empty) username when attempting to connect to the master server
```

## Punca
Fail `C:\xampp\mysql\data\multi-master.info` rosak (berisi baris log, mungkin selepas komputer dimatikan mengejut). MariaDB menganggap setiap baris sebagai "master" replikasi, lalu mencipta fail `master-*.info`, `relay-log-*` dan `mysql-relay-bin-*` yang palsu, dan sambungan biasa tersangkut. Data jadual tidak terjejas.

## Penyelesaian
1. Hentikan MySQL melalui XAMPP Control Panel.
2. Pindahkan (jangan padam) `multi-master.info`, `master-*.info`, `relay-log-*`, `mysql-relay-bin-*` ke folder sandaran.
3. Hidupkan semula MySQL; semak log tiada lagi ralat replikasi.
4. Mulakan semula proses yang memegang sambungan lama (queue worker, scheduler).

## Arahan yang berjaya
~~~text
$d='C:\xampp\mysql\data'; $b="$d\_sandaran_replikasi"; New-Item -ItemType Directory -Force $b
Get-ChildItem $d -File | Where-Object { $_.Name -eq 'multi-master.info' -or $_.Name -like 'master-*.info' -or $_.Name -like 'relay-log-*' -or $_.Name -like 'mysql-relay-bin-*' } | Move-Item -Destination $b
C:\xampp\mysql\bin\mysql.exe -uroot --connect-timeout=3 -e "SELECT 1"
~~~

Berlaku pada: [[2026-11-09]]

Petunjuk: 504 + `mysqld` hidup tetapi `mysql -e "SELECT 1"` tersangkut → semak hujung `mysql_error.log` untuk perkataan "Master"/"Slave".

## Berkaitan
- Hab: [[Pangkalan Data MySQL dan MariaDB]]
- Lihat juga: [[XAMPP MariaDB gagal start kerana jadual sistem mysql.db rosak]]
