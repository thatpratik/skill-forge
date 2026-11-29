# Video slop patterns

These are the defaults that make a video read as templated or AI-generated: the choices that show up when nobody made a choice. Check each planned decision against every row. A match is a **hit**. Repair it unless the user explicitly asked for it or their brand spec uses it; in that case it is a deliberate exception and goes in the brief's *Deliberate exceptions* line.

Each row: **pattern** → why it reads as slop → **repair** (what to do instead).

## Look

| Pattern | Why it's slop | Repair |
| --- | --- | --- |
| Purple → pink → blue gradient backgrounds, mesh-gradient blobs | The converged "tech" look on every AI/SaaS promo | Derive the palette from the brand or subject; one dominant color, one accent, neutrals |
| Neon glow on near-black (`#0D1117`-style), cyber grids | Dev-tool cosplay; says nothing about the product | Pick a background value with a reason (paper, brand dark, product UI surface) |
| Floating 3D devices rotating in a void | Stock mockup reflex; hides the actual product | Show the real UI at readable scale, cropped to the moment that matters |
| Abstract particles, bokeh, lens flares as filler | Motion with no meaning, used to pad empty frames | Fill time with content or hold on a strong frame; let negative space be the design |
| Stock footage of people smiling at laptops, pointing at screens, handshakes | Universally recognized as stock; zero specificity | Real product, real customers (supplied), or a stylized treatment that commits |
| Inter / Roboto / system font as the display face, everything centered | Default output; reads as a demo | Named display face with character, paired with a text face; a deliberate alignment grid |
| Emoji or generic icon packs as visual vocabulary | Placeholder energy | Custom glyphs, product iconography, or typography carrying the idea |
| Glassmorphism cards, drop-shadow-on-everything | Trend residue | Flat planes or one consistent depth model |

## Motion

| Pattern | Why it's slop | Repair |
| --- | --- | --- |
| Every element fades up 20px with a stagger | The single most common default; makes all motion feel identical | Give each element type its own entrance tied to its role; some elements simply cut in |
| One easing curve (ease-in-out) for everything | Flat, characterless motion | Define a small motion system: entrances decelerate, exits accelerate, named curves and durations per role |
| Bouncy overshoot springs on a serious brand | Playfulness the brand didn't ask for | Match spring stiffness/damping to the motion personality chosen |
| Word-by-word kinetic typography for every line | Exhausting; nothing is emphasized when everything is | Animate text by phrase; reserve per-word motion for the one line that earns it |
| Typewriter text reveal | Cliché for "tech" or "AI" | Reveal by mask, cut, or let the text simply be there |
| Glitch, RGB-split, VHS transitions | Shortcut to "edgy" | Hard cuts or match cuts motivated by shape, color, or movement continuity |
| Whoosh-and-zoom transition between every scene | Template transition pack | Mostly hard cuts; one signature transition used at most at structural turns |
| Camera shake, constant slow zoom on everything | Fake energy | Camera moves only when they reveal or follow something |
| Unmotivated parallax layers | Depth for its own sake | Use depth only when it explains spatial relationships |
| Every shot the same length | Metronomic, no rhythm | Vary shot length on purpose: quick cuts build, long holds land a point |
| Text on screen too short to read | Pacing set by music, not reading speed | Hold text ≥ word count ÷ 3.5 seconds, plus 0.5s |

## Sound

| Pattern | Why it's slop | Repair |
| --- | --- | --- |
| Upbeat corporate ukulele / claps / whistling | Stock library default | Music brief with genre, tempo (BPM), instrumentation, and energy curve tied to the structure |
| "Inspiring" piano swelling into strings | Same as above, for "emotional" | Same; or let silence and sound design carry the opening |
| Epic trailer hits and braams for a product update | Scale mismatch | Size the music to the stakes of the content |
| A whoosh on every transition | Sound-design template | Sound effects only on actions that would make a sound, mixed low |

## Copy and voiceover

| Pattern | Why it's slop | Repair |
| --- | --- | --- |
| "In today's fast-paced world…", "Imagine a world where…" openers | The most recognizable AI script opener | Open on the specific problem, product moment, or a concrete claim |
| Unlock, supercharge, revolutionize, seamless, game-changer, effortless, elevate, empower | Empty verbs and adjectives | Say what the thing does, with the actual noun and number |
| Triads everywhere ("Faster. Smarter. Better.") | Rhythm in place of meaning | One concrete claim per beat |
| "Introducing…" over a countdown or logo spin | Launch template | Lead with the payoff; name the product once it's earned |
| End line "The future of X is here." | Generic closer | End on the CTA and one specific, ownable line |
| Fabricated stats, made-up testimonials, fake logo walls | Damages credibility, and the build session will ship them | Only user-supplied proof; otherwise `[REAL STAT NEEDED]` |
| Rhetorical-question hook ("Tired of…?") | Infomercial tic | State the tension directly |

## Structure

| Pattern | Why it's slop | Repair |
| --- | --- | --- |
| Logo intro before any content | Viewers leave before the hook | Hook in the first 2 seconds; logo at the end (or as a small persistent mark) |
| Feature list montage, one feature per 2s | Says everything, lands nothing | Pick the 1–3 messages that matter and give each room |
| No single idea the viewer can repeat | Brief never defined the takeaway | Write the one-sentence takeaway first; every scene serves it |
