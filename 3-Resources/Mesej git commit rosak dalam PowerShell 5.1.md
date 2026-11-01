---
jenis: penyelesaian
topik: PowerShell, git
dicipta: 2026-10-26
up: "[[PowerShell dan Windows]]"
---
# Mesej git commit rosak dalam PowerShell 5.1

## Masalah
`git commit -m @'...'@` dalam Windows PowerShell 5.1 gagal apabila mesej mengandungi tanda petikan berganda (`"`). Git menganggap potongan mesej sebagai nama fail:

`error: pathspec '...' did not match any file(s) known to git`

## Punca
PowerShell 5.1 tidak meng-escape `"` dengan betul semasa menghantar argumen kepada program luar (native), jadi mesej dipecahkan kepada beberapa argumen.

## Penyelesaian
1. Jangan hantar mesej berpetikan sebagai argumen `-m` dalam PowerShell 5.1.
2. Guna Git Bash dengan heredoc dan `git commit -F -` (mesej dibaca daripada stdin).
3. Alternatif: tulis mesej ke fail dan guna `git commit -F fail.txt`.

## Arahan yang berjaya
~~~text
git commit -F - <<'EOF'
Tajuk commit dengan "petikan"

Badan mesej.
EOF
~~~

Lihat juga: [[php -r gagal dalam PowerShell 5.1 kerana petikan berganda dibuang]] (punca yang sama, gejala berbeza)

## Pautan berkaitan
- Nota harian: [[2026-10-26]], [[2026-10-28]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Laravel tinker --execute tiada output dalam PowerShell]]
