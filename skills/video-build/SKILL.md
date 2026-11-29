---
name: video-build
description: Builds the video described in VIDEO.md as a Remotion project with the brief's music, served as a browser preview the user can play and scrub; no rendering. Verifies the build by measuring the live page frame by frame. Use when the user wants to build, make, or preview the video from VIDEO.md.
---

# Video Build

Turn `VIDEO.md` into a playable, scrubbable video in the browser. The deliverable is a running **preview page**: a Remotion Player with controls, the brief's music, and scene-jump buttons. Rendering to a file is a later, separate request.

Two hard lines run through every step:

- **Preview only.** The user plays the video in their browser. Rendering commands (`remotion render`, `remotion still`, Lambda) stay unrun; a `render` script may exist in `package.json` for later.
- **Measure, never look.** Verification reads the live DOM: geometry, computed styles, opacity, font loading, timing, audio metadata. Screenshots and image captures are never taken, at any step, for any reason. Numbers are the evidence.

## Workflow

### 1. Read the brief

Read `VIDEO.md` end to end. Extract into a working list: format (size, fps, duration), safe areas, palette, fonts, minimum text size, motion system (curves, durations), every scene with its timing and verbatim copy, music spec, assets, deliberate exceptions, and the acceptance checklist.

- No `VIDEO.md` → tell the user to run the `video-brief` skill first, and stop.
- Build tool named in section 8 is Remotion or undecided → continue. Any other code-based tool (HyperFrames, Motion Canvas) → ask whether to switch to Remotion or use that tool's own preview, applying the same measuring approach. Non-code tool (After Effects, Premiere) → tell the user this skill can't build for it, and stop.
- Fetch current Remotion docs (Context7 or remotion.dev) for any API you use; Remotion moves fast.

### 2. Settle the music

The brief's *Sound* section names the track.

- **File path or URL supplied** → copy the file into `video/public/` (download only from a URL the user gave).
- **Only a description** (genre, BPM, mood) → ask with `AskUserQuestion`: *Provide a track file* (recommended) / *Build without music for now, slot reserved*. Never invent, synthesize, or source a track the user didn't supply.

Music wiring: one `<Audio>` from `@remotion/media` with `staticFile()`, volume shaped by the brief's energy curve using `useCurrentFrame()` + `interpolate()` inline in the `volume` prop (clamped), and a fade-out over the last beat or the brief's stated tail. If the brief gives a BPM, use the `beatFrame(n)` helper in `config.ts` and land cuts and key hits on beats wherever the brief's timestamps allow. Voiceover files, if supplied, follow the same pattern on their own `<Audio>`.

### 3. Scaffold

Create the project in `video/` at the repo root (or the folder the brief names), using the layout and starter code in [references/project-layout.md](references/project-layout.md). The key rule: **`src/config.ts` is the single source of truth.** Every number from the brief (size, fps, palette, fonts, safe area, scene timings, copy, music settings) lives there once, and both the composition and the audit read it.

Install the latest `remotion`, `@remotion/cli`, `@remotion/player`, `@remotion/media`, `react`, `react-dom`, `vite`, `@vitejs/plugin-react`, `typescript`, and `playwright` (dev). Load fonts from the source the brief names and gate the composition on them with `delayRender`/`continueRender` or `@remotion/google-fonts`.

### 4. Build the scenes

One component per scene in `src/scenes/`, placed with `<Sequence from durationInFrames>` from `config.ts`. Use only the brief's palette, fonts, curves, and durations; drive all motion from `useCurrentFrame()` (CSS transitions and animations don't scrub).

Tag the DOM so it can be measured:
- Composition root: `data-composition`.
- Each scene wrapper: `data-scene="<scene id>"`.
- Every meaningful element: `data-el="<unique id>"` plus `data-kind="text" | "logo" | "image" | "shape"`. Copy elements use the ids listed in that scene's `copy` array.
- Elements meant to bleed off-frame: `data-bleed`. Text allowed to overlap other text: `data-allow-overlap`.

### 5. Measure and fix

Start the preview (`npm run preview`, in the background) and run the audit described in [references/audit.md](references/audit.md): it seeks the Player through **every frame** and measures every tagged element against the brief: bounds and safe area, text clipping, text overlap, palette, fonts loaded and sized, contrast, verbatim copy, text hold time, scene timing, flashes, music file and volume curve, and console errors.

Run it with `npm run audit`, or call `window.__video.audit()` through whatever browser automation is available (an evaluate/script tool). Fix every issue in the code and re-run. Done when the report shows `pass: true` with zero console errors, and every acceptance-checklist item in `VIDEO.md` maps to a passing check or a deliberate exception.

### 6. Hand off

Leave the preview server running and give the user:
- The URL, and how to use it: play/pause (space or the button), drag the scrub bar, click a scene name to jump to it, frame/time readout under the player. Audio starts after the first click (browser autoplay rules).
- The final audit summary: frames checked, checks passed.
- Anything still open: `[REAL … NEEDED]` placeholders, music slot left empty, deliberate exceptions kept.
- That rendering is ready when they are (`npm run render`), not run yet.
- For small tweaks afterwards (copy, sizes, colors, timings), the `video-fixer` agent makes them without touching the design.
