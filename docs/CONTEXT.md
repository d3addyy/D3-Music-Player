# D3 Music Player — Project Context

> Hand this file to any AI model or developer to get them up to speed on the project.
> **Status:** Planning complete. Nothing built yet. Do not start building until D3 says "start."

---

## 1. What we're building

A web app where people upload **1 to 5 music tracks**. The site analyzes each track and plays it in a player wrapped in **audio-reactive visuals**: scenes that move, pulse, explode and morph based on the actual music.

- **Name:** D3
- **URL / project slug:** `d3musicplayer` (e.g. `d3musicplayer.vercel.app`)
- **Owner:** D3 (designer, runs a graphic design practice; wants this to look sick, not generic)

---

## 2. Core principles

1. **Everything runs in the browser.** Audio files never leave the user's device: no uploads to a server, no storage, no hosting costs, and no copyright liability for hosting other people's music.
2. **It should feel like a music video, not a screensaver.** That's why the auto-director mode (section 6) exists.
3. **Dark theme.** The red D3 logo has to pop.
4. **Build in phases.** Each phase ships something playable before the next one starts.

---

## 3. Brand & design

### Palette (read from D3's swatch image; verify the exact hex values against the original)

| Role | Color | Hex |
|---|---|---|
| Primary / accent (logo red) | Red | `#E2142A` |
| Secondary accent / warm highlight | Cream-peach | `#FFE1B7` |
| Muted UI / secondary text / borders | Gray | `#5A5A5A` |
| Background | Black | `#000000` |
| Primary text / high contrast | White | `#FFFFFF` |

**Usage rules**
- The background is black (or near-black layers built from it). Red is the hero color, used for the logo, active states, peaks and beat flashes.
- Cream-peach is the secondary visual color, for warm glows and particle mixes, so the visuals aren't 100% red.
- White is for text and the brightest sparks. Gray is for inactive UI.

### Logo
- The "D3" wordmark: aggressive, angular, slanted letterforms with a **red halftone-dot texture** and a sharp slash tail.
- The supplied logo image is on a **white background**. The site is dark, so it needs a **transparent PNG or SVG version** before building (or the background gets removed during the build).

### Visual language (derived from the logo)
- **Halftone dots** are the signature motif. Use them as a screen-overlay option, in particle styling, and on UI textures.
- **Sharp angles and slashes**: angled cuts on panels and buttons, diagonal transitions between scenes.
- Overall vibe: aggressive, energetic, street/esports-poster energy rather than soft synthwave pastel.

---

## 4. The 9 visualizer scenes (LOCKED)

| # | Scene | What it is | Audio driver | Best for |
|---|---|---|---|---|
| 1 | **PULSE BARS** | Mirrored frequency spectrum with glow trails; log scale weighted so the bass hits | FFT frequency bands | Electronic, anything punchy |
| 2 | **HALO** | Radial spectrum circling the track's cover art (pulled from ID3 tags) or a generated orb; breathes with the kick | FFT + bass energy | Pop, hip-hop, album tracks |
| 3 | **SCOPE** | Neon oscilloscope; Lissajous mode on stereo tracks (L/R phase draws geometric loops) | Time-domain signal / stereo phase | Synthwave, minimal, retro |
| 4 | **TIMELINE** | The full-track waveform pre-rendered as the scrubber; shows drops before they arrive; click to seek | Offline full-track analysis | Always present (player UI) |
| 5 | **STARDUST** | ~50k GPU particles that explode on beats and swirl with the mids (flagship scene) | Beat onsets + mids | EDM, high-energy drops |
| 6 | **TERRAIN** | Wireframe landscape scrolling toward the viewer; spectrum history forms the mountains | FFT history | Synthwave, cinematic builds |
| 7 | **WORMHOLE** | Tunnel/kaleidoscope shader; speed tied to BPM, symmetry count jumps on section changes | Tempo + song structure | Build-ups, trance, psych |
| 8 | **SHARD** | Icosahedron that warps with noise and shatters on big drops | Drop detection + bass | Heavy drops, dubstep, trap |
| 9 | **SPIN** | Vinyl/turntable with cover art, tonearm and a subtle wave halo | Subtle volume pulses | Lo-fi, acoustic, chill |

**Overlay (not a scene):** a toggleable **HUD** layer with LED level meters (VU), BPM, and track title/artist.

### Deliberately cut or postponed (and why)
- **AI-generated / neural visuals:** real-time generative AI needs GPU servers and costs money per second of playback. The surreal look gets faked with shaders instead.
- **Kinetic lyrics:** lyrics can't be extracted from audio for free. That needs speech-to-text on a server or manual lyric/timing input. Pushed to a later phase.
- **Standalone VU meter scene:** too boring as a full scene, so it became part of the HUD overlay.

---

## 5. Audio pipeline

**Live (every frame)**
- Web Audio API `AnalyserNode` provides frequency data (FFT) and time-domain data (waveform).
- Stereo is split via `ChannelSplitterNode` for SCOPE's Lissajous mode.
- Band energies: sub-bass, bass, low-mid, mid, high-mid, treble, smoothed.
- Beat detection: energy-based onset detection on the low bands.

**Offline (once per track, on upload)**
- `decodeAudioData` decodes the full file, then the track is analyzed for:
  - BPM estimate
  - Loudness envelope across the whole song (feeds TIMELINE)
  - Section changes: intro, build, drop, breakdown, outro (energy-based)
  - "Bass-heaviness" and overall energy profile (feeds auto-director scene choice)
- Cover art and title/artist are read from ID3/metadata tags when present.

---

## 6. Auto-director mode

The player picks and switches scenes automatically based on the offline analysis:
- Quiet intro: SPIN or HALO
- Build-up: WORMHOLE, accelerating
- Drop: STARDUST or SHARD
- Breakdown: SCOPE or TERRAIN
- Transitions are timed to beats and section boundaries (diagonal-slash wipes to match the brand).

Manual mode lets the user pick any scene and lock it.

---

## 7. Player features

- Drag-and-drop or file-picker upload, **max 5 tracks**, about 20 min each as a soft cap.
- Formats: anything the browser decodes (MP3, WAV, OGG, FLAC, M4A).
- Playlist with reordering, next/prev, and crossfade between tracks.
- Fullscreen mode, with controls that auto-hide when the mouse/touch is idle.
- Keyboard shortcuts: space = play/pause, arrows = seek/track, 1–9 = scene, F = fullscreen, H = HUD, A = auto-director.
- **Lite mode** for weaker devices and phones: fewer particles, cheaper shaders, lower render resolution. It auto-detects and can be toggled by hand.

---

## 8. Tech stack (planned)

- Vanilla JS or a lightweight setup (Vite) to keep it fast.
- **Web Audio API** for analysis.
- **Three.js + custom GLSL shaders** for STARDUST, TERRAIN, WORMHOLE, SHARD.
- **Canvas 2D** for PULSE BARS, HALO, SCOPE, TIMELINE, SPIN.
- A small ID3 tag reader library for cover art and metadata.
- Hosting: **Vercel** (project name `d3musicplayer`); a GitHub repo is optional.

---

## 9. Build phases

1. **Shell:** upload, playlist, player controls, audio pipeline, PULSE BARS, TIMELINE, branding/theme.
2. **2D scenes:** HALO, SCOPE, SPIN, plus the HUD overlay.
3. **3D scenes:** STARDUST, TERRAIN, WORMHOLE, SHARD, plus lite mode.
4. **Auto-director:** offline analysis, scene choreography, beat-synced transitions.
5. **Later / maybe:** kinetic lyrics, export a video clip, shareable presets.

---

## 10. Open questions (to settle before or during Phase 1)

- Exact hex codes: confirm against the original swatch.
- Logo: is a transparent PNG/SVG available?
- Phone-first or desktop-first? Recommendation: support both, with lite mode auto-enabled on mobile.
- Deploy target: confirm Vercel, plus whether a custom domain will be used later.
