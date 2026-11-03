---
jenis: penyelesaian
topik: Windows Defender, PHP
dicipta: 2026-11-03
up: "[[PowerShell dan Windows]]"
---
# Windows Defender MpCmdRun gagal dari PHP sehingga semua fail dianggap virus

## Masalah
Sistem Laravel mengimbas setiap fail muat naik dengan `MpCmdRun.exe -Scan -ScanType 3 -File <fail>`. Bila sistem dijalankan melalui `php artisan serve`, SETIAP muat naik ditolak sebagai "mengandungi virus", termasuk PDF yang bersih. Output sebenar MpCmdRun:

~~~text
CmdTool: Failed with hr = 0x80508023
autoInitMpCmdRun.Initialize failed with 0x800700a1
~~~

## Punca
1. Kod keluar **2** daripada MpCmdRun bermaksud "ancaman ditemui" ATAU "imbasan gagal". Kod lama menganggap kod 2 sentiasa virus.
2. `php artisan serve` hanya mewariskan sebahagian pemboleh ubah persekitaran kepada proses anak. Tanpa `ALLUSERSPROFILE` (dan beberapa pemboleh ubah sistem lain), MpCmdRun gagal dimulakan (0x800700a1).

## Penyelesaian
1. Kod 2 hanya dikira ancaman jika output melaporkannya: padan `Threat information`, `found [1-9] threats` atau baris `Threat :`. Jika output mengandungi `found no threats` atau `CmdTool: Failed`, ia bukan virus; anggap "tidak dapat diimbas" (dibenarkan dengan amaran, atau ditolak jika antivirus diwajibkan).
2. Bekalkan persekitaran secara eksplisit kepada Symfony Process: `SystemRoot`, `windir`, `ProgramData`, `ALLUSERSPROFILE`, `ProgramFiles`, `TEMP`, `TMP`.
3. Log amaran setiap kali imbasan tidak dapat dibuat supaya kegagalan tidak senyap.

## Arahan yang berjaya
~~~text
$persekitaran = [
    'SystemRoot' => getenv('SystemRoot') ?: 'C:\\Windows',
    'ALLUSERSPROFILE' => getenv('ALLUSERSPROFILE') ?: 'C:\\ProgramData',
    'ProgramData' => ..., 'ProgramFiles' => ..., 'windir' => ..., 'TEMP' => ..., 'TMP' => ...,
];
new Process([$mpcmdrun, '-Scan', '-ScanType', '3', '-File', $fail, '-DisableRemediation'], null, $persekitaran);
~~~
Uji dengan fail EICAR untuk memastikan ancaman sebenar masih dikesan.
