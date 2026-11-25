---
jenis: sumber
topik: antivirus, keselamatan
dicipta: 2026-11-25
up: "[[Keselamatan Web]]"
---
# Ujian antivirus dengan fail EICAR

## Ringkasan dalam 3 ayat
EICAR ialah fail ujian standard antarabangsa: 68 aksara teks yang tidak berbahaya, tetapi semua antivirus mengesannya sebagai virus. Ia digunakan untuk membuktikan bahawa pengimbas benar-benar berjalan dan mengesan ancaman, bukan sekadar "tiada ralat". Untuk sistem yang mengimbas upload, uji tiga keadaan: fail EICAR (mesti dikesan), fail bersih (mesti lulus), dan pengimbas dimatikan (mesti ditolak jika fail-closed).

## Perkara penting
- Teks EICAR mesti berada di awal fail. Dalam dokumen atau skrip, bina teks itu daripada dua bahagian (contohnya `printf '%s%s' 'bahagian1' 'bahagian2'`) supaya dokumen itu sendiri tidak dikuarantin antivirus.
- Jalankan scan sebagai user yang sama dengan aplikasi (contohnya `sudo -u www-data`), dengan mode fail yang sama (0600), supaya masalah kebenaran juga diuji.
- ClamAV: kod keluar 0 = bersih, 1 = dijangkiti (`Eicar-Test-Signature FOUND`), 2 = ralat. Windows Defender MpCmdRun: kod 2 boleh bermaksud ancaman ATAU ralat, jadi baca output.
- Di Windows, jangan tulis fail EICAR ke cakera tanpa sebab: Defender akan mengkuarantinnya. Uji dalam Docker/Linux.
- Digunakan dalam [[DMS PKINK - Sistem Arkib Digital]]. Berkait: [[ClamAV clamdscan Access denied untuk fail upload PHP (--fdpass)]], [[Pemeriksaan fail muat naik (antivirus, bom fail, CSP sandbox)]].

## Sumber asal
- eicar.org (Anti-Malware Testfile); dokumentasi ClamAV (clamdscan)

## Berkaitan
- Hab: [[Keselamatan Web]]; lihat juga [[Ujian Perisian]]
- Nota harian: [[2026-11-25]]
