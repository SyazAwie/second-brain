---
jenis: sumber
topik: Laravel, Cloudflare, rangkaian
dicipta: 2026-11-19
up: "[[Laravel]]"
---
# Laravel TrustProxies dan IP pelanggan sebenar di belakang Cloudflare

## Ringkasan dalam 3 ayat
Laravel hanya mempercayai header proksi (`X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` dan lain-lain) jika permintaan datang daripada IP yang disenaraikan dalam `trustProxies(at: [...])`. Jika aplikasi berada di belakang Cloudflare, nilai `$request->ip()` bergantung pada cara trafik sampai ke pelayan: melalui `cloudflared` di mesin yang sama (sambungan dari loopback) atau terus dari pelayan proksi Cloudflare (IP awam Cloudflare). Jika konfigurasi tidak sepadan dengan mod sebenar, semua pengguna boleh kelihatan berkongsi satu IP, dan ini menjejaskan had cubaan log masuk, sekatan IP automatik dan log audit.

## Perkara penting
- **Mod `cloudflared` (terowong):** sambungan sampai dari `127.0.0.1`. IP pelanggan sebenar ada dalam `CF-Connecting-IP` (juga `X-Forwarded-For`). Hanya baca header itu bila `REMOTE_ADDR` ialah loopback, supaya pihak luar tidak boleh memalsukannya.
- **Mod proksi (DNS beroren):** sambungan sampai dari julat IP Cloudflare. Sama ada senaraikan julat IP rasmi Cloudflare dalam `trustProxies`, atau pulihkan IP sebenar di peringkat pelayan web (Apache `mod_remoteip` / nginx `real_ip`) supaya PHP terus menerima IP pelanggan.
- Jangan sesekali guna `trustProxies(at: '*')` pada pelayan yang boleh dicapai terus dari Internet, kerana sesiapa boleh menghantar `X-Forwarded-For` palsu.
- Header yang dipercayai secara lalai (Laravel 11+): XFF, Host, Port, Proto, Prefix, AWS_ELB. Jika `X-Forwarded-Host` dipercayai, URL yang dijana daripada permintaan (contoh pautan set semula kata laluan) mengikut Host itu. Tetapkan `APP_URL` dan pertimbangkan untuk tidak mempercayai Host.
- Tetapan SSL Cloudflare (Flexible / Full / Full strict) menentukan sama ada pelayan menerima HTTP atau HTTPS. Mod Flexible + `X-Forwarded-Proto` yang tidak dipercayai boleh menyebabkan gelung lencongan HTTPS.
- Sahkan mod sebenar dahulu (tanya pentadbir pelayan: terowong atau proksi? mod SSL?) sebelum mengubah kod. Pembetulan di peringkat pelayan web tidak memerlukan versi aplikasi baharu.
- **Semak dari luar (2026-12-01):** laman yang dilindungi cabaran bot Cloudflare memberi `403` + `Cf-Mitigated: challenge` kepada curl, jadi header aplikasi perlu dibaca dari pelayar sebenar (cth. `fetch(location.href)` dalam konsol). `openssl s_client` tetap boleh menyemak sijil (sijil tepi Cloudflare, bukan sijil origin).
- **Cara sahkan IP yang dilihat aplikasi:** log masuk sebagai pentadbir dan lihat lajur IP dalam sejarah log masuk / log audit. IP dalam julat Cloudflare (`104.16–31.`, `172.64–71.`, `162.158.`, `108.162.` …) atau `127.0.0.1` bermakna IP sebenar hilang; IP rumah/telefon sebenar bermakna pelayan sudah dikonfigurasi.
- Jika aplikasi hanya mempercayai header terowong apabila mod demo dihidupkan, pelayan produksi di belakang Cloudflare tidak akan mendapat IP sebenar melainkan pelayan web memulihkannya (`mod_remoteip`).
- **IP sebenar pun boleh dikongsi (2026-12-06):** semua staf di sebalik NAT pejabat / Wi-Fi syarikat tiba dengan SATU IP awam, dan tiada aplikasi web boleh membezakan peranti mereka. Had kadar dan sekatan automatik ikut IP akan mengunci seluruh pejabat. Penyelesaian DMS tanpa tetapan: anggap IP "dikongsi" bila >= 3 akaun berbeza pernah berjaya log masuk daripadanya dalam 30 hari (penyerang perlu kata laluan sah beberapa akaun); IP dikongsi tidak disekat automatik (pentadbir tetap dimaklumkan), had ikut IP x10, had setiap akaun kekal. Kosongkan cache status bila log masuk berjaya.
- **Reka bentuk akhir (seperti "smart lockout" sistem besar):** IP bukan identiti. (1) Had setiap akaun tanpa mengira IP, dengan tempoh tunggu meningkat (5/10/15 salah = 1/15/60 minit); (2) kuki peranti dipercayai (OWASP device cookie, disulitkan) dengan kaunter sendiri supaya penceroboh tidak boleh mengunci pemilik; (3) had IP dan sekatan automatik hanya bagi peranti tidak dikenali, dan sekatan automatik hanya menutup borang awam, bukan sesi aktif. Pendaftaran awam: had IP = penghadang banjir sahaja (cth. 60/jam) + had keseluruhan permohonan menunggu. Langkah seterusnya: CAPTCHA (Turnstile) dan peraturan WAF di Cloudflare.

## Sumber asal
- Dokumentasi Laravel: Requests, bahagian "Configuring Trusted Proxies"
- Senarai IP Cloudflare: https://www.cloudflare.com/ips/
- Dokumentasi Cloudflare: "Restoring original visitor IPs"

## Berkaitan
- Hab: [[Laravel]]; lihat juga [[Keselamatan Web]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Lihat juga: [[Laravel di belakang cloudflared - URL permintaan guna Host yang ditulis semula]], [[Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba]]
- Nota harian: [[2026-11-19]], [[2026-12-01]]
