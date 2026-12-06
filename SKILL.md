---
name: motion-lyric-video
description: >-
  Build crisp 2.5D spatial camera-swipe motion graphics, After Effects-style
  kinetic typography, and beat-synced music lyric videos using Remotion
  (React + TypeScript + CSS 3D perspective + @remotion/motion-blur +
  @remotion/media-utils). Use when the user asks to create a lyric video,
  kinetic text animation, 3D-swipe motion edit, audio-reactive visualizer, or
  animated music video.
---

# 2.5D Spatial Swipe & Kinetic Lyric Video Engine

Build sleek, beat-synced **2D-in-3D-space motion graphics and lyric videos**—the After Effects / Alight Motion look: crisp editorial 2D typography, clean graphic accents, and a virtual 3D camera that whip-pans, tilts, zooms, and swipes between spatial planes with real parallax depth.

> **Anti-Slop Rule (IMPORTANT):** Do **NOT** generate heavy/cheesy Three.js 3D modeling (extruded 3D text blocks, wireframe cyber tunnels, floating octahedrons/toruses) unless the user explicitly asks for full WebGL 3D objects. Default to **Mode A (2.5D Spatial Camera Swipe)**.

## Default Stack

- **Mode A (Default — 2.5D Spatial Camera Swipe):**
  - **Core:** `remotion` + `@remotion/cli` + `@remotion/media-utils` + `@remotion/google-fonts`
  - **Spatial Camera & Swipe Blur:** CSS `perspective` + `transformStyle: "preserve-3d"` inverse camera rig + `@remotion/motion-blur` (`<CameraMotionBlur>`) for clean whip-pan motion blur.
- **Mode B (Optional WebGL 3D — ONLY when explicitly requested):** `@remotion/three` + `three` + `@react-three/fiber@9` (see [three-3d-patterns.md](./references/three-3d-patterns.md)).
- **Resolution & FPS Presets:**
  - Landscape (YouTube): `1920x1080`, `60fps`.
  - Vertical (TikTok / Reels / Shorts): `1080x1920`, `60fps` with `10%` top/bottom safe margins.

## Workflow

### 1. Gather Inputs & Precision Timing
Ask only for missing essentials (or build a sleek showcase if the user wants a prototype):
- **Audio file** (`.mp3`, `.wav`, `.m4a`) -> place in `public/`, load via `staticFile()`.
- **Lyrics + Timestamps** in one of:
  - **Word-level JSON (Best for tight hits):** Extract via `faster-whisper` (`word_timestamps=True`) when only an audio file or rough `.lrc` is given—generic `.lrc` files often drift `1–2s`.
  - `.lrc` / `.srt` / `.vtt` subtitles
  - Plain lyrics + BPM (build a beat-locked cue sheet, then refine in Remotion Studio).
- **Visual Direction:** Clean editorial dark, glossy Y2K/AMV, warm filmic, or minimal Swiss typography; font pairing via `@remotion/google-fonts`.

### 2. Scaffold Project (Non-Interactive)
Avoid interactive `create-video` prompts; write `package.json`, `tsconfig.json`, `remotion.config.ts` directly in a dedicated directory (e.g., `C:\Users\inul\.gemini\antigravity\scratch\<project-name>` or active workspace) and install:
```bash
npm install remotion @remotion/cli @remotion/media-utils @remotion/google-fonts @remotion/motion-blur
```

### 3. Build 2.5D Camera Swipe Choreography
Read [2.5D Camera Swipe Patterns](./references/camera-swipe-25d.md) and [Timing & Audio Patterns](./references/remotion-patterns.md) before writing components.

Follow these 7 craft rules:
1. **3D Camera Whip-Swipe Rig ("2D tapi 3D Swipe"):** Scatter crisp 2D lyric cards/clusters across wide `(x, y, z)` coordinates (`1800px–4500px+` spans, not tiny micro-offsets) with varied tilts (`rotateX`, `rotateY`, `rotateZ`). Drive an inverse camera container inside `perspective(1200px)` + `preserve-3d` using snappy `expo-out` (`Easing.bezier(0.16, 1, 0.3, 1)`) + `spring()` whip transitions (`~15–22` frames) with banking `roll` and beat `zoom` push.
2. **Multi-Zone World Travel ("Pindah Tempat, Jangan Situ-Situ Aja"):** Never keep the entire song over one static background! Divide the track into **3–5 distinct spatial zones/biomes** (e.g., *Mist Horizon* -> *Shattered Corridor* -> *Open Moonlight Sky* -> *Warm Memory Room*), each anchored at its own distant world region or entered via **Z-dive fly-through / whip-cut**. Shift palette, local atmosphere planes, lighting temperature, and midground props per zone so the viewer genuinely feels transported to new places.
3. **Motion Variety (No Repetitive Swipes):** Alternate camera choreography between **Lateral Whip-Pans**, **Vertical Drops/Rises**, **Z-Dives** (flying *past/through* the outgoing lyric into the next zone behind it), and **Dutch-Tilt Orbit Swings** (`yaw` + `roll`), placing passing landmark streaks/markers mid-flight to sell speed and distance.
4. **Real Parallax Z-Depth (No Heavy 3D Meshes):** Separate elements across far background (`z = -1000px`), midground graphic accents/hairlines/tags (`z = -280px..+140px`), and foreground hero lyrics (`z = 0..+280px`) so every swipe creates natural foreshortening and parallax sweep.
5. **Editorial Typography & Masked Reveals:** Pair contrasting `@remotion/google-fonts` (e.g., bold geometric sans + italic serif accent or wide display + mono metadata). Wrap sliding lines in `overflow: "hidden"` masks and stagger word pops cleanly—never use raw linear sliding.
6. **Whip Velocity & Motion Blur:** Use `<CameraMotionBlur samples={4} shutterAngle={140}>` around the 2.5D stage (or subtle directional stretch at peak whip velocity) so fast camera swipes feel silky like After Effects.
7. **Multi-Band Audio Reactivity & GPU Discipline:** Split `visualizeAudio({ numberOfSamples: 64 })` into `subBass` (`0..4` -> subtle camera Z-push / scale pulse), `mids` (`4..16` -> ambient gradient drift / bar equalizer), and `highs` (`16..40` -> crisp accent flash / highlight pop). Avoid heavy CSS `filter: blur()` or `backdropFilter` on large full-screen DOM nodes—use crisp `radial-gradient` layers instead.

### 4. Verify & GPU Render Before Full Export
1. Run TypeScript check: `npx tsc --noEmit`.
2. Render 2–3 key still frames (including mid-swipe frames!) and visually inspect typography crispness, safe margins, and parallax alignment:
   ```bash
   npx remotion still src/index.ts <CompositionId> out/check-35.png --frame=35 --gl=angle
   ```
3. Launch live preview when iterating interactively: `npx remotion studio`.
4. Render full MP4 on GPU (omit `--crf` because `--crf` disables hardware acceleration in Remotion):
   ```bash
   npx remotion render src/index.ts <CompositionId> out/final.mp4 --codec=h264 --video-bitrate=14M --gl=angle --hardware-acceleration=if-possible --concurrency=4
   ```
