---
jenis: penyelesaian
topik: Linux, CRLF, sha256sum
dicipta: 2026-11-02
up: "[[PowerShell dan Windows]]"
---
# SHA256SUMS dengan CRLF gagal disemak sha256sum di Linux

## Masalah
Fail `SHA256SUMS.txt` yang dijana oleh skrip Python di Windows tidak boleh disemak dengan `sha256sum -c`:

~~~text
sha256sum: 'pakej.zip'$'\r': No such file or directory
pakej.zip: FAILED open or read
~~~

## Punca
`Path.write_text()` dalam Python di Windows menukar `\n` kepada `\r\n`. `sha256sum` menganggap `\r` sebahagian daripada nama fail.

## Penyelesaian
1. Tulis fail checksum sebagai bait dengan hujung baris LF.
2. Sahkan dengan `sha256sum -c SHA256SUMS.txt` (Git Bash di Windows juga boleh).
3. Semak hujung baris dengan `od -c fail | tail` (mesti `\n`, bukan `\r \n`).

## Arahan yang berjaya
~~~text
(folder / 'SHA256SUMS.txt').write_bytes(f'{hash}  {nama_zip}\n'.encode('utf-8'))
sha256sum -c SHA256SUMS.txt   ->   pakej.zip: OK
~~~
Nota: semasa menyemak CR dalam banyak fail, jangan guna `grep -c $'\r'` di dalam `"$( )"` (petikan boleh mengelirukan); guna `tr -cd '\r' < fail | wc -c`.

Berkaitan: [[Pakej pemasangan Laravel yang bersih untuk pelanggan]]
