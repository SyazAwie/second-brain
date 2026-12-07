---
jenis: sumber
topik: MCP, Claude Code, keselamatan, alat AI
dicipta: 2026-11-30
up: "[[Claude Code dan Second Brain]]"
---
# codebase-memory-mcp - penilaian sebelum pasang

## Ringkasan dalam 3 ayat
`DeusData/codebase-memory-mcp` ialah pelayan MCP (ditulis dalam C, lesen MIT) yang mengindeks kod dalam bentuk graf secara lokal, supaya agent AI boleh membuat pertanyaan tanpa membaca banyak fail. Projek ini nampak sah: kira-kira 49k bintang, aktif (v0.12.1, Okt 2026), ramai penyumbang, dan setiap keluaran ada checksum SHA-256, Sigstore cosign, SLSA L3 provenance serta imbasan VirusTotal. **Belum dipasang** setakat 30 Nov 2026.

## Perkara penting
- **Akses luas:** SECURITY.md sendiri menyatakan ia membaca seluruh codebase, menulis fail konfigurasi agent, dan menjalankan proses latar belakang (daemon).
- **Installer menambah banyak benda:** MCP, skills, arahan dan hooks, dengan hooks hidup secara default. Ini menambah konteks atau token setiap sesi. Guna `install --no-hooks` jika tidak mahu hooks.
- **Windows Defender:** ada pengesanan `Trojan:Script/Wacatac.B!ml`, yang projek itu anggap false positive (heuristik ML; 61 daripada ~62 enjin VirusTotal bersih). Issue #1194 (masih terbuka) melaporkan `Trojan:Win32/Peardis.C` pada v0.9.0, dan maintainer menasihatkan supaya fail itu dibiarkan dikuarantin. Jangan matikan Defender.
- Binary Windows tidak ditandatangani (amaran SmartScreen).
- **Percanggahan dokumen:** README kata "no network request of its own accord", tetapi SECURITY.md menyatakan ada semakan versi ke `api.github.com/.../releases/latest`, tanpa data projek.
- **Cara selamat:** muat turun `install.ps1` dan baca dulu, jangan guna `irm | iex`. Sahkan fail dengan:
  `gh attestation verify <fail> --repo DeusData/codebase-memory-mcp --signer-workflow DeusData/codebase-memory-mcp/.github/workflows/_build.yml`
- **Nyahpasang:** `codebase-memory-mcp uninstall`. Indeks graf dikekalkan secara default dalam `~/.cache/codebase-memory-mcp`.
- Paling berguna untuk codebase besar. Untuk projek kecil, manfaatnya kurang.

## Sumber asal
- https://github.com/DeusData/codebase-memory-mcp
- https://github.com/DeusData/codebase-memory-mcp/blob/main/SECURITY.md
- https://github.com/DeusData/codebase-memory-mcp/issues/1194
