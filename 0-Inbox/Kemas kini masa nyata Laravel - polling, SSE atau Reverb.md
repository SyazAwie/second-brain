---
jenis: sumber
topik: Laravel, masa nyata, seni bina
dicipta: 2026-12-06
up: "[[Laravel]]"
---
# Kemas kini masa nyata Laravel - polling, SSE atau Reverb

## Ringkasan dalam 3 ayat
Untuk sistem dalaman ~100 staf di belakang Cloudflare, dengan satu pelayan Apache/Linux dan satu pelayan Windows, polling ringan setiap 20 s bersama Web Push memberi hasil terbaik untuk usaha yang paling kecil. SSE memegang satu pekerja PHP bagi setiap tab terbuka dan diputuskan oleh Cloudflare selepas ~100–125 s senyap. Laravel Reverb paling pantas tetapi memerlukan proses yang sentiasa berjalan serta konfigurasi proksi WebSocket oleh pentadbir pada kedua-dua pelayan.

## Perkara penting
- Polling: satu endpoint ringkasan untuk semua kiraan (loceng, lencana sidebar, status dokumen yang dibuka); berhenti bila tab tersembunyi (`document.hidden`), semak serta-merta bila tab kembali kelihatan; 100 tab ÷ 20 s = 5 permintaan/s. Diukur: ~170 ms termasuk terowong.
- Web Push mempercepat: `sw.js` menghantar `postMessage` kepada tab yang terbuka bila push tiba, tab terus menyemak.
- Senarai dan halaman dokumen: papar banner "Muat semula" (role="status") dan jangan muat semula automatik, supaya pengguna tidak hilang tempat atau borang separuh diisi.
- Endpoint mesti melalui polisi yang sama; rekod yang tidak boleh dilihat diabaikan (tiada petunjuk kewujudan).
- Kiraan untuk layout dan endpoint perlu datang dari satu fungsi supaya sentiasa sama.
- Cloudflare menyokong WebSocket pada semua pelan; tamat masa baca proksi ~100–125 s (Enterprise boleh dinaikkan).

## Sumber asal
- Kerja v1.2.0 Phase 4 [[DMS PKINK - Sistem Arkib Digital]], 2026-12-06; pengguna memilih polling + Web Push.
- Dokumentasi Laravel Reverb (production: process manager, reverse proxy `/app` dan `/apps`); Cloudflare connection limits dan error 524.
- Nota harian: [[2026-12-06]]
