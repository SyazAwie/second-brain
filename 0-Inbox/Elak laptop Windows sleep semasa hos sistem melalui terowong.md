---
jenis: sumber
topik: Windows, kuasa, powercfg, terowong, bateri
dicipta: 2026-12-03
up: "[[PowerShell dan Windows]]"
---
# Elak laptop Windows sleep semasa hos sistem melalui terowong

## Ringkasan dalam 3 ayat
Sistem yang dibuka melalui Cloudflare Quick Tunnel berjalan sepenuhnya pada laptop, jadi bila laptop sleep atau hibernate pengguna luar mendapat ralat Cloudflare (1033/530). Matikan sleep, hibernate dan tindakan tutup penutup bagi mod dicas sahaja dengan `powercfg`, dan rekod nilai asal dahulu dalam skrip pemulihan supaya boleh dipatah balik. Screen off dan lockscreen (Win+L) tidak menjejaskan sistem, tetapi Sign out / Switch user akan menutup proses.

## Perkara penting
- **Baca nilai asal dahulu:** `powercfg /query SCHEME_CURRENT SUB_SLEEP STANDBYIDLE`, `... HIBERNATEIDLE`. Untuk penutup guna `powercfg /qh SCHEME_CURRENT SUB_BUTTONS LIDACTION`, kerana `/query` tidak memaparkan tetapan tersembunyi itu.
- **Ubah (mod dicas sahaja):**
  ```powershell
  powercfg /setacvalueindex SCHEME_CURRENT SUB_SLEEP STANDBYIDLE 0
  powercfg /setacvalueindex SCHEME_CURRENT SUB_SLEEP HIBERNATEIDLE 0
  powercfg /setacvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0   # 0 = Do nothing, 1 = Sleep
  powercfg /setactive SCHEME_CURRENT
  ```
  Nilai dalam saat (0 = tidak pernah). Tidak perlu admin. Tetapan bateri (DC) dibiarkan, jadi laptop mesti terus dicas.
- **Pulihkan:** skrip yang sama dengan nilai asal (pada laptop ini: sleep AC 10800 s, hibernate AC 10800 s, LIDACTION AC 1).
- **Melalui Settings:** System → Power & battery → Screen, sleep, & hibernate timeouts; dan Lid & power button controls (atau Control Panel → Power Options → Choose what closing the lid does).
- **Beza:** screen off = skrin sahaja padam, sistem jalan. Sleep = keadaan dalam RAM, semua berhenti, sambung semula dalam beberapa saat. Hibernate = RAM disalin ke SSD dan laptop mati; terowong mungkin perlu dimulakan semula, dan alamat trycloudflare akan berubah.
- **Semak sama ada laptop pernah sleep:** log System, Kernel-Power 42 (sleep), Power-Troubleshooter 1 (bangun), Kernel-Power 506/507 (modern standby), Kernel-General 12 (boot).
  ```powershell
  Get-WinEvent -FilterHashtable @{LogName='System'; StartTime=(Get-Date).Date; Id=42,1,506,507,12}
  ```
- **Bateri bila sentiasa dicas:** bateri tidak boleh "overcharge" dan lithium-ion tiada memory effect (mitos dari zaman NiCd/NiMH). Yang memendekkan hayat bateri ialah kekal 100% lama dan panas. Lenovo Vantage → Battery Conservation Mode menghadkan cas sekitar 80%.
- **Penutup (lid) dan clamshell mode:** "tutup penutup" = lipat skrin sehingga rapat. Dengan LIDACTION AC = 0, laptop yang dicas terus berjalan bila ditutup. Jika monitor luar bersambung, ia menjadi satu-satunya skrin (perlu papan kekunci dan tetikus luar). Bila guna bateri, laptop tetap sleep bila ditutup walaupun monitor luar bersambung. Jangan masukkan laptop yang masih bercas ke dalam beg, dan biarkan lubang angin terbuka (letak atas stand).

## Sumber asal
- Sesi Claude Code 2026-12-03 semasa sistem [[DMS PKINK - Sistem Arkib Digital]] dibuka melalui terowong.
- Berkait: [[Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba]], [[Spesifikasi laptop Lenovo LOQ 15IAX9]]
- Nota harian: [[2026-12-03]]
