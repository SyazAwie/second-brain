---
jenis: sumber
topik: keselamatan, Laravel, log masuk
dicipta: 2026-12-06
up: "[[Keselamatan Web]]"
---
# Smart lockout - had log masuk ikut akaun dan kuki peranti

## Ringkasan dalam 3 ayat
Sistem besar tidak menggunakan IP sebagai identiti, kerana ramai pengguna berkongsi satu IP (NAT pejabat, data mudah alih, hotspot). Perlindungan teka kata laluan dibina berlapis: had setiap akaun dengan tempoh tunggu yang meningkat, kuki peranti dipercayai supaya penyerang tidak boleh mengunci pemilik sebenar, dan had IP hanya bagi peranti yang tidak dikenali. Sekatan keras pada IP yang dikongsi boleh dijadikan senjata: penceroboh cukup salah log masuk beberapa kali untuk mengunci seluruh pejabat.

## Perkara penting
- **Lapisan 1: had setiap akaun, tanpa mengira IP.** Contoh: 5/10/15 salah dalam 60 minit = tunggu 1/15/60 minit. Selepas peringkat pertama, setiap cubaan menunggu, jadi kaunter naik perlahan. Akaun yang tidak wujud dilayan sama (kunci = hash ID log masuk), supaya tidak mendedahkan akaun yang berdaftar.
- **Lapisan 2: kuki peranti dipercayai** (OWASP "device cookie"). Diberi selepas log masuk berjaya, disulitkan (Laravel `EncryptCookies` menghalang pemalsuan), sah beberapa puluh hari, dengan kaunter percubaannya sendiri. Batalkan bila akaun dikunci atau pentadbir menamatkan sesi pengguna.
- **Lapisan 3: had IP** hanya bagi peranti tidak dikenali. Ia menghalang semburan kata laluan (satu kata laluan dicuba pada banyak akaun). Kegagalan dari peranti dipercayai tidak dikira untuk sekatan IP.
- **"Lokasi biasa":** IP dari mana beberapa akaun berbeza sudah berjaya log masuk ialah rangkaian dikongsi, jadi jangan sekat secara automatik (konsep yang sama dengan "familiar location" Microsoft Entra Smart Lockout).
- **Lapisan pinggir (seterusnya):** CAPTCHA seperti Cloudflare Turnstile bila banyak kegagalan (cabaran, bukan sekatan), dan peraturan had kadar WAF pada `/login`.
- **Ujian Laravel:** kuki respons tidak dibawa automatik ke permintaan seterusnya. Ambil dengan `$r->getCookie(NAMA)->getValue()` dan hantar semula dengan `->withCookie(NAMA, $nilai)` (dienkrip semula oleh rangka kerja). `withUnencryptedCookie` mensimulasikan kuki palsu, yang akan dibuang oleh `EncryptCookies`.

## Sumber asal
- OWASP: Slow Down Online Guessing Attacks with Device Cookies
- Microsoft Entra ID: Smart Lockout (familiar vs unfamiliar locations)
- Dokumentasi Laravel: Rate Limiting, Cookies

## Berkaitan
- Hab: [[Keselamatan Web]], [[Laravel]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Lihat juga: [[Sekatan IP mengunci seluruh pejabat di sebalik NAT]], [[Laravel TrustProxies dan IP pelanggan sebenar di belakang Cloudflare]]
- Nota harian: [[2026-12-06]]
