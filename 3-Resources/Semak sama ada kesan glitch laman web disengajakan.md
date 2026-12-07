---
jenis: sumber
topik: web, debugging
dicipta: 2026-12-02
up: "[[CSS dan UI Web]]"
---
# Semak sama ada kesan glitch laman web disengajakan

## Ringkasan dalam 3 ayat
Laman promosi filem dan game sering guna kesan retro seperti scanlines CRT, teks berkelip dan logo "glitch" yang nampak macam rosak. Cara pantas untuk bezakan reka bentuk daripada pepijat ialah semak nama class dan animasi CSS, serta console browser. Kalau ada nama seperti `glitch`, `scanline`, `flicker` atau `blink` dan console tiada ralat, maka kesan itu disengajakan.

## Perkara penting
- Buka DevTools (F12) dan semak tab Console. Jika tiada ralat merah, laman berfungsi seperti dirancang.
- Jalankan dalam Console untuk senarai animasi CSS dan class berkaitan glitch:
  ```js
  const names=new Set();for(const s of document.styleSheets){try{for(const r of s.cssRules){if(r.type===7)names.add(r.name)}}catch(e){}}
  const cls=[...new Set([...document.querySelectorAll('[class]')].flatMap(e=>[...e.classList]).filter(c=>/glitch|scan|crt|flicker|noise|static|distort/i.test(c)))];
  ({keyframes:[...names],classes:cls})
  ```
- Glitch sebenar biasanya nampak lain: skrin terkoyak, elemen hilang, laman tergantung atau sangat perlahan. Punca lazim ialah hardware acceleration browser atau pemacu GPU.
- Contoh: spideytracker.net (laman promosi *Spider-Man: Brand New Day*) guna class `logo-glitch` dan animasi `ticker-blink` serta `premap-blink`. Kesannya disengajakan.

## Sumber asal
- Sesi Claude Code, 2 Disember 2026: semakan https://spideytracker.net/intl/en/
- Nota harian: [[2026-12-02]]
