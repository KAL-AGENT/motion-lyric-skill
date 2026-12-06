# Remotion Timing, Multi-Band Audio & 2.5D Hybrid Patterns

Reference snippets for lyric timing extraction, multi-band audio analysis, and 2.5D DOM/SVG fallback layers.

## 1. LRC & Word-Level Timing Helpers

Convert standard `.lrc` lines (`[00:12.34] Lyric text`) into frame-aligned cue objects:

```ts
export interface LyricLine {
  startSec: number;
  endSec: number;
  text: string;
}

const LRC_LINE_RE = /^\[(\d{2}):(\d{2}(?:\.\d{1,3})?)\]\s*(.*)$/;

export function parseLrc(raw: string, fallbackDurationSec = 4): LyricLine[] {
  const cues: { startSec: number; text: string }[] = [];

  for (const line of raw.split(/\r?\n/)) {
    const match = line.trim().match(LRC_LINE_RE);
    if (!match) continue;
    const mins = Number(match[1]);
    const secs = Number(match[2]);
    const text = match[3].trim();
    if (!text) continue;
    cues.push({ startSec: mins * 60 + secs, text });
  }

  return cues.map((cue, i) => ({
    startSec: cue.startSec,
    endSec: i < cues.length - 1 ? cues[i + 1].startSec : cue.startSec + fallbackDurationSec,
    text: cue.text,
  }));
}
```

For tight word-by-word kinetic hits (when user only provides an `.mp3`/`.wav`), extract exact timestamps using `faster-whisper` (`word_timestamps=True`) before authoring `lyrics.ts`:

```python
from faster_whisper import WhisperModel
import json

model = WhisperModel("base", device="cpu", compute_type="int8")
segments, _ = model.transcribe("public/track.mp3", word_timestamps=True)
out = [
    {
        "text": seg.text.strip(),
        "start": seg.start,
        "end": seg.end,
        "words": [{"word": w.word.strip(), "start": w.start, "end": w.end} for w in seg.words],
    }
    for seg in segments
]
print(json.dumps(out, indent=2))
```

## 2. Beat-Grid & Multi-Band Audio Analyzer

Split spectrum into `subBass` (kick/camera FOV punch), `mids` (shader flow/ribbon motion), and `highs` (snare/hi-hat flash & chromatic aberration):

```ts
import { useCurrentFrame, useVideoConfig } from "remotion";
import { useAudioData, visualizeAudio } from "@remotion/media-utils";

export function useBeatPulse(bpm: number, offsetSec = 0) {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const timeSec = Math.max(0, frame / fps - offsetSec);
  const beatProgress = (timeSec * (bpm / 60)) % 1;
  return Math.exp(-beatProgress * 5.2);
}

export interface AudioBands {
  subBass: number;
  mids: number;
  highs: number;
}

export function useAudioBands(audioSrc: string): AudioBands {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const audioData = useAudioData(audioSrc);
  if (!audioData) return { subBass: 0, mids: 0, highs: 0 };

  const spectrum = visualizeAudio({
    fps,
    frame,
    audioData,
    numberOfSamples: 64,
  });

  const avg = (start: number, end: number) => {
    let sum = 0;
    for (let i = start; i < end; i++) sum += spectrum[i] ?? 0;
    return sum / Math.max(1, end - start);
  };

  return {
    subBass: Math.min(1, avg(0, 4) * 2.4),
    mids: Math.min(1, avg(4, 16) * 3.2),
    highs: Math.min(1, avg(16, 40) * 4.5),
  };
}
```

## 3. 2.5D CSS Perspective Stage (When Using Vector/DOM Layers)

When the user specifically needs rich custom SVG/DOM illustrations instead of WebGL, wrap the stage in `perspective` + `preserve-3d` and avoid heavy `filter: blur()`/`backdropFilter` (which slows GPU/software compositing—use radial gradients instead):

```tsx
<div
  style={{
    width: "100%",
    height: "100%",
    perspective: 1100,
    overflow: "hidden",
  }}
>
  <div
    style={{
      width: "100%",
      height: "100%",
      transformStyle: "preserve-3d",
      transform: `translate3d(${camX}px, ${camY}px, ${camZ}px) rotateX(${rotX}deg) rotateY(${rotY}deg) rotateZ(${roll}deg)`,
    }}
  >
    {/* Place child layers at distinct translateZ(-200px .. +160px) depths */}
  </div>
</div>
```

## 4. Karaoke Sweep (DOM Fallback)

```tsx
import React from "react";
import { interpolate, useCurrentFrame } from "remotion";

export const KaraokeLine: React.FC<{
  text: string;
  durationFrames: number;
  baseColor?: string;
  activeColor?: string;
}> = ({ text, durationFrames, baseColor = "rgba(255,255,255,0.28)", activeColor = "#ffffff" }) => {
  const frame = useCurrentFrame();
  const pct = interpolate(frame, [0, durationFrames], [0, 100], {
    extrapolateLeft: "clamp",
    extrapolateRight: "clamp",
  });

  return (
    <div style={{ position: "relative", display: "inline-block" }}>
      <span style={{ color: baseColor }}>{text}</span>
      <span
        style={{
          position: "absolute",
          inset: 0,
          color: activeColor,
          clipPath: `inset(0 ${100 - pct}% 0 0)`,
        }}
      >
        {text}
      </span>
    </div>
  );
};
```
