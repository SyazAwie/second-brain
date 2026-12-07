---
jenis: penyelesaian
topik: python, pakej DMS
dicipta: 2026-12-07
up: "[[DMS PKINK - Sistem Arkib Digital]]"
---
# Python 3.10.11 tarfile extractall tiada parameter filter

## Masalah
`python skrip/dev/bina_pakej.py` gagal di laptop:
`TypeError: TarFile.extractall() got an unexpected keyword argument 'filter'`

## Punca
`filter='data'` hanya ada mulai Python 3.10.12 / 3.11.4. Python lalai dalam Git Bash (`Python310`) ialah 3.10.11. Python MSYS2 (`C:\msys64\mingw64\bin\python`) ialah 3.11.9 dan menyokongnya.

## Penyelesaian
1. Jalankan skrip binaan pakej dengan Python 3.11 MSYS2 (atau naik taraf Python lalai ke 3.11+).

## Arahan yang berjaya
~~~text
/c/msys64/mingw64/bin/python skrip/dev/bina_pakej.py
~~~
