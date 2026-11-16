---
jenis: sumber
topik: statistik, ARIMA, statsmodels
dicipta: 2026-11-16
up: "[[Sains Data dan Ramalan Siri Masa]]"
---
# Ramalan ARIMA h-langkah bentuk tertutup

Berkaitan: [[2026-11-16]], [[asfreq ffill mencipta baris palsu dalam siri masa]], [[Sasaran perubahan (delta) untuk XGBoost siri masa]]

## Ringkasan dalam 3 ayat
Memanggil `get_forecast()` dari setiap asal ujian (~32,000 kali) terlalu perlahan untuk ARIMA dengan pemboleh ubah exogen. Untuk ARIMA(1,1,1) dengan regresi (y = x'β + u), ramalan h-langkah boleh dikira untuk semua asal sekali gus daripada **satu** laluan `filter()`. Keputusan disahkan sama dengan `get_forecast()` hingga 1e-11 MW.

## Perkara penting
- **Formula:** ŷ(t+k) = x(t+k)'β + u(t) + a(t)·(1−φᵏ)/(1−φ), dengan u = y − x'β dan a(t) = ŷ(t+1|t) − x(t+1)'β − u(t).
- ŷ(t+1|t) diperoleh daripada `res.predict()` (ramalan satu langkah) atas siri penuh, dengan parameter dibekukan daripada latihan.
- `ARIMA` dalam statsmodels dengan `exog` ialah regresi dengan ralat ARIMA (bukan ARIMAX dalam bentuk beza).
- **Sahkan dahulu** dengan `get_forecast()` pada beberapa asal dalam tempoh latihan, sebelum menyentuh set ujian.
- Fit pada 200k pemerhatian: kira-kira 0.2 s setiap log-likelihood. Kadangkala gagal menumpu walaupun `maxiter=200`; semak `mle_retvals`.

## Sumber asal
- Kod: `C:\UITM\FYP\rerun\03c_freeze.py` (fungsi `arima_hstep`)
