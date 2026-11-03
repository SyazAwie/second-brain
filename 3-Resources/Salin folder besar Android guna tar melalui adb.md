---
jenis: sumber
topik: Android, ADB, tar
dicipta: 2026-11-03
up: "[[Android dan Telefon]]"
---
# Salin folder besar Android guna tar melalui adb

## Ringkasan dalam 3 ayat
`adb pull` berhenti terus apabila nama fail terlalu panjang untuk Windows, dengan ralat "Not a directory". Cara yang lebih selamat ialah bungkus folder dalam phone menjadi satu fail tar yang dihantar terus melalui `adb exec-out`, dan pulangkan semula melalui `adb exec-in`. Dalam PowerShell, redirect data binari mesti dibuat melalui `cmd /c`, kerana paip PowerShell boleh merosakkan data binari.

## Perkara penting
- Backup dari phone ke laptop:
  `cmd /c "adb exec-out tar -cf - -C /sdcard/<folder induk> <folder> > backup.tar"`
- Sahkan backup: `tar -tvf backup.tar` mesti lulus tanpa ralat, dan bilangan fail mesti sama dengan `find <folder> -type f | wc -l` dalam phone.
- Pulangkan ke phone:
  `cmd /c "adb exec-in tar -xf - -C /sdcard/<folder induk> < backup.tar"`
- Untuk pulangkan sebahagian sahaja, `tar` Windows (bsdtar) boleh bina tar baharu daripada tar sedia ada:
  `tar -cf kecil.tar --exclude "Media/Folder Besar" "@backup.tar"`
- Kelajuan: ke laptop lebih kurang 0.5 GB seminit, tetapi ke phone lebih perlahan (lebih kurang 0.27 GB seminit), terutamanya untuk banyak fail kecil.
- Jika salinan dihentikan separuh jalan, proses `tar` dalam phone mungkin masih hidup. Semak dengan `ps -A | grep tar`, kemudian hentikan dengan `kill`.
- Fail terakhir yang sedang ditulis semasa dihentikan mungkin tidak lengkap. Pulangkan semula kemudian untuk menindihnya.

## Sumber asal
- Pengalaman semasa [[WhatsApp Android auto tutup - database corrupt]]
- Lihat juga [[ADB - Android Debug Bridge]]
