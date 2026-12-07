---
jenis: sumber
topik: PowerShell, C#, Win32 API, Windows
up: "[[PowerShell dan Windows]]"
dicipta: 2026-11-29
---
# Kawal tetapan Windows dari PowerShell melalui Add-Type CSharp

## Ringkasan dalam 3 ayat
Banyak tetapan Windows tiada cmdlet PowerShell, tetapi boleh dikawal melalui API Win32/COM yang dipanggil dari kelas C# yang dikompil dengan `Add-Type -TypeDefinition`. PowerShell 5.1 mengkompil C# 5, jadi elakkan `$"..."`, `?.` dan `nameof`. Semua fungsi di bawah tidak perlu admin.

## Perkara penting
- **Kadar segar skrin:** `EnumDisplaySettings` (senarai mod) dan `ChangeDisplaySettingsEx` dengan `DM_DISPLAYFREQUENCY` serta `CDS_UPDATEREGISTRY`. Pembantu Laptop menggunakannya untuk 144 Hz semasa dicas dan 60 Hz semasa guna bateri. Status kuasa dibaca melalui `SystemInformation.PowerStatus.PowerLineStatus`.
- **Tukar output audio lalai:** senaraikan peranti dengan `IMMDeviceEnumerator`, kemudian set dengan antara muka COM tak berdokumen `IPolicyConfig` (`SetDefaultEndpoint` untuk role 0, 1 dan 2). Parameter rentetan mesti `[MarshalAs(UnmanagedType.LPWStr)]`.
- **Kekunci pintas global:** `RegisterHotKey` pada `NativeWindow`, kemudian tangkap `WM_HOTKEY` (0x0312). Guna `MOD_NOREPEAT`. Ctrl+Alt+Shift+huruf jarang bertembung dengan aplikasi lain, berbanding Ctrl+Alt+huruf yang diguna IntelliJ.
- **Tetingkap sentiasa di atas:** `GetForegroundWindow` + `SetWindowPos(HWND_TOPMOST / HWND_NOTOPMOST)`. Semak status melalui `WS_EX_TOPMOST`.
- **Halang tidur:** `SetThreadExecutionState(ES_CONTINUOUS | ES_SYSTEM_REQUIRED | ES_DISPLAY_REQUIRED)`. Ia mesti dipanggil dari thread yang kekal hidup dan tidak menghalang tidur bila penutup laptop ditutup.
- **Suhu CPU** tidak boleh dibaca dengan tepat tanpa driver admin. Kaunter `Thermal Zone Information` hanya memberi suhu ACPI tetap (~28°C). Suhu GPU NVIDIA boleh dibaca dengan `nvidia-smi`, tetapi ia membangunkan dGPU, jadi baca hanya semasa dicas.

## Sumber asal
- Kod: `C:\Users\syazw\Scripts\PembantuLaptop\Pembantu.cs`
- Berkait: [[Ikon taskbar tersuai dengan PowerShell NotifyIcon]]
