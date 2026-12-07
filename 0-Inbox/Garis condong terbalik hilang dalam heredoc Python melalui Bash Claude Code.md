---
jenis: penyelesaian
topik: Claude Code, Python, Bash, PHP
dicipta: 2026-12-07
up: "[[Claude Code dan Second Brain]]"
---
# Garis condong terbalik hilang dalam heredoc Python melalui Bash Claude Code

## Masalah
Skrip Python ringkas (dalam heredoc `<<'EOF'`) digunakan untuk menggantikan teks dalam fail PHP. Rentetan yang mengandungi namespace PHP seperti `use App\Notifications\...` gagal dengan:
`SyntaxError: (unicode error) 'unicodeescape' codec can't decode bytes ... malformed \N character escape`.
Menggandakan garis condong (`App\\Notifications`) juga gagal kerana garis condong berganda menjadi satu sebelum sampai kepada Python.

## Punca
`\N{...}` ialah urutan escape dalam rentetan Python biasa. Teks yang dihantar melalui alat Bash juga boleh kehilangan garis condong berganda, jadi rentetan bukan raw dengan namespace PHP mudah rosak.

## Penyelesaian
1. Untuk perubahan yang mengandungi namespace PHP (`App\...`), gunakan alat Edit, bukan skrip Python.
2. Jika perlu guna Python, letakkan SEMUA rentetan yang mengandungi garis condong dalam rentetan raw (`r"..."`), termasuk rentetan gantian.
3. Elakkan `sed` dengan garis condong pada fail CRLF; padanan boleh gagal tanpa ralat.

## Arahan yang berjaya
~~~python
s = s.replace(r"use App\Models\User;", r"use App\Models\User;" + "\n" + r"use App\Rules\EmelRasmi;")
~~~

## Berkaitan
- Hab: [[Claude Code dan Second Brain]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-07]]
