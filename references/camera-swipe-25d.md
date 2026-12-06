# 2.5D Spatial Camera Swipe Patterns (After Effects / Alight Motion Style)

Build crisp 2D typography and graphic layers inside a `perspective` + `preserve-3d` 3D world, driven by a virtual 3D camera that whip-pans, banks, and zooms between spatial lyric anchors. Zero heavy 3D modeling.

## 1. Inverse 3D Camera Rig (`camera25d.ts`)

Place lyric blocks at `(x, y, z, rx, ry, rz)` in pixel world-space, then move the virtual camera between waypoints using tight whip-pan curves:

```ts
import { Easing, interpolate, spring } from "remotion";

export interface SwipeWaypoint {
  frame: number;
  x: number;
  y: number;
  z: number;
  pitch?: number; // rotateX deg
  yaw?: number;   // rotateY deg
  roll?: number;  // rotateZ deg
  zoom?: number;  // base 1.0
}

export function evaluateCamera25D(
  frame: number,
  fps: number,
  waypoints: SwipeWaypoint[],
  beatPulse = 0,
) {
  let idx = 0;
  for (let i = 0; i < waypoints.length; i++) {
    if (frame >= waypoints[i].frame) idx = i;
  }

  const prev = waypoints[Math.max(0, idx - 1)];
  const curr = waypoints[idx];
  const local = Math.max(0, frame - curr.frame);

  // Tight, snappy whip transition (~0.28s feel)
  const raw =
    idx === 0
      ? 1
      : spring({
          frame: local,
          fps,
          config: { damping: 19, stiffness: 220, mass: 0.75 },
        });

  const t = interpolate(raw, [0, 1], [0, 1], {
    easing: Easing.bezier(0.16, 1, 0.3, 1),
    extrapolateLeft: "clamp",
    extrapolateRight: "clamp",
  });

  const lerp = (a: number, b: number) => a + (b - a) * t;
  const tSec = frame / fps;

  // Peak velocity in the middle of a swipe (0 -> 1 -> 0) for subtle whip bank/zoom dip
  const whipVel = idx === 0 ? 0 : Math.sin(Math.min(1, t) * Math.PI);

  return {
    x: lerp(prev.x, curr.x) + Math.sin(tSec * 1.3) * 8,
    y: lerp(prev.y, curr.y) + Math.cos(tSec * 1.0) * 6,
    z: lerp(prev.z, curr.z) + beatPulse * 18 - whipVel * 90,
    pitch: lerp(prev.pitch ?? 0, curr.pitch ?? 0),
    yaw: lerp(prev.yaw ?? 0, curr.yaw ?? 0),
    roll: lerp(prev.roll ?? 0, curr.roll ?? 0) + whipVel * 2.4,
    zoom: lerp(prev.zoom ?? 1, curr.zoom ?? 1) + beatPulse * 0.025,
    whipVel,
  };
}
```

Apply the inverse camera transform inside a `perspective(1200px)` viewport:

```tsx
<div
  style={{
    width: "100%",
    height: "100%",
    perspective: 1200,
    perspectiveOrigin: "50% 50%",
    overflow: "hidden",
    position: "relative",
  }}
>
  <div
    style={{
      position: "absolute",
      inset: 0,
      transformStyle: "preserve-3d",
      transformOrigin: "50% 50%",
      transform: `
        scale(${cam.zoom})
        rotateZ(${-cam.roll}deg)
        rotateY(${-cam.yaw}deg)
        rotateX(${-cam.pitch}deg)
        translate3d(${-cam.x}px, ${-cam.y}px, ${-cam.z}px)
      `,
    }}
  >
    {/* Place 2D planes at distinct 3D world positions */}
    {children}
  </div>
</div>
```

## 2. Placing Crisp 2D Lyric Planes in 3D Space

Each lyric phrase sits centered at `(x, y, z)` with optional 3D tilt (`rx, ry, rz`) so the camera physically swipes *around* and *past* flat editorial typography:

```tsx
<div
  style={{
    position: "absolute",
    left: "50%",
    top: "50%",
    transformStyle: "preserve-3d",
    transform: `
      translate3d(${cue.x}px, ${cue.y}px, ${cue.z}px)
      translate(-50%, -50%)
      rotateX(${cue.rx ?? 0}deg)
      rotateY(${cue.ry ?? 0}deg)
      rotateZ(${cue.rz ?? 0}deg)
    `,
    opacity,
  }}
>
  {/* Masked word-by-word kinetic text + accent bar */}
</div>
```

## 3. Parallax Depth Layers (Zero Heavy 3D Models)

Always separate 2D graphic elements across 3 depth tiers so every camera swipe feels genuinely three-dimensional:
- **Far Background (`z = -900px` to `-500px`):** Smooth atmospheric mesh gradients (using `radial-gradient`, never expensive `filter: blur()`), subtle architectural/editorial lines, or oversized faint watermark type (`opacity: 0.04`).
- **Midground (`z = -250px` to `+120px`):** Thin hairline dividers, tiny corner crosshairs (`+`), beat progress bars, or floating timecode/tag pills (`01 / CHORUS`).
- **Foreground Hero (`z = 0px` to `+260px`):** High-contrast mixed-weight 2D typography (`@remotion/google-fonts`), masked line reveals (`overflow: "hidden"`), and highlight pill wipes.

## 4. Multi-Zone World Travel ("Pindah Tempat, Jangan Situ-Situ Aja")

Moving a camera over one static background still feels like the same room. To make the viewer feel like they are **traveling across different places**:

1. **Use Wide World Coordinates (`2,000px–5,000px+` jumps):**
   - Verse 1 Zone: `(x: 0..2400, y: 0..-600, z: 0..-400)` — e.g. Cold Mist / Slate Horizon
   - Pre-Chorus Zone: `(x: 5200..7400, y: 1200..2200, z: -900..-1600)` — e.g. Deep Violet / Tilted Corridor
   - Chorus Zone (Z-Dive Fly-Through): `(x: 5200, y: 1800, z: -2800..-4600)` — flying *through* the previous lyric plane into a wide open bright/contrast sky!
2. **Anchor Local Environment / Biome Planes per Zone:**
   Place distinct local backdrop plates, color washes (`radial-gradient`), horizon lines, and props at each zone's `(x, y, z)` region—and blend/crossfade the outer ambient gradient smoothly with `interpolate(frame, [zoneStart - 15, zoneStart + 15], ...)` so the entire atmosphere shifts when arriving at a new place.
3. **Alternate 4 Camera Moves (Never Repeat Twice):**
   - **Lateral Whip:** Huge `x` jump + `yaw` (`±14°`) + `roll` bank
   - **Vertical Elevator Drop/Rise:** Huge `y` jump (`±2000px`) + `pitch` (`±10°`)
   - **Z-Dive Fly-Through:** Camera `z` plunges `-1400px` straight *past* the outgoing lyric (which scales past the lens edges) into the next zone behind it
   - **Dutch-Tilt Orbit:** Simultaneous `x`, `z`, `yaw`, and `roll` arc around a centerpiece
4. **Passing Travel Landmarks:** Place thin vertical/horizontal speed lines, floating section markers, or parallax dividers halfway between zones (`x = 3600, z = -300`) so they streak past the camera mid-whip and sell real physical distance.

## 5. Velocity Motion Blur During Swipes

For crisp After Effects-style motion blur during whip-pans without heavy WebGL shaders, wrap the 2.5D stage in `@remotion/motion-blur`:

```tsx
import { CameraMotionBlur } from "@remotion/motion-blur";

<CameraMotionBlur samples={4} shutterAngle={140}>
  <Stage25D />
</CameraMotionBlur>
```

Keep `samples={4}` (fast on 2D DOM layers) or disable during quick still checks when iterating layout.
