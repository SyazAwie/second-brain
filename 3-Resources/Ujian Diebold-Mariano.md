---
jenis: sumber
topik: statistik, penilaian ramalan
dicipta: 2026-11-16
up: "[[Sains Data dan Ramalan Siri Masa]]"
---
# Ujian Diebold-Mariano

Berkaitan: [[2026-11-16]], [[Sasaran perubahan (delta) untuk XGBoost siri masa]]

## Ringkasan dalam 3 ayat
Ujian Diebold-Mariano (DM) menguji sama ada dua model ramalan mempunyai ketepatan yang berbeza secara statistik pada set ujian yang sama. Ia membandingkan perbezaan kerugian d(t) = e₁(t)² − e₂(t)², dan menggunakan varians HAC (Newey-West) kerana ralat ramalan siri masa berautokorelasi. Statistik negatif bermaksud model pertama lebih baik.

## Perkara penting
- Statistik DM = purata(d) / √(varians HAC / n), dibandingkan dengan taburan normal.
- Untuk data 10 min dengan autokorelasi kuat, lag HAC yang konservatif ialah 144 (1 hari).
- Signifikan secara statistik tidak semestinya penting secara praktikal. Contoh: cuaca hanya kurangkan RMSE 0.56 MW (0.7%) pada 10 min tetapi p = 4e-6.
- Jika ujian ditambah selepas melihat keputusan, labelkan sebagai **post-hoc**.

## Sumber asal
- Diebold & Mariano (1995), "Comparing Predictive Accuracy", Journal of Business & Economic Statistics.
- Kod: `C:\UITM\FYP\rerun\06_diagnostics.py`
