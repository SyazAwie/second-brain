---
jenis: sumber
topik: Windows, Startup, registry, prestasi
up: "[[PowerShell dan Windows]]"
dicipta: 2026-11-29
---
# Matikan aplikasi Startup Windows melalui registry StartupApproved

## Ringkasan dalam 3 ayat
Butang **Disable** dalam Task Manager → Startup apps tidak memadam entri `Run`, tetapi menulis nilai ke kunci `StartupApproved`. Nilai binari yang bermula dengan `03` bermaksud dimatikan, `02` dihidupkan, diikuti cap masa FILETIME 8 bait. Cara ini boleh diskrip dan diterbalikkan semula melalui Task Manager.

## Perkara penting
- Kunci: `HKCU|HKLM:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run` (`Run32` untuk entri WOW6432Node) dan `\StartupFolder` untuk pintasan dalam folder Startup.
- Nama nilai mesti sama dengan nama entri `Run` atau nama fail `.lnk`.
- Sebelum mematikan, semak dahulu kebergantungan. Contohnya OneDrive perlu kekal jika Desktop, Documents dan Pictures di-backup ke OneDrive (semak `[Environment]::GetFolderPath('Desktop')`).
- Servis yang tak perlu hidup sendiri: `Set-Service <nama> -StartupType Manual` (perlu admin). Sediakan pintasan untuk menghidupkannya bila perlu (`Start-Process powershell -Verb RunAs ... Start-Service`).
- Tugasan berjadual yang menunjuk ke fail yang sudah tiada dalam AppData patut dibuang. Ia berisiko jika ada perisian lain meletakkan fail dengan nama sama di laluan itu.
- Semak perisian kawalan jauh yang mendengar pada semua rangkaian: `Get-NetTCPConnection -State Listen` dan peraturan firewall masuk.

~~~powershell
$nilai = [byte[]](@(3,0,0,0) + [BitConverter]::GetBytes([DateTime]::Now.ToFileTime()))
Set-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run' -Name 'Adobe Acrobat Synchronizer' -Value $nilai -Type Binary
~~~

## Sumber asal
- Sesi Claude Code 29 Nov 2026 (pembersihan Startup laptop LOQ)
- Berkait: [[Spesifikasi laptop Lenovo LOQ 15IAX9]]
