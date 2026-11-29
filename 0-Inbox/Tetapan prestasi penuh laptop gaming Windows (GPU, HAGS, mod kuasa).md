---
jenis: sumber
topik: Windows, laptop gaming, GPU, prestasi
dicipta: 2026-11-29
up: "[[PowerShell dan Windows]]"
---
# Tetapan prestasi penuh laptop gaming Windows (GPU, HAGS, mod kuasa)

## Ringkasan dalam 3 ayat
Laptop gaming dengan dua GPU (Intel + NVIDIA) tidak semestinya menggunakan GPU NVIDIA atau kuasa penuh secara lalai. Kebanyakan tetapan boleh disemak dan diubah dari PowerShell melalui CIM/WMI, `powercfg` dan registry. Mod kuasa Lenovo (Fn+Q) dan GPU Working Mode (MUX) pula hanya boleh diubah melalui papan kekunci atau Lenovo Vantage.

## Perkara penting
- **Semak teras CPU:** `Get-CimInstance Win32_Processor` (NumberOfCores, NumberOfLogicalProcessors, NumberOfEnabledCore). Pastikan `bcdedit /enum '{current}'` tiada `numproc`, dan `powercfg /query SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMAX` bernilai `0x64` (100%).
- **Mod kuasa Windows:** baca `ActiveOverlayAcPowerScheme` di `HKLM:\SYSTEM\CurrentControlSet\Control\Power\User\PowerSchemes`. GUID `ded574b5-45a0-4f42-8737-46345c09c238` = Best Performance.
- **GPU untuk setiap app:** registry `HKCU:\Software\Microsoft\DirectX\UserGpuPreferences`. Nama nilai ialah laluan penuh .exe, dan datanya `GpuPreference=2;` (2 = High performance/NVIDIA, 1 = Power saving). Ia sama seperti Settings → Display → Graphics, dan berkesan bila app dibuka semula.
- **Game Unreal Engine (contoh Palworld):** set kedua-dua fail launcher (`Palworld.exe`) dan fail sebenar (`...\Binaries\Win64\*-Win64-Shipping.exe`).
- **Cari game:** `steamapps\common` (termasuk library lain dalam `libraryfolders.vdf`), manifest Epic di `C:\ProgramData\Epic\EpicGamesLauncher\Data\Manifests\*.item`, dan `C:\XboxGames`. Folder game yang tiada .exe biasanya tinggalan game yang sudah di-uninstall.
- **HAGS:** `HwSchMode` (DWORD) di `HKLM:\SYSTEM\CurrentControlSet\Control\GraphicsDrivers`, 2 = On, 1 = Off. Perlu admin dan restart. Jika nilai tiada, maksudnya belum ditetapkan secara manual.
- **Had kuasa GPU:** `nvidia-smi --query-gpu=name,driver_version,power.max_limit,clocks.max.graphics --format=csv`.
- **Lenovo LOQ/Legion:** Fn+Q tukar mod (merah = Performance). Kaedah WMI `LENOVO_GAMEZONE_DATA.GetSmartFanMode` gagal dengan "Invalid method Parameter(s)" pada laptop ini, jadi mod perlu disemak secara manual. GPU Working Mode = dGPU dalam Lenovo Vantage menjadikan semua app guna NVIDIA, tetapi bateri cepat habis.
- **RAM tidak sepadan** (contoh 12 GB + 8 GB) hanya dual-channel sebahagian. Untuk naik taraf, guna dua batang yang sama saiz.

## Sumber asal
- Semakan Claude Code pada laptop [[Spesifikasi laptop Lenovo LOQ 15IAX9]], 29 Nov 2026
- Nota harian: [[2026-11-29]]
