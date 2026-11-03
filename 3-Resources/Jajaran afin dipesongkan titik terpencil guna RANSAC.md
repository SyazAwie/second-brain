---
jenis: penyelesaian
topik: OCR, imej, RANSAC
dicipta: 2026-11-03
up: "[[OCR dan AI Tempatan]]"
---
# Jajaran afin dipesongkan titik terpencil guna RANSAC

## Masalah
Menjajarkan imej templat borang kosong dengan imbasan menggunakan pasangan titik (perkataan bercetak yang sepadan) dan transformasi afin kuasa dua terkecil. Satu pasangan yang salah padan (titik terpencil besar) menyebabkan padanan tersasar, tetapi ralat median masih kecil, jadi padanan yang salah itu "lulus":

`Failed asserting that 6 is identical to 7.` (bilangan titik dalaman)

## Punca
1. Kuasa dua terkecil biasa memberi berat kepada semua titik, jadi satu titik terpencil yang jauh menarik padanan.
2. Membuang titik ber-ralat besar secara berulang tidak menolong. Titik baik tersingkir semasa padanan masih tersasar, dan tidak pernah dimasukkan semula.
3. RANSAC yang mencuba gabungan tiga titik **ikut tertib** dengan had cubaan menyebabkan semua cubaan mengandungi titik pertama. Jika titik itu terpencil, semua cubaan gagal.

## Penyelesaian
1. RANSAC: kira afin tepat daripada tiga titik, dan kira titik dalaman dalam toleransi tetap. Pilih yang paling banyak titik dalaman.
2. Bila gabungan terlalu banyak, ambil sampel tiga titik secara rawak dengan **benih tetap** (LCG sendiri) supaya hasil sama setiap kali.
3. Perhalusi dengan kuasa dua terkecil atas titik dalaman, dan nilai semula semua titik pada setiap lelaran.
4. Uji dengan titik terpencil sintetik pada indeks pertama dan kedua, bukan hanya data sebenar yang bersih.

## Arahan yang berjaya
~~~text
php artisan test --filter=BezaTemplatTest
~~~
