---
jenis: sumber
topik: Android, ADB
dicipta: 2026-11-03
up: "[[Android dan Telefon]]"
---
# ADB - Android Debug Bridge

## Ringkasan dalam 3 ayat
ADB ialah alat baris arahan daripada Google untuk berhubung dengan phone Android dari komputer melalui cable USB. Dengan ADB, kita boleh baca log sistem, salin fail ke dan dari phone, serta urus app tanpa menyentuh skrin. ADB hanya berfungsi selepas USB debugging dihidupkan dan komputer dibenarkan pada phone.

## Perkara penting
- Install di Windows: `winget install Google.PlatformTools`. Tutup dan buka semula terminal supaya PATH dikemas kini.
- Persediaan phone: tekan Build number 7 kali untuk buka Developer options, hidupkan USB debugging, kemudian Allow pada pop-up.
- Cable mesti boleh pindah data. Cable cas sahaja tidak akan dikesan langsung oleh Windows.
- `adb devices -l` untuk semak sambungan.
- `adb logcat -c` untuk kosongkan log, dan `adb logcat -d -b crash -v time` untuk baca rekod crash app.
- `adb shell monkey -p <pakej> -c android.intent.category.LAUNCHER 1` untuk buka app.
- `adb shell dumpsys package <pakej>` untuk tengok versi dan tarikh install/update app.
- `adb pull` dan `adb push` untuk salin fail. Untuk folder besar atau nama fail panjang, guna tar. Lihat [[Salin folder besar Android guna tar melalui adb]].
- `adb shell pm clear <pakej>` memadam data app, termasuk folder `Android/media/<pakej>`. Backup dahulu sebelum guna arahan ini.

## Sumber asal
- Dokumentasi rasmi: https://developer.android.com/tools/adb
- Digunakan dalam [[WhatsApp Android auto tutup - database corrupt]]
