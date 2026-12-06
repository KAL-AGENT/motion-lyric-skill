# Three.js / @remotion/three 3D Kinetic Patterns

Verified patterns for Remotion 4 + React 19 + `@react-three/fiber` v9 + `three` (`TextGeometry` + GLSL shaders).

> **CRITICAL DETERMINISM & RENDERING RULES:**
> 1. **No `useFrame` accumulation:** Never mutate state inside R3F's `useFrame((_, delta) => ...)` or call unseeded `Math.random()`. Drive **every** camera pose, shader uniform, and particle coordinate directly as a pure function of `useCurrentFrame()` and `fps`.
> 2. **Use `useLayoutEffect` for Camera Updates + `preserveDrawingBuffer: true`:** Remotion's `<ThreeCanvas>` calls `advance()` inside a `useEffect` sibling before child `useEffect`s run. Put camera updates in `useLayoutEffect` and pass `gl={{ preserveDrawingBuffer: true, antialias: true }}` on `<ThreeCanvas>`.
> 3. **Avoid `@react-three/postprocessing` `<EffectComposer>` in headless `frameloop="never"`:** In Remotion headless ANGLE renders, `<EffectComposer>` can leave frames blank because `ThreeCanvas` sets `frameloop="never"`. Achieve neon depth with emissive materials + multi-point rim lighting + GLSL shader backdrops + lightweight additive glow meshes.

## 1. Spatial Camera Flythrough Rig (`cameraRig.ts`)

Scatter lyric scenes across `(x, y, z)` world coordinates and fly the camera between waypoints with `spring` + `expo-out`, banking `roll`, subtle drift, and beat `FOV` punch:

```ts
import { Easing, interpolate, spring } from "remotion";
import * as THREE from "three";

export interface CameraWaypoint {
  frame: number;
  position: [number, number, number];
  target: [number, number, number];
  roll?: number;
  fov?: number;
}

export function evaluateCameraRig(
  frame: number,
  fps: number,
  waypoints: CameraWaypoint[],
  beatPulse: number,
) {
  let activeIdx = 0;
  for (let i = 0; i < waypoints.length; i++) {
    if (frame >= waypoints[i].frame) activeIdx = i;
  }

  const prev = waypoints[Math.max(0, activeIdx - 1)];
  const curr = waypoints[activeIdx];
  const localFrame = Math.max(0, frame - curr.frame);

  const whip =
    activeIdx === 0
      ? 1
      : spring({
          frame: localFrame,
          fps,
          config: { damping: 16, stiffness: 135, mass: 0.9 },
        });

  const t = interpolate(whip, [0, 1], [0, 1], {
    easing: Easing.bezier(0.22, 1, 0.36, 1),
    extrapolateLeft: "clamp",
    extrapolateRight: "clamp",
  });

  const position = new THREE.Vector3(...prev.position).lerp(
    new THREE.Vector3(...curr.position),
    t,
  );
  const target = new THREE.Vector3(...prev.target).lerp(
    new THREE.Vector3(...curr.target),
    t,
  );

  const tSec = frame / fps;
  position.x += Math.sin(tSec * 1.4) * 0.18;
  position.y += Math.cos(tSec * 1.1) * 0.14;
  position.z -= beatPulse * 0.35;

  const baseRoll = (prev.roll ?? 0) + ((curr.roll ?? 0) - (prev.roll ?? 0)) * t;
  const whipBank = Math.sin(Math.min(1, t) * Math.PI) * 0.12;
  const roll = baseRoll + whipBank + Math.sin(tSec * 0.9) * 0.025;

  const fov =
    (prev.fov ?? 52) + ((curr.fov ?? 52) - (prev.fov ?? 52)) * t + beatPulse * 3.8;

  return { position, target, roll, fov };
}
```

Apply inside `<ThreeCanvas>` using `useLayoutEffect`:

```tsx
const CameraDriver: React.FC<{
  frame: number;
  fps: number;
  waypoints: CameraWaypoint[];
  beatPulse: number;
}> = ({ frame, fps, waypoints, beatPulse }) => {
  const { camera } = useThree();
  useLayoutEffect(() => {
    const pose = evaluateCameraRig(frame, fps, waypoints, beatPulse);
    camera.position.copy(pose.position);
    camera.lookAt(pose.target);
    camera.rotateZ(pose.roll);
    if (camera instanceof THREE.PerspectiveCamera) {
      camera.fov = pose.fov;
      camera.updateProjectionMatrix();
    }
  }, [camera, frame, fps, waypoints, beatPulse]);
  return null;
};
```

## 2. True 3D Extruded Typography (`TextGeometry` + Bounding-Box Row Layout)

- **Why `TextGeometry` over `drei` `<Text>`:** `troika-three-text` builds glyphs asynchronously in a Web Worker, which causes missing text on still/first frames unless manually wrapped in `delayRender` + `onSync`. Importing `three/examples/fonts/helvetiker_bold.typeface.json` (with `"resolveJsonModule": true` in `tsconfig.json`) builds **true beveled 3D geometry synchronously** with metallic sides (`material-0` face, `material-1` side extrusion)!
- **Bounding-Box Spacing Rule:** Never hardcode fixed `spacingX` per word—measure `geo.computeBoundingBox()` so short words (`"TO"`, `"IN"`) and long words (`"WELCOME"`, `"EVERY"`) never overlap.

```tsx
import { FontLoader } from "three/examples/jsm/loaders/FontLoader.js";
import { TextGeometry } from "three/examples/jsm/geometries/TextGeometry.js";
import helvetikerBold from "three/examples/fonts/helvetiker_bold.typeface.json";

const PARSED_FONT = new FontLoader().parse(helvetikerBold as never);

function buildRowLayout(words: string[], y: number, gap = 0.65) {
  const built = words.map((word) => {
    const isHero = word.length >= 6 || word === "3D";
    const geo = new TextGeometry(word, {
      font: PARSED_FONT,
      size: isHero ? 0.88 : 0.72,
      depth: isHero ? 0.36 : 0.24,
      curveSegments: 8,
      bevelEnabled: true,
      bevelThickness: 0.035,
      bevelSize: 0.025,
      bevelSegments: 3,
    });
    geo.computeBoundingBox();
    const width = geo.boundingBox!.max.x - geo.boundingBox!.min.x;
    geo.center();
    return { word, geometry: geo, width, y, isHero };
  });

  const totalWidth =
    built.reduce((s, item) => s + item.width, 0) + Math.max(0, built.length - 1) * gap;
  let cursor = -totalWidth / 2;

  return built.map((item) => {
    const x = cursor + item.width / 2;
    cursor += item.width + gap;
    return { ...item, x };
  });
}
```

*(Note: If a project requires Unicode/custom `.ttf`/`.otf` fonts in 3D, render synchronous Hi-DPI `CanvasTexture` planes with `@remotion/google-fonts` loaded via `delayRender()`/`continueRender()`.)*

## 3. Deterministic Particles & GLSL Reactive Backdrop

Never call `Math.random()` inside render without a deterministic seed:

```ts
function seeded(i: number): number {
  const x = Math.sin(i * 12.9898 + 78.233) * 43758.5453;
  return x - Math.floor(x);
}
```

Drive GLSL shader uniforms directly per frame:

```ts
const uniforms = useMemo(() => ({ uTime: { value: 0 }, uPulse: { value: 0 } }), []);
uniforms.uTime.value = frame / fps;
uniforms.uPulse.value = beatPulse;
```

## 4. Sub-Frame Motion Blur (`@remotion/motion-blur`)

For whip-pan sequences where speed blur sells the camera cut, wrap the scene in `<CameraMotionBlur samples={6} shutterAngle={160}>` for final renders (keep `samples={2}` or omit during draft previews to avoid multiplying render time).
