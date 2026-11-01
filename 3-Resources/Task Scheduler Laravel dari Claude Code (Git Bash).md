---
jenis: penyelesaian
topik: Windows, Task Scheduler, Git Bash, Laravel
dicipta: 2026-10-27
up: "[[PowerShell dan Windows]]"
---
# Task Scheduler Laravel dari Claude Code (Git Bash)

## Masalah
Mahu jalankan `php artisan schedule:run` setiap minit melalui Windows Task Scheduler (untuk sandaran harian dan pembersihan fail). Arahan `schtasks` gagal:

~~~text
ERROR: Invalid argument/option - 'C:/Program Files/Git/Create'.
~~~

Selepas itu, arahan PowerShell yang ditampal dalam tetingkap PowerShell biasa juga gagal:

~~~text
Missing expression after unary operator '!'.
~~~

## Punca
- Awalan `!` dalam Claude Code menjalankan arahan dalam **Git Bash**. Git Bash (MSYS) menukar argumen yang bermula dengan `/` (cth. `/Create`) kepada laluan folder Git.
- `!` hanya bermakna dalam prompt Claude Code. Dalam tetingkap PowerShell biasa, ia dibaca sebagai operator, dan teks dalam tanda petik `'...'` hanya dipaparkan semula, tidak dijalankan.
- Tugas yang dicipta melalui `schtasks` secara lalai **tidak berjalan semasa laptop guna bateri**.

## Penyelesaian
1. Dalam prompt Claude Code (Git Bash), letak `MSYS_NO_PATHCONV=1` di depan `schtasks`.
2. Guna `conhost.exe --headless` supaya tiada tetingkap konsol muncul setiap minit (laluan tanpa ruang kosong).
3. Matikan syarat bateri melalui PowerShell (`Get-ScheduledTask` / `Set-ScheduledTask`).
4. Semak dengan `schtasks /Query ... /V /FO LIST`: **Last Result: 0** bermaksud berjaya.

## Arahan yang berjaya
~~~text
# Prompt Claude Code (Git Bash)
! MSYS_NO_PATHCONV=1 schtasks /Create /TN "DMS PKINK Penjadual" /SC MINUTE /MO 1 /F /TR 'conhost.exe --headless C:\Users\NAMA\.config\herd\bin\php83\php.exe C:\laluan\projek\artisan schedule:run'

# Tetingkap PowerShell biasa (tanpa !)
$t = Get-ScheduledTask -TaskName "DMS PKINK Penjadual"; $t.Settings.DisallowStartIfOnBatteries = $false; $t.Settings.StopIfGoingOnBatteries = $false; Set-ScheduledTask -InputObject $t | Out-Null
schtasks /Query /TN "DMS PKINK Penjadual" /V /FO LIST | Select-String "Status","Last Run Time","Last Result","Next Run Time"
~~~

Berkaitan: [[DMS PKINK - Sistem Arkib Digital]], [[Paginasi Laravel Rosak dalam Projek Bootstrap]]

## Pautan berkaitan
- Nota harian: [[2026-10-27]]
- Berkait: [[Sandaran tahan ransomware (simpanan bertingkat dan luar talian)]], [[Pindah laman Netlify dengan fungsi berjadual ke cPanel]]
