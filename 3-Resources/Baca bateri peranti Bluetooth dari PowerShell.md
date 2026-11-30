---
jenis: sumber
topik: Bluetooth, PowerShell, Windows, perkakasan
up: "[[PowerShell dan Windows]]"
dicipta: 2026-11-29
---
# Baca bateri peranti Bluetooth dari PowerShell

## Ringkasan dalam 3 ayat
Windows menyimpan peratus bateri peranti Bluetooth sebagai sifat peranti PnP, dan sifat itu boleh dibaca dengan `Get-PnpDeviceProperty` tanpa admin. Bateri hanya wujud jika peranti itu sendiri melaporkannya. Earphone klasik melaporkannya melalui profil Hands-Free, manakala peranti BLE perlu ada Battery Service 0x180F. Tetikus M09 tiada servis bateri dan dongle 2.4G tidak pernah melaporkan bateri, jadi Windows memang tak boleh memaparkannya.

## Perkara penting
- **Kunci bateri:** `{104EA319-6EE2-4701-BD47-8DDBF425BBE5} 2`. Untuk earphone klasik, kunci ini ada pada peranti `BTHENUM\{0000111E-...}` (Hands-Free) yang berkongsi alamat sama.
- **Kunci status bersambung:** `{83DA6326-97A6-4088-9453-A1923F573B29} 15` pada peranti induk `BTHENUM\DEV_<alamat>`. Nilainya Boolean.
- Untuk BLE, semak senarai servis `BTHLEDEVICE\{0000180F-...}`. Jika servis itu tiada, peranti tidak melaporkan bateri.
- Bateri tetikus atau papan kekunci melalui dongle 2.4G hanya boleh dibaca oleh aplikasi pengeluar.

~~~powershell
Get-PnpDevice -PresentOnly | Where-Object InstanceId -like 'BTHENUM\*' | ForEach-Object {
  $b = Get-PnpDeviceProperty -InstanceId $_.InstanceId -KeyName '{104EA319-6EE2-4701-BD47-8DDBF425BBE5} 2' -ErrorAction SilentlyContinue
  if ($null -ne $b.Data) { "$($_.FriendlyName): $($b.Data)%" } }
~~~

## Sumber asal
- Sesi Claude Code 29 Nov 2026 (earphone Lenovo thinkplus XT81, tetikus M09)
- Berkait: [[Ikon taskbar tersuai dengan PowerShell NotifyIcon]]
