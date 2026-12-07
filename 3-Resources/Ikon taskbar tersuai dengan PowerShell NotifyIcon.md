---
jenis: sumber
topik: PowerShell, WinForms, Windows, taskbar
up: "[[PowerShell dan Windows]]"
dicipta: 2026-11-29
---
# Ikon taskbar tersuai dengan PowerShell NotifyIcon

## Ringkasan dalam 3 ayat
Skrip PowerShell 5.1 boleh memaparkan ikon di system tray (sebelah jam) melalui `System.Windows.Forms.NotifyIcon`, dengan ikon yang dilukis semula setiap beberapa saat untuk memaparkan nombor. Teknik ini digunakan untuk Bateri Earphone dan Pembantu Laptop (RAM/CPU/GPU, servis, ping). Ia tidak perlu aplikasi pihak ketiga, tetapi setiap proses menggunakan kira-kira 130 MB RAM.

## Perkara penting
- **Lukis ikon:** guna `Bitmap` 32x32 → `Graphics` → `GetHicon()` → `Icon.FromHandle().Clone()`. Panggil `DestroyIcon` dan `Dispose` ikon lama supaya tiada kebocoran GDI.
- **Bezakan ikon:** lukis simbol daripada fon **Segoe Fluent Icons** (Windows 11) sebagai latar belakang malap, kemudian nombor tebal bergaris hitam (`GraphicsPath.AddString` + `DrawPath` + `FillPath`) di atasnya. Contoh kod: E950 cip, E7B8 kotak, E701 Wi-Fi, E7F6 headphone. Semak rupa pada saiz 20px, iaitu saiz sebenar pada skala 125%.
- **Had tooltip:** `NotifyIcon.Text` dalam .NET Framework hanya terima 63 aksara. Windows sebenarnya benarkan 127. Set medan peribadi `text` melalui reflection, kemudian panggil `UpdateIcon(true)`.
- **Menu klik kanan:** bina semula item `ContextMenuStrip` dalam event `Opening` supaya status sentiasa terkini. Set `$e.Cancel = $false` kerana menu kosong dibatalkan secara lalai.
- **Jangan sekat UI:** ping dan `nvidia-smi` dijalankan dalam thread latar belakang (kelas C# melalui `Add-Type`). Pemasa WinForms hanya membaca nilai terakhir.
- **Satu salinan sahaja:** guna `System.Threading.Mutex` bernama.
- **Mula automatik:** letak pintasan `wscript.exe senyap.vbs skrip.ps1` dalam folder Startup.
- **Fail `.ps1` dengan aksara bukan ASCII** (contohnya `°`) mesti disimpan sebagai UTF-8 dengan BOM.
- Ikon baharu biasanya disorok di bawah **^**. Untuk paparkan terus: Settings → Personalization → Taskbar → Other system tray icons → hidupkan *Windows PowerShell*.

## Sumber asal
- Kod: `C:\Users\syazw\Scripts\PembantuLaptop\pembantu-laptop.ps1`, `Pembantu.cs`, `C:\Users\syazw\Scripts\BTBateri\bt-bateri.ps1`
- Berkait: [[Aplikasi tray PowerShell hilang selepas dilancarkan dari terminal]], [[Kawal tetapan Windows dari PowerShell melalui Add-Type CSharp]], [[Baca bateri peranti Bluetooth dari PowerShell]]
