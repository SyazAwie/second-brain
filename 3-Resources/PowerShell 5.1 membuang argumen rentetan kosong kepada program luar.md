---
jenis: penyelesaian
topik: PowerShell, Windows
dicipta: 2026-11-19
up: "[[PowerShell dan Windows]]"
---
# PowerShell 5.1 membuang argumen rentetan kosong kepada program luar

## Masalah
Skrip PHP menerima beberapa jawapan prompt sebagai argumen (`php skrip.php folder arahan '' PULIHKAN`). Jawapan pertama sepatutnya kata laluan kosong, tetapi program menerima `PULIHKAN` sebagai kata laluan dan arahan gagal dengan *Access denied ... (using password: YES)*.

## Punca
Windows PowerShell 5.1 membuang argumen rentetan kosong (`''` atau `""`) apabila memanggil program luar (native exe). Semua argumen selepasnya beralih satu kedudukan. PowerShell 7.3+ membetulkan tingkah laku ini.

## Penyelesaian
1. Jangan hantar argumen kosong kepada program luar dalam PowerShell 5.1.
2. Gunakan penanda, contohnya `__KOSONG__`, dan tukar kepada rentetan kosong di dalam skrip penerima.
3. Alternatif: hantar nilai melalui fail atau pemboleh ubah persekitaran.

## Arahan yang berjaya
~~~php
$jawapan = array_map(fn ($j) => $j === '__KOSONG__' ? '' : $j, array_slice($argv, 3));
~~~
~~~powershell
php jalan_artisan.php C:\dms sandaran:pulih __KOSONG__ PULIHKAN
~~~

Berkait: [[Prompt tersembunyi artisan di Windows tidak boleh dipaip]], [[PowerShell dan Windows]], [[2026-11-19]]

## Berkaitan
- Hab: [[PowerShell dan Windows]]
