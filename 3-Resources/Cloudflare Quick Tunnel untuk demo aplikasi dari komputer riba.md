---
jenis: sumber
topik: rangkaian, demo, Cloudflare, Laravel
dicipta: 2026-10-28
up: "[[Laravel]]"
---
# Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba

## Ringkasan dalam 3 ayat
`cloudflared tunnel --url http://127.0.0.1:80` membuka laman tempatan kepada Internet melalui alamat rawak `https://….trycloudflare.com`: percuma, HTTPS automatik, tanpa akaun, tanpa membuka port router, dan berfungsi melalui data telefon peserta. Sesuai bila aplikasi bergantung pada perkakasan komputer riba (cth. GPU untuk AI tempatan) yang tiada pada hosting awan. Alamat berubah setiap kali terowong dimulakan, dan terowong hidup selagi proses `cloudflared` berjalan.

## Perkara penting
- Pasang di Windows: `winget install --id Cloudflare.cloudflared` (ke `C:\Program Files (x86)\cloudflared\`; PATH proses lain mungkin belum dikemas kini, jadi sediakan laluan penuh sebagai sandaran).
- Pelayan berasaskan nama hos (Herd/Valet/nginx) perlukan `--http-host-header nama-laman.test`, kerana Host asal `….trycloudflare.com` tidak dikenali.
- Akibatnya Laravel menjana URL dengan `nama-laman.test`. Simpan alamat terowong (cth. dalam fail JSON) dan guna `URL::forceRootUrl()` + `URL::forceScheme('https')` bagi permintaan yang datang melalui terowong.
- Kenal pasti permintaan terowong: header `CF-Connecting-IP` **dan** `REMOTE_ADDR` loopback (cloudflared berjalan pada komputer sama). Jangan percayai header itu daripada IP lain.
- IP sebenar pengguna ada dalam `CF-Connecting-IP`. Tanpanya semua peserta kelihatan sebagai `127.0.0.1` dan berkongsi had kadar log masuk / sekatan IP.
- Fail alamat boleh tertinggal bila proses dihentikan dengan Ctrl+C. Tulis **degupan** (cap masa) setiap 10 s dan anggap terowong mati jika degupan > 30 s, supaya aplikasi tidak menghala ke alamat yang sudah mati.
- Pautan dalam emel yang dijana semasa pentadbir menggunakan alamat tempatan akan pecah di telefon peserta: paksa semua URL ikut alamat terowong semasa sesi.
- Keselamatan: sesiapa yang ada pautan boleh mengakses laman. Pastikan data yang dibuka bukan data sebenar, atau tambah lapisan kod akses / Cloudflare Access.
- **Alamat tetap (dinilai 2026-12-03, belum diguna):** Quick Tunnel tidak boleh diberi alamat tetap. Ada tiga pilihan. (1) Cloudflare Named Tunnel + domain sendiri: terowong percuma, domain sekitar RM45–60 setahun untuk .com, dan header `CF-Connecting-IP` kekal. (2) ngrok: satu domain statik percuma, tetapi pelawat nampak halaman amaran dan kuota terhad. (3) Tailscale Funnel: percuma, alamat `*.ts.net`. Pilihan 2 dan 3 bukan Cloudflare, jadi kod yang hanya mempercayai `CF-Connecting-IP` akan melihat semua pelawat sebagai 127.0.0.1. Subdomain domain organisasi memerlukan kelulusan IT organisasi.
- **Ubah kod semasa terowong hidup (2026-12-06):** arahan PHP/artisan yang sedang berjalan sudah memuatkan kodnya ke memori, jadi sunting kod tidak menjejaskan terowong itu (alamat dan had masa lama kekal). Tetapan baharu hanya terpakai bila arahan dimulakan semula, dan memulakan semula Quick Tunnel sentiasa memberi alamat baharu yang perlu dikongsi semula.
- **Had masa untuk akses awam data sebenar:** dalam DMS PKINK, `demo:terowong --sebenar` lalai 2 jam (maksimum 8) dan `--jam=0` = tanpa had masa (dipilih sendiri, mula/tamat direkod dalam log audit). Lalai yang berhad dikekalkan supaya data sebenar tidak terdedah tanpa had secara tidak sengaja.

## Sumber asal
- Kerja projek [[DMS PKINK - Sistem Arkib Digital]] Fasa D (demo di telefon), 2026-10-28.
- Dokumentasi Cloudflare: "Quick Tunnels" (TryCloudflare).
- Berkait: [[Mod demo Laravel dengan fail penanda dan pangkalan data salinan]], [[Herd nginx 504 selepas 60 saat untuk permintaan PHP yang lama]].

## Pautan berkaitan
- Nota harian: [[2026-10-28]], [[2026-12-06]]
- Berkait: [[Kamera pelayar dengan getUserMedia]], [[Pindah laman Netlify dengan fungsi berjadual ke cPanel]]
