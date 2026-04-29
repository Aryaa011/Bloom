# 🌸 Bloom — Send a Bouquet

> A 3D interactive bouquet you can fill with links, a voice message, and a personal note — then send to someone you love.
---

## What is Bloom?

Bloom lets you build a beautiful 3D flower bouquet, place YouTube videos, Spotify songs, Instagram posts, or any link on individual flowers, record a voice message, write a personal note — then share it all as a single link. The receiver opens it and sees a full-screen 3D bouquet with everything waiting inside.

No app download. No account needed. Just one HTML file.

---
live demo: https://app.netlify.com/projects/bloomms
## Features

### Phase 1 — The Bouquet
- Two 3D GLB bouquets — **Rose Bouquet** and **Lilies** — rendered in WebGL via Three.js
- Full **360° orbit drag** — rotate the bouquet freely with mouse or touch
- **Scroll to zoom** in and out
- Gentle **auto-rotation** animation when idle
- Built-in **background switcher** — 8 color themes (dark, purple, navy, wine, forest, sepia, cream, sky)
- **Add any link** — YouTube, Spotify, Instagram, Google Maps, SoundCloud, Twitter, or any URL
- **Rich link cards** float on the bouquet — YouTube shows video thumbnail, Spotify shows album art, all others fetch Open Graph preview
- **Drag cards** anywhere on the bouquet to position them over specific flowers
- **Card size slider** — resize all cards at once or drag the corner handle per card
- **Create / Preview toggle** — see exactly what the receiver will see before sending
- **Share URL** — entire bouquet state encoded into the URL hash, works on any host

### Phase 2 — The Personal Touch
- **Opening message card** — receiver first sees a full-screen message with falling petals before the bouquet reveals
- **Voice message recorder** — record up to 60 seconds directly in the browser
- Live **waveform visualiser** while recording
- **Playback preview** before placing
- **"Place on flower" button** — voice card appears floating on the lily, draggable to any position
- Receiver taps the voice card → audio plays with animated wave bars

### Phase 3 — The Experience
- **Occasion selector** — Love, Birthday, Friendship, Congrats — each changes background gradient and light color
- **Ambient background music** — generative pentatonic melody with harmony layers and reverb, plays softly while viewing the bouquet
- Rotating **album art disc** music player with play/pause and volume control
- Auto-detects YouTube/Spotify links and shows them in the music player
- **Full mobile responsive** — panel slides up from bottom, touch drag, optimized pixel ratio for 60fps on phones

### Voice — Cross-Device (Supabase)
- Voice recordings upload to **Supabase Storage** as public audio files
- Works across any device — sender on desktop, receiver on mobile
- Automatic fallback to base64 if upload fails

---

## Tech Stack

| Layer | Technology |
|---|---|
| 3D Rendering | [Three.js r128](https://threejs.org/) |
| 3D Models | GLB / glTF format (embedded as base64) |
| Audio | Web Audio API — MediaRecorder + AudioContext |
| Voice Storage | [Supabase Storage](https://supabase.com/) |
| Link Previews | YouTube oEmbed, Spotify oEmbed, allorigins proxy |
| Fonts | Google Fonts — Cormorant Garamond + DM Sans |
| Hosting | Any static host (Netlify, Vercel, GitHub Pages) |
| Backend | None — fully client-side except Supabase for voice |

---

## Project Structure

```
bloom/
├── bloom.html          # The entire app — single self-contained file
├── README.md           # This file
```

Both GLB models are embedded as base64 directly inside `bloom.html` — no external assets needed. The file is ~12MB but loads in under 5 seconds on a modern connection.

---

## Getting Started

### 1. Open locally
Just double-click `bloom.html` in any browser. No server needed.

### 2. Host it
Drag `bloom.html` to any of these:

- **Netlify Drop** → [netlify.com/drop](https://netlify.com/drop) — get a live URL in 30 seconds
- **Vercel** → `npx vercel` in the folder
- **GitHub Pages** → push to a repo, enable Pages, set source to root

Your URL will change from the local `file:///...` path to something like `https://your-project.netlify.app`. The share links will automatically use your hosted domain.

### 3. Set up voice (cross-device)

Voice messages already work locally. For cross-device sharing:

1. Create a free project at [supabase.com](https://supabase.com)
2. Go to **Storage → New bucket** → name it `bloom-voice` → toggle **Public** ON
3. Go to **Settings → API Keys** → copy your **Project URL** and **anon key**
4. In `bloom.html`, find this section and replace the values:

```js
const SB_URL = 'https://your-project.supabase.co';
const SB_KEY = 'your-anon-key';
const SB_BUCKET = 'bloom-voice';
```

5. In Supabase → **Storage → bloom-voice → Policies** → add a policy allowing `SELECT` for the `anon` role so anyone with the link can play the audio.

---

## How Sharing Works

When you tap **Send this bouquet**, the entire bouquet state — message, bouquet type, occasion, link cards with positions, voice URL — is encoded into the URL hash:

```
https://yourdomain.com/#b=eyJtIjoidGhpbmtpbmcuLi4...
```

The receiver opens that URL. The app reads the hash, loads the correct 3D model, restores all link cards at their exact positions, shows the opening message card, and plays the ambient music. No database required for anything except voice files.

---

## Customization

### Add more bouquet GLBs
In the `GLB_B64` object, add your new model:
```js
GLB_B64.yourmodel = "base64encodedglbdata...";
```
Then add a button in the bouquet picker and a case in `swapModel()`.

### Change the ambient music notes
Find the `notes` array in `startAmbientMusic()`:
```js
const notes = [261.63, 293.66, 329.63, 392.00, 440.00, 523.25, 587.33, 659.25];
```
These are Hz values for C D E G A C D E (pentatonic scale). Change them to any frequencies you like.

### Add more occasion themes
Add to `OCCASION_THEMES`:
```js
apology: { bg: ['#1a1a2e','#2d2d50'], light: 0x8888ff, bouquet: 'lilies' },
```
Then add a button in the occasion grid HTML.

### Change colors
All colors are CSS variables at the top of the `<style>` block:
```css
:root {
  --rose: #C8546A;
  --rose-d: #a8384e;
  --rose-light: #f0b8c8;
  --cream: #FAF6F0;
  --dark: #0d0810;
}
```

---

## Browser Support

| Browser | Support |
|---|---|
| Chrome 90+ | ✅ Full |
| Edge 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Safari 15+ | ✅ Full |
| Mobile Chrome | ✅ Full |
| Mobile Safari | ✅ Full (mic requires HTTPS) |

> **Note:** Voice recording requires HTTPS when hosted. It works on `localhost` for local testing. Netlify, Vercel, and GitHub Pages all provide HTTPS automatically.

---

## Known Limitations

- **Voice cross-device** requires Supabase setup (see above). Without it, voice works only in the same browser session.
- **Spotify/YouTube audio** — ambient music is generative (Web Audio API). Direct platform audio playback requires their official SDKs and auth tokens, which need a backend.
- **File size** — ~12MB due to embedded GLBs. On slow connections, the loader screen plays while the model parses. Consider hosting GLBs separately and loading via URL for faster initial load on a real deployment.
- **URL length** — very long share URLs (many links + large positions) can hit browser URL limits. The base64 encoding of the state is efficient but voice base64 fallback can make URLs very long — use Supabase to avoid this.

---

## Roadmap

- [ ] More GLB bouquet varieties
- [ ] Spotify/YouTube audio via official embeds (needs backend)
- [ ] Sender notification when receiver opens bouquet (Supabase Realtime)
- [ ] Multiple pages / bouquet gallery
- [ ] Custom domain support for share links
- [ ] PWA — installable as an app

---

## License

MIT — use it, remix it, send flowers with it.

---

*Made with ❤️ and Three.js*
