---
jenis: sumber
topik: PowerShell, Windows
dicipta: 2026-11-01
up: "[[Laman Utama]]"
---
# PowerShell dan Windows

## Ringkasan dalam 3 ayat
Windows PowerShell 5.1 ialah shell lalai di komputer kerja ini, dan banyak masalah berpunca daripada cara ia menghantar argumen kepada program luar serta alias terbinanya. Nota ini ialah indeks kepada masalah PowerShell, Git Bash dan penyelenggaraan Windows yang pernah diselesaikan. Pengajaran berulang: untuk kod yang ada petikan, tulis ke fail skrip dan jalankan fail itu.

## Perkara penting
- **PowerShell 5.1: petikan dan argumen**
  - [[Mesej git commit rosak dalam PowerShell 5.1]]
  - [[php -r gagal dalam PowerShell 5.1 kerana petikan berganda dibuang]]
  - [[Laravel tinker --execute tiada output dalam PowerShell]]
  - [[php artisan tinker tergantung bila diberi fail skrip]]
- **Skrip PowerShell**
  - [[PowerShell - fungsi Del ditindih alias terbina]]
  - [[PowerShell env kosong membuang pemboleh ubah dan withServerVariables kekal dalam ujian Laravel]]
  - [[Get-ItemProperty gagal Specified cast is not valid pada kunci Uninstall]]
- **Pemboleh ubah persekitaran Windows**
  - [[Web Push Laravel di Windows (OPENSSL_CONF)]]
  - [[php artisan serve tidak turunkan pembolehubah persekitaran (OPENSSL_CONF)]]
- **Git Bash dan Task Scheduler**
  - [[Task Scheduler Laravel dari Claude Code (Git Bash)]]
  - [[Worker queue Laravel di Windows - tugas log masuk dan kunci tersangkut]]: `Register-ScheduledTask` tanpa hak pentadbir.
- **Penyelenggaraan komputer**
  - [[App masih dalam senarai Installed apps walaupun fail sudah dipadam]]
  - [[Audit dan pembersihan ruang cakera Windows]]
- **Skrip dan fail (2026-11-02)**
  - [[Set-Location gagal senyap menyebabkan arahan berjalan dalam folder salah]]: guna `-ErrorAction Stop` dan laluan penuh.
  - [[PowerShell 5.1 merosakkan aksara UTF-8 (mojibake)]]
  - [[SHA256SUMS dengan CRLF gagal disemak sha256sum di Linux]]
  - [[Windows Defender MpCmdRun gagal dari PHP sehingga semua fail dianggap virus]]
- **JSON dan XAMPP (2026-11-09)**
  - [[PowerShell 5.1 ConvertFrom-Json papar System.Object untuk tatasusunan JSON]]: guna `--jq` atau balut dalam kurungan.
  - [[XAMPP MariaDB tersangkut kerana multi-master.info rosak]]: 504 walaupun `mysqld` hidup.
- **Skrip, terminal dan rangkaian (2026-11-16 hingga 19)**
  - [[Internet hotspot WiFi perlahan - diagnosis dari laptop Windows]]
  - [[artisan test filter dengan paip gagal dalam PowerShell (php bat Herd)]]
  - [[Set-Content utf8 PowerShell 5.1 menambah BOM pada fail PHP]]
  - [[sapi_windows_set_ctrl_handler untuk Ctrl+C dalam PHP CLI Windows]]
  - [[Prompt tersembunyi artisan di Windows tidak boleh dipaip]]
  - [[PowerShell 5.1 membuang argumen rentetan kosong kepada program luar]]
  - [[php artisan serve tidak meneruskan pemboleh ubah DB ke pelayan]]
- **XAMPP (2026-11-23)**
  - [[XAMPP MariaDB gagal start kerana jadual sistem mysql.db rosak]]: log berhenti tanpa ERROR, jalankan `mysqld --console`.
- **Pendrive, PATH dan Java (2026-11-29)**
  - [[Pendrive USB hilang dengan Disk Event 51]]
  - [[Padam selamat dan format pendrive dengan diskpart clean all]]
  - [[Ubah PATH Windows dengan selamat melalui registry]]: System PATH menang atas User PATH; jangan guna `setx`.
  - [[Python MSYS2 tiada pip - guna py launcher]]: `python`/`python3`/`pip` kini Python 3.10.
  - [[Java 8 kekal default walaupun JDK 23 dipasang]]: JAVA_HOME bertanda petik; uninstall Java 8 dengan msiexec.
  - [[Spesifikasi laptop Lenovo LOQ 15IAX9]]: termasuk slot SSD kedua (M.2 2280) untuk upgrade storan.
- **Automasi dan tetapan Windows (2026-11-29)**
  - [[Kawal tetapan Windows dari PowerShell melalui Add-Type CSharp]]
  - [[Matikan aplikasi Startup Windows melalui registry StartupApproved]]
  - [[Menu klik kanan tersuai Windows tanpa admin]]
  - [[Tetapan prestasi penuh laptop gaming Windows (GPU, HAGS, mod kuasa)]]
  - [[Baca bateri peranti Bluetooth dari PowerShell]]
  - [[Ikon taskbar tersuai dengan PowerShell NotifyIcon]]
  - [[Aplikasi tray PowerShell hilang selepas dilancarkan dari terminal]]
  - [[Tesseract gagal dalam skrip PowerShell 5.1 kerana stderr dianggap ralat]]
- **Pendrive (2026-12-02)**
  - [[Android TV cipta folder telefon pada pendrive]]: folder kosong gaya telefon; semak dahulu, kemudian padam dengan `-LiteralPath`.
- **Kuasa laptop dan Docker (2026-12-03 hingga 06)**
  - [[Elak laptop Windows sleep semasa hos sistem melalui terowong]]
  - [[PowerShell 5.1 merosakkan petikan dalam arahan docker exec]]
- Lihat juga: [[Laravel]], [[Pangkalan Data MySQL dan MariaDB]], [[Claude Code dan Second Brain]] (hook, MCP, PSREF)

## Sumber asal
- https://learn.microsoft.com/powershell
