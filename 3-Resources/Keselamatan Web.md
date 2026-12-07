---
jenis: sumber
topik: keselamatan web
dicipta: 2026-11-01
up: "[[Laman Utama]]"
---
# Keselamatan Web

## Ringkasan dalam 3 ayat
Amalan keselamatan yang dilaksanakan dalam projek [[DMS PKINK - Sistem Arkib Digital]], terutamanya semasa persediaan produksi (2026-10-27) dan Fasa Keselamatan (2026-10-28). Setiap nota menerangkan teknik umum yang boleh digunakan semula dalam projek lain. Nota ini ialah indeks; tambah pautan baharu setiap kali ada nota keselamatan baharu.

## Perkara penting
- **Pelayar dan CDN**
  - [[Subresource Integrity (SRI) untuk fail CDN]]
- **Data dan eksport**
  - [[Suntikan formula CSV (CSV injection)]]
- **Pengesahan dan dokumen**
  - [[Pengesahan dua faktor TOTP dalam Laravel]]
  - [[Kod pengesahan HMAC untuk dokumen bercetak ber-QR]]
- **Fail dan sandaran**
  - [[Pemeriksaan fail muat naik (antivirus, bom fail, CSP sandbox)]]
  - [[Sandaran tahan ransomware (simpanan bertingkat dan luar talian)]]
- **Akses awam semasa demo**
  - [[Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba]] (bahagian keselamatan: kod akses, jangan percayai header daripada IP lain)
- **Antivirus dan pakej (2026-11-02)**
  - [[Windows Defender MpCmdRun gagal dari PHP sehingga semua fail dianggap virus]]: kod keluar 2 bukan semestinya virus.
  - [[Pakej pemasangan Laravel yang bersih untuk pelanggan]]: tiada rahsia dalam zip, checksum SHA-256.
- **Kawalan akses (2026-11-17)**
  - [[Laravel Policy denyAsNotFound (404 bukan 403)]]
- **Proksi dan IP pelanggan (2026-11-19)**
  - [[Laravel TrustProxies dan IP pelanggan sebenar di belakang Cloudflare]]: jangan `trustProxies(at: '*')` pada pelayan yang boleh dicapai terus.
- **Pelayan Linux: antivirus dan SSL (2026-11-25)**
  - [[ClamAV clamdscan Access denied untuk fail upload PHP (--fdpass)]]: clamd tidak boleh baca fail sementara upload PHP.
  - [[Ujian antivirus dengan fail EICAR]]: buktikan pengimbas benar-benar mengesan, bukan sekadar "tiada ralat".
  - [[Semak SSL certificate setiap vhost Apache dengan openssl s_client]]: certificate sebenar bagi setiap domain (SNI).
- **Log masuk di sebalik NAT dan eksport (2026-12-06)**
  - [[Sekatan IP mengunci seluruh pejabat di sebalik NAT]]
  - [[Smart lockout - had log masuk ikut akaun dan kuki peranti]]
  - [[Laporan Excel selamat dengan PhpSpreadsheet]]
  - [[Amaran fail pendua dengan hash SHA-256 dan token pelayan]] (hab: [[Laravel]])
- **Alat AI**
  - [[codebase-memory-mcp - penilaian sebelum pasang]] (hab: [[Claude Code dan Second Brain]])
- Lihat juga: [[Laravel]]

## Sumber asal
- https://cheatsheetseries.owasp.org
