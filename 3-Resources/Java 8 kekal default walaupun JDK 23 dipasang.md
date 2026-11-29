---
jenis: penyelesaian
topik: Java, JDK, PATH, JAVA_HOME, Windows, registry
dicipta: 2026-11-29
up: "[[PowerShell dan Windows]]"
---
# Java 8 kekal default walaupun JDK 23 dipasang

## Masalah
JDK 23 sudah dipasang, tetapi `java -version` dan `javac -version` masih memaparkan 1.8.0_301. Alat seperti Maven dan Gradle juga gagal mencari Java.

~~~text
> where.exe java
C:\Program Files\Java\jdk1.8.0_301\bin\java.exe
JAVA_HOME = "C:\Program Files\Java\jdk1.8.0_301"     <- ada tanda petik
~~~

## Punca
- `C:\Program Files\Java\jdk1.8.0_301\bin` dimasukkan **dua kali** dalam System PATH. JDK 23 tidak dimasukkan langsung.
- `JAVA_HOME` disimpan **dengan tanda petik**. Windows menyimpannya sebagai sebahagian nilai, jadi `%JAVA_HOME%\bin` menjadi laluan yang tidak sah.
- Proses yang sudah terbuka (terminal, Claude Code) masih memegang PATH lama walaupun registry sudah dibaiki. Ini boleh mengelirukan semasa pengesahan.

## Penyelesaian
1. Sandarkan nilai **mentah** System PATH, User PATH dan JAVA_HOME ke fail teks. Lihat [[Ubah PATH Windows dengan selamat melalui registry]].
2. Tetapkan `JAVA_HOME` (System, REG_SZ) kepada folder utama JDK 23, **tanpa tanda petik** dan bukan `\bin`.
3. Letakkan `%JAVA_HOME%\bin` di hadapan System PATH, kemudian buang entri literal `jdk1.8.0_301\bin` dan `jdk-23\bin`. Tukar jenis Path kepada REG_EXPAND_SZ supaya `%JAVA_HOME%` dikembangkan.
4. Hantar `WM_SETTINGCHANGE`, kemudian sahkan dalam proses baharu yang dilancarkan melalui Explorer.
5. Sebelum uninstall Java 8, semak aplikasi yang mungkin bergantung padanya. Weka, TLauncher dan Minecraft membawa Java sendiri. SableCC 3.7 berfungsi dengan JDK 23.
6. Uninstall Java 8 JDK dan JRE dengan `msiexec /x {GUID} /qn`, satu demi satu, dan bandingkan PATH/JAVA_HOME selepas setiap satu. Hasilnya tidak berubah, dan kira-kira 520 MB dibebaskan. Lihat [[Audit dan pembersihan ruang cakera Windows]].
7. Entri NetBeans yang tinggal dalam Apps & Features (folder dan uninstaller sudah tiada) dibuang terus daripada registry selepas `reg export`. Lihat [[App masih dalam senarai Installed apps walaupun fail sudah dipadam]].

## Arahan yang berjaya
~~~text
# GUID uninstall daripada UninstallString dalam registry Uninstall
msiexec /x {GUID-JDK8} /qn /norestart /l*v uninstall.log

# Kunci Uninstall dengan nilai rosak: guna .NET, bukan Get-ItemProperty
$k=[Microsoft.Win32.Registry]::LocalMachine.OpenSubKey('SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\<kunci>')
$k.GetValue('DisplayName')
[Microsoft.Win32.Registry]::LocalMachine.DeleteSubKeyTree('SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\<kunci>')
~~~

## Pautan berkaitan
- Nota harian: [[2026-11-29]]
- Berkait: [[Python MSYS2 tiada pip - guna py launcher]] (masalah PATH yang sama), [[Get-ItemProperty gagal Specified cast is not valid pada kunci Uninstall]] (ditemui lagi pada kunci NetBeans), [[Spesifikasi laptop Lenovo LOQ 15IAX9]]
- Susulan: folder `C:\Program Files\NetBeans 8.2` (tiada entri Apps & Features, hanya mengandungi `uninstall.exe`) dibuang selepas isinya disahkan. Uninstaller NetBeans lama memerlukan Java 8, jadi ia tidak dijalankan.
