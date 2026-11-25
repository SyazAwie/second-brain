---
jenis: projek
status: selesai
mula: 2026-11-16
sasaran_siap: 2026-11-23
---
# FYP - Ramalan Beban Elektrik (FMLDS 2026)

Projek Tahun Akhir (FYP) UiTM: ramalan beban elektrik (MW) dengan XGBoost berbanding ARIMA dan garis dasar naif, beserta papan pemuka Streamlit. Hasilnya ditulis sebagai paper untuk persidangan IEEE FMLDS 2026. Folder kerja: `C:\UITM\FYP` (rujuk [[Senarai Projek - Laptop dan GitHub]]).

Tarikh `mula` ialah tarikh nota pertama dalam vault, bukan tarikh projek sebenar bermula. Sasaran siap ialah tarikh pembentangan FMLDS 2026.

## Matlamat
Apa yang dikira "siap"?
- Pembentangan FMLDS 2026 pada **23 Nov 2026**.

## Tugasan
- [x] Audit projek FYP dan sediakan fakta slaid (`slide_prep/FMLDS_slide_facts.md`) (2026-11-16)
- [x] Rerun eksperimen dengan data dibaiki (`rerun/`) (2026-11-16)
- [x] Papan pemuka `dashboard_v2/` guna model M6 yang dibekukan, dan tangkapan skrin untuk Rajah 8 (2026-11-16)
- [x] Pembaikan `app_fixed/` (2026-11-16)
- [x] Pembentangan FMLDS 2026 (23 Nov 2026, dalam talian, Sesi W3B, dibentangkan sendiri)

## Nota dan keputusan
- 2026-11-16, **audit:** tarikh cuaca tertukar hari/bulan; 29% baris sintetik (`asfreq` + ffill); Jadual I paper tidak dapat dihasilkan semula; kod guna GridSearchCV, bukan RandomizedSearchCV. Lihat [[Pandas tarikh DMY tertukar dengan format mixed]], [[asfreq ffill mencipta baris palsu dalam siri masa]].
- 2026-11-16, **rerun:** 159,460 baris sebenar, split 80:20 ikut masa, konfigurasi dibekukan sebelum ujian; 8 model × 4 horizon (10 min, 1 j, 6 j, 24 j). M6 (sasaran perubahan) terbaik di semua horizon: RMSE 10 min 82.4 MW, berbanding persistence 122.4 dan ARIMA 91.0. Persediaan XGBoost asal paper kalah kepada persistence pada 10 min. Lihat [[Sasaran perubahan (delta) untuk XGBoost siri masa]], [[Ramalan ARIMA h-langkah bentuk tertutup]], [[Ujian Diebold-Mariano]].
- 2026-11-16, **cuaca:** sumbangan kecil, −0.7% RMSE pada 10 min dan −5% hingga −6% pada 6–24 j (andaian cuaca oracle). Lihat [[Open-Meteo forecast API tarikh di luar julat]].
- 2026-11-16, **papan pemuka:** ujian konsistensi lulus (ramalan sama hingga 1e-12 MW). Lihat [[Streamlit AppTest]], [[Tangkap skrin Streamlit dengan Chrome headless]].

- 2026-11-23, **pembentangan:** selesai dalam talian (Sesi W3B), dibentangkan sendiri. Susulan dalam [[Pengajian UiTM]]: sijil penyertaan dan DOI paper belum diterima.

## Pautan berkaitan
- Area: [[Pengajian UiTM]]
- Topik: [[Sains Data dan Ramalan Siri Masa]]
- Nota harian: [[2026-11-16]]
