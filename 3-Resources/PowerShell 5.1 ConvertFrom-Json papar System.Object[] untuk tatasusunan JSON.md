---
jenis: penyelesaian
topik: PowerShell, JSON, gh
dicipta: 2026-11-09
up: "[[PowerShell dan Windows]]"
---
# PowerShell 5.1 ConvertFrom-Json papar System.Object[] untuk tatasusunan JSON

Berkaitan: [[PowerShell dan Windows]] · [[2026-11-09]]

## Masalah
Senaraikan repo GitHub dengan `gh repo list ... --json ... | ConvertFrom-Json | ForEach-Object { ... }` dalam Windows PowerShell 5.1. Output hanya satu baris:

~~~text
System.Object[] | System.Object[] | System.Object[] | fork=System.Object[] | ...
~~~

## Punca
Dalam PowerShell 5.1, `ConvertFrom-Json` menghantar keseluruhan tatasusunan JSON sebagai **satu objek** ke pipeline, bukan satu demi satu. `ForEach-Object` hanya berjalan sekali, dan `$_.name` memulangkan tatasusunan semua nama, yang dipaparkan sebagai `System.Object[]`. PowerShell 7 tidak mempunyai masalah ini.

## Penyelesaian
1. Paling mudah: biar `gh` sendiri yang memformat output dengan `--jq` (atau `--template`) dan elakkan `ConvertFrom-Json`.
2. Jika mesti guna PowerShell 5.1: balut dalam kurungan supaya tatasusunan dibuka, `(... | ConvertFrom-Json) | ForEach-Object { ... }`.
3. Atau guna PowerShell 7 (`pwsh`).

## Arahan yang berjaya
~~~text
gh repo list SyazAwie --limit 200 --json name,visibility,primaryLanguage,createdAt,pushedAt,description --jq '.[] | "\(.name) | \(.visibility) | \(.primaryLanguage.name // "-") | \(.createdAt[:10]) | \(.pushedAt[:10]) | \(.description // "")"'
~~~
