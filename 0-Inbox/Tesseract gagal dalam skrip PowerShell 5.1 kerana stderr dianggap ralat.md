---
jenis: penyelesaian
topik: PowerShell, Tesseract, OCR, Windows
dicipta: 2026-11-29
up: "[[PowerShell dan Windows]]"
---
# Tesseract gagal dalam skrip PowerShell 5.1 kerana stderr dianggap ralat

## Masalah
Skrip PowerShell 5.1 yang ada `$ErrorActionPreference = 'Stop'` gagal sebaik sahaja memanggil `tesseract.exe`, walaupun Tesseract sebenarnya berjaya. Log ralat cuma menunjukkan mesej biasa Tesseract:

~~~text
Estimating resolution as 538
~~~

## Punca
- Tesseract menulis mesej maklumat biasa ke **stderr**.
- Dalam PowerShell 5.1, output stderr daripada program luar ditukar menjadi rekod ralat (NativeCommandError). Ini berlaku walaupun ada `2>$null`.
- Jika `$ErrorActionPreference = 'Stop'`, rekod itu menjadi ralat yang menghentikan skrip.
- Masalah sama berlaku pada FFmpeg dan program lain yang menulis log ke stderr.

## Penyelesaian
1. Set `$ErrorActionPreference = 'Continue'` sebelum memanggil program luar seperti itu (atau dalam blok itu sahaja).
2. Semak kejayaan berdasarkan hasilnya (fail output wujud atau `$LASTEXITCODE`), bukan berdasarkan stderr.
3. Pilihan lain: `Start-Process -Wait -NoNewWindow -RedirectStandardError <fail-log>`. Cara ini tak mencetuskan rekod ralat.
4. Berkait: fail `.ps1` yang ada aksara bukan ASCII (contohnya `°` atau `→`) mesti disimpan sebagai **UTF-8 dengan BOM**. Tanpa BOM, PowerShell 5.1 membacanya sebagai ANSI. Lihat [[PowerShell 5.1 merosakkan aksara UTF-8 (mojibake)]].

## Arahan yang berjaya
~~~powershell
$ErrorActionPreference = 'Continue'   # Tesseract tulis mesej biasa ke stderr
& 'C:\Program Files\Tesseract-OCR\tesseract.exe' $gambar $asasOutput -l eng 2>$null
if (-not (Test-Path "$asasOutput.txt")) { throw 'Tesseract gagal membaca gambar' }

# Simpan semula skrip sebagai UTF-8 dengan BOM
$t = [IO.File]::ReadAllText($f, [Text.Encoding]::UTF8)
[IO.File]::WriteAllText($f, $t, (New-Object Text.UTF8Encoding $true))
~~~

Konteks: menu klik kanan "Salin teks dari gambar" dalam `C:\Users\syazw\Scripts\PembantuLaptop\alat-fail.ps1`.
