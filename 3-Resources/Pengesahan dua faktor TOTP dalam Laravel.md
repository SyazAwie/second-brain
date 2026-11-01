---
jenis: sumber
topik: keselamatan web, Laravel, 2FA
dicipta: 2026-10-28
up: "[[Keselamatan Web]]"
---
# Pengesahan dua faktor TOTP dalam Laravel

## Ringkasan dalam 3 ayat
TOTP (Time-based One-Time Password) menjana kod 6 digit setiap 30 saat daripada satu rahsia yang dikongsi antara pelayan dan aplikasi telefon (Google/Microsoft Authenticator). Pelayan menyemak kod dengan rahsia yang sama dan membenarkan sedikit beza jam (±30 saat). Dalam Laravel, pakej `pragmarx/google2fa` menjana rahsia dan menyemak kod, manakala `bacon/bacon-qr-code` menjana QR untuk diimbas.

## Perkara penting
- Aliran log masuk: semak kata laluan dengan `Auth::validate()` (tanpa log masuk), simpan "menunggu kod" dalam sesi dengan had masa (cth. 5 minit), barulah `Auth::login()` selepas kod betul.
- Rahsia dan kod pemulihan disimpan **disulitkan** (cast `encrypted` / `encrypted:array`), dan disembunyikan daripada log audit & `$hidden`.
- Kod pemulihan sekali guna (8 kod) untuk telefon hilang; bandingkan dengan `hash_equals`.
- Had cubaan kod (cth. 5 seminit) kerana kod 6 digit boleh diteka secara kasar.
- Label akaun dalam aplikasi telefon kelihatan; guna emel, bukan nombor IC.
- Jadikan wajib melalui tetapan `.env` untuk peranan pentadbir sahaja bila sistem diserahkan.
- Digunakan pertama kali dalam [[DMS PKINK - Sistem Arkib Digital]].

## Sumber asal
- RFC 6238 (TOTP); dokumentasi pragmarx/google2fa

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Berkait: [[Kod pengesahan HMAC untuk dokumen bercetak ber-QR]], [[Emel Laravel berjenama dengan logo dibenam (CID)]]
