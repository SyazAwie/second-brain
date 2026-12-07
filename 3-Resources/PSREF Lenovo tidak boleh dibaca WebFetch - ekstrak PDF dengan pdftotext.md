---
jenis: penyelesaian
topik: Lenovo, PSREF, WebFetch, PDF, Claude Code
dicipta: 2026-11-30
up: "[[Claude Code dan Second Brain]]"
---
# PSREF Lenovo tidak boleh dibaca WebFetch - ekstrak PDF dengan pdftotext

## Masalah
Mencari spesifikasi rasmi (slot SSD, RAM) untuk laptop Lenovo melalui laman PSREF dengan WebFetch.
- Halaman produk `psref.lenovo.com/Product/...?MT=xxxx` hanya memulangkan 26 aksara ("Product - Lenovo PSREF"), sebab jadual spesifikasi dimuat dengan JavaScript.
- PDF spesifikasi (`.../syspool/Sys/PDF/<siri>/<model>/<model>_Spec.PDF`) dipulangkan sebagai bait PDF mentah, jadi WebFetch tidak dapat membaca teksnya.

## Punca
WebFetch tidak menjalankan JavaScript dan tidak mengekstrak teks daripada PDF yang dimampatkan (FlateDecode). Fail PDF itu masih disimpan ke folder `tool-results` sesi.

## Penyelesaian
1. Dapatkan model tepat dari laptop: `Get-CimInstance Win32_ComputerSystem` (Model = Machine Type, SystemFamily = nama model).
2. Muat turun PDF PSREF dengan WebFetch. Fail asal tersimpan dalam folder `tool-results`.
3. Ekstrak teks dengan `pdftotext` (ada dalam Git Bash, `/mingw64/bin/pdftotext`), kemudian `grep` bahagian Storage/Memory.
4. Semak tarikh di kaki halaman PDF dan pastikan model dalam PDF sama dengan model laptop.

## Arahan yang berjaya
~~~text
pdftotext -layout "<fail PDF dari tool-results>" out.txt
grep -n -i -E "storage|m\.2|2242|2280|slot|memory" out.txt
~~~

Lihat [[Spesifikasi laptop Lenovo LOQ 15IAX9]].
