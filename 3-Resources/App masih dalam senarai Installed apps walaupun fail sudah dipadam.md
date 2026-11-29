---
jenis: penyelesaian
topik: Windows, registry, penyelenggaraan komputer
dicipta: 2026-10-26
up: "[[PowerShell dan Windows]]"
---
# App masih dalam senarai Installed apps walaupun fail sudah dipadam

## Masalah
Folder game dipadam secara manual, tetapi app masih muncul dalam Settings > Apps > Installed apps dengan saiz besar (54 GB). Butang Uninstall gagal kerana lokasi pemasangan dikesan "salah".

## Punca
- Senarai Installed apps dibaca daripada kunci registry `...\CurrentVersion\Uninstall`, bukan daripada fail sebenar.
- Saiz yang dipaparkan ialah nilai `EstimatedSize` (dalam KB) yang ditulis oleh installer. Ia tidak dikira semula, jadi angka lama kekal walaupun fail sudah tiada.
- `UninstallString` menunjuk ke uninstaller yang sudah dipadam, jadi Uninstall gagal.
- Kesimpulan: ruang storan itu sebenarnya sudah lama dibebaskan.

## Penyelesaian
1. Cari entri dalam tiga lokasi registry (HKLM, HKLM WOW6432Node, HKCU) dan semak `InstallLocation`, `UninstallString`, `EstimatedSize`.
2. Sahkan folder `InstallLocation` memang tiada, dan scan cakera untuk sisa fail.
3. Backup kunci dengan `reg export` sebelum padam.
4. Padam kunci Uninstall yatim dan folder metadata kecil yang tinggal.
5. Servis/driver yatim dan kunci HKLM perlu PowerShell sebagai Administrator (`sc.exe delete <nama>`).

## Arahan yang berjaya
~~~text
reg export "HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\<NamaKunci>" "Backup\app.reg" /y
Remove-Item -LiteralPath 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\<NamaKunci>' -Recurse -Force
"{0:N1} GB" -f (<EstimatedSize>/1MB)   # tukar EstimatedSize (KB) ke GB
~~~

Lihat juga: [[Get-ItemProperty gagal Specified cast is not valid pada kunci Uninstall]], [[Audit dan pembersihan ruang cakera Windows]]

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Kes kedua (2026-11-29): entri NetBeans 23 tinggal dalam Apps & Features selepas folder dan uninstaller dipadam. Lihat [[Java 8 kekal default walaupun JDK 23 dipasang]].
