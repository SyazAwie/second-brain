---
jenis: penyelesaian
topik: Android, WhatsApp, SQLite
dicipta: 2026-11-03
up: "[[Android dan Telefon]]"
---
# WhatsApp Android auto tutup - database corrupt

## Masalah
WhatsApp di phone Android (Android 13) tertutup sendiri sejurus selepas dibuka. Laptop pada mulanya tak detect phone langsung melalui ADB.

~~~text
FATAL EXCEPTION: AsyncCommitThread
android.database.sqlite.SQLiteDatabaseCorruptException: database disk image is malformed (code 11 SQLITE_CORRUPT)
~~~

## Punca
- Sambungan: cable pertama hanya untuk cas (tiada wayar data), jadi Windows dan ADB tak nampak phone.
- WhatsApp: fail database chat dalam phone rosak (corrupt). Storage masih cukup, jadi bukan sebab storage penuh.
- Backup terbaru (2 Nov) sudah membawa kerosakan yang sama. Restore daripadanya menyebabkan crash berulang. Backup lebih lama (27 Okt) bersih.

## Penyelesaian
1. Install ADB di Windows: `winget install Google.PlatformTools`.
2. Hidupkan Developer options dan USB debugging, guna cable data, dan Allow USB debugging.
3. Buka WhatsApp sambil baca logcat untuk tangkap crash.
4. Backup ke laptop dahulu: folder `Databases`, `Backups` dan `Media` dalam `/sdcard/Android/media/com.whatsapp/WhatsApp/`.
   - `adb pull` gagal dengan "Not a directory" kerana nama fail terlalu panjang untuk Windows. Guna tar melalui `adb exec-out`, yang menghasilkan satu fail dan mengelakkan had panjang path.
   - Dalam PowerShell, guna `cmd /c` untuk redirect data binari. Paip PowerShell boleh merosakkan data binari.
   - Sahkan backup: `tar -tvf` mesti lulus, dan bilangan fail dalam tar mesti sama dengan bilangan fail dalam phone.
5. `pm clear com.whatsapp` juga memadam folder `Android/media/com.whatsapp`, termasuk backup dan gambar. Sebab itu backup ke laptop wajib dibuat dahulu.
6. Salin backup chat balik ke phone, kemudian sahkan nombor dengan OTP dan tekan Restore.
7. Jika masih crash selepas restore, maksudnya backup itu sendiri rosak. Clear data semula, ambil backup penuh yang lebih lama, namakan semula sebagai `msgstore.db.crypt14`, dan masukkan fail itu sahaja.
8. Pastikan tiada crash, kemudian pulangkan gambar dan video melalui `adb exec-in tar -xf -`.

## Arahan yang berjaya
~~~text
adb devices -l
adb logcat -c
adb shell monkey -p com.whatsapp -c android.intent.category.LAUNCHER 1
adb logcat -d -b crash -v time

cmd /c "adb exec-out tar -cf - -C /sdcard/Android/media/com.whatsapp/WhatsApp Media > Media.tar"
tar -tvf Media.tar

adb shell pm clear com.whatsapp
adb push msgstore-2026-10-27.1.db.crypt14 /sdcard/Android/media/com.whatsapp/WhatsApp/Databases/msgstore.db.crypt14
cmd /c "adb exec-in tar -xf - -C /sdcard/Android/media/com.whatsapp/WhatsApp < Media.tar"
~~~

## Berkaitan
- [[ADB - Android Debug Bridge]]
- [[Salin folder besar Android guna tar melalui adb]]
- Nota harian: [[2026-11-03]]
