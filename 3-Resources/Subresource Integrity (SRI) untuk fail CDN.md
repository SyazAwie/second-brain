---
jenis: sumber
topik: keselamatan web, CDN
dicipta: 2026-10-27
up: "[[Keselamatan Web]]"
---
# Subresource Integrity (SRI) untuk fail CDN

## Ringkasan dalam 3 ayat
SRI ialah atribut `integrity` pada tag `<script>` atau `<link>` yang memuat fail daripada CDN. Pelayar mengira hash fail yang dimuat turun dan menolaknya jika tidak sepadan, jadi jika CDN diceroboh atau fail diubah, kod itu tidak dijalankan. Ia mesti digandingkan dengan `crossorigin="anonymous"` dan versi pakej yang tetap.

## Perkara penting
- Bentuk: `integrity="sha384-..." crossorigin="anonymous"`.
- Versi mesti tetap (contoh `bootstrap@5.3.3`), bukan `@5` atau `@latest`, kerana fail berubah akan memecahkan hash.
- Hash boleh diambil daripada laman jsDelivr atau dijana: `openssl dgst -sha384 -binary fail.js | openssl base64 -A`.
- Bila menaik taraf versi, kemas kini hash juga.
- Digunakan pertama kali untuk Bootstrap 5.3.3 dan Bootstrap Icons 1.11.3, projek [[DMS PKINK - Sistem Arkib Digital]].

## Sumber asal
- MDN: Subresource Integrity

## Pautan berkaitan
- Nota harian: [[2026-10-27]]
- Berkait: [[Suntikan formula CSV (CSV injection)]]
