---
jenis: penyelesaian
topik: PowerShell, PHP
dicipta: 2026-11-17
up: "[[PowerShell dan Windows]]"
---
# Set-Content utf8 PowerShell 5.1 menambah BOM pada fail PHP

## Masalah
Selepas menggantikan teks dalam fail PHP dengan `(Get-Content -Raw).Replace(...) | Set-Content -Encoding utf8`, fail itu bermula dengan bait `EF BB BF` (BOM). BOM sebelum `<?php` dikeluarkan sebagai output, dan boleh merosakkan header HTTP atau `declare(strict_types=1)`.

## Punca
Dalam Windows PowerShell 5.1, `-Encoding utf8` bermaksud **UTF-8 dengan BOM**. Pengekodan tanpa BOM hanya wujud dalam PowerShell 7 (`utf8NoBOM`).

## Penyelesaian
1. Semak tiga bait pertama fail. Jika `EF BB BF`, buang.
2. Untuk menulis fail kod dari PowerShell 5.1, guna .NET dengan `UTF8Encoding($false)`.
3. Berulang 2026-12-06 (ujian "matikan pembetulan seketika" dengan `Get-Content -Raw` + `-replace` + `Set-Content -Encoding utf8`): BOM DAN mojibake (`·` jadi `Â·`) sekali gus. Untuk perubahan sementara pada fail kod, guna alat sunting teks atau `git stash`/`git checkout -- fail`, bukan kitaran Get-Content/Set-Content.

## Arahan yang berjaya
~~~text
$b = [IO.File]::ReadAllBytes($p); if ($b[0] -eq 0xEF) { [IO.File]::WriteAllBytes($p, $b[3..($b.Length-1)]) }
[IO.File]::WriteAllText($p, $teks, (New-Object Text.UTF8Encoding $false))
~~~

Berkait: [[PowerShell 5.1 merosakkan aksara UTF-8 (mojibake)]]

## Berkaitan
- Hab: [[PowerShell dan Windows]]
- Nota harian: [[2026-11-17]]
