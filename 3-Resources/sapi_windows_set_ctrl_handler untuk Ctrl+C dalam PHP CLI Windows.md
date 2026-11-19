---
jenis: sumber
topik: PHP, Windows
dicipta: 2026-11-17
up: "[[PowerShell dan Windows]]"
---
# sapi_windows_set_ctrl_handler untuk Ctrl+C dalam PHP CLI Windows

## Ringkasan dalam 3 ayat
Di Windows, `pcntl_signal` tidak wujud, jadi skrip PHP CLI (contohnya arahan artisan yang berjalan lama) biasanya mati serta-merta bila Ctrl+C ditekan, tanpa sempat mengemas. `sapi_windows_set_ctrl_handler()` (PHP 7.4+, CLI Windows sahaja) mendaftar fungsi yang dipanggil bila Ctrl+C/Ctrl+Break ditekan. Gelung boleh menyemak bendera itu untuk menghentikan proses anak, memadam fail keadaan dan merekod log audit sebelum keluar.

## Perkara penting
- Semak `function_exists('sapi_windows_set_ctrl_handler')` (tiada di Linux/macOS; guna `pcntl_signal(SIGINT, ...)` di sana).
- Pengendali hanya menetapkan bendera; kerja sebenar dibuat dalam gelung utama.
- Gabungkan dengan "degupan" fail keadaan supaya keadaan lama tamat sendiri jika proses tetap dibunuh secara paksa.

## Sumber asal
- Manual PHP: `sapi_windows_set_ctrl_handler`.
- Digunakan dalam `demo:terowong --sebenar` ([[DMS PKINK - Sistem Arkib Digital]]).

## Berkaitan
- Hab: [[PowerShell dan Windows]]
- Nota harian: [[2026-11-17]]
