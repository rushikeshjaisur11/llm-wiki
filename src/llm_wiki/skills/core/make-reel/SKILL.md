---
name: make-reel
description: Build one Orb-style Instagram reel (1080x1920 @60fps, 60-90 s, English) end to end from a topic line — research with sources, script + beats.json visual plan, lint, Remotion composition from the Orb kit + viz library, Chatterbox voice (bold/lively) with word-synced captions, SFX/music plan, phone-scale frame QA, raw render, Instagram caption. Use for "make a reel", "/make-reel <topic>", "redo reel N", or when tools/daily.py runs it headless.
---

# make-reel — one reel, end to end

Read first: `brand.md` (style), `reels/_schema.md` (folder + beats.json + lint rules),
`remotion/src/lib/viz/catalog.json` (available visuals). Run everything from the repo root.
Python `.venv\Scripts\python` (3.15), voice `.venv-voice\Scripts\python` (3.12). `PYTHONIOENCODING=utf-8`.
ffmpeg: prepend `FFMPEG_BIN` from `.env` to PATH.

Argument: a reel folder `reels/reel-N-<slug>` (what `tools/daily.py` passes: it already holds `topic.md`
with the queue line `- [series] Title — angle` and `status` = `drafting`), OR a topic line typed by the owner.
Resuming a folder: keep what exists, read `redo.md` / `failure.md` / `qa_report.md` there and fix exactly
what they say, then continue from the first stage whose output is missing or stale.

## Stage 1 — folder + research
- Topic line typed by the owner: N = highest existing reel number + 1; create `reels/reel-N-<slug>/`,
  write the line to `topic.md` and `status` = `drafting`. Remove the line from `topics/queue.md` if present.
- Research with WebSearch/WebFetch. Prefer official docs, papers, primary reporting. Every factual
  claim in the script gets a `[n]` marker and a `## Sources` entry (title + URL). Numbers are sourced
  or explicitly marked "illustrative" on screen and in script.md. If sources disagree, say so in script.md.
- Original angle and examples only. Never reuse another creator's scenarios, wording or diagrams.

## Stage 2 — script.md + beats.json
- Structure: **hook** (concrete pain/incident; frame 0 fully composed) → **why** → **how** (2–4 scenes,
  each with its own visual) → **payoff** (before/after or metric) → **takeaway** (one line, then the SPOKEN tease
  "Next, we'll see <next topic in plain words>." — owner rule; lint enforces it; matches `next` on screen).
- 160–240 spoken words (Turbo narrator runs ~2.6 words/s incl. breaths; lines are chained with ~0.5 s breaths, no long pauses), 6–10 scenes, 60–90 s. Plain, precise, slightly witty English.
  No "comment below" / "follow for more" CTAs.
- beats.json per `reels/_schema.md`. For each content scene choose the catalog visual that SHOWS the
  concept (read every description). If none fits, design ONE `newViz` (max 1 per reel): add the
  component under `remotion/src/lib/viz/`, its entry in `meta.ts` and `registry.ts`, run
  `cd remotion && npm run viz-catalog && npx vitest run`.
- Orb state follows the story: `bad` for the problem, `think` while explaining, `good` for the fix.
  `orbSize` big on hook + takeaway, small elsewhere. Headline ≤ 9 words with one `accent` phrase.
- `series` from the topic tag; `mode` dark unless the series calls for light; `next` = next topic in the queue.
- Run `tools/lint_visual_plan.py reels/reel-N-<slug>/beats.json` until it prints nothing.

## Stage 3 — composition
**Owner rule (2026-11-24): every reel gets its own topic-native world — never the same template twice.**
Pick a visual metaphor for THIS topic (reel 2 = a cutting mat: paper strips, blade cuts, label-maker tape,
sticky notes) and build the whole frame from it: background, headline treatment, narrator (or none), captions,
scene transitions. The orb `BeatsReel` below is reel 1's world — do not reuse it as-is. Reuse plumbing only
(`chunkLines` captions, `lib/viz/util` easing, word-synced `at()` lookups — see `shots/reel-2`).
No stray glyphs on screen: no `§`, `␣`, `→`, sub-word token fragments or token ids; plain ASCII labels.
Keep: safe area, captions at y≈1470, one idea per scene, frame 0 thumbnail-grade.
The QA gate also fails any >= 4 s stretch where the content area (y 260-1400) does not change (dead air while the
voice runs — reels 5/6/8 had 4.8-5.2 s holds). Something must always move: any 2 s fully-still stretch fails the QA gate's freeze check (reel 3's takeaway
hold did). Use a text-free background layer (slow drifting glow, particles, twinkle) — NOT a whole-frame
sub-pixel sway/translate: text snaps to pixels separately from lines, so labels visibly jitter (owner caught it
on reel 5's axis numbers). Animate continuous values (stroke dashoffset, transforms), never a growing point list.
**Owner rule (2026-11-24): no house style.** Use whatever animation the concept needs — motion graphics, 2D/3D
(`@remotion/three`), data viz (d3), kinetic type, code/terminal (`lib/terminal`), UI mockups (`lib/browser`),
Lottie, rough.js sketch, stick figures — and mix them inside one reel if that explains it better. No tool is
the default; don't lean on one style across reels.

**Owner rule (2026-11-25): reels 2–4 still read as one template — break it.** They all share the same skeleton:
progress scale/strip across the top, boxed headline under it, one card in the middle, caption plate at the
bottom, camera pan/feed between scenes. Concretely:
- **No top progress scale/ruler/barcode/strip.** It is not important; drop it. Series label (e.g. "RAG 04") only
  on frame 0, small, and part of the world (not a header bar).
- **No fixed scene skeleton.** Do not put a headline box at the top of every scene. Layout changes with the idea:
  full-bleed visual with no headline, one huge number, a split screen, a zoom INTO the object, a top-down
  diagram, kinetic type filling the frame. At most half the scenes may carry an on-screen headline.
- **Animation = the mechanism, accurately.** Each scene animates what really happens, step by step, in the
  right order, with real numbers computed in code — e.g. RRF: show each rank, compute 1/(60+rank) live, add the
  two scores, re-sort; cosine: rotate actual vectors and show the angle/number updating; chunking: real text split
  at real token counts. No decorative motion that doesn't map to a step; no "card pops in" as the whole visual.
  Every step lands on the word that names it. Illustrative data is fine (labelled), wrong mechanics are not.
- **Motion vocabulary per topic**, not reused: pick from morphs, path drawing, particle flows, physics (springs,
  collisions), 3D (`@remotion/three`), camera dolly/zoom into detail, masks/reveals, counters, graph re-layouts.
  Transitions come from the content (one object becomes the next), not a generic pan/feed.
- **Before coding, write `## Visual design` in script.md**: per scene — the shot (layout + what moves), which real
  step each motion shows, the word it syncs to, and one line "differs from reels N-1/N-2 because …".

**Owner rule (2026-11-26): explanation animation comes first.** The "how" scenes are the product. Explainer grammar:
- **One persistent diagram per concept that evolves** — add, move, recolour, split, merge parts of the same
  objects across beats instead of cutting to a new picture. A new scene continues the previous object (the list
  becomes the bars, the dot becomes the point on the curve).
- **Camera directs attention**: one world larger than the frame; zoom/pan (spring) to the part being explained,
  pull back to show where it fits. Overview -> detail -> overview.
- **Focus**: whatever the narrator names is full-strength; everything else dims to ~30 %. Never two things
  competing for attention at once.
- **Progressive disclosure**: build the diagram piece by piece on the words that name each piece; never show the
  finished diagram first and talk over it.
- **Callouts**: arrows / brackets draw (evolvePath) from a label to the exact thing named, anchored with measured
  text positions (`textWidth`), at the moment it is named.
- **Show the computation**: numbers are produced on screen (operands appear, combine, result counts up), and every
  number on screen is computed in code from the illustrative/sourced inputs.
- **End on the changed state**: each how-beat ends with a visible before/after held for >= 0.6 s.

**Renderer choice (owner 2026-12-07: "okay with a different renderer, just animation quality should be good").**
Default Remotion. HyperFrames (HTML + GSAP, Apache-2.0, POC at `hyperframes/poc`, CLI pinned 0.10.20, set
`HYPERFRAMES_NO_TELEMETRY=1`) is allowed per reel when the chosen style is best built from its registry blocks or GSAP
timelines (kinetic type, UI/launch motion). POC findings: same Chrome-quality pixels as Remotion; its `npm run check`
adds strong QA (28 px type floor, text overflow, contrast, motion); but rendering is slow (8 s @ 60 fps = 5.5 min on
this laptop, so a 65 s reel is about 45 min vs about 10 min in Remotion). Output contract either way: a silent
1080x1920 @ 60 fps mp4 at `remotion/out/<composition>.mp4`; `tools/finish_reel.py` adds voice, SFX and music.
Word timings for GSAP come from `beats.json` `vo[].words`. Fonts in HyperFrames must be auto-resolved names (e.g.
`Inter`) or declared with `@font-face`. GSAP-style eases also exist in Remotion (`Easing.elastic`, `Easing.back`), so
switching renderer only for an ease is not a reason.
**HyperFrames production recipe (reel 19, 2026-12-24).** Copy `hyperframes/reel-19` (package.json, hyperframes.json,
`template.hf`, `build.py`). `template.hf` holds the page with `__VO__` / `__S__` / `__DUR__` placeholders. Keep the
`.hf` extension, because a second `.html` with `data-composition-id` fails `check` (multiple roots). `build.py`
injects beats.json, and the timeline reads word times through a JS `at(line, word)`, the same as Remotion. Captions
are built in JS (4-word chunks, `tl.set` colour per word). Initial states live in CSS, and every later `fromTo` needs
`immediateRender: false`. Loop: `python build.py`, then `npx hyperframes@0.10.20 check` (it fails on overlapping text,
occluded text, contrast below 3:1 and multiple roots; it warns on lines held too short to read), then
`npx hyperframes@0.10.20 snapshot --at <s,...>` (writes a contact sheet; read it), then render with
`render -o ../../remotion/out/<Composition>.mp4 --fps 60 -q high --gpu --browser-gpu -w 4`. Fade text fully (opacity
0) when something covers it: translucent dimmers trip the overlap and contrast checks. The standalone `/hyperframes`
skill is not installed; installing it is the owner's step (`npx hyperframes skills update hyperframes`).

**3D and extra tools (2026-12-24, `docs/research/2026-12-24-skills-and-tools.md`).** Before writing a
`@remotion/three` scene, load the matching `threejs-*` skills (react-three-fiber, lighting, materials first). Check the
APIs against the pinned three 0.171. Menu options, never defaults: a Manim math clip (install manim-skill on demand,
render it silent, composite it in Remotion) or a generated 3D hero prop (Hunyuan3D-2mini GLB, installed on demand).

**Moves kit (`remotion/src/lib/moves`, 2026-12-07) — reach for it before hand-building motion.** 23 named moves in
5 families, each a frame-pure component taking scene-local `t` (and `at`): emphasis (Indicate, Circumscribe, Flash,
FocusOn, PassingFlash, Wiggle, ScanBracket), entrance (MaskRise, MarkerUnderline, CardDeal, DrawThenFill, GrowArrow,
`lag()` stagger), transition (FlashCut, WhipPan, PortalWipe, IrisWipe, MorphShape), camera (ParallaxCamera + camAt,
CrashZoom), data (DigitRoll, Gauge, LiveBars, TimelineTravel). Every move carries `bestFor` + `source` in the catalog;
watch them all in the `MovesGallery` composition. In `## Visual design`, name the moves each scene uses.
**Growing the kit (owner: the kit must stay extensible):** when a reel needs a technique the kit lacks, build it as a
move (component + one MoveMeta with a 3 s demo in its family file, or a new family file added to `index.ts`), bump
`MovesGallery` durationInSeconds (the catalog test states the number), `npm run gen`, then use it in the reel. Research
new moves from primary sources (shotcraft cards, Manim's animation reference, motion-design references) and record
the source in the move's `source` field.

**Technique library (2026-12-07).** Before writing `## Visual design`, skim `references/shotcraft/README.md` and pick
the cards whose techniques serve this reel (transitions, camera moves, data moves, type entrances). Re-implement at
1080x1920 @ 60 fps (cards assume 1920x1080 @ 30 fps: double their frame counts). Name the cards you used in the
`## Visual design` table. For Remotion API questions (captions, audio, fonts, three, transitions, render settings)
load the official `remotion-best-practices` skill (vendored at `.claude/skills/remotion-best-practices`, upstream
4.0.549 vs our 4.0.486: check an API exists in our version before using it). Number counters: `DigitRoll` from
`lib/motion/DigitRoll.tsx` (odometer roll, seconds-based).

**Motion kit (`remotion/src/lib/motion`, 2026-11-26 research pass) — use it in every new reel:**
`EASE.enter/exit/move` (Material emphasized curves: enter decelerates, exit accelerates), `tw(t,a,d,ease)`,
`spr(t,a,fps,'snappy'|'gentle'|'bouncy')` (Remotion `spring()`), `<Scenes>` (outgoing scene fully gone before the
next lands — no crossfade overlaps), `<Grain>` (animated, text-free film grain on top: hides 8-bit banding on dark
gradients and keeps frames changing), `textWidth()` (layout-utils `measureText`), `SAFE` zones. Shape morphs:
`interpolatePath` / `evolvePath` from `@remotion/paths`. Motion blur: `CameraMotionBlur` from
`@remotion/motion-blur` only around fast-moving objects (expensive; `HtmlInCanvasMotionBlur` needs Remotion >= 4.0.5xx).
**Top safe zone**: nothing critical above y = 260 (Instagram's top UI covers ~210-250 px; estimates) — together
with bottom 380 px / right 160 px. Render settings live in `scripts/render-all.mjs` (`jpegQuality: 100`,
`x264Preset: 'slow'`; JPEG default 80 softened text and banded gradients).

**Owner rule (2026-12-07): choose the animation style intelligently, per reel.** When the owner names a technique
("use 3D", "more expressive"), it ADDS an option to the menu — it is not an order to use it on the next reel
(reel 11 went 3D only because 3D had just been mentioned). Before `## Visual design`, write `## Style choice` in
script.md:
1. Name the core mechanism in one line (what must the viewer SEE change?).
2. Shortlist 3 styles from the menu below that could show that mechanism. **Owner rule: the animation must be the
   one that BEST EXPLAINS the topic.** Score each 1-5 and weight: explains the mechanism best (a viewer who knows
   nothing would understand the steps from the picture alone) ×3 · accurate to how it really works ×2 · readable at
   phone size in 1-2 s ×1 · build/render cost on our 8 GB GPU ×1. Pick the highest; one line on why the others lost.
   Freshness is only a tie-breaker between near-equal scores, never a reason to pick a weaker explanation.
3. Sameness is handled by the world, not by weakening the explanation: if the best style is the same as the
   previous reel's, keep the style and change the metaphor, palette, type and camera language. Mixing 2 styles in
   one reel is welcome when a scene's idea changes nature (e.g. kinetic type hook -> data-viz how), per scene: pick
   the style that best explains THAT scene.

**Style menu** (tools already in the repo unless noted; add new ones here when a reel invents one):
| Style | Best for | Look / motion | Tools |
|---|---|---|---|
| Flat vector motion graphics (Kurzgesagt-like) | processes, systems, cause -> effect | layered shapes, parallax, soft shadows, overlap | SVG/React, `lib/motion` |
| 2.5D isometric world | architectures, pipelines, infra, "where data flows" | isometric blocks, packets moving along pipes | SVG with iso projection |
| Real 3D studio (clay / product render) | physical or spatial things: hardware, vector spaces, splitting/stacking objects | lit solids, shadows, camera orbit/dolly, cutaways | `@remotion/three` (recipe below) |
| Math / diagram morph (3Blue1Brown-like) | formulas, geometry, probability, metrics | thin lines on dark, shapes morph into each other, equations build | SVG + `@remotion/paths` `interpolatePath` |
| Data viz / live chart | numbers, distributions, before/after, trends | bars/lines grow, axes re-scale, points re-sort | d3, `lib/chart` |
| Kinetic typography | hooks, definitions, takeaways, short punchy claims | words scale/slide/mask on the beat, type IS the visual | `textWidth`, masks |
| UI mockup / screen | product behaviour, prompts, chat, dashboards, PRs | realistic app frames, cursor, typing, clicks | `lib/browser`, `lib/kit` |
| Terminal / code | CLIs, code changes, config, logs | typed commands, diffs, highlighted lines | `lib/terminal`, CodeTyper |
| Hand-drawn whiteboard / sketch | intuition, analogies, "napkin" explanations | rough strokes drawing on, marker colours | roughjs |
| Paper cut-out / collage (Vox-like) | news-y framing, history, comparisons | textured paper layers, tape, stamps, stop-motion jitter on 12 fps | SVG + texture images |
| Stick-figure scene | a human doing a physical task as metaphor | ink on paper, props, simple acting | `lib/stick` |
| Node graph / network | agents, tool calls, dependencies, routing | nodes pop, edges draw, packets travel, graph re-layouts | SVG/d3-force (seeded) |
| Particle / flow sim | traffic, streams, queues, load, sampling | thousands of dots flowing, splitting, clustering | SVG/canvas, seeded rng |
| Map / spatial metaphor | coverage, distribution shift, regions, "blind spots" | survey map, zones, camera over terrain | SVG world + camera (reel 10) |
| Physical metaphor machine | pipelines as factories, gates, filters | conveyors, gates, scales, springs (2D or 3D) | SVG physics or three |
| Lottie character / icon animation | quick emotional beats, reactions | polished vector loops | `@remotion/lottie` (licensed files only) |
| Apple-style premium product motion | a single hero concept, launches, "the one idea" | glossy objects on black/white, slow dolly, big clean type, depth blur | CSS gradients + blur, or three |
| SaaS launch / floating UI | product flows, before/after app behaviour | tilted 3D screens, floating cards, glow, cursor | CSS 3D transforms (`perspective`, `rotateX`), `lib/browser` |
| Glassmorphism panels | layered info, dashboards, stacked concepts | frosted translucent panels over moving colour, light edges | CSS `backdrop-filter: blur()` (renders in Chrome) |
| Infographic / icon + stat | stats, comparisons, "3 numbers that matter" | icons, big numbers count up, pictogram grids | SVG icons (own), counters |
| Flowchart build | decision logic, routing, if/else, retries | boxes + arrows draw on in order, active path highlights | SVG + `evolvePath` |
| Split screen / A vs B | trade-offs, old vs new, wrong vs right | two synced halves, same beat, divider moves to the winner | layout + shared timeline |
| Newspaper / headline clippings | incidents, "this really happened", news hooks | serif headlines, paper clippings, highlighter swipes | SVG paper textures (own text only, never real mastheads) |
| Risograph / print texture | warm editorial explainers, history | 2-3 spot colours, halftone dots, slight misregistration, grain | SVG filters (`feTurbulence`, offsets), `Grain` |
| Cel / frame-by-frame hand-drawn | personality, playful analogies | "boiling" lines redrawn every 3-4 frames (12-15 fps feel) | roughjs with seed = floor(frame/4) |
| Liquid / metaball morphs | merging, splitting, clustering, transitions | gooey blobs merge and separate | SVG gooey filter (`feGaussianBlur` + `feColorMatrix`) |
| Infinite zoom / powers of ten | scale (token -> doc -> corpus), hierarchy | camera dives through nested layers seamlessly | nested worlds + exponential camera scale |
| Exploded / cutaway technical drawing | internals of a system or model | parts slide apart along axes with leader-line labels | SVG or three |
| Generative shader background | mood, energy, abstract "AI" moments behind type | flowing noise fields, gradients reacting to the beat | three `ShaderMaterial` on a plane, time = frame |
| Neon / synthwave grid | hype hooks, "future" framing (use sparingly) | glow lines, perspective grid, bloom | SVG glow filters or three |
| Character-led mini story | user pain, before/after experience | one simple flat character acts out the problem | SVG rig (own design), `lib/stick` for ink style |
| Card stack / swipe deck | lists, top-N, ranked options | cards fan, swipe, re-sort with springs | CSS transforms + `spr` |
| Continuous action (one hero, flowing world) | a story of one request/user/document moving through a system | one subject stays on screen > 60 % of the reel; the world slides past it; scenes change because the camera/world moves | SVG/HTML world + camera |
| Cartoon collage | analogies, everyday metaphors | paper cut-out characters and props in ONE collage world the camera travels across | SVG + paper textures (own art) |
| Visual journalism | incidents, real-world evidence, timelines | documents, charts, maps and annotated screenshots laid out in one board; camera dives to each, markers circle the proof | SVG board + camera, `evolvePath` callouts |
| White catalog | comparing tools, components, options | objects on clean white, labelled like a product catalogue, items slide into numbered slots | flat SVG / CSS |
| Vintage sketch | history, "how it started", first principles | sepia paper, pencil line drawings drawing on, hand annotations | roughjs on paper texture |
| Cartoon stage | a character acting out a problem step by step | one fully-alive stage per beat (>= 10 things moving), zoom 1.08-1.95 inside the stage, short cut/slide between stages | SVG rig (own design), `lib/stick` |
The six explainer modes above (continuous action ... cartoon stage) come from bang-motion's explainer guide
(github.com/bangtutorial/bang-motion, MIT). Source for the extra styles: 2026 motion-trend and explainer-style roundups (Vidico, Creamy Animation, GDJ, Wyzowl,
Yum Yum Videos — vendor blogs, opinion not data) + Remotion feasibility notes (ours). Never copy a named creator's
artwork, characters or mastheads — borrow the technique only.
Used so far (primary): r2 cutting mat (flat/physical), r3 star atlas (spatial), r4 receipts (paper), r5 kinetic Swiss type, r6 editorial manuscript (paper),
r7 blueprint test rig (diagram), r8 courtroom balance (physical metaphor), r9 transit map (map/flat), r10 coverage map (map/particles), r11 3D clay studio (3D).

**Owner rule (2026-12-07): premium motion — benchmark the best explainer creators.** Research:
`docs/research/2026-12-07-animation-audio-quality.md`. The bar is 3Blue1Brown (objects transform into the next idea),
Kurzgesagt (fake 3D depth, secondary action, overlapping action, soft light on flat shapes), Branch Education (lit 3D
models, cutaways, camera flies inside the machine), ByteByteGo (one diagram teaches the system). Every reel:
- **Depth**: at least 3 layers (background / mid / foreground). Camera moves shift them at different rates (parallax),
  subtle, not swimming. Flat shapes get a soft highlight edge + a soft drop shadow so they read as solid objects.
- **If the style choice picked 3D** (it fits physical or spatial structure: a server rack, GPU, vector space, a
  machine; it is never the default): build it with `@remotion/three` (`<ThreeCanvas width height>`; animate ONLY from
  `useCurrentFrame()`, never R3F `useFrame()`; `<Sequence layout="none">` inside it; ambient + directional (+ hemisphere)
  light; `MeshStandardMaterial`/`MeshPhysicalMaterial`; shadows only on the hero object; low poly — 8 GB GPU).
  Show the inside: cutaway / exploded view / camera dolly through the object. Labels and numbers stay in a 2D
  screen-space overlay anchored with a world->screen projection (reel 10's `toScreen()` pattern; for 3D use
  `Vector3.project(camera)`). 2D-only reels are fine when the idea is abstract — pick per concept.
- **3D look recipe** (plain three, no extra deps): `<ThreeCanvas shadows ... gl={{ antialias: true }}>`
  (+ `onCreated={({gl}) => gl.shadowMap.type = THREE.PCFSoftShadowMap}`), key directional light casting shadow +
  hemisphere fill + a rim light from behind, a `ShadowMaterial` catcher plane under the objects (cheap contact
  shadow), `<fog>` in the background colour for depth, R3F's default ACES tone mapping kept; glowing parts =
  `meshStandardMaterial emissive` with `toneMapped={false}`. Rounded edges (`RoundedBoxGeometry` from
  `three/examples/jsm/geometries/RoundedBoxGeometry.js`) read as premium; bevel everything. drei / postprocessing
  (SSAO, depth of field) are NOT installed — add only if a reel truly needs them (expensive per frame).
  Light/flat reels (reel 13) failed the freeze + dead-stretch gate with only a subtle drift: give every scene a
  meaningful constant motion (marching dashes on live connections, light/shadow sweep of >= 10 px, breathing icons).
  Entrance springs on frame-0 elements must already be settled at frame 0 (start them at a negative time).
  Camera grammar from the animated-shorts skill (github.com/mromidev/claude-animated-shorts, MIT): hard cut on big
  jumps, everything else a smootherstep glide of 36-80 frames at 60 fps; every hold creeps (no fully static hold);
  props closer than ~2 m to the lens become blobs, re-check them whenever a camera moves. Premium post stack (needs
  `postprocessing` — not installed; add only when the style choice needs it): ink outline pass (~3 px at 1080,
  near-black, silhouettes and depth jumps only) BEFORE lens blur, then per-shot depth of field, bloom on objects
  only, neutral tone map, grade. Their sound recipe: synthesized SFX per motion event, music ducked under the voice.
  Keep the 3D camera alive with a steady ONE-WAY drift/yaw (reel 11: `applyAxisAngle` around the look point) — a
  sine orbit stalls at its turnaround and tripped the 4 s dead-stretch gate.
  Project 3D points to the 2D overlay with a `THREE.PerspectiveCamera` built from the same camera params
  (`v.clone().project(cam)` -> `x = (v.x + 1) / 2 * W`, `y = (1 - v.y) / 2 * H`).
- **Expressive motion** (Disney principles, brand-grade restraint): anticipation (a 4-8 % pull-back/compress before a
  big move), overshoot-and-settle springs on every arrival (`spr(..., 'bouncy'|'snappy')`, not linear tweens),
  overlapping action (child parts trail the parent by 40-80 ms; staggers on groups), follow-through (things keep
  moving a little after the cause stops), secondary action (a hit makes a ripple, a counter bumps, neighbours nudge),
  squash/stretch ≤ 8 % only on fast objects, travel on arcs not straight lines, `CameraMotionBlur` on fast moves.
- **Continuity**: transforms beat cuts — morph the shape (`interpolatePath`), fly the object to its new role, or let
  the camera travel; a hard cut needs a reason.
- **QA "creator bar" check** (Stage 6, per hero frame): depth layers visible? light/shadow on solids? did the previous
  object become this one? anything moving that isn't explaining (remove it)? would this frame hold up next to a
  Kurzgesagt / Branch Education still? Any "no" -> fix before rendering.

**Stick-scene tool (optional, one of many)** (hand-drawn stick figure working a physical prop — lever, stamp,
filing cabinet, conveyor): fits only when a process or cause→result reads best as a physical metaphor. Follow `.claude/skills/stick-scene/SKILL.md` for the craft
(read its `references/craft.md` and the `examples/`; pitch 2–3 metaphors unless the owner said go; style rules:
ink `#141414`, white paper, one accent, few words, figure never hidden, show the result). Reel-specific
differences from that skill:
- Scene file goes in `remotion/src/shots/reel-N/stick/<id>.js` (template: `.claude/skills/stick-scene/templates/scene.js`).
  Render with `<StickScene scene="<id>" playAt={<local s of the spoken trigger word>} width={948} height={628} />`
  from `lib/stick`; import `lib/stick` first, then `'./stick/<id>.js'`. One stick scene = one beat; `playAt`
  per beat, and the scene's `dur` must fit inside the beat. `n` picks a play variant.
- Size for phone: drawing scale = min(h/230, w/width) — keep the scene `width` ≈ 330 for a 948×628 card
  (≈ 2.7×), so 9–11 px labels read at phone size. Put it on a white card (the scene is ink-on-paper).
- No `Math.random()` in scene code (Remotion renders frames out of order); derive variation from `S.n`/`S.t`.
- QA with this repo's `scripts/frames.mjs` (Stage 6); the skill's own `frames.mjs`/`motion.mjs` (need
  `playwright@1.56.1` in a scratch dir) are optional extra checks for joint jumps / arm-through-face.
- Demo: composition `StickDemo` (`shots/demo/StickDemo.tsx`). Runtime `lib/stick/stick.js` is vendored unchanged
  (nilbuild/stick-scene @ ca84311, MIT) — don't edit it; update by re-copying.

Orb template (reel 1 only), `remotion/src/shots/reel-N/ReelN<Pascal>.tsx`:
```tsx
import React from 'react';
import { BeatsReel, type Beats } from '../../lib/orb';
import beats from '../../../../reels/reel-N-<slug>/beats.json';
import { AMP, VO } from './vo.gen';
export const compositionConfig = { id: 'ReelN<Pascal>', durationInSeconds: <beats.format.durationSec>, fps: 60, width: 1080, height: 1920 };
const ReelN: React.FC = () => <BeatsReel beats={beats as Beats} vo={VO} amp={AMP} durationSec={compositionConfig.durationInSeconds} />;
export default ReelN;
```
The hook should SHOW the incident (e.g. the wrong answer being struck through), not just the orb: put bespoke
scene content in `stages={{ s1: (local, theme, dur) => ... }}` using `GlassCard`, `Msg`,
`Chip` from `lib/orb` — still topic-specific, still inside the stage box (948 × 628 px).
`durationInSeconds` must be a number literal (the registry parser reads it). Then `cd remotion && npm run gen`.

## Stage 4 — voice
Write the VO to be SPOKEN: short sentences, a question or two, signposts ("Here's the thing.", "Step one."),
a punchline line per scene. Read it aloud in your head; flat lists of facts sound flat.

**Natural human delivery (owner, 2026-11-25; new reels only — never re-voice existing reels).** Talk like a person
explaining to a friend: contractions, "So…", "And…", "Here's the thing.", a trailing "…" before a reveal, a
rhetorical question then its answer. Emotion goes in an optional `vo[].say` (what gets spoken); `vo[].text`
stays the clean caption/lint text with the same words minus tags. Tags (Chatterbox Turbo, each verified to render
as sound or tone, never read out):
- sounds: `[sigh]` `[chuckle]` `[laugh]` (adds "haha") `[gasp]` `[groan]` (adds "uh") `[clear throat]` `[sniff]` `[cough]` `[shush]` (adds "shh")
- tone for the line that follows: `[happy]` `[surprised]` `[sarcastic]` `[dramatic]` `[whispering]` `[angry]` `[fear]` `[crying]` (`[narration]` = neutral reset; never `[advertisement]` — garbles words)
Nothing is compulsory: use a tag only where a real narrator would make that sound or shift tone — a sigh at
a frustrating failure, a chuckle at an ironic twist, `[surprised]` on a counter-intuitive number, `[whispering]`
for an aside/secret, `[happy]` on the fix landing. Put it at a sentence or clause break, never mid-phrase. Match
the emotion to the moment; a reel with zero tags is fine if none fits. Never two tags back to back.
**Owner (2026-11-25, reel 5): the `[sigh]` sounded "so much artificial".** Treat every sound tag as suspect:
carry emotion with wording, punctuation and rhythm first ("And the bot still says... no."). A sound tag ships
only after you render that exact line with and without it, listen-check (transcribe + duration), and offer the
owner both takes as an audition. Default: no sound tags.

`.venv-cb\Scripts\python tools/gen_voice_chatterbox.py --beats <beats> --emit-ts remotion/src/shots/reel-N/vo.gen.ts`
(set `PYTHONPATH=tools`). **Default engine = Qwen3-TTS 1.7B CustomVoice, speaker Aiden** (2026-12-10, reel-16
audition, picked by Claude on the owner's request; reels 16+): delivery set per beat by an `instruct` mood prompt in
`tools/qwen_synth.py`, venv + models at `~/tools/qwen3-tts` (override `QWEN_TTS_DIR`), ~4.6 GB VRAM, ~50-90 s per line.
`--engine index` = IndexTTS2 with emotion from the text (reels 14-15): cloned from `media/library/voice/narrator-ref.wav`, `use_emo_text`, `emo_alpha` 0.6.
It runs in its own uv venv at `~/tools/index-tts` (override `INDEXTTS_DIR` in `.env`) through `tools/indextts_synth.py`;
one batch per round, about 25-40 s of GPU per line. Emotion mode can DROP words (the audition's hook lost half a
sentence), so every line is transcribed (Whisper, numerals spelled out) and only failing lines are re-rolled with a
new seed, up to 3 rounds. `--engine turbo` = Chatterbox Turbo (reels 5-13), `--engine standard` = reels 1-4 voice (pair
with `--tempo 0.9`). Runs on the NVIDIA GPU only. Word times come from MMS forced alignment of the script (Whisper
stamps drift 100s of ms and broke caption sync on reel 5).
**Write for the ear (2026-12-07 research).** TTS reads punctuation as timing: comma = short pause, period = longer,
"?" lifts the pitch, "..." holds before a reveal; a missing period runs thoughts together. Vary sentence length on
purpose (a three-word punch after a long one; long = calm, short = urgent). Every sentence must be sayable in one
breath (~16 words max). No parentheses, slashes, symbols or abbreviations in `say`; write numbers the way they are
spoken ("thirty-eight percent"). Render the 1-2 hardest lines first as test takes before the full VO.
Chatterbox Turbo ignores `cfg_weight` / `exaggeration`; its only delivery knob is `temperature` (keep the default
unless an A/B says otherwise). Reference clip >= 5 s (ours qualifies).
**Engine status (2026-12-07):** IndexTTS2 is the default (bilibili Model Use License: commercial use allowed below
100 M MAU / RMB 1 B revenue; keep its LICENSE notice; don't use its outputs to train other commercial models).
Chatterbox was retired upstream in Aug 2026 (unmaintained MIT archive) and stays only as the fallback.
Higgs Audio / VibeVoice are licence-blocked for this account.
`VOICE_ENGINE=kokoro`: `.venv-voice\Scripts\python tools/gen_voice_kokoro.py …` (same args).
`VOICE_ENGINE=elevenlabs`: upstream `tools/gen_voice.py` with `--emit-ts`.
Both rewrite vo/scene times and `format.durationSec` — copy the new duration into `compositionConfig`.

## Stage 5 — sound
`sfx-plan.json` (format: `"master"`, `"master_fps": 60`, `"catalog": "media/library/sfx/catalog.json"`,
`"render": {"preview": "reels/<r>/output/voiced.mp4", "out": "reels/<r>/output/sfx.mp4", "end_s": <dur>, "duck": true}`,
`"events": [{at_s, sfx_id, gain_db, cue, optional?}]`). Library first (`media/library/sfx/catalog.json`),
brand.md §8 taste: whoosh on scene changes, soft pop/impact on the 2–3 hero reveals, never under every word.
Cue times from scene `startSec` + the visual's own timing. 3–5 cues total. Do NOT set music:
`tools/finish_reel.py` rotates the owner-approved beds (lofi-warm, tech-pulse, ambient-pad) at −15 dB.

## Stage 6 — frame QA (never skip)
**Anti-slideshow check** (adapted from bang-motion's mechanical PPT tests, MIT). Check the CODE and the frames, not
the feeling; any failure = redesign that scene:
1. Scenes change because the world or camera moves (travel, whip, push-through, object becomes the next object), not
   because one box fades out and an unrelated box fades in.
2. A thread survives across scenes: one hero object or one world on screen for > 60 % of the reel.
3. Text tiers per scene <= 2: one big number/sentence + one label living in the world. A kicker + title + body stack is
   a slide. A small document/stamp of <= 3 short lines counts as an object.
4. Every second's motion comes from the reel's chosen motion language, never only a slow zoom on a still.
5. Transitions: at least two kinds, one with depth; never the same transition at every cut.
6. No miniatures: the thing being explained fills the frame (camera zoom >= 1.08 on the subject); no thumb-sized
   subject floating in empty space.
7. Legibility: nothing the viewer must read below 32 px at 1080 wide; small world labels >= 24 px.
8. Attention order inside a scene: the spoken sentence's key word lands first, then the main object, then details.
On-screen type: sentence case, weight 500-700, no automatic full stops (punctuation only when it changes meaning).
`cd remotion && node scripts/frames.mjs ReelN<Pascal> <frames> --scale=0.5` with frame 0, every scene
start + 1 s, every scene's hero moment, and the last frame. READ every PNG and score:
hook frame thumbnail-grade · one idea per scene · centre visual is about THIS concept · text legible at
phone size · nothing overlapping · nothing critical in bottom 380 px / right 160 px · orb state matches
the narration · captions in sync. **Sameness check:** put 4 mid-scene frames of this reel next to 4 from each of
the previous two reels (`outbox/` masters, ffmpeg hstack). If a viewer could mistake them for the same series
template (same top strip, same headline-box + card + plate stack, same transition) → redesign, don't polish.
**Accuracy check:** for each scene, write in accuracy.md (qa_report.md is rewritten by the gate) the step it shows and confirm the on-screen numbers
are what the code computes and the order matches the real algorithm. Fix and re-render; max 3 loops. Still failing → write `failure.md`,
set `status` = `failed`, stop.

## Stage 7 — raw render + caption
`cd remotion && node scripts/render-all.mjs ReelN<Pascal> --scale=1` → `remotion/out/ReelN<Pascal>.mp4`.
`caption.md`: line 1 hook (≤ 125 chars), blank line, 3–5 "•" bullets recapping the reel, blank line,
"Sources:" list, blank line, 5–10 niche hashtags. Set `status` = `rendered-raw`.
`tools/finish_reel.py` + `tools/qa_gate.py` take it from there.

## Hard-won rules (kept from upstream)
- Frames inside `<Sequence>` are LOCAL. Viz components get scene-local seconds already.
- Animation is frame-based only (`useCurrentFrame`), seeded randomness only.
- Every reveal syncs to its spoken word; check twice.
