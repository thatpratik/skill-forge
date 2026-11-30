# Review viewer

Three files added to the `video/` project from `video-build`, plus one line in `vite.config.ts`.

```
video/
  preview/review.html       page shell
  preview/review.tsx        viewer: player, timestamped notes, pins, send / approve
  scripts/review-plugin.ts  Vite middleware: serves round state, saves submissions
  scripts/crop.mjs          small-crop capture (≤ 480×480 composition px)
  review/                   round-N.json (user), responses-N.json (Claude), crops/
```

## Files on disk

| File | Written by | Shape |
| --- | --- | --- |
| `review/round-N.json` | viewer, on send | `{round, status: "changes" \| "approved", submittedAt, notes: Note[]}` |
| `review/responses-N.json` | Claude, after the round | `[{id, outcome: "fixed" \| "changed" \| "declined", summary}]` |

`Note` is `{id, frame, time, scene, el, point, text}`: `time` in seconds, `scene` the scene id at that frame, `el` the `data-el` id under the pin (or null), `point` composition pixels (or null).

## vite.config.ts

```ts
import {defineConfig} from 'vite';
import react from '@vitejs/plugin-react';
import {reviewPlugin} from './scripts/review-plugin';

export default defineConfig({
  root: 'preview',
  publicDir: '../public',
  plugins: [react(), reviewPlugin()],
  server: {port: 5173, strictPort: true},
});
```

## scripts/review-plugin.ts

```ts
import type {Plugin} from 'vite';
import {existsSync, mkdirSync, readFileSync, readdirSync, writeFileSync} from 'node:fs';
import {join} from 'node:path';

const dir = join(process.cwd(), 'review');
const readJson = (file: string) => (existsSync(file) ? JSON.parse(readFileSync(file, 'utf8')) : null);

export const reviewPlugin = (): Plugin => ({
  name: 'video-review',
  configureServer(server) {
    server.middlewares.use('/__review', (req, res) => {
      mkdirSync(dir, {recursive: true});
      const done = readdirSync(dir).filter((f) => /^round-\d+\.json$/.test(f)).length;
      const round = done + 1;
      res.setHeader('content-type', 'application/json');

      if (req.method === 'GET') {
        const last = readJson(join(dir, `round-${done}.json`));
        const responses = readJson(join(dir, `responses-${done}.json`));
        res.end(JSON.stringify({round, previous: last ? {notes: last.notes, responses: responses ?? []} : null}));
        return;
      }

      if (req.method === 'POST') {
        let body = '';
        req.on('data', (chunk) => (body += chunk));
        req.on('end', () => {
          const parsed = JSON.parse(body);
          writeFileSync(join(dir, `round-${round}.json`), JSON.stringify({...parsed, round}, null, 2));
          res.end(JSON.stringify({ok: true, round}));
        });
        return;
      }

      res.statusCode = 405;
      res.end('{}');
    });
  },
});
```

## preview/review.html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Video Review</title>
  </head>
  <body style="margin:0;background:#111;color:#ddd;font-family:system-ui,sans-serif">
    <div id="root"></div>
    <script type="module" src="./review.tsx"></script>
  </body>
</html>
```

## preview/review.tsx

```tsx
import {Player, PlayerRef} from '@remotion/player';
import {useEffect, useRef, useState} from 'react';
import {createRoot} from 'react-dom/client';
import {Video} from '../src/Video';
import {VIDEO} from '../src/config';

type Note = {
  id: string; frame: number; time: number; scene: string | null;
  el: string | null; point: {x: number; y: number} | null; text: string;
};
type Response = {id: string; outcome: string; summary: string};
type State = {round: number; previous: {notes: Note[]; responses: Response[]} | null};
type Pin = {x: number; y: number; el: string | null};

const DRAFT_KEY = 'video-review-draft';

const loadDraft = (): Note[] => {
  try {
    return JSON.parse(localStorage.getItem(DRAFT_KEY) ?? '[]');
  } catch {
    return [];
  }
};

const saveDraft = (notes: Note[]) => {
  try {
    localStorage.setItem(DRAFT_KEY, JSON.stringify(notes));
  } catch {
    return;
  }
};

const stamp = (frame: number) => {
  const t = frame / VIDEO.fps;
  return `${Math.floor(t / 60)}:${(t % 60).toFixed(2).padStart(5, '0')}`;
};

const sceneAt = (frame: number) =>
  VIDEO.scenes.find((s) => frame >= s.from && frame < s.from + s.durationInFrames)?.id ?? null;

const isTyping = (target: EventTarget | null) =>
  target instanceof HTMLElement && (target.tagName === 'TEXTAREA' || target.tagName === 'INPUT');

const button = {background: '#2a2a2a', color: '#eee', border: '1px solid #444', borderRadius: 6, padding: '6px 12px', cursor: 'pointer'};

const App = () => {
  const ref = useRef<PlayerRef>(null);
  const [frame, setFrame] = useState(0);
  const [notes, setNotes] = useState<Note[]>(loadDraft);
  const [draft, setDraft] = useState('');
  const [pinning, setPinning] = useState(false);
  const [pin, setPin] = useState<Pin | null>(null);
  const [state, setState] = useState<State | null>(null);
  const [sent, setSent] = useState<string | null>(null);

  useEffect(() => {
    fetch('/__review').then((r) => r.json()).then(setState);
  }, []);

  useEffect(() => saveDraft(notes), [notes]);

  useEffect(() => {
    const player = ref.current;
    if (!player) return;
    const onFrame = () => setFrame(player.getCurrentFrame());
    player.addEventListener('frameupdate', onFrame);
    const onKey = (e: KeyboardEvent) => {
      if (isTyping(e.target)) return;
      if (e.code === 'Space') {
        e.preventDefault();
        player.toggle();
      }
      if (e.code === 'ArrowLeft' || e.code === 'ArrowRight') {
        e.preventDefault();
        const delta = (e.code === 'ArrowLeft' ? -1 : 1) * (e.shiftKey ? VIDEO.fps : 1);
        player.pause();
        player.seekTo(Math.min(VIDEO.durationInFrames - 1, Math.max(0, player.getCurrentFrame() + delta)));
      }
    };
    window.addEventListener('keydown', onKey);
    return () => {
      player.removeEventListener('frameupdate', onFrame);
      window.removeEventListener('keydown', onKey);
    };
  }, []);

  const onPin = (e: React.MouseEvent) => {
    const root = document.querySelector<HTMLElement>('[data-composition]');
    if (!root) return;
    const box = root.getBoundingClientRect();
    const scale = box.width / VIDEO.width;
    const hit = document
      .elementsFromPoint(e.clientX, e.clientY)
      .map((n) => n.closest<HTMLElement>('[data-el]'))
      .find((n): n is HTMLElement => Boolean(n));
    setPin({
      x: Math.round((e.clientX - box.left) / scale),
      y: Math.round((e.clientY - box.top) / scale),
      el: hit?.dataset.el ?? null,
    });
    setPinning(false);
  };

  const addNote = () => {
    const text = draft.trim();
    if (!text) return;
    const note: Note = {
      id: crypto.randomUUID().slice(0, 8),
      frame,
      time: Number((frame / VIDEO.fps).toFixed(3)),
      scene: sceneAt(frame),
      el: pin?.el ?? null,
      point: pin ? {x: pin.x, y: pin.y} : null,
      text,
    };
    setNotes((list) => [...list, note].sort((a, b) => a.frame - b.frame));
    setDraft('');
    setPin(null);
  };

  const submit = async (status: 'changes' | 'approved') => {
    const payload = {status, submittedAt: new Date().toISOString(), notes: status === 'approved' ? [] : notes};
    const res = await fetch('/__review', {
      method: 'POST',
      headers: {'content-type': 'application/json'},
      body: JSON.stringify(payload),
    });
    if (!res.ok) return;
    setNotes([]);
    setSent(status === 'approved'
      ? 'Approved. Claude will run a final check and render the MP4.'
      : `Sent ${payload.notes.length} notes. Claude will tell you when the next round is ready; reload this page then.`);
  };

  const previous = state?.previous;

  return (
    <main style={{display: 'grid', gridTemplateColumns: 'minmax(0, 1fr) 360px', gap: 20, padding: 20, maxWidth: 1600, margin: '0 auto'}}>
      <section>
        <div style={{position: 'relative'}}>
          <Player
            ref={ref}
            component={Video}
            durationInFrames={VIDEO.durationInFrames}
            compositionWidth={VIDEO.width}
            compositionHeight={VIDEO.height}
            fps={VIDEO.fps}
            controls
            clickToPlay={false}
            spaceKeyToPlayOrPause={false}
            style={{width: '100%'}}
          />
          {pinning ? (
            <div onClick={onPin} style={{position: 'absolute', inset: 0, cursor: 'crosshair', outline: '2px dashed #f5c542'}} />
          ) : null}
        </div>
        <p style={{fontVariantNumeric: 'tabular-nums'}}>
          {stamp(frame)} · frame {frame} · scene {sceneAt(frame) ?? '-'}
          <span style={{opacity: 0.6}}> · space play/pause · ←/→ one frame · shift+←/→ one second</span>
        </p>
        <nav style={{display: 'flex', flexWrap: 'wrap', gap: 8}}>
          {VIDEO.scenes.map((s) => (
            <button key={s.id} type="button" style={button} onClick={() => ref.current?.seekTo(s.from)}>
              {s.label} · {stamp(s.from)}
            </button>
          ))}
        </nav>
      </section>

      <aside style={{display: 'flex', flexDirection: 'column', gap: 16}}>
        <h1 style={{fontSize: 18, margin: 0}}>Review round {state?.round ?? '…'}</h1>

        {previous?.responses.length ? (
          <details open style={{background: '#1a1a1a', borderRadius: 8, padding: 12}}>
            <summary>Last round: what changed</summary>
            {previous.responses.map((r) => {
              const note = previous.notes.find((n) => n.id === r.id);
              return (
                <p key={r.id} style={{fontSize: 13}}>
                  <button type="button" style={{...button, padding: '2px 6px'}} onClick={() => note && ref.current?.seekTo(note.frame)}>
                    {note ? stamp(note.frame) : '?'}
                  </button>{' '}
                  <strong>{r.outcome}</strong>: {r.summary}
                </p>
              );
            })}
          </details>
        ) : null}

        {sent ? (
          <p style={{background: '#1d2a1d', padding: 12, borderRadius: 8}}>{sent}</p>
        ) : (
          <>
            <div style={{display: 'flex', flexDirection: 'column', gap: 8}}>
              <label htmlFor="note">Note at {stamp(frame)}</label>
              <textarea
                id="note"
                rows={3}
                value={draft}
                onFocus={() => ref.current?.pause()}
                onChange={(e) => setDraft(e.target.value)}
                style={{background: '#1a1a1a', color: '#eee', border: '1px solid #444', borderRadius: 6, padding: 8}}
              />
              <div style={{display: 'flex', gap: 8, alignItems: 'center'}}>
                <button type="button" style={button} onClick={() => setPinning(!pinning)}>
                  {pinning ? 'Click the frame…' : pin ? 'Re-pin' : 'Pin a spot'}
                </button>
                {pin ? <span style={{fontSize: 12}}>{pin.el ?? 'background'} ({pin.x}, {pin.y})</span> : null}
                <button type="button" style={{...button, marginLeft: 'auto'}} onClick={addNote}>Add note</button>
              </div>
            </div>

            <ol style={{listStyle: 'none', padding: 0, margin: 0, display: 'flex', flexDirection: 'column', gap: 8}}>
              {notes.map((n) => (
                <li key={n.id} style={{background: '#1a1a1a', borderRadius: 8, padding: 10, fontSize: 14}}>
                  <button type="button" style={{...button, padding: '2px 6px'}} onClick={() => ref.current?.seekTo(n.frame)}>
                    {stamp(n.frame)}
                  </button>{' '}
                  {n.el ? <code>{n.el}</code> : null}
                  <p style={{margin: '6px 0'}}>{n.text}</p>
                  <button type="button" style={{...button, padding: '2px 6px'}} onClick={() => setNotes((l) => l.filter((x) => x.id !== n.id))}>
                    Remove
                  </button>
                </li>
              ))}
            </ol>

            <div style={{display: 'flex', gap: 8, marginTop: 'auto'}}>
              <button type="button" style={{...button, flex: 1}} disabled={!notes.length} onClick={() => submit('changes')}>
                Send {notes.length} note{notes.length === 1 ? '' : 's'}
              </button>
              <button type="button" style={{...button, flex: 1, background: '#1f3a24'}} disabled={notes.length > 0} onClick={() => submit('approved')}>
                Approve
              </button>
            </div>
          </>
        )}
      </aside>
    </main>
  );
};

createRoot(document.getElementById('root')!).render(<App />);
```

*Approve* is disabled while notes exist, so approval always means "no changes".

## scripts/crop.mjs

The only image capture in the whole pipeline. It seeks the preview to a frame and saves just the region around one element (or an explicit box), padded 24px, refusing anything over 480×480 composition pixels.

```
node scripts/crop.mjs <frame> <data-el id | x,y,w,h> [out.png]
```

```js
import {chromium} from 'playwright';
import {mkdirSync} from 'node:fs';
import {dirname} from 'node:path';

const MAX = 480;
const PAD = 24;
const [frameArg, target, outArg] = process.argv.slice(2);
if (!frameArg || !target) {
  console.error('usage: node scripts/crop.mjs <frame> <data-el id | x,y,w,h> [out.png]');
  process.exit(2);
}
const frame = Number(frameArg);
const out = outArg ?? `review/crops/f${frame}-${target.replace(/[^\w-]/g, '_')}.png`;

const browser = await chromium.launch();
const page = await browser.newPage({viewport: {width: 1600, height: 2400}, deviceScaleFactor: 2});
await page.goto('http://localhost:5173/');
await page.waitForFunction(() => window.__video?.ready);
await page.evaluate((f) => window.__video.seek(f), frame);
await page.evaluate(() => document.fonts.ready);

const result = await page.evaluate(({target, MAX, PAD}) => {
  const root = document.querySelector('[data-composition]');
  const box = root.getBoundingClientRect();
  const scale = box.width / root.offsetWidth;
  let r;
  if (/^\d+,\d+,\d+,\d+$/.test(target)) {
    const [x, y, w, h] = target.split(',').map(Number);
    r = {x, y, w, h};
  } else {
    const el = root.querySelector(`[data-el="${CSS.escape(target)}"]`);
    if (!el) return {error: `no element "${target}" at this frame`};
    const e = el.getBoundingClientRect();
    r = {x: (e.left - box.left) / scale, y: (e.top - box.top) / scale, w: e.width / scale, h: e.height / scale};
  }
  const x = Math.max(0, r.x - PAD);
  const y = Math.max(0, r.y - PAD);
  const w = Math.min(r.w + PAD * 2, root.offsetWidth - x);
  const h = Math.min(r.h + PAD * 2, root.offsetHeight - y);
  if (w > MAX || h > MAX) return {error: `region ${Math.round(w)}×${Math.round(h)} exceeds ${MAX}×${MAX}; pass a smaller x,y,w,h`};
  return {clip: {x: box.left + x * scale, y: box.top + y * scale, width: w * scale, height: h * scale}, region: {x, y, w, h}};
}, {target, MAX, PAD});

if (result.error) {
  console.error(result.error);
  await browser.close();
  process.exit(1);
}
mkdirSync(dirname(out), {recursive: true});
await page.screenshot({path: out, clip: result.clip});
console.log(JSON.stringify({out, frame, region: result.region}));
await browser.close();
```

Read the saved PNG to look at it. For a large element, crop the part the note is about with an explicit `x,y,w,h` instead of the whole element.
