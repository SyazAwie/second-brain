---
jenis: penyelesaian
topik: Python, pip, Windows, MSYS2, npm
dicipta: 2026-11-25
up: 
---
# Python MSYS2 tiada pip - guna py launcher

## Masalah
Di Windows, `python` dalam PowerShell memanggil Python MSYS2, bukan Python biasa. `pip` tidak boleh digunakan:
~~~text
C:\msys64\mingw64\bin\python.exe: No module named pip
~~~

## Punca
`C:\msys64\mingw64\bin` berada lebih awal dalam PATH berbanding Python yang dipasang dari python.org. `where.exe python` menyenaraikan tiga calon dan yang pertama menang.

## Penyelesaian
1. Senaraikan semua Python dengan `where.exe python` dan `py -0p`.
2. Guna py launcher dengan versi tertentu (`py -3.10`) untuk pip dan untuk menjalankan skrip. Jangan bergantung pada `python`.
3. Dalam projek, tetapkan arahan skrip (cth. `npm pkg set scripts.tts="py -3.10 scripts/tts.py"`) supaya tidak tersalah Python.

Catatan sampingan: npm 11 baharu menyekat skrip pasca-pasang (`npm warn install-scripts ... esbuild`). Untuk Remotion, esbuild masih berfungsi kerana binari platform datang melalui optionalDependencies. Sahkan dengan `node -e "require('esbuild').version"` sebelum meluluskan skrip.

## Arahan yang berjaya
~~~text
where.exe python
py -0p
py -3.10 -m pip install --upgrade edge-tts mutagen
py -3.10 -m edge_tts --list-voices | Select-String "ms-MY"
~~~
