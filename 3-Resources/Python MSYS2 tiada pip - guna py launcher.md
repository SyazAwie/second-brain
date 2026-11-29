---
jenis: penyelesaian
topik: Python, pip, Windows, MSYS2, npm
dicipta: 2026-11-25
up: "[[PowerShell dan Windows]]"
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

## Kemas kini 2026-11-29: punca dibaiki terus dalam PATH
- **Punca sebenar:** `C:\msys64\mingw64\bin` ada dalam **Machine** PATH. Windows meletakkan Machine PATH sebelum User PATH, jadi MSYS2 menang walaupun Python310 berada di awal User PATH.
- **Pembaikan:** buang `C:\msys64\mingw64\bin` daripada Machine PATH sahaja. Ia masih ada dalam User PATH selepas Python310, jadi gcc/g++/gdb masih berfungsi.
- **Punca kedua `pip` rosak:** ada fail kosong 0 bait `C:\Windows\System32\pip` yang dipilih oleh PowerShell sebelum `pip.exe`. Semak dengan `Get-Command pip -All`, kemudian padam fail kosong itu.
- Java dibaiki sekali: JDK 23 menggantikan `jdk1.8.0_301\bin` dalam PATH, dan `JAVA_HOME` ditetapkan **tanpa tanda petik**. Lihat [[2026-11-29]].
- Tulis PATH melalui `Microsoft.Win32.Registry` dengan `GetValueKind` asal (REG_SZ/REG_EXPAND_SZ) supaya `%USERPROFILE%` tidak rosak. Buat sandaran dengan `reg export` dahulu.

~~~text
Get-Command pip -All
[Environment]::GetEnvironmentVariable('Path','Machine') -split ';'
reg export "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment" machine-env.reg
~~~

### `python3` membuka Microsoft Store (exit 9009)
- Python dari python.org tidak menyediakan `python3.exe`, jadi `python3` jatuh kepada alias WindowsApps (AppExecLink, tag `0x8000001b`). Jika alias dimatikan sahaja, `python3` jatuh pula kepada MSYS2.
- **Pembaikan:** buang alias `python.exe` dan `python3.exe` dalam `%LOCALAPPDATA%\Microsoft\WindowsApps` (sama dengan suis dalam Settings), kemudian cipta hard link `python3.exe` -> `python.exe` dalam folder Python310.
- **Perlu dicipta semula** selepas Python dinaik taraf atau di-repair.

~~~text
New-Item -ItemType HardLink -Path "$py\python3.exe" -Target "$py\python.exe"
fsutil hardlink list "$py\python.exe"
~~~

## Pautan berkaitan
- Indeks: [[PowerShell dan Windows]]
- Nota harian: [[2026-11-25]], [[2026-11-29]]
- Berkait: [[Ubah PATH Windows dengan selamat melalui registry]], [[Java 8 kekal default walaupun JDK 23 dipasang]], [[Spesifikasi laptop Lenovo LOQ 15IAX9]]
