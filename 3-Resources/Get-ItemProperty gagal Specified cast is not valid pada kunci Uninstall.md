---
jenis: penyelesaian
topik: PowerShell, registry
dicipta: 2026-10-26
up: "[[PowerShell dan Windows]]"
---
# Get-ItemProperty gagal Specified cast is not valid pada kunci Uninstall

## Masalah
Menyenaraikan app yang dipasang dengan wildcard pada registry gagal sepenuhnya:

~~~text
Get-ItemProperty : Specified cast is not valid.
FullyQualifiedErrorId : System.InvalidCastException,Microsoft.PowerShell.Commands.GetItemPropertyCommand
~~~

`-ErrorAction SilentlyContinue` tidak membantu; tiada output langsung.

## Punca
Sekurang-kurangnya satu kunci di bawah `...\CurrentVersion\Uninstall` ada nilai registry yang rosak atau jenis data luar biasa. Bila `Get-ItemProperty` dipanggil dengan wildcard (`Uninstall\*`), satu kunci rosak menghentikan keseluruhan arahan.

## Penyelesaian
1. Senaraikan kunci dengan `Get-ChildItem` dahulu.
2. Baca setiap kunci secara berasingan dengan `Get-ItemProperty -LiteralPath`, dibalut `try/catch` dan `-ErrorAction Stop`.
3. Kunci yang rosak dilangkau; yang lain dibaca seperti biasa.

## Arahan yang berjaya
~~~text
$roots = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall',
         'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall',
         'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall'
foreach ($r in $roots) { foreach ($k in (Get-ChildItem $r -ErrorAction SilentlyContinue)) {
  try { $p = Get-ItemProperty -LiteralPath $k.PSPath -ErrorAction Stop
        if ($p.DisplayName) { [pscustomobject]@{Nama=$p.DisplayName; SaizMB=[math]::Round(($p.EstimatedSize -as [double])/1024)} } }
  catch {} } }
~~~

Lihat juga: [[App masih dalam senarai Installed apps walaupun fail sudah dipadam]]

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Berkait: [[Audit dan pembersihan ruang cakera Windows]]
- Ditemui lagi (2026-11-29) pada kunci Uninstall NetBeans 23. Gunakan `[Microsoft.Win32.Registry]::LocalMachine.OpenSubKey(...).GetValue('DisplayName')` dan `DeleteSubKeyTree`. Lihat [[Java 8 kekal default walaupun JDK 23 dipasang]].
