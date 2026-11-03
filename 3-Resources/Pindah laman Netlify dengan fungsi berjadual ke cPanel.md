---
jenis: sumber
topik: hosting, cPanel, Netlify, cron
dicipta: 2026-11-01
up: "[[CSS dan UI Web]]"
---
# Pindah laman Netlify dengan fungsi berjadual ke cPanel

## Ringkasan dalam 3 ayat
Laman statik (HTML/JS/CSS) yang dihos di Netlify boleh dipindah terus ke `public_html` cPanel tanpa mengubah kod. Backend luaran seperti Supabase kekal di tempatnya. Yang tidak berpindah sendiri ialah **Netlify Functions berjadual**: di cPanel, fungsi itu perlu dijalankan oleh Cron Job melalui skrip Node kecil yang memanggil `handler()` fungsi tersebut.

## Perkara penting
- Bahagikan sistem kepada 3 bahagian dahulu: laman statik (pindah), backend/DB luaran (kekal), dan tugas berjadual (perlu pengganti).
- Skrip pembungkus `node cpanel/run-function.js <nama>`:
  - Muatkan `.env` sendiri, kerana cron tidak mempunyai pemboleh ubah persekitaran Netlify.
  - Hadkan nama fungsi kepada senarai putih.
  - Panggil `require('netlify/functions/<nama>.js').handler()`.
  - Keluar dengan kod 1 jika `statusCode >= 400`.
- Cron Job: `cd /home/NAMA/projek && node cpanel/run-function.js <nama> >> cron.log 2>&1`. Dapatkan laluan sebenar `node` dengan `which node`; pada hosting dengan Node Selector, laluannya biasanya di bawah `nodevenv`.
- Kod projek dan `.env` diletak **di luar** `public_html` (`chmod 600 .env`). Hanya fail laman dimuat naik ke `public_html`.
- `.htaccess`: `Options -Indexes`, paksa HTTPS (perlu untuk login Supabase dan kamera), dan cache JS/CSS pendek supaya kemas kini cepat sampai.
- Tukar **Site URL** dan **Redirect URLs** dalam Supabase Auth kepada domain baharu.
- Selepas peralihan berjaya, matikan site Netlify lama supaya tugas berjadual tidak jalan dua kali.
- Syarat hosting: SSL, Terminal/SSH, Node.js 18+ dan Cron Jobs. Jika Node.js tiada, kekalkan fungsi berjadual di Netlify dan hos laman sahaja di cPanel.

## Sumber asal
- Sesi Claude Code projek e-Aduan Permohonan Pembangunan PPD Pontian (sistem kawan), 2026-10-28. Rujuk [[2026-10-28]].
- Panduan penuh dalam repo projek: `PANDUAN-PINDAH-CPANEL.md`.

## Pautan berkaitan
- Berkait: [[Task Scheduler Laravel dari Claude Code (Git Bash)]], [[Semakan Sistem Wedding Amir & Suhailah]], [[Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba]]
