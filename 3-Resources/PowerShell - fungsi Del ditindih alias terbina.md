---
jenis: penyelesaian
topik: PowerShell
dicipta: 2026-10-26
up: "[[PowerShell dan Windows]]"
---
# PowerShell - fungsi Del ditindih alias terbina

## Masalah
Skrip pembersihan cakera mentakrifkan fungsi `Del` yang ada pengawal (tolak laluan sensitif) sebelum memadam. Bila dijalankan, folder gagal dipadam dan fail tunggal dipadam tanpa melalui pengawal:

~~~text
Del : Windows PowerShell is in NonInteractive mode. Read and Prompt functionality is not available.
FullyQualifiedErrorId : InvalidOperation,Microsoft.PowerShell.Commands.RemoveItemCommand
~~~

## Punca
`del` ialah alias terbina untuk `Remove-Item`. Dalam PowerShell, alias didahulukan berbanding fungsi, jadi panggilan `Del "laluan"` terus ke `Remove-Item` tanpa `-Recurse` dan tanpa pengawal. Folder pula meminta pengesahan, yang gagal dalam mod tidak interaktif.

## Penyelesaian
1. Namakan semula fungsi kepada nama yang tidak bertembung, ikut gaya Kata Kerja-Kata Nama (contoh `Remove-Safe`).
2. Semak nama dulu dengan `Get-Command NamaFungsi` sebelum guna; pastikan `CommandType` ialah `Function`, bukan `Alias`.
3. Jalankan semula skrip; item yang sudah tiada dilangkau dengan selamat.

## Arahan yang berjaya
~~~text
function Remove-Safe($path) {
    if ($path -match '(?i)FYP|SEM7|cert|sijil|result') { return }
    Remove-Item -LiteralPath $path -Recurse -Force -Confirm:$false -ErrorAction Stop
}
Get-Command Remove-Safe   # sahkan CommandType = Function
~~~

Nama lain yang perlu dielak kerana alias terbina: `del`, `rm`, `rd`, `cp`, `mv`, `ls`, `dir`, `cat`, `echo`, `sort`, `diff`.

Lihat juga: [[Audit dan pembersihan ruang cakera Windows]]

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
