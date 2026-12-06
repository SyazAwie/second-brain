---
jenis: penyelesaian
topik: ClamAV, antivirus, Linux, Apache, PHP
dicipta: 2026-11-25
up: "[[Keselamatan Web]]"
---
# ClamAV clamdscan Access denied untuk fail upload PHP (--fdpass)

## Masalah
Sistem Laravel di Ubuntu 24.04 + Apache mengimbas setiap fail upload dengan `clamdscan --no-summary <fail>` (antivirus wajib, fail-closed). Semua upload ditolak dengan mesej "tidak dapat diimbas untuk virus", walaupun clamd berjalan.

~~~text
/tmp/phpXXXXXX: Access denied. ERROR      (kod keluar 2)
~~~

## Punca
1. `clamdscan` menghantar **laluan** fail kepada daemon clamd, dan clamd (user `clamav`) membuka fail itu sendiri.
2. Fail sementara upload PHP dimiliki `www-data` dengan mode 0600, jadi clamd tidak boleh membacanya. Di Ubuntu, Apache juga boleh guna `PrivateTmp`, jadi clamd langsung tidak nampak fail dalam /tmp Apache.
3. Kod keluar 2 = ralat, dan sistem fail-closed menolak fail.

## Penyelesaian
1. Guna `clamdscan --fdpass`: clamdscan membuka fail sebagai www-data dan menghantar file descriptor kepada clamd melalui soket Unix (LocalSocket, lalai Ubuntu `LocalSocketMode 666`).
2. Tanpa ubah kod: wrapper script yang namanya masih mengandungi "clam", kemudian tetapkan laluan binari antivirus dalam `.env` dan `php artisan optimize` (config cache).
3. `freshclam` mesti dijalankan sebelum clamd boleh start (hentikan servis `clamav-freshclam` dulu, jika tidak "Failed to lock").
4. RAM: clamd ~1 GB, puncak ~2 GB semasa muat semula database (ClamAV 1.5.4, Nov 2026).
5. Uji dengan EICAR sebagai www-data. Bina teks EICAR daripada dua bahagian dalam dokumen supaya dokumen itu sendiri tidak ditanda antivirus.

Nota sampingan: `php artisan tinker --execute` sebagai www-data tidak keluarkan apa-apa (psysh tidak boleh tulis `/var/www/.config`). Jalankan dengan `HOME=/tmp`.

## Arahan yang berjaya
~~~text
sudo tee /usr/local/bin/clamdscan-dms >/dev/null <<'EOF'
#!/bin/sh
exec /usr/bin/clamdscan --fdpass "$@"
EOF
sudo chmod 755 /usr/local/bin/clamdscan-dms

sudo -u www-data /usr/local/bin/clamdscan-dms --no-summary /tmp/eicar.com   # FOUND, kod 1
sudo -u www-data /usr/local/bin/clamdscan-dms --no-summary /tmp/bersih.txt  # OK, kod 0
~~~

Diuji dalam Docker `ubuntu:24.04` (apt clamav clamav-daemon; tiada systemd, jadi `mkdir /run/clamav && chown clamav:clamav /run/clamav` lalu `clamd`).

**Kemas kini 2026-12-06 (DMS v1.2.0):** kod kini menambah `--fdpass` secara automatik bila binari ialah `clamdscan` biasa pada OS bukan Windows (`PemeriksaFail::arahanClamav`), jadi wrapper tidak lagi wajib. `clamscan` (membaca fail sendiri), wrapper bernama lain dan Windows tidak berubah. Disahkan dengan imej `clamav/clamav:stable` (ClamAV 1.5.5), fail milik `nobody` mod 0600: tanpa `--fdpass` keluar `File path check failure: Permission denied` (kod 2); dengan `--fdpass` fail bersih `OK` (kod 0), EICAR `FOUND` (kod 1). Nota harian: [[2026-12-06]].

Berkait: [[Pemeriksaan fail muat naik (antivirus, bom fail, CSP sandbox)]], [[Windows Defender MpCmdRun gagal dari PHP sehingga semua fail dianggap virus]]

## Berkaitan
- Hab: [[Keselamatan Web]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-11-25]]
