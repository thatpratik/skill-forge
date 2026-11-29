---
name: video-review
description: Opens a review viewer for the video built by video-build, where the user leaves notes pinned to exact timestamps or approves. Takes all notes at once, sends the small fixes to the video-fixer agent in one batch, handles the rest itself, and renders the MP4 only on approval. Use when the user wants to review, give feedback on, or approve the video.
---

# Video Review

Run review **rounds** on the video in `video/` until the user approves it, then render the MP4. Each round has the same shape: the user writes every note in the viewer and submits once, Claude handles the whole batch, and the viewer reopens with what was done.

Three hard lines hold for the whole skill:

- **Render only on approval.** `npm run render` runs only after the user approves: the viewer's *Approve* button with zero notes, or the user writing "approved" in chat. Fixing every note is not approval. Nothing else triggers a render.
- **Measure first; crop if you must.** Understand notes from the DOM: the element id and point the user pinned, plus geometry and computed styles at that frame. When a note is about how something looks and the numbers can't settle it, capture one **small crop** (at most 480×480 composition pixels around the element) with the crop script. Full-frame screenshots are never taken.
- **Batch.** One wait for the user's notes, one dispatch to `video-fixer`, one audit at the end of the round.

## Workflow

### 1. Set up the viewer

Requires a project built by `video-build` (`video/` with `src/config.ts`, the preview page, and `window.__video`). If missing, tell the user to run `video-build` first, and stop.

If `video/preview/review.html` doesn't exist yet, add the viewer from [references/viewer.md](references/viewer.md): the review page, the Vite plugin that saves submissions, and the crop script. Register the plugin in `vite.config.ts`. Start the preview server in the background if it isn't running.

### 2. Open the viewer and wait

Work out the round number `N` (count of `video/review/round-*.json` files, plus one). Open `http://localhost:5173/review.html` in the user's browser (`open` on macOS, `xdg-open` on Linux) and tell them how it works, in short: pause anywhere and write a note, click *Pin* to mark the exact spot on the frame, send all notes together, or press *Approve* if nothing needs to change.

Then wait for the submission with one background command, so the user can take their time:

```
until [ -f video/review/round-N.json ]; do sleep 3; done; cat video/review/round-N.json
```

If the user types notes in chat instead, treat them as the round's submission.

### 3. Approval or notes

Read the round file. `status: "approved"` → go to step 7. `status: "changes"` → continue.

### 4. Triage every note

For each note, use its `frame`, `scene`, `el` (the tagged element under the pin), and `point`. Seek the preview there and measure the element if you need its current values. Sort each note into exactly one bucket:

- **Small fix**: changes only text, sizes, colors, or timings. That is the `video-fixer` scope.
- **Larger change**: anything else the note clearly asks for: layout, motion, new or removed elements, scene structure, music edits, assets.
- **Unclear**: you can't tell which element or what change is meant even after measuring (and a crop, if it's about appearance).

Ask about every unclear note in **one** `AskUserQuestion` round, each question naming the note's timestamp and quoting it. Re-sort them with the answers.

### 5. Fix

1. **Small fixes, one dispatch.** Send every small fix to the `video-fixer` agent in a single `Agent` call (`subagent_type: "video-fixer"`). The prompt lists each note with its id, timestamp (seconds and frame), scene, element id, pinned point, and the note text verbatim, plus the path to `video/`. Wait for its change list. If `video-fixer` isn't installed, make these edits yourself under the same rules (smallest edit, `config.ts` first, `VIDEO.md` kept in sync) and say so.
2. **Larger changes, yourself, after the fixer returns** so the two never edit the same file at once. Follow the `video-build` conventions: values in `config.ts`, motion from `useCurrentFrame()`, DOM tags on every new element, the brief's palette, fonts, and motion system. When a note changes the direction, update `VIDEO.md` to match; if it brings back a pattern from the brief's slop review, record it as a deliberate exception.
3. **Audit once.** Run `npm run audit` (step 1). Fix anything the round broke. Done when it passes.

### 6. Report and loop

Write `video/review/responses-N.json`: one entry per note, `{id, outcome: "fixed" | "changed" | "declined", summary}`, where *summary* says what changed in a sentence (before → after for values). The viewer shows these at the top of the next round.

Give the user the same summary in chat, grouped by note timestamp, with anything declined and why. Then go back to step 2 for round N+1.

### 7. Render on approval

1. Run `npm run audit` (step 1). It must pass; if it doesn't, fix it, and tell the user what changed before rendering.
2. Run `npm run render` → `video/out/video.mp4`.
3. Verify the file by measuring it: `ffprobe` (if available) for duration, resolution, frame rate, and an audio stream when the brief has music. Each must match `VIDEO.md`.
4. Give the user the path, file size, and those measured values.
