---
jenis: sumber
topik: Laravel, demo, seni bina
dicipta: 2026-10-28
up: "[[Laravel]]"
---
# Mod demo Laravel dengan fail penanda dan pangkalan data salinan

## Ringkasan dalam 3 ayat
Untuk membiarkan orang awam mencuba sistem tanpa menyentuh data sebenar, sediakan pangkalan data **salinan** (mysqldump → DB baharu) dan folder fail berasingan, kemudian tukar konfigurasi pada awal setiap permintaan bila satu **fail penanda** wujud. Pertukaran dibuat dalam `AppServiceProvider::register()` (sebelum sambungan DB dibuka) dan hanya untuk permintaan web, jadi penjadual dan sandaran harian kekal pada DB sebenar. `.env` tidak diubah, jadi menghidupkan/mematikan mod tidak berisiko meninggalkan tetapan yang salah.

## Perkara penting
- `config(['database.connections.mysql.database' => 'db_demo', 'filesystems.disks.local.root' => ..., 'app.debug' => false, 'mail.default' => 'log'])` dalam `register()`, dengan syarat `! $this->app->runningInConsole()`.
- Arahan konsol: `sedia` (salin + bersihkan + simpan keadaan asas), `hidup`, `mati`, `set-semula` (import semula keadaan asas, ~1 s).
- Pengawal keselamatan: tolak jika nama DB demo sama dengan DB sebenar; tulis hanya melalui sambungan khas ke DB demo.
- Bersihkan salinan: rawakkan kata laluan semua akaun kecuali akaun demo, kosongkan sesi, token, langganan push, sekatan IP.
- Mod "demo" (log masuk satu ketikan + sekat tindakan berisiko melalui middleware ikut corak nama laluan) berbeza daripada mod "percubaan" (sistem penuh untuk latihan, data peserta dipadam selepas sesi).
- Ujian: tukar mod melalui `config(['demo.mod' => 'demo'])`, bukan fail penanda sebenar.
- Proses berat serentak (OCR/AI pada satu GPU): `Cache::lock('nama', ttl)->block(saat)` menyusun permintaan satu demi satu; tangkap `LockTimeoutException` untuk mesej "sistem sibuk", dan lepaskan kunci dalam `finally`.
- Ujian mutasi ringkas (matikan sekatan / buang cache sementara) mengesahkan ujian benar-benar mengesan pepijat.

## Sumber asal
- Kerja projek [[DMS PKINK - Sistem Arkib Digital]] Fasa D, 2026-10-28.
- Berkait: [[Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba]], [[Ujian mutasi manual]].

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Berkait: [[MySQL TIMESTAMP gagal untuk tarikh selepas 2038]], [[Herd nginx 504 selepas 60 saat untuk permintaan PHP yang lama]], [[Laravel di belakang cloudflared - URL permintaan guna Host yang ditulis semula]]
