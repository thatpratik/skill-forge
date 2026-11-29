# Audit

The audit is the only verification. It runs inside the preview page, seeks the Player to each frame, reads the DOM, and returns a JSON report. No pixels are captured.

## What it checks

| Check | Rule | Source in config |
| --- | --- | --- |
| `scene-timing` | Scenes are contiguous, start at 0, end at `durationInFrames`; at every frame the mounted `[data-scene]` set equals the scenes covering that frame | `scenes` |
| `bounds` | Visible text and logos sit inside the safe area; any visible element without `data-bleed` sits inside the frame | `safeArea`, `width`, `height` |
| `clipped` | Text elements have no overflow (`scrollWidth`/`scrollHeight` beyond client size) | — |
| `overlap` | Visible text elements don't intersect each other unless one has `data-allow-overlap` | — |
| `palette` | Text color and any non-transparent background are palette colors | `palette` |
| `font` | First family of each text element is a brief font and is loaded (`document.fonts.check`) | `fonts` |
| `text-size` | Text is at least the minimum size, in composition pixels | `minTextPx` |
| `contrast` | Text at full opacity has WCAG contrast ≥ 4.5 (≥ 3 for 24px+ or bold 19px+) against its nearest background | `palette.background` fallback |
| `copy` | Every scene's `copy` entry appears with exactly that text inside that scene | `scenes[].copy` |
| `hold` | Each text element stays at ≥ 0.9 opacity for at least `words ÷ wordsPerSecond + paddingSeconds` | `hold` |
| `flash` | No more than 3 large background luminance swings (Δ ≥ 0.1) in any one-second window | — |
| `music` | Track loads, decodes, and lasts at least the video (unless looped) | `music` |
| `console` | No page errors during the whole scrub | — |

A check that the brief lists as a deliberate exception is fixed by adjusting config or tags (e.g. `data-allow-overlap`), never by deleting the check.

## preview/audit.ts

```ts
import type {PlayerRef} from '@remotion/player';
import {VIDEO} from '../src/config';

type Issue = {check: string; el?: string; firstFrame?: number; count: number; detail: string};
type Measured = {
  id: string; kind: string; scene: string | undefined;
  x: number; y: number; w: number; h: number; opacity: number;
  color: string; background: {hex: string; alpha: number}; surface: string;
  family: string; size: number; weight: number; text: string;
  clipped: boolean; fontReady: boolean; bleed: boolean; allowOverlap: boolean;
};

const parseColor = (value: string) => {
  const m = value.match(/rgba?\(([^)]+)\)/);
  if (!m) return {hex: value, alpha: 1};
  const [r, g, b, a = '1'] = m[1].split(/[\s,/]+/).filter(Boolean);
  const hex = '#' + [r, g, b].map((v) => Math.round(Number(v)).toString(16).padStart(2, '0')).join('');
  return {hex, alpha: Number(a)};
};

const luminance = (hex: string) => {
  const [r, g, b] = [1, 3, 5]
    .map((i) => parseInt(hex.slice(i, i + 2), 16) / 255)
    .map((v) => (v <= 0.03928 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4));
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
};

const contrast = (a: string, b: string) => {
  const [hi, lo] = [luminance(a), luminance(b)].sort((p, q) => q - p);
  return (hi + 0.05) / (lo + 0.05);
};

const effectiveOpacity = (el: HTMLElement, root: HTMLElement) => {
  let opacity = 1;
  for (let node: HTMLElement | null = el; node && node !== root.parentElement; node = node.parentElement) {
    const cs = getComputedStyle(node);
    if (cs.display === 'none' || cs.visibility === 'hidden') return 0;
    opacity *= Number(cs.opacity);
  }
  return opacity;
};

const surfaceColor = (el: HTMLElement, root: HTMLElement) => {
  for (let node: HTMLElement | null = el; node && node !== root.parentElement; node = node.parentElement) {
    const bg = parseColor(getComputedStyle(node).backgroundColor);
    if (bg.alpha > 0.5) return bg.hex;
  }
  return VIDEO.palette.background;
};

const getRoot = () => document.querySelector<HTMLElement>('[data-composition]')!;

const measure = (): Measured[] => {
  const root = getRoot();
  const box = root.getBoundingClientRect();
  const scale = box.width / VIDEO.width;
  return [...root.querySelectorAll<HTMLElement>('[data-el]')].map((el) => {
    const r = el.getBoundingClientRect();
    const cs = getComputedStyle(el);
    const family = cs.fontFamily.split(',')[0].replace(/["']/g, '').trim();
    return {
      id: el.dataset.el!,
      kind: el.dataset.kind ?? 'shape',
      scene: el.closest<HTMLElement>('[data-scene]')?.dataset.scene,
      x: (r.left - box.left) / scale,
      y: (r.top - box.top) / scale,
      w: r.width / scale,
      h: r.height / scale,
      opacity: effectiveOpacity(el, root),
      color: parseColor(cs.color).hex,
      background: parseColor(cs.backgroundColor),
      surface: surfaceColor(el.parentElement ?? el, root),
      family,
      size: parseFloat(cs.fontSize),
      weight: Number(cs.fontWeight),
      text: (el.textContent ?? '').replace(/\s+/g, ' ').trim(),
      clipped: el.scrollWidth > el.clientWidth + 1 || el.scrollHeight > el.clientHeight + 1,
      fontReady: document.fonts.check(`${cs.fontWeight} 16px "${family}"`),
      bleed: el.hasAttribute('data-bleed'),
      allowOverlap: el.hasAttribute('data-allow-overlap'),
    };
  });
};

export const seek = (player: PlayerRef, frame: number) =>
  new Promise<void>((resolve) => {
    player.pause();
    player.seekTo(frame);
    requestAnimationFrame(() => requestAnimationFrame(() => resolve()));
  });

const intersects = (a: Measured, b: Measured) =>
  a.x < b.x + b.w && b.x < a.x + a.w && a.y < b.y + b.h && b.y < a.y + a.h;

export const audit = async (player: PlayerRef, step = 1) => {
  await document.fonts.ready;
  const issues = new Map<string, Issue>();
  const report = (check: string, frame: number | undefined, detail: string, el?: string) => {
    const key = `${check}|${el ?? ''}|${detail}`;
    const existing = issues.get(key);
    if (existing) existing.count += 1;
    else issues.set(key, {check, el, firstFrame: frame, count: 1, detail});
  };

  const palette = new Set(Object.values(VIDEO.palette).map((h) => h.toLowerCase()));
  const {safeArea: sa, width: W, height: H, fps} = VIDEO;
  const scenes = [...VIDEO.scenes].sort((a, b) => a.from - b.from);

  let cursor = 0;
  for (const scene of scenes) {
    if (scene.from !== cursor) report('scene-timing', scene.from, `scene starts at ${scene.from}, expected ${cursor}`, scene.id);
    cursor = scene.from + scene.durationInFrames;
  }
  if (cursor !== VIDEO.durationInFrames) report('scene-timing', cursor, `scenes end at ${cursor}, video ends at ${VIDEO.durationInFrames}`);

  const holds = new Map<string, {current: number; longest: number; text: string}>();
  const copySeen = new Set<string>();
  const lumSwings: number[] = [];
  let prevLum: number | null = null;

  for (let f = 0; f < VIDEO.durationInFrames; f += step) {
    await seek(player, f);
    const root = getRoot();
    const expectedScenes = scenes.filter((s) => f >= s.from && f < s.from + s.durationInFrames).map((s) => s.id).sort();
    const mountedScenes = [...root.querySelectorAll<HTMLElement>('[data-scene]')].map((n) => n.dataset.scene!).sort();
    if (expectedScenes.join() !== mountedScenes.join()) report('scene-timing', f, `mounted [${mountedScenes}] expected [${expectedScenes}]`);

    const lum = luminance(parseColor(getComputedStyle(root).backgroundColor).hex);
    if (prevLum !== null && Math.abs(lum - prevLum) >= 0.1) lumSwings.push(f);
    prevLum = lum;

    const els = measure();
    const visible = els.filter((e) => e.opacity > 0.01);
    const texts = visible.filter((e) => e.kind === 'text');

    for (const e of visible) {
      if ((e.kind === 'text' || e.kind === 'logo') &&
        (e.x < sa.left - 0.5 || e.y < sa.top - 0.5 || e.x + e.w > W - sa.right + 0.5 || e.y + e.h > H - sa.bottom + 0.5)) {
        report('bounds', f, `outside safe area (${e.x.toFixed(0)},${e.y.toFixed(0)} ${e.w.toFixed(0)}×${e.h.toFixed(0)})`, e.id);
      } else if (!e.bleed && (e.x < -0.5 || e.y < -0.5 || e.x + e.w > W + 0.5 || e.y + e.h > H + 0.5)) {
        report('bounds', f, 'outside frame without data-bleed', e.id);
      }
      if (e.background.alpha > 0 && !palette.has(e.background.hex)) report('palette', f, `background ${e.background.hex} not in palette`, e.id);
    }

    for (const e of texts) {
      if (e.clipped) report('clipped', f, 'text overflows its box', e.id);
      if (!palette.has(e.color)) report('palette', f, `text color ${e.color} not in palette`, e.id);
      if (!VIDEO.fonts.includes(e.family)) report('font', f, `family "${e.family}" not in brief`, e.id);
      if (!e.fontReady) report('font', f, `"${e.family}" not loaded`, e.id);
      if (e.size < VIDEO.minTextPx) report('text-size', f, `${e.size}px below ${VIDEO.minTextPx}px`, e.id);
      if (e.opacity >= 0.9) {
        const large = e.size >= 24 || (e.weight >= 700 && e.size >= 18.66);
        const ratio = contrast(e.color, e.surface);
        if (ratio < (large ? 3 : 4.5)) report('contrast', f, `${ratio.toFixed(2)}:1 on ${e.surface}`, e.id);
      }
    }

    for (let i = 0; i < texts.length; i++) {
      for (let j = i + 1; j < texts.length; j++) {
        const [a, b] = [texts[i], texts[j]];
        if (a.opacity > 0.5 && b.opacity > 0.5 && !a.allowOverlap && !b.allowOverlap && intersects(a, b)) {
          report('overlap', f, `overlaps ${b.id}`, a.id);
        }
      }
    }

    for (const scene of scenes) {
      for (const entry of scene.copy) {
        const el = els.find((e) => e.id === entry.el && e.scene === scene.id);
        if (el && el.text === entry.text) copySeen.add(`${scene.id}|${entry.el}`);
      }
    }

    for (const e of els.filter((x) => x.kind === 'text')) {
      const h = holds.get(e.id) ?? {current: 0, longest: 0, text: e.text};
      h.current = e.opacity >= 0.9 ? h.current + step : 0;
      h.longest = Math.max(h.longest, h.current);
      h.text = e.text || h.text;
      holds.set(e.id, h);
    }
  }

  for (const scene of scenes) {
    for (const entry of scene.copy) {
      if (!copySeen.has(`${scene.id}|${entry.el}`)) report('copy', scene.from, `expected "${entry.text}"`, entry.el);
    }
  }

  for (const [id, h] of holds) {
    const words = h.text.split(' ').filter(Boolean).length;
    const needed = Math.ceil((words / VIDEO.hold.wordsPerSecond + VIDEO.hold.paddingSeconds) * fps);
    if (h.longest < needed) report('hold', undefined, `held ${h.longest} frames, needs ${needed} for ${words} words`, id);
  }

  for (let i = 0; i < lumSwings.length; i++) {
    if (lumSwings.filter((f) => f >= lumSwings[i] && f < lumSwings[i] + fps).length > 3) {
      report('flash', lumSwings[i], 'more than 3 luminance swings within one second');
      break;
    }
  }

  if (VIDEO.music.src) {
    try {
      const res = await fetch(`/${VIDEO.music.src}`);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const buffer = await new AudioContext().decodeAudioData(await res.arrayBuffer());
      const videoSeconds = VIDEO.durationInFrames / fps;
      if (!VIDEO.music.loop && buffer.duration < videoSeconds) {
        report('music', undefined, `track ${buffer.duration.toFixed(2)}s shorter than video ${videoSeconds.toFixed(2)}s`);
      }
    } catch (err) {
      report('music', undefined, `track failed to load: ${String(err)}`);
    }
  }

  for (const message of window.__video?.errors ?? []) report('console', undefined, message);

  const list = [...issues.values()];
  return {pass: list.length === 0, framesChecked: Math.ceil(VIDEO.durationInFrames / step), issues: list};
};
```

## scripts/audit.mjs

Headless runner. Needs `npx playwright install chromium` once.

```js
import {chromium} from 'playwright';

const url = process.argv[2] ?? 'http://localhost:5173';
const step = Number(process.argv[3] ?? 1);
const browser = await chromium.launch();
const page = await browser.newPage({viewport: {width: 1600, height: 1000}});
const consoleErrors = [];
page.on('console', (m) => m.type() === 'error' && consoleErrors.push(m.text()));
page.on('pageerror', (e) => consoleErrors.push(e.message));
await page.goto(url);
await page.waitForFunction(() => window.__video?.ready);
const report = await page.evaluate((s) => window.__video.audit(s), step);
report.consoleErrors = consoleErrors;
console.log(JSON.stringify(report, null, 2));
await browser.close();
process.exit(report.pass && consoleErrors.length === 0 ? 0 : 1);
```

For long videos, a first pass with `step` 2–5 finds most issues fast; the final pass that marks the build done uses step 1.
