---
jenis: sumber
topik: Windows, PATH, registry, PowerShell, pemboleh ubah persekitaran
dicipta: 2026-11-29
up: "[[PowerShell dan Windows]]"
---
# Ubah PATH Windows dengan selamat melalui registry

## Ringkasan dalam 3 ayat
PATH Windows terdiri daripada System PATH (HKLM) diikuti User PATH (HKCU). Folder dalam System PATH sentiasa menang, walaupun folder yang sama ada di awal User PATH. Jangan guna `setx` (ia memotong nilai pada 1024 aksara dan mengembangkan `%VAR%`). Baca dan tulis nilai mentah melalui `Microsoft.Win32.Registry`, kekalkan jenis REG_SZ/REG_EXPAND_SZ, siarkan `WM_SETTINGCHANGE`, kemudian sahkan dalam proses baharu.

## Perkara penting
- **Lokasi:** `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` (System, perlu Administrator) dan `HKCU\Environment` (User).
- **Baca mentah:** `GetValue('Path', $null, 'DoNotExpandEnvironmentNames')`. Jika tidak, `%USERPROFILE%` dan `%JAVA_HOME%` dikembangkan dan rosak apabila ditulis semula.
- **Kekalkan jenis:** semak dengan `GetValueKind('Path')`. Gunakan REG_EXPAND_SZ jika ada `%VAR%`. Pemboleh ubah yang dirujuk (contohnya JAVA_HOME) sebaiknya REG_SZ.
- **Sandarkan dahulu:** `reg export` atau tulis nilai mentah ke fail teks.
- **Cari konflik:** `where.exe <arahan>` dan `Get-Command <arahan> -All`. Calon pertama menang. Fail tanpa sambungan dalam System32 (contohnya fail kosong bernama `pip`) boleh menenggelamkan `pip.exe`.
- **Alias WindowsApps** (`python.exe`, `python3.exe`) ialah AppExecLink (tag `0x8000001b`) yang membuka Microsoft Store. Matikan dalam *Settings > Apps > Advanced app settings > App execution aliases*.
- **Proses yang sedang berjalan tidak dikemas kini.** Selepas menghantar `WM_SETTINGCHANGE`, sahkan dengan skrip `.bat` yang dilancarkan melalui `explorer.exe`. Explorer sudah menerima nilai baharu, jadi proses itu tidak mewarisi PATH lama.

## Sumber asal
~~~text
$k=[Microsoft.Win32.Registry]::LocalMachine.OpenSubKey('SYSTEM\CurrentControlSet\Control\Session Manager\Environment',$true)
$raw=$k.GetValue('Path',$null,'DoNotExpandEnvironmentNames'); $kind=$k.GetValueKind('Path')
$k.SetValue('Path', $baharu, [Microsoft.Win32.RegistryValueKind]::ExpandString)

# WM_SETTINGCHANGE (SendMessageTimeout HWND_BROADCAST, 0x1A, "Environment")
# atau cara mudah: [Environment]::SetEnvironmentVariable('X','1','User'); ...('X',$null,'User')

Start-Process explorer.exe -ArgumentList '"C:\...\verify.bat"'   # semak dalam proses baharu
~~~

## Pautan berkaitan
- Nota harian: [[2026-11-29]]
- Digunakan dalam: [[Python MSYS2 tiada pip - guna py launcher]], [[Java 8 kekal default walaupun JDK 23 dipasang]]
- Berkait: [[php artisan serve tidak turunkan pembolehubah persekitaran (OPENSSL_CONF)]], [[Web Push Laravel di Windows (OPENSSL_CONF)]]
