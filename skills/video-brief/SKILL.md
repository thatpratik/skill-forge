---
name: video-brief
description: Writes VIDEO.md, a self-contained creative direction file for a video (style, brand, palette, type, motion, audio, script, scene-by-scene timeline) that any later session can build from without asking anything. Use when the user wants to plan, brief, or set the direction for a video, motion piece, promo, explainer, or reel before building it.
---

# Video Brief

Produce `VIDEO.md` at the project root: a **direction file** for one video. The test for the finished file is a *cold start*: a fresh session with no access to this conversation reads `VIDEO.md` and starts building immediately, with zero questions and zero guesses. Every decision is written down, made concrete (hex values, font names, seconds, easing curves, verbatim copy), and attributed to the user or marked as assumed.

## Workflow

### 1. Pick the depth

Call `AskUserQuestion` with one question, header `Brief depth`, these three options:

| Label | Description |
| --- | --- |
| Detailed | I'll ask you about style, brand identity, colors, type, motion, audio, script and format until every decision is yours. |
| Guided | You give a general direction (style plus anything specific you expect); I fill in the rest and flag what I assumed. |
| Your call | Tell me what the video is about; I decide everything else. |

If the user already said what the video is about, put that in the question text so they see it was heard.

### 2. Gather input for the chosen depth

Use `AskUserQuestion` for every question round: up to 4 questions per call, each with 2–4 concrete options and an obvious recommended option first. Free text arrives through "Other". Ask for files (logo, brand guide, footage, reference links) in plain chat, since they can't be picked from options. Read any brand assets, style guides, or existing design tokens in the repo before asking about them, and offer what you found as the first option.

- **Detailed**: work through every section of [references/question-bank.md](references/question-bank.md). The step is done when every field in the brief template has a user-given answer or the user explicitly said "you decide" for it.
- **Guided**: ask only the Guided set in [references/question-bank.md](references/question-bank.md) (subject, purpose and audience, platform and length, style direction, must-haves). Infer everything else from those answers.
- **Your call**: ask only what the video is about (and platform, if it is unclear and changes the format). Decide everything else yourself, picking a direction with a point of view that fits the subject. Commit to one direction; no menus.

### 3. Run the slop review

Read [references/slop-patterns.md](references/slop-patterns.md) in full before drafting any direction. Check every planned decision (style, palette, type, motion, transitions, music, voiceover, copy, structure) against each pattern. Where a decision matches, apply the listed repair, unless the user explicitly asked for it or their brand spec requires it; record those exceptions in the brief's *Deliberate exceptions* line so a later session doesn't "fix" them. The step is done when every pattern has been checked and every hit is either repaired or recorded as an exception.

### 4. Show style frames for approval

Build 2–3 **style frames** whenever the look isn't already fixed by user-supplied material (a brand guide plus a reference video they want matched): always for *Your call*, almost always for *Guided*, and for *Detailed* when the answers leave room for interpretation.

- Each frame is a single self-contained HTML file at 1:1 pixels of the target aspect ratio (e.g. 1920×1080 or 1080×1920), showing a real key moment from the planned video with the real copy, palette, and type: the opening frame, a mid-video beat, and the end card.
- Use the frames to compare *distinct directions* when the direction is still open (one frame per direction), or to show three moments of one direction when it is settled.
- Save them to `video-brief/frames/` in the project, take a screenshot of each if a browser tool is available, then ask with `AskUserQuestion` which direction to go with, or whether the frames are approved. Iterate until one is approved.

Skip this step only when the user declines visuals.

### 5. Confirm, then write

Summarize the direction in a short chat message (concept, look, length and format, structure, audio) and ask for approval with `AskUserQuestion`. On approval, write `VIDEO.md` using [references/brief-template.md](references/brief-template.md). Fill every section. Write nothing vague: "modern, clean feel" becomes named fonts, hex values, durations, and curves. Link the approved style frames from the brief.

### 6. Run the cold start check

Re-read `VIDEO.md` as if you were a new session with only this file and the repo. List any question you would still need to ask; answer each one in the file. Done when the list is empty. Then tell the user where the file is and how to start the build (the `video-build` skill, or "Build the video described in VIDEO.md").

## Rules

- Attribute every decision: user-given decisions are stated plainly; inferred or chosen ones carry `(assumed)` so the user can scan and override them.
- Use only real data. Stats, quotes, testimonials, customer names, and logos come from the user; anywhere they are missing, write a visible placeholder like `[REAL STAT NEEDED]`.
- Keep the brief about direction and spec. Name the build tool if the user chose one (Remotion, HyperFrames, After Effects, etc.) and note constraints that matter for it, but leave implementation code to the build session.
- If `VIDEO.md` already exists, read it, and ask whether to revise it or replace it before changing anything.
