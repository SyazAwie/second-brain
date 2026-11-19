---
jenis: penyelesaian
topik: PowerShell, Laravel, Herd
dicipta: 2026-11-17
up: "[[PowerShell dan Windows]]"
---
# artisan test filter dengan paip gagal dalam PowerShell (php bat Herd)

## Masalah
`php artisan test --filter='TestA|TestB'` dalam PowerShell gagal:

`'TestB' is not recognized as an internal or external command`

Dalam Git Bash pula, `php: command not found`.

## Punca
- Laravel Herd memasang `php` sebagai skrip `php.bat`. Argumen dihantar melalui `cmd.exe`, yang menganggap `|` sebagai paip walaupun ia dalam tanda petikan PowerShell.
- Shell Bash tidak mewarisi PATH Herd.

## Penyelesaian
1. Jalankan beberapa fail ujian dengan memberi laluan fail, bukan regex dengan `|`.
2. Atau jalankan satu `--filter` (tanpa `|`) bagi setiap kumpulan.

## Arahan yang berjaya
~~~text
php artisan test tests/Feature/ModDemoTest.php tests/Feature/AksesAwamTest.php
~~~

## Berkaitan
- Hab: [[PowerShell dan Windows]]
- Lihat juga: [[Ujian Perisian]]
- Nota harian: [[2026-11-17]]
