---
jenis: sumber
topik: Apache, SSL, Linux
dicipta: 2026-11-25
up: "[[Keselamatan Web]]"
---
# Semak SSL certificate setiap vhost Apache dengan openssl s_client

## Ringkasan dalam 3 ayat
Bila satu server Apache melayan beberapa domain (vhost) pada port 443, Apache memilih certificate berdasarkan nama yang dihantar browser (SNI). Jika vhost sesuatu domain tersilap menunjuk ke fail certificate domain lain, browser memberi amaran "Your connection is not private", dan ciri yang memerlukan HTTPS sah (contohnya Service Worker / Web Push) gagal. `openssl s_client -servername` boleh menyemak certificate yang sebenarnya diberi untuk setiap domain, terus dari server.

## Perkara penting
- Semak dari server sendiri (tidak bergantung pada DNS):
  ~~~text
  echo | openssl s_client -connect localhost:443 -servername <domain> 2>/dev/null \
    | openssl x509 -noout -subject -issuer -enddate
  ~~~
  Format OpenSSL 3.0 (Ubuntu 24.04): `subject=CN = <domain>`.
- `sudo apache2ctl -S` menunjukkan vhost mana melayan setiap nama dan port, berserta fail config dan nombor barisnya.
- Semak sentiasa SEMUA domain di server yang sama selepas ubah config, supaya sistem lain tidak terjejas.
- `certbot --apache -d <domain>` mengubah vhost sedia ada atau mencipta `<nama>-le-ssl.conf`, dan reload Apache sendiri. `--no-redirect` mengekalkan redirect sedia ada. `certbot renew --dry-run` menguji renew.
- Sebelum ubah: `tar -czf` folder `/etc/apache2` (+ `/etc/letsencrypt`) ke `/root`. Rollback: `a2dissite` site baharu + `tar -xzf` file tertentu. Jangan `rm -rf /etc/apache2`.
- Di Chrome, kegagalan pendaftaran Service Worker "An SSL certificate error occurred" ialah tanda pengguna pernah klik "Proceed" pada amaran certificate.
- Header `Server: Apache/2.4.x (Ubuntu)` disorok dengan `ServerTokens Prod` dan `ServerSignature Off` dalam `conf-available/security.conf`.
- Digunakan dalam [[DMS PKINK - Sistem Arkib Digital]].

## Sumber asal
- Dokumentasi Apache (mod_ssl, SNI), certbot, man openssl-s_client; diuji dalam Docker `ubuntu:24.04` dengan Apache 2.4.58.

## Berkaitan
- Hab: [[Keselamatan Web]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-11-25]]
