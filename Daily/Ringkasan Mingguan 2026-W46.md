---
jenis: ringkasan-mingguan
minggu: 2026-W46
julat: 2026-11-10 hingga 2026-11-16
dicipta: 2026-11-16
up: "[[Indeks Nota Harian]]"
---
# Ringkasan Mingguan 2026-W46

Julat: Selasa 10 Nov hingga Isnin 16 Nov 2026. Ada dua nota harian: [[2026-11-11]] dan [[2026-11-16]]. Tiada nota untuk 10 Nov atau 12 hingga 15 Nov. Nota 16 Nov sebenarnya jatuh dalam minggu W47, tetapi dimasukkan ke sini kerana penyelenggaraan dijalankan pada hari itu. Nota 9 Nov sudah diringkaskan dalam [[Ringkasan Mingguan 2026-W45]].

## Apa yang saya kerjakan minggu ini

### [[Latihan Industri PKINK]]: Lawatan Latihan Industri 1 (11 Nov)
- Rangka slide pembentangan (10–15 minit) disediakan daripada maklumat projek [[DMS PKINK - Sistem Arkib Digital]] (README, PROGRESS, sejarah git) dan carian web tentang latar belakang PKINK.
- Slide dikurangkan kepada **6**, satu bagi setiap perkara yang diminta SV: Company Background, Job Scope, Technical Skills & Tools, Relevance to Programme, Progress & Challenges dan Upcoming Plans. Kandungan ditulis dalam English supaya boleh disalin terus ke Canva.
- Penerangan setiap slide dan jangkaan soalan SV disediakan dalam BM. Contoh soalan: kenapa guna AI tempatan, ketepatan AI ~86%, dan siapa akan menjaga sistem selepas latihan tamat.

### [[FYP - Ramalan Beban Elektrik (FMLDS 2026)]] (16 Nov)
- **Audit:** empat masalah ditemui:
  - tarikh cuaca tertukar hari/bulan;
  - 29% baris sintetik daripada `asfreq` + ffill;
  - Jadual I paper tidak dapat dihasilkan semula;
  - kod guna GridSearchCV, bukan RandomizedSearchCV.
- **Rerun eksperimen:**
  - data dibaiki kepada 159,460 baris sebenar, split 80:20 ikut masa, dan konfigurasi dibekukan sebelum ujian;
  - 8 model diuji pada 4 horizon;
  - M6 (sasaran perubahan) terbaik di semua horizon. RMSE pada 10 min ialah 82.4 MW, berbanding 122.4 MW bagi persistence dan 91.0 MW bagi ARIMA;
  - persediaan XGBoost asal paper kalah kepada persistence pada 10 min.
- **Cuaca:** sumbangannya kecil, iaitu −0.7% RMSE pada 10 min dan −5% hingga −6% pada 6–24 j.
- **Papan pemuka dan aplikasi:**
  - `dashboard_v2/` kini guna model M6 yang dibekukan, dan ujian konsistensi lulus;
  - tangkapan skrin baharu dibuat untuk Rajah 8 paper;
  - `app_fixed/` dibaiki: tarikh cuaca, Is_Peak_Hour 10–17, lag basi dalam mod Live, dan status sidebar.

### Second Brain
- Penyelenggaraan mingguan ini:
  - 9 nota Inbox dipindah ke 3-Resources;
  - hab baharu [[Sains Data dan Ramalan Siri Masa]] dicipta;
  - nota projek [[FYP - Ramalan Beban Elektrik (FMLDS 2026)]] dicipta.

## Masalah yang diselesaikan
Ada 4 nota selesai masalah baharu minggu ini:

### [[Sains Data dan Ramalan Siri Masa]] (4)
- [[Pandas tarikh DMY tertukar dengan format mixed]]
- [[asfreq ffill mencipta baris palsu dalam siri masa]]
- [[Open-Meteo forecast API tarikh di luar julat]]
- [[Tangkap skrin Streamlit dengan Chrome headless]] (juga dalam [[Ujian Perisian]])

Ada juga 5 nota sumber baharu:
- [[Sasaran perubahan (delta) untuk XGBoost siri masa]]
- [[Ramalan ARIMA h-langkah bentuk tertutup]]
- [[Ujian Diebold-Mariano]]
- [[Streamlit AppTest]]
- [[Pakej holidays untuk cuti umum Malaysia]]

## Pembelajaran utama
1. **Data yang salah tidak selalu menimbulkan ralat.** `format='mixed'` menukar hari dan bulan secara senyap, dan `asfreq` + ffill mencipta 29% baris palsu. Sentiasa semak julat tarikh, langkah masa dan bilangan baris berbanding data mentah.
2. **Bandingkan dengan garis dasar naif.** Persediaan XGBoost asal kalah kepada persistence pada 10 min. Model pokok tidak boleh mengekstrapolasi, jadi lebih baik meramal perubahan (M6).
3. **Bekukan konfigurasi sebelum menyentuh set ujian.** Kaedah bentuk tertutup (ARIMA h-langkah) disahkan dahulu dalam tempoh latihan berbanding `get_forecast()`.
4. **Signifikan secara statistik tidak sama dengan penting secara praktikal.** Cuaca hanya mengurangkan RMSE 0.7% pada 10 min walaupun ujian Diebold-Mariano memberi p yang sangat kecil.
5. **Slide pembentangan ikut apa yang diminta.** Rangka LI dipermudah kepada 6 slide yang sepadan dengan 6 perkara yang diminta SV.

## Perkara tergantung
Dipetik daripada nota. Status selepas tarikh nota tidak dicatat.
- **Lawatan LI**, 2026-11-11: "Perlu diisi sendiri sebelum pembentangan: kod program, nama penyelia, tarikh latihan, kod kursus. Semak fakta PKINK di pkink.gov.my."
- **FYP**, 2026-11-16: "Pembentangan FMLDS 2026: 23 Nov 2026."
- **DMS PKINK**, nota projek (belum ditanda): "Fasa R", "Tindakan pengerasan pelayan (dibuat sendiri)", "Fasa TB baki: TB4 beza imej, TB7 manual", "Set ujian berlabel 30–50 dokumen untuk angka pembentangan PKINK", "Senarai semakan sebelum produksi", "Takrifkan Peringkat 2". Tiada kemas kini minggu ini.
- **Dari W45, tiada kemas kini minggu ini:**
  - baki media WhatsApp (~23 GB) dalam laptop;
  - tugasan inventori projek dalam [[Senarai Projek - Laptop dan GitHub]], termasuk "Muat naik projek FYP dan projek AI ke GitHub";
  - entri Riot Vanguard (dari W44).

## Statistik penyelenggaraan
- Nota baharu minggu ini: **11**, iaitu 2 nota harian, 4 nota selesai masalah dan 5 nota sumber. Sesi penyelenggaraan ini mencipta **3** lagi: hab [[Sains Data dan Ramalan Siri Masa]], projek [[FYP - Ramalan Beban Elektrik (FMLDS 2026)]] dan ringkasan ini.
- Fail dipadam: **0**
- Fail dipindah: **9**, semuanya dari 0-Inbox ke 3-Resources. Inbox kini kosong.
- Pautan rosak dibaiki: **2**, iaitu `[[Ringkasan Mingguan 2026-W46]]` dalam [[2026-11-09]] dan [[2026-11-11]]. Satu pautan sengaja dibiarkan: `[[Ringkasan Mingguan 2026-W47]]` dalam [[2026-11-16]].
- Frontmatter dilengkapkan: **10 nota** (9 nota sumber dan selesai masalah serta [[2026-11-16]]). Kemas kini MOC/area: **6 nota** (Laman Utama, Indeks Nota Harian, Ujian Perisian, Rajah dan ERD, Pengajian UiTM, Latihan Industri PKINK).
- Nota yatim yang tinggal: **0**
