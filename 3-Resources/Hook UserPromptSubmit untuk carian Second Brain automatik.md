---
jenis: sumber
topik: Claude Code, hooks, Obsidian, Second Brain
dicipta: 2026-11-30
up: "[[Claude Code dan Second Brain]]"
---
# Hook UserPromptSubmit untuk carian Second Brain automatik

## Ringkasan dalam 3 ayat
Sebelum ini Claude hanya merujuk vault apabila ia sendiri ingat untuk berbuat demikian, berdasarkan arahan teks dalam CLAUDE.md, dan hanya untuk ralat teknikal. Kini hook `UserPromptSubmit` (`~/.claude/hooks/vault-recall.js`) mencari kata kunci daripada setiap mesej dalam vault, lalu menyuntik sehingga 5 nota berkaitan ke konteks Claude. Ia berjalan dalam kira-kira 0.1 saat dan tidak mengeluarkan apa-apa untuk mesej pendek, slash command atau perbualan biasa.

## Perkara penting
- **Skop carian:** 0-Inbox, 1-Projects, 2-Areas, 3-Resources dan 4-Archives. Daily, Templates dan Lampiran tidak dicari.
- **Pemarkahan:** padanan tajuk +3, padanan isi +1. Nota hanya disenaraikan jika ada sekurang-kurangnya satu padanan tajuk dan satu padanan lain, atau tiga padanan isi. Hasil yang markahnya kurang separuh daripada hasil terbaik dibuang.
- **Pengajaran:** padanan substring menghasilkan padanan palsu ("port" padan "import", "tulis" padan "ditulis"). Ia dibaiki dengan regex yang hanya padan dari awal perkataan: `(?:^|[^\p{L}\p{N}])kata`.
- Senarai stopword BM santai (aku, nak, tak, je, buat, check ...) dan English diperlukan supaya perkataan biasa tidak dipadankan.
- **Output hook:** JSON `hookSpecificOutput.additionalContext` untuk konteks Claude, dan `systemMessage` ("Second Brain: N nota berkaitan dijumpai") untuk paparan kepada pengguna.
- **Had:** padanan perkataan sahaja, tiada sinonim ("storan" tidak padan "storage"). Sebab itu CLAUDE.md global masih mengarahkan Claude membuat Grep sendiri sebelum kerja teknikal.
- **Uji paip:** `printf '{"prompt":"..."}' | node ~/.claude/hooks/vault-recall.js`
- Didaftarkan dalam `~/.claude/settings.json` di bawah `hooks.UserPromptSubmit`. Semak atau matikan melalui `/hooks`.

## Sumber asal
- Dibina dalam sesi Claude Code, 30 Nov 2026
