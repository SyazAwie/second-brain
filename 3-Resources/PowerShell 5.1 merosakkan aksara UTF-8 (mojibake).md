---
jenis: penyelesaian
topik: PowerShell, UTF-8
dicipta: 2026-11-02
up: "[[PowerShell dan Windows]]"
---
# PowerShell 5.1 merosakkan aksara UTF-8 (mojibake)

## Masalah
Fail Markdown yang digabungkan dengan PowerShell mengandungi `â†’` di tempat anak panah `→` (dan aksara bukan ASCII lain rosak). Selepas fail itu ditulis semula, kerosakan menjadi kekal.

## Punca
Windows PowerShell 5.1 membaca fail UTF-8 **tanpa BOM** sebagai ANSI (Windows-1252) bila `Get-Content` dipanggil tanpa `-Encoding`. Bait UTF-8 bagi `→` (E2 86 92) ditafsir sebagai tiga aksara 1252, kemudian ditulis semula sebagai UTF-8 → teks berganda-kod.

## Penyelesaian
1. Baca dan tulis dengan pengekodan eksplisit: `[IO.File]::ReadAllText($f, [Text.Encoding]::UTF8)` dan `[IO.File]::WriteAllText($f, $t, (New-Object Text.UTF8Encoding $false))`.
2. Untuk memulihkan teks yang sudah rosak: tukar kembali bait Windows-1252 kepada UTF-8.
3. Elak juga mesej `git commit -m` yang mengandungi petikan berganda dalam PowerShell; tulis mesej ke fail dan guna `git commit -F fail.txt`.

## Arahan yang berjaya
~~~text
$rosak = [IO.File]::ReadAllText($f, [Text.Encoding]::UTF8)
$pulih = [Text.Encoding]::UTF8.GetString([Text.Encoding]::GetEncoding(1252).GetBytes($rosak))
[IO.File]::WriteAllText($f, $pulih, (New-Object Text.UTF8Encoding $false))
~~~
