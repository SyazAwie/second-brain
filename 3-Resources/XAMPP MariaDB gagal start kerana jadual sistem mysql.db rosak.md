---
jenis: penyelesaian
topik: XAMPP, MariaDB, MySQL, Windows
dicipta: 2026-11-23
up: "[[Pangkalan Data MySQL dan MariaDB]]"
---
# XAMPP MariaDB gagal start kerana jadual sistem mysql.db rosak

Berkaitan: [[XAMPP MariaDB tersangkut kerana multi-master.info rosak]] · [[PowerShell dan Windows]]

## Masalah
MySQL dalam XAMPP Control Panel hidup sekejap lalu mati. `mysql_error.log` berhenti pada `Server socket created on IP: '::'.` tanpa mesej ralat (log fail tidak tunjuk punca). Ralat sebenar hanya kelihatan bila `mysqld` dijalankan dengan `--console`:

```text
[ERROR] mysqld.exe: Table '.\mysql\db' is marked as crashed and last (automatic?) repair failed
[ERROR] Fatal error: Can't open and lock privilege tables
```

Selepas `mysql.db` dibaiki, ia gagal sekali lagi dengan ralat replikasi palsu (`Slave I/O: Invalid (empty) username`, `Failed to initialize multi master structures`), kerana `multi-master.info` sekali lagi diisi sampah.

## Punca
Jadual sistem Aria (`mysql.db` dan 15 jadual `mysql.*` lain) rosak, mungkin selepas komputer dimatikan mengejut. `db.MAD` membesar sampai 178 MB walaupun hanya ada 3 rekod. `multi-master.info` juga ditulis semula dengan sampah (ada serpihan rekod `mysql.db`) sewaktu pembaikan, jadi kedua-dua masalah mungkin datang daripada kerosakan yang sama.

## Penyelesaian
1. Hentikan MySQL. Jalankan `mysqld --console` untuk lihat ralat sebenar.
2. Sandarkan `data\mysql\`, kemudian baiki dengan `aria_chk -r` dari folder `data` (jika dijalankan dari dalam `data\mysql`, ia tidak jumpa `aria_log_control`).
3. Hidupkan semula, kemudian jalankan `mysqlcheck --repair --databases mysql` untuk jadual lain yang ditanda crashed.
4. Jika ia gagal semula dengan ralat "Master/Slave", pindahkan fail replikasi palsu (lihat nota multi-master.info).
5. Kesan sampingan: rekod `mysql.db` hilang, jadi pengguna yang ada GRANT peringkat pangkalan data (contohnya `pma`, pengguna aplikasi khas) tinggal `USAGE` sahaja. Beri GRANT semula jika perlu. Pengguna `root` tidak terjejas.

## Arahan yang berjaya
~~~text
# 1. lihat ralat sebenar
C:\xampp\mysql\bin\mysqld.exe --defaults-file=C:\xampp\mysql\bin\my.ini --standalone --console

# 2. sandar + baiki (dari folder data)
Copy-Item C:\xampp\mysql\data\mysql C:\xampp\mysql\sandaran_mysql_<tarikh> -Recurse
cd C:\xampp\mysql\data
C:\xampp\mysql\bin\aria_chk.exe -r mysql\db

# 3. baiki jadual sistem lain (server hidup)
C:\xampp\mysql\bin\mysqlcheck.exe -uroot --repair --databases mysql

# 4. pindah fail replikasi palsu (server mati)
$d='C:\xampp\mysql\data'; $b='C:\xampp\mysql\sandaran_replikasi'; New-Item -ItemType Directory -Force $b
Get-ChildItem $d -File | ? { $_.Name -match '^(multi-master\.info|master.*\.info|relay-log.*|mysql-relay-bin.*)$' } | Move-Item -Destination $b
~~~

Petunjuk: log berhenti pada "Server socket created" tanpa ERROR → jalankan `mysqld --console`, kerana log fail tidak merekodkan ralat jadual kebenaran.

Berlaku pada: [[2026-11-23]]

## Berkaitan
- Hab: [[Pangkalan Data MySQL dan MariaDB]]; lihat juga [[PowerShell dan Windows]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
