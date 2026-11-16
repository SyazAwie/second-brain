---
jenis: sumber
topik: Python, ciri kalendar
dicipta: 2026-11-16
up: "[[Sains Data dan Ramalan Siri Masa]]"
---
# Pakej holidays untuk cuti umum Malaysia

Berkaitan: [[2026-11-16]], [[Sasaran perubahan (delta) untuk XGBoost siri masa]]

## Ringkasan dalam 3 ayat
Pakej Python `holidays` memberi senarai cuti umum mengikut negara, dan digunakan untuk ciri `Is_Public_Holiday` dalam model ramalan beban. `holidays.Malaysia()` tanpa subdivisi hanya memberi cuti **kebangsaan** (13 hari pada 2024). Deepavali tidak termasuk kerana Sarawak tidak meraikannya.

## Perkara penting
- Pasang: `py -m pip install holidays` (versi digunakan: 0.107).
- `hol = holidays.Malaysia(years=range(2022, 2027))`, kemudian `idx.normalize().isin(pd.DatetimeIndex(list(hol.keys())))`.
- Nama cuti dalam Bahasa Melayu (contoh "Hari Raya Puasa", "Hari Kebangsaan").
- Untuk cuti negeri, guna parameter `subdiv` (contoh "KUL", "SGR").
- Dalam model M6 pada horizon 24 j, `Is_Public_Holiday` menyumbang ~10% gain.

## Sumber asal
- https://pypi.org/project/holidays/
