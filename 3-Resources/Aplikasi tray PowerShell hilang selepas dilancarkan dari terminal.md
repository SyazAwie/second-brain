---
jenis: penyelesaian
topik: PowerShell, Windows, tray, Claude Code
dicipta: 2026-11-29
up: "[[PowerShell dan Windows]]"
---
# Aplikasi tray PowerShell hilang selepas dilancarkan dari terminal

## Masalah
Aplikasi ikon taskbar (skrip PowerShell + WinForms `NotifyIcon`) berjalan elok semasa diuji, tetapi beberapa minit kemudian ikonnya hilang. `ralat.log` kosong. Event log hanya menunjukkan enjin PowerShell bermula (ID 400) tanpa event berhenti (ID 403), dan tiada event `Application Error`. Ini bermakna proses dibunuh dari luar, bukan ranap.

## Punca
Kemungkinan besar (tidak disahkan 100%): skrip dilancarkan terus dengan `Start-Process powershell.exe` dari sesi terminal Claude Code. Bila sesi shell itu ditutup atau dikitar semula, proses anaknya turut dibunuh. Aplikasi lain yang dilancarkan melalui `wscript.exe` + fail `.vbs` (`WScript.Shell.Run`) tidak terjejas.

## Penyelesaian
1. Sentiasa lancarkan aplikasi latar belakang melalui pelancar `.vbs`. Cara ini sama seperti pintasan dalam folder Startup.
2. Tambah log kitaran hayat (`mula` / `tamat`) dan `Application.add_ThreadException` supaya punca kematian boleh dikesan lain kali.
3. Sahkan dalam **panggilan terminal berasingan** bahawa PID masih hidup selepas sesi pelancar tamat.

## Arahan yang berjaya
~~~powershell
# Lancar melalui wscript (tiada tetingkap, tidak terikat dengan terminal)
Start-Process wscript.exe -ArgumentList '"C:\Users\syazw\Scripts\PembantuLaptop\senyap.vbs"','"C:\Users\syazw\Scripts\PembantuLaptop\pembantu-laptop.ps1"'

# Cari bila skrip bermula/berhenti
Get-WinEvent -FilterHashtable @{LogName='Windows PowerShell'; Id=400,403} |
  Where-Object Message -match 'pembantu-laptop\.ps1'
~~~

Berkait: [[Ikon taskbar tersuai dengan PowerShell NotifyIcon]]
