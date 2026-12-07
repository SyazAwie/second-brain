---
jenis: sumber
topik: pendrive, Android TV, Windows, susun fail
dicipta: 2026-12-02
up: "[[PowerShell dan Windows]]"
---
# Android TV cipta folder telefon pada pendrive

## Ringkasan dalam 3 ayat
Apabila pendrive dicucuk ke Android TV atau Google TV, sistem Android mencipta folder storan standard pada root pendrive: Music, Podcasts, Ringtones, Alarms, Notifications, Pictures, Movies, Download, DCIM, Documents, Audiobooks, Recordings dan Android. Folder-folder itu biasanya kosong. Isinya cuma cache `.thumbnails` (`.database_uuid`, `.nomedia`) dan folder `Android\data\<pakej>` aplikasi seperti `com.google.android.apps.tv.dreamx`. Folder ini boleh dipadam dengan selamat selepas disemak, tetapi ia akan muncul semula setiap kali pendrive dicucuk ke peranti Android.

## Perkara penting
- **Kenal pasti puncanya:** semua folder mempunyai masa cipta yang sama (dalam kes ini 1/12/2026 4:35 PM), dan `Android\data` mengandungi nama pakej Google TV.
- **Semak dahulu sebelum padam:** senaraikan semua fail secara rekursif dan pastikan tiada fail sebenar selain `.nomedia` dan `.database_uuid`. Fail sebenar dipindahkan ke folder asas dahulu.
- **Susunan asas yang dipilih:** Documents, Pictures, Videos, Music dan Downloads. Folder Music, Pictures dan Documents yang sedia ada dikekalkan, kemudian folder `.thumbnails` di dalamnya dibuang.
- **Claude Code:** `Remove-Item "E:\$f"` dalam gelung disekat sebagai "system path", dan mod auto menolak pemadaman pada pendrive sehingga pengguna memberi kebenaran jelas. Guna `-LiteralPath` dengan senarai laluan tetap dan minta kebenaran pengguna dahulu.

## Sumber asal
- Sesi Claude Code 2026-12-02, pendrive SYAZWI (exFAT, 32 GB).

~~~text
# Senarai fail sebenar (abaikan cache Android)
Get-ChildItem E:\ -Recurse -Force -File |
  Where-Object { $_.FullName -notlike 'E:\System Volume Information*' -and $_.Name -notin '.nomedia','.database_uuid' }

# Padam folder Android yang kosong
Remove-Item -LiteralPath 'E:\Podcasts','E:\Ringtones','E:\Alarms','E:\Notifications','E:\Movies','E:\Download','E:\DCIM','E:\Audiobooks','E:\Recordings','E:\Android' -Recurse -Force
Remove-Item -LiteralPath 'E:\Music\.thumbnails','E:\Pictures\.thumbnails' -Recurse -Force
~~~

## Pautan berkaitan
- Indeks: [[PowerShell dan Windows]]
- Nota harian: [[2026-12-02]]
- Berkait: [[Padam selamat dan format pendrive dengan diskpart clean all]] (pendrive yang sama diformat exFAT pada 29 Nov)
