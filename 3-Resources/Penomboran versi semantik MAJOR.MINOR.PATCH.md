---
jenis: sumber
topik: pengurusan keluaran, versi
dicipta: 2026-12-01
up: "[[Laravel]]"
---
# Penomboran versi semantik MAJOR.MINOR.PATCH

## Ringkasan dalam 3 ayat
Versi semantik menulis nombor versi sebagai `MAJOR.MINOR.PATCH`, dan nombor yang dinaikkan memberitahu jenis perubahan. PATCH untuk pembetulan pepijat sahaja, MINOR untuk ciri baharu yang masih serasi (naik taraf biasa), dan MAJOR untuk perubahan besar yang memecahkan keserasian. Bila tarikh keluaran dan skop belum pasti (contohnya menunggu maklum balas ujian pengguna), pilih nombor MINOR seterusnya dan simpan nombor PATCH untuk hotfix kecemasan.

## Perkara penting
- **PATCH (1.1.0 → 1.1.1):** pembetulan sahaja, tiada ciri baharu. Sesuai untuk hotfix semasa tempoh ujian.
- **MINOR (1.1.x → 1.2.0):** ciri baharu + pembetulan; naik taraf dari versi sebelumnya masih boleh dibuat dengan skrip biasa. PATCH kembali ke 0.
- **MAJOR (1.x → 2.0.0):** reka semula modul utama, skema banyak berubah, atau naik taraf perlukan migrasi data besar.
- Simpan versi di **satu tempat dalam kod** (cth. `config/app.php` `'versi' => '1.1.0'` dalam Laravel), bukan dalam `.env`, supaya versi yang dipaparkan sentiasa sepadan dengan kod yang dipasang. Skrip binaan pakej patut membaca atau menyemak nilai yang sama supaya nama zip tidak berbeza.
- Paparkan versi di tempat yang mudah dilihat (footer halaman log masuk, bawah sidebar) supaya pengguna dan penyokong teknikal tahu versi yang sedang digunakan. Untuk sistem dalaman tersuai, risiko mendedahkan versi rendah kerana tiada senarai CVE awam untuk versi itu (berbeza dengan versi Apache/PHP yang patut disorok).
- Elakkan akhiran seperti `-uat` dalam keluaran rasmi jika skrip binaan dan dokumen mengharapkan format `X.Y.Z` sahaja.

## Sumber asal
- https://semver.org/
- Projek: [[DMS PKINK - Sistem Arkib Digital]] (keputusan 2026-12-01: keluaran selepas ujian staf = v1.2.0)

## Berkaitan
- Nota harian: [[2026-12-01]]
