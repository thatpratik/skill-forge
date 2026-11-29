# Project layout

```
video/
  package.json
  vite.config.ts
  tsconfig.json
  public/            music, fonts, logos, images, footage
  src/
    config.ts        single source of truth, filled from VIDEO.md
    motion.ts        easing curves and durations from the brief's motion system
    Video.tsx        composition: root, scene sequences, audio
    scenes/          one component per scene
    Root.tsx         <Composition> registration (studio and future render)
    index.ts         registerRoot(Root)
  preview/
    index.html
    main.tsx         Player page the user plays and scrubs
    audit.ts         in-page measurement (see audit.md)
  scripts/
    audit.mjs        headless runner for the audit
```

## package.json scripts

```json
{
  "scripts": {
    "preview": "vite",
    "studio": "remotion studio src/index.ts",
    "audit": "node scripts/audit.mjs http://localhost:5173",
    "render": "remotion render src/index.ts Video out/video.mp4"
  }
}
```

`render` exists for later. Leave it unrun.

## vite.config.ts

```ts
import {defineConfig} from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  root: 'preview',
  publicDir: '../public',
  plugins: [react()],
  server: {port: 5173, strictPort: true},
});
```

## src/config.ts

Shape to fill from the brief. Times are authored in seconds to match `VIDEO.md` and converted once.

```ts
const fps = 30;
const s = (seconds: number) => Math.round(seconds * fps);

export type CopyEntry = {el: string; text: string};
export type Scene = {id: string; label: string; from: number; durationInFrames: number; copy: CopyEntry[]};

const scenes: Scene[] = [
  {id: 'hook', label: 'Hook', from: s(0), durationInFrames: s(2), copy: [{el: 'hook-title', text: 'Verbatim copy from VIDEO.md'}]},
];

export const VIDEO = {
  id: 'Video',
  width: 1920,
  height: 1080,
  fps,
  durationInFrames: s(30),
  safeArea: {top: 54, right: 96, bottom: 54, left: 96},
  palette: {background: '#000000', text: '#ffffff', accent: '#ff0000'} as Record<string, string>,
  fonts: ['Display Face', 'Text Face'],
  minTextPx: 28,
  hold: {wordsPerSecond: 3.5, paddingSeconds: 0.5},
  music: {src: 'music.mp3' as string | null, bpm: 96 as number | null, loop: false, fadeInFrames: s(0.5), fadeOutFrames: s(1.5)},
  scenes,
};

export const beatFrame = (n: number) =>
  VIDEO.music.bpm ? Math.round((n * 60 * fps) / VIDEO.music.bpm) : 0;
```

## src/Video.tsx

```tsx
import {AbsoluteFill, Sequence, interpolate, staticFile, useCurrentFrame} from 'remotion';
import {Audio} from '@remotion/media';
import {VIDEO} from './config';
import {sceneComponents} from './scenes';

export const Video: React.FC = () => {
  const frame = useCurrentFrame();
  const {music, durationInFrames} = VIDEO;
  return (
    <AbsoluteFill data-composition style={{backgroundColor: VIDEO.palette.background}}>
      {VIDEO.scenes.map((scene) => {
        const SceneComponent = sceneComponents[scene.id];
        return (
          <Sequence key={scene.id} name={scene.label} from={scene.from} durationInFrames={scene.durationInFrames}>
            <AbsoluteFill data-scene={scene.id}>
              <SceneComponent />
            </AbsoluteFill>
          </Sequence>
        );
      })}
      {music.src ? (
        <Audio
          src={staticFile(music.src)}
          loop={music.loop}
          volume={interpolate(
            frame,
            [0, music.fadeInFrames, durationInFrames - music.fadeOutFrames, durationInFrames - 1],
            [0, 1, 1, 0],
            {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'},
          )}
        />
      ) : null}
    </AbsoluteFill>
  );
};
```

Replace the four-point volume curve with the brief's energy curve when it gives one.

## src/scenes/index.ts and src/Root.tsx

```ts
import {Hook} from './Hook';

export const sceneComponents: Record<string, React.FC> = {hook: Hook};
```

```tsx
import {Composition} from 'remotion';
import {Video} from './Video';
import {VIDEO} from './config';

export const Root: React.FC = () => (
  <Composition
    id={VIDEO.id}
    component={Video}
    durationInFrames={VIDEO.durationInFrames}
    fps={VIDEO.fps}
    width={VIDEO.width}
    height={VIDEO.height}
  />
);
```

## preview/main.tsx

```tsx
import {Player, PlayerRef} from '@remotion/player';
import {useEffect, useRef, useState} from 'react';
import {createRoot} from 'react-dom/client';
import {Video} from '../src/Video';
import {VIDEO} from '../src/config';
import {audit, seek} from './audit';

declare global {
  interface Window {
    __video?: {
      ready: boolean;
      audit: (step?: number) => Promise<unknown>;
      seek: (frame: number) => Promise<void>;
      errors: string[];
    };
  }
}

const errors: string[] = [];
window.addEventListener('error', (e) => errors.push(e.message));
window.addEventListener('unhandledrejection', (e) => errors.push(String(e.reason)));

const format = (frame: number) => `${(frame / VIDEO.fps).toFixed(2)}s · frame ${frame}`;

const App = () => {
  const ref = useRef<PlayerRef>(null);
  const [frame, setFrame] = useState(0);

  useEffect(() => {
    const player = ref.current;
    if (!player) return;
    const onFrame = () => setFrame(player.getCurrentFrame());
    player.addEventListener('frameupdate', onFrame);
    window.__video = {
      ready: true,
      audit: (step = 1) => audit(player, step),
      seek: (frame) => seek(player, frame),
      errors,
    };
    return () => player.removeEventListener('frameupdate', onFrame);
  }, []);

  return (
    <main style={{maxWidth: 1280, margin: '24px auto', padding: '0 16px', fontFamily: 'system-ui', color: '#ddd'}}>
      <Player
        ref={ref}
        component={Video}
        durationInFrames={VIDEO.durationInFrames}
        compositionWidth={VIDEO.width}
        compositionHeight={VIDEO.height}
        fps={VIDEO.fps}
        controls
        clickToPlay
        style={{width: '100%'}}
      />
      <p style={{fontVariantNumeric: 'tabular-nums'}}>{format(frame)}</p>
      <nav style={{display: 'flex', flexWrap: 'wrap', gap: 8}}>
        {VIDEO.scenes.map((scene) => (
          <button key={scene.id} type="button" onClick={() => ref.current?.seekTo(scene.from)}>
            {scene.label} · {(scene.from / VIDEO.fps).toFixed(1)}s
          </button>
        ))}
      </nav>
    </main>
  );
};

createRoot(document.getElementById('root')!).render(<App />);
```

Give the page `<body style="background:#111">` in `preview/index.html` with a `<div id="root">` and `<script type="module" src="./main.tsx">`.
