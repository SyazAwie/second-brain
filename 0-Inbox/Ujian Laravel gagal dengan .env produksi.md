---
jenis: penyelesaian
topik: Laravel, ujian perisian, Docker
dicipta: 2026-12-06
up: "[[Ujian Perisian]]"
---
# Ujian Laravel gagal dengan .env produksi

## Masalah
Suite lulus di komputer pembangun, tetapi dalam kontena Docker (yang menyalin `.env.example` produksi) 139 ujian gagal dan 29 ralat. Kebanyakan permintaan admin dialihkan ke `/profil#dua-faktor`.

## Punca
`phpunit.xml` hanya menetapkan sebahagian pemboleh ubah. Kunci lain (contohnya `DUA_FAKTOR_WAJIB`, `SANDARAN_MASA`, `MAIL_FROM_ADDRESS`) dibaca daripada `.env` mesin itu. `.env` pembangun tidak menetapkannya, jadi lalai kod digunakan; `.env` produksi menghidupkannya. Ujian bergantung pada mesin, bukan pada kod.

## Penyelesaian
1. Ulang keadaan kontena di komputer sendiri: Laravel memuat `.env.testing` (jika wujud) menggantikan `.env` semasa ujian. Cipta salinan sementara daripada `.env.example`, jalankan suite, kemudian padam (fail ini mungkin tidak diabaikan oleh git).
2. Kunci tetapan yang dianggap oleh ujian dalam `phpunit.xml` dengan `force="true"`, supaya `.env` mana-mana mesin tidak boleh menukarnya.
3. Ujian yang memerlukan tetapan dihidupkan menetapkannya sendiri dengan `config([...])`.

## Arahan yang berjaya
~~~text
<env name="DUA_FAKTOR_WAJIB" value="false" force="true"/>
<env name="ANTIVIRUS_WAJIB" value="false" force="true"/>
<env name="SESSION_SECURE_COOKIE" value="false" force="true"/>
<env name="APP_URL" value="http://localhost" force="true"/>
~~~

## Pautan berkaitan
- Berkait: [[Fail keadaan sebenar bocor ke dalam ujian Laravel]], [[Uji import SQL pada versi MariaDB tepat dengan Docker]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-06]]
