# D3 Music Player

Drop up to 5 tracks and watch them come alive. D3 decodes your music right in the browser, analyzes it (BPM, drops, song structure) and plays it through 8 audio-reactive scenes. Your files never leave your device.

![D3](assets/d3-logo.png)

## Scenes

| Key | Scene | Driven by |
|---|---|---|
| 1 | **PULSE BARS** | Bass-weighted frequency spectrum |
| 2 | **HALO** | Radial spectrum around the track's cover art |
| 3 | **SCOPE** | Oscilloscope; Lissajous mode on stereo tracks |
| 4 | **SPIN** | Vinyl with tonearm that follows track progress |
| 5 | **STARDUST** | 50k GPU particles that burst on beats |
| 6 | **TERRAIN** | Synthwave wireframe landscape built from spectrum history |
| 7 | **WORMHOLE** | Kaleidoscope tunnel, speed locked to BPM |
| 8 | **SHARD** | Halftone icosahedron that shatters on drops |

**TIMELINE** is the scrubber: the full-track waveform, drop markers, and a color strip mapping the song's sections.

## Features

- Drag-and-drop upload, up to 5 tracks (MP3, WAV, OGG, FLAC, M4A)
- Offline analysis per track: BPM, drop detection, sections (intro / build / drop / groove / breakdown / outro)
- **Auto-director** (A): picks scenes to fit each section of the song
- Crossfade between tracks, drag or ↑ to reorder the playlist
- Cover art and title/artist from ID3 tags
- HUD with LED level meters, halftone overlay, fullscreen with auto-hiding controls
- **Lite mode** (L) for phones and slower machines
- Opens with a demo beat generated in the browser, so there's something to play right away

## Keyboard

`Space` play/pause · `←` `→` seek · `↑` `↓` track · `1`–`8` scene · `A` auto · `H` HUD · `D` dots · `L` lite · `F` fullscreen

## Run it

It's one static file. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

Deploy to Vercel by importing this repo (no build step; framework: Other).

## Tech

Vanilla JS, Web Audio API (live FFT plus offline decode for analysis), Canvas 2D for scenes 1–4, Three.js r128 with custom GLSL shaders for scenes 5–8. Fonts: Chakra Petch and JetBrains Mono.

Full project brief: [docs/CONTEXT.md](docs/CONTEXT.md)
