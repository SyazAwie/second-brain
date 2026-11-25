---
jenis: sumber
topik: Remotion, video, React, slaid
dicipta: 2026-11-25
up: "[[Video Tutorial dan Rakaman Pelayar]]"
---
# Video slaid HTML ke MP4 dengan Remotion

## Ringkasan dalam 3 ayat
Remotion (React/TypeScript) menukar slaid HTML kepada video MP4 dengan membina semula setiap slaid sebagai komponen React yang dirender bingkai demi bingkai oleh Chrome headless. Semua animasi mesti dikira daripada nombor bingkai (`useCurrentFrame()` + `interpolate()`), bukan CSS transition, supaya hasil render tepat dan boleh diulang. Tempoh video boleh dikira automatik daripada fail audio melalui `calculateMetadata`, jadi video ikut sendiri apabila skrip suara berubah.

## Perkara penting
- **Persediaan tanpa folder bersarang:** `npm init -y` kemudian `npm i remotion @remotion/cli @remotion/google-fonts react react-dom`; tulis sendiri `src/index.ts` (`registerRoot`), `src/Root.tsx` dan `remotion.config.ts`.
- **Unit `cqw` dari HTML:** pada pentas 1920px, 1cqw = 19.2px. Fungsi `cqw(n) = n * 1920 / 100` mengekalkan reka letak asal.
- **Easing CSS:** `cubic-bezier(.2,.7,.2,1)` → `Easing.bezier(0.2, 0.7, 0.2, 1)`; CSS `ease` → `Easing.bezier(0.25, 0.1, 0.25, 1)`.
- **Peralihan crossfade:** setiap slaid ialah `<Sequence>` yang dipanjangkan ~0.9s ke dalam slaid seterusnya sambil pudar keluar; slaid kemudian dilukis di atas.
- **Tempoh automatik:** `calculateMetadata` membuat `fetch(staticFile("audio/manifest.json"))`, kira jumlah bingkai, dan hantar manifest sebagai props.
- **Audio:** dalam Remotion 4.0.5xx, `Audio` sudah deprecated; guna `Html5Audio`.
- **Fon:** `loadFont("normal", { weights: [...], subsets: ["latin"] })` dari `@remotion/google-fonts/<Fon>` menunggu fon dimuat sebelum render.
- **Semak sendiri:** `npx remotion still src/index.ts <ID> out.png --frame=N` untuk bingkai tertentu (selepas animasi, semasa animasi, semasa peralihan) sebelum render penuh.
- **Kelajuan:** 7,085 bingkai 1080p dirender dalam ~200s.
- **Format piksel:** output `yuvj420p` (julat penuh). Warna disahkan tepat dengan mengambil sampel piksel melalui ffmpeg `crop=1:1:x:y,format=rgb24`.

## Sumber asal
- Projek: [[Video Pembentangan ABP 2027 - PPD Pontian]], [[2026-11-25]]
- Berkaitan: [[Sync animasi video dengan masa perkataan edge-tts]], [[Normalkan loudness video ke -16 LUFS dengan ffmpeg loudnorm]]
