---
jenis: sumber
topik: laptop, perkakasan, spesifikasi, Windows
dicipta: 2026-11-29
up: "[[PowerShell dan Windows]]"
---
# Spesifikasi laptop Lenovo LOQ 15IAX9

## Ringkasan dalam 3 ayat
Laptop utama ialah Lenovo LOQ 15IAX9 (laptop gaming 15.6") dengan i5-12450HX, RAM DDR5 20 GB dan RTX 3050 6 GB. Ia menjalankan Windows 11 Home 26H2 dan digunakan untuk pembangunan Laravel/PHP, Python, Java, Docker dan AI tempatan (Ollama). Profil penuh untuk memory Claude chat disimpan di `Downloads\spek-laptop.md`.

## Perkara penting
- **CPU:** Intel Core i5-12450HX, 8 teras (4P + 4E), 12 thread
- **RAM:** 20 GB DDR5 (12 GB + 8 GB, tidak sepadan), berjalan pada 4800 MT/s. Maksimum 64 GB.
- **GPU:** RTX 3050 Laptop 6 GB VRAM + Intel UHD. Model AI tempatan perlu kecil atau dikuantisasi. Lihat [[Ollama lambat kerana model separuh di CPU - num_gpu 99]].
- **Skrin:** 15.6" 1920x1080, 144 Hz
- **Storan:** SSD NVMe Micron 512 GB, kira-kira 140 GB kosong. Lihat [[Audit dan pembersihan ruang cakera Windows]].
- **Upgrade storan (PSREF Lenovo, 22 Apr 2026):** dua slot M.2 2280 PCIe 4.0 x4; satu dipakai SSD asal (saiz 2242), satu kosong. Boleh tambah SSD kedua tanpa cabut yang lama. Lenovo hanya menguji sehingga 1 TB setiap pemacu (had ujian, bukan had perkakasan). Pilih SSD M.2 2280 NVMe single-sided. Belum disahkan sama ada slot kedua sudah ada skru/standoff; semak bila buka penutup. Cabut sambungan bateri sebelum buka.
- **Percanggahan RAM:** PSREF menyatakan "Up to 32GB DDR5-4800", dua slot SODIMM, dengan nota bahawa nilai maksimum itu sekadar ujian kesediaan teknikal. Angka 64 GB di atas belum disahkan dengan sumber rasmi.
- **Bateri:** 60 Wh, kesihatan 91%, 108 kitaran (29 Nov 2026). Battery Conservation Mode (Lenovo Vantage) dihidupkan 3 Dis 2026 kerana laptop kebanyakan masa dicas. Laptop diletakkan atas stand tinggi di pejabat (bilik sejuk) dan atas stand bersama cooling pad di rumah.
- **Kuasa (bila dicas), sejak 3 Dis 2026, kekal atas pilihan pengguna:** sleep = Never, hibernate = Never, tutup penutup = Do nothing. Tetapan bateri tidak diubah (sleep 10 minit). Nilai asal: sleep/hibernate 3 jam, penutup = Sleep. Pengguna ubah sendiri melalui Settings jika perlu.
- **Firmware:** UEFI, Secure Boot, TPM 2.0. Hyper-V/VBS aktif untuk Docker/WSL2. BitLocker dimatikan.
- **Alat utama (selepas PATH dibaiki pada 29 Nov 2026):** Python 3.10 (`python`/`python3`/`pip`), JDK 23 (satu-satunya Java), Node 26, PHP 8.3 + Herd + XAMPP, Docker Desktop, VirtualBox, MSYS2 gcc, FFmpeg, Tesseract, Ollama
- Nombor siri, kunci produk, MAC dan IP sengaja tidak dicatat.

## Sumber asal
- Imbasan Claude Code (PowerShell CIM/WMI, `powercfg /batteryreport`), 29 Nov 2026
- Berkait: [[Python MSYS2 tiada pip - guna py launcher]], [[Java 8 kekal default walaupun JDK 23 dipasang]], [[Ubah PATH Windows dengan selamat melalui registry]]
- Nota harian: [[2026-11-29]]
