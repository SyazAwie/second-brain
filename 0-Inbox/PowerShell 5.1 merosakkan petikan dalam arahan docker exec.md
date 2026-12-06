---
jenis: penyelesaian
topik: PowerShell, Docker, Windows
dicipta: 2026-12-06
up: "[[PowerShell dan Windows]]"
---
# PowerShell 5.1 merosakkan petikan dalam arahan docker exec

## Masalah
Arahan `docker exec bekas sh -c '... -e "create table ..." ...'` dari PowerShell 5.1 gagal dengan ralat sintaks SQL (`near ''`), dan fail ujian dalam bekas tidak dicipta. `composer require "pakej:^5.12"` pula menyimpan kekangan `5.12` tanpa `^`.

## Punca
1. PowerShell 5.1 membina baris arahan untuk program luar dan membuang petikan berganda dalam argumen yang mengandungi petikan tunggal.
2. `composer` dalam Herd ialah fail `.bat`; cmd.exe mentafsir `^` sebagai aksara escape dan membuangnya.

## Penyelesaian
1. Tulis arahan berbilang lapis ke dalam fail skrip `.sh`, `docker cp` ke dalam bekas, kemudian `docker exec bekas sh /tmp/skrip.sh`.
2. Atau jalankan dari Git Bash dengan `MSYS_NO_PATHCONV=1` supaya laluan `/tmp/...` tidak ditukar.
3. Selepas `composer require` dari PowerShell, semak `composer.json`; betulkan kekangan dan jalankan `composer update --lock`.

## Arahan yang berjaya
~~~text
export MSYS_NO_PATHCONV=1
docker cp skrip.sh bekas:/tmp/skrip.sh && docker exec bekas sh /tmp/skrip.sh
~~~

## Pautan berkaitan
- Berkait: [[PowerShell 5.1 membuang argumen rentetan kosong kepada program luar]], [[artisan test filter dengan paip gagal dalam PowerShell (php bat Herd)]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-06]]
