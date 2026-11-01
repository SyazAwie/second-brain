---
jenis: sumber
topik: Windows, penyelenggaraan komputer
dicipta: 2026-10-26
up: "[[PowerShell dan Windows]]"
---
# Audit dan pembersihan ruang cakera Windows

## Ringkasan dalam 3 ayat
Audit ruang cakera dibuat dengan mengukur saiz folder dari atas ke bawah, kemudian menyemak tempat yang biasa membazir ruang seperti installer lama, cache pembangun, VM, game dan fail sistem. Setiap calon dinilai ikut saiz, tarikh terakhir diubah, dan sama ada ia boleh dijana semula. Pemadaman dibuat berperingkat dengan pengawal yang melindungi folder penting, dan perkara yang perlu admin diasingkan ke skrip berasingan.

## Perkara penting
- **Ukur saiz folder:** `du -sh --apparent-size *` dalam Git Bash lebih pantas daripada `Get-ChildItem -Recurse`. Scan seluruh `C:\` boleh ambil >10 minit, jadi jalankan di latar belakang dan teruskan semakan lain.
- **Jangan berhenti pada folder pengguna sahaja.** Folder di akar `C:\` (contoh folder kuliah) boleh jadi pemakan ruang terbesar.
- **Calon selamat (boleh dijana semula):** installer `.exe/.msi/.zip` yang app-nya sudah dipasang, `AppData\Local\Temp`, `npm cache clean --force`, `pip cache purge`, folder `venv`/`.venv`, folder `Library` projek Unity, cache HuggingFace, model AI dalam Chrome (`OptGuideOnDeviceModel`), cache NVIDIA (`ProgramData\NVIDIA Corporation\...\ota-artifacts`, `Downloader`).
- **Cari salinan berganda:** fail `.zip` di sebelah folder yang sudah di-extract, ISO + zip yang sama, fail `.gguf` yang sudah diimport ke Ollama.
- **VM VirtualBox:** padam dengan `VBoxManage unregistervm "<nama>" --delete` supaya cakera maya dan pendaftaran dibuang bersama.
- **Fail sistem:** `powercfg /h off` buang `hiberfil.sys` (tetapi Fast Startup hilang); `dism /Online /Cleanup-Image /StartComponentCleanup` bersihkan Windows Update. Jangan sentuh `pagefile.sys`.
- **Saiz dalam senarai app tidak boleh dipercayai** — ia nilai `EstimatedSize` registry, bukan saiz sebenar (contoh: app dilapor 426 MB, sebenarnya 14 GB).
- **Pelajaran keselamatan:**
  - Senaraikan isi folder sebelum padam; nama generik seperti `results` mungkin mengandungi sesuatu penting.
  - Pengawal laluan (contoh tolak `FYP|SEM7|cert|sijil|result`) mesti ditetapkan **sebelum** mula padam.
  - `Remove-Item` tidak melalui Recycle Bin; pada SSD NVMe dengan TRIM, pemulihan hampir mustahil.
  - Folder muat turun app chat (contoh Telegram Desktop) selalunya ada dokumen penting — semak dulu.
- **Hasil sesi ini:** ruang kosong C: naik dari 60 GB ke 187.5 GB.

## Sumber asal
- Sesi Claude Code, 26 Okt 2026
- [[PowerShell - fungsi Del ditindih alias terbina]]
- [[App masih dalam senarai Installed apps walaupun fail sudah dipadam]]

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Berkait: [[Get-ItemProperty gagal Specified cast is not valid pada kunci Uninstall]]
