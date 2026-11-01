---
jenis: penyelesaian
dicipta: 2026-11-01
topik: Laravel, queue, Windows, Task Scheduler
up: "[[Laravel]]"
---
# Worker queue Laravel di Windows - tugas log masuk dan kunci tersangkut

## Masalah
1. Mencipta tugas Task Scheduler yang memulakan `php artisan queue:work` setiap kali log masuk Windows gagal:
   `schtasks /Create ... /SC ONLOGON` → `ERROR: Access is denied.`
2. Bila worker dibunuh di tengah kerja (Task ditamatkan, log keluar), kerja itu tersangkut "sedang diproses" sehingga had masa kerja (~11 minit) walaupun sistem sudah ada sandaran "proses segerak bila worker mati".
3. (Kecil) Pendengar acara `Looping` yang memulangkan `false` menghentikan worker secara senyap.

## Punca
1. `schtasks /SC ONLOGON` memerlukan hak pentadbir, walaupun untuk akaun sendiri.
2. Fail kunci tuntutan hanya dinilai ikut umur fail, jadi kunci milik proses yang sudah mati masih dianggap sah. Degupan worker juga dipercayai selagi "sibuk" belum melebihi had masa kerja.
3. Laravel `Worker::daemonShouldRun()` menggunakan `events->until(new Looping(...)) === false` untuk menjeda worker. Pendengar ringkas `fn () => $syarat && fungsi()` memulangkan `false` bila fungsi itu `void`.

## Penyelesaian
1. Guna `Register-ScheduledTask` dengan pencetus log masuk untuk akaun sendiri (tidak perlu pentadbir). Tetapkan `ExecutionTimeLimit 0`, kerana Windows menghentikan tugas selepas 3 hari secara lalai.
2. Tulis PID pemilik ke dalam fail kunci dan dalam fail degupan. Semak sama ada proses itu masih wujud (`tasklist /FI "PID eq N"` di Windows). Kunci milik proses yang mati diambil alih serta-merta.
3. Pendengar worker ditulis sebagai blok `function (...): void { if (...) {...} }`, tidak pernah memulangkan nilai.
4. Tulis fail degupan secara atomik (fail sementara + `rename`), supaya pembaca tidak melihat fail separuh ditulis dan menyangka worker mati.
5. Skrip `.cmd` yang berulang (`:ulang ... goto ulang`) memulakan semula worker selepas `queue:restart` atau ranap. Simpan `.cmd` dengan CRLF (`*.cmd text eol=crlf` dalam `.gitattributes`).

## Arahan yang berjaya
~~~text
$t = New-ScheduledTaskAction -Execute 'conhost.exe' -Argument '--headless C:\laluan\projek\skrip\worker-ocr.cmd C:\laluan\php.exe'
$p = New-ScheduledTaskTrigger -AtLogOn -User "$env:USERDOMAIN\$env:USERNAME"
$s = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -ExecutionTimeLimit ([TimeSpan]::Zero) -MultipleInstances IgnoreNew
Register-ScheduledTask -TaskName 'Nama Tugas Worker' -Action $t -Trigger $p -Settings $s
Start-ScheduledTask -TaskName 'Nama Tugas Worker'

tasklist /FI "PID eq 1234" /NH /FO CSV     (semak proses masih hidup)
~~~
