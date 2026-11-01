---
jenis: sumber
topik: keselamatan, sandaran, ransomware
dicipta: 2026-10-28
up: "[[Keselamatan Web]]"
---
# Sandaran tahan ransomware (simpanan bertingkat dan luar talian)

## Ringkasan dalam 3 ayat
Ransomware dan penyerang yang memeras ugut biasanya memadam atau menyulitkan sandaran yang boleh dicapai dari pelayan yang sama, termasuk folder awan yang disegerakkan. Pertahanan utama ialah salinan **luar talian** (cakera luaran yang dicabut, digilirkan) dan simpanan **bertingkat** (harian, mingguan, bulanan) supaya serangan yang lambat dikesan masih ada sandaran bersih. Sandaran yang tidak pernah diuji pulih boleh gagal bila paling diperlukan, jadi uji pemulihan secara automatik.

## Perkara penting
- Peraturan 3-2-1: 3 salinan, 2 media berbeza, 1 di luar tapak/luar talian.
- Simpanan bertingkat (cth. 14 harian + 8 mingguan + 6 bulanan); ambil tarikh daripada nama fail kerana salinan awan menukar masa ubah suai.
- Sulitkan zip sandaran (AES-256, `ZipArchive::setEncryptionName`) dan simpan kata laluan **di luar pelayan**.
- Uji pemulihan berkala ke pangkalan data sementara, bandingkan jadual & bilangan baris, kemudian padam.
- Pengguna DB aplikasi berkeistimewaan terhad (tiada DROP), DB hanya mendengar pada localhost, kata laluan root.
- Pelan tindak balas insiden dicetak: jangan bayar tebusan, asingkan pelayan, simpan bukti, pulihkan daripada salinan luar talian, tukar semua rahsia, lapor kepada pihak berkuasa (Cyber999 / polis).
- Digunakan pertama kali dalam Fasa Keselamatan [[DMS PKINK - Sistem Arkib Digital]]. Berkait: [[PowerShell env kosong membuang pemboleh ubah dan withServerVariables kekal dalam ujian Laravel]].

## Sumber asal
- Amalan sandaran 3-2-1; panduan ransomware CyberSecurity Malaysia / CISA

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Berkait: [[Pemeriksaan fail muat naik (antivirus, bom fail, CSP sandbox)]], [[Task Scheduler Laravel dari Claude Code (Git Bash)]]
