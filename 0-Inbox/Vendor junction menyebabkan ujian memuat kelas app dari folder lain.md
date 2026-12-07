---
jenis: penyelesaian
topik: Laravel, Composer, PHPUnit, Windows
dicipta: 2026-12-07
up: "[[Laravel]]"
---
# Vendor junction menyebabkan ujian memuat kelas app dari folder lain

## Masalah
Untuk menguji hasil gabungan dua cawangan tanpa memasang semula pakej, kod dieksport (`git archive`) ke folder sementara dan folder `vendor` dipautkan dengan junction Windows (`mklink /J vendor <worktree lain>\vendor`). Ujian yang sepatutnya lulus gagal dengan banyak (49) ralat, seolah-olah kod gabungan rosak.

## Punca
Autoloader Composer (`vendor/composer/autoload_*.php`) mengira laluan projek daripada `__DIR__` folder vendor. Melalui junction, `__DIR__` ialah laluan SEBENAR (folder sasaran), jadi kelas `App\...` dimuatkan dari folder `app/` projek asal, bukan dari kod yang dieksport. Ujian menguji kod lain.

## Penyelesaian
1. Jangan pautkan `vendor` dengan junction atau symlink untuk menguji salinan kod.
2. Salin folder `vendor` sebenar (lebih perlahan, tetapi betul), atau jalankan `composer install` dalam folder salinan.
3. Bandingkan dengan menjalankan ujian yang sama pada salinan cawangan utama dalam persediaan yang sama: jika ia juga gagal, puncanya persediaan, bukan kod.

## Arahan yang berjaya
~~~bash
T=$(git merge-tree --write-tree origin/main cawangan-saya)
git archive "$T" | tar -x -C /lokasi/salinan
cp -r vendor /lokasi/salinan/vendor     # salinan sebenar, bukan mklink /J
~~~

## Berkaitan
- Hab: [[Laravel]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-07]]
