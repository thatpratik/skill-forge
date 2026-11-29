# VIDEO.md template

Fill every section. Put `(assumed)` after any value the user didn't give. Concrete values only: hex codes, font names and weights, pixel sizes, seconds, frame counts, easing curves, verbatim copy.

<video-template>

# <Video title>

> Direction file for one video. Everything needed to build it is in this file. Values marked (assumed) were chosen during briefing; values without the mark were given by the user.

**Brief depth:** Detailed | Guided | Your call · **Approved:** <date>

## 1. Concept

- **Subject:** one sentence.
- **Takeaway:** the single sentence a viewer should be able to repeat afterward.
- **Purpose:** what the viewer should do or feel.
- **Audience:** who they are and what they already know.
- **Concept line:** the creative idea in one or two sentences (the "how", e.g. "the product's UI builds itself out of the problem's mess").

## 2. Format

| Property | Value |
| --- | --- |
| Platform / placement | |
| Duration | seconds (and frame count at fps) |
| Aspect ratio & resolution | e.g. 16:9, 1920×1080 |
| Frame rate | |
| Sound-on or sound-off viewing | |
| Loop | yes / no |
| Safe areas | e.g. platform UI overlays on vertical video |

## 3. Look

### Palette
| Role | Hex | Usage |
| --- | --- | --- |
| Background | | |
| Primary text | | |
| Accent | | where and how often it appears |
| … | | |

### Typography
| Role | Font, weight | Size at master resolution | Tracking / case |
| --- | --- | --- | --- |
| Display | | | |
| Body / captions | | | |

Font source (Google Fonts, local files path, license).

### Imagery and assets
- Visual style in concrete terms (what is on screen, how it is treated).
- Asset list: every logo, screenshot, footage clip, illustration, with path or "to be supplied by user".
- Logo usage rules.

### Style frames
Links to approved frames in `video-brief/frames/` and what each represents.

## 4. Motion system

- **Personality:** e.g. precise and calm.
- **Easing:** named curves with values, e.g. `enter: cubic-bezier(0.16, 1, 0.3, 1)`, `exit: cubic-bezier(0.7, 0, 0.84, 0)`, or spring `{ stiffness, damping, mass }`.
- **Durations:** per role, e.g. text in 0.5s, UI transitions 0.4s, scene transitions 0.6s.
- **Entrances / exits:** per element type.
- **Transitions:** default (e.g. hard cut) and the one signature transition, where it is used.
- **Camera:** static / push / parallax rules.
- **Text hold rule:** minimum on-screen time for copy.

## 5. Sound

- **Music:** genre, BPM, instrumentation, energy curve mapped to scenes; track file or license if supplied.
- **Voiceover:** voice character, pace (words per minute), language; or none.
- **Sound design:** which actions get sound, mix level.
- **Captions:** style, position, burn-in or sidecar file.

## 6. Script and timeline

Scene-by-scene. Copy is verbatim; on-screen text and VO are separate columns.

| # | Time (start–end) | Visual | On-screen text | VO / audio | Motion notes |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0–2.0s | | | | |
| 2 | | | | | |
| … | | | | | |

**End card:** exact content (logo, CTA, URL/handle) and duration.

## 7. Guardrails

- **Slop patterns checked:** the slop review was run against every pattern; repairs applied are listed here in a line each.
- **Deliberate exceptions:** patterns kept on purpose and why (user request or brand spec). A build session must not "fix" these.
- **Brand don'ts:** user-stated rules.
- **Accessibility:** no flashes over 3 per second, caption contrast, reading time.
- **Placeholders:** every `[REAL … NEEDED]` item still waiting on the user.

## 8. Production

- **Build tool:** and any tool-specific constraints.
- **Deliverables:** master format and codec, cutdowns, alternate ratios, poster frame.
- **Deadline / review points.**

## 9. Acceptance checklist

A build is done when:
- [ ] Duration, ratio, resolution and fps match section 2.
- [ ] Only palette colors and specified fonts appear.
- [ ] Every scene in section 6 exists with the verbatim copy and timing within ±0.25s.
- [ ] Motion uses only the curves and durations in section 4.
- [ ] Every on-screen line meets the text hold rule.
- [ ] No slop pattern appears except the listed deliberate exceptions.
- [ ] All deliverables in section 8 are exported.

</video-template>
