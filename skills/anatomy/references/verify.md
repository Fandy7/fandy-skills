# Verify

Look at the figure the way a demanding reviewer would, before anyone else does. Rendering it is cheap, and guessing is expensive.

## Capture
`scripts/capture.mjs` starts its own headless Chrome (set `CHROME_PATH` if it can't find one), loads a file or URL, clips to the first `.iso-plate` by default, and prints the readout, console errors/exceptions, and whether the page scrolls sideways. Both scripts start Chrome with WebGL on (`--enable-unsafe-swiftshader --ignore-gpu-blocklist`), so shaders show in stills; use `drive.mjs` for anything timed or slowed.

```sh
node scripts/capture.mjs page.html --out shots/desk.png                         # desktop 1440, dpr 2
node scripts/capture.mjs page.html --out shots/phone.png --width 390            # phone
node scripts/capture.mjs page.html --out shots/hover.png --hover 0.7,0.5        # pointer at 70% across
node scripts/capture.mjs page.html --out shots/tour.png --times 1200,2400,3600  # motion: extra shots over time
node scripts/capture.mjs page.html --out shots/joint.png --zoom 200,80,220,170  # close-up at 4x, in card px
node scripts/capture.mjs page.html --out shots/still.png --reduced              # reduced motion
node scripts/capture.mjs http://localhost:3000/docs --select "figure:nth-of-type(3) .iso-plate"   # one figure on a dev-server page
```
`--select` takes any CSS selector. `--times` delays count from the first shot (`1200,2400,3600` ≈ 1.2/2.4/3.6 s after it; a capture takes 60–200 ms, so closer delays run late), saved as `name-<ms>.png`. `--key ArrowRight,ArrowRight` sends `drive.mjs` key codes (`7`=`Digit7`, `.`=`Period`, comma written `Comma`). Other options: `--height` (1000), `--scale` (2), `--wait` (2500 ms), `--zoom-scale` (4), `--theme dark|light`. Read every PNG you make.

## Drive
`scripts/drive.mjs` runs a scripted session in headless Chrome with WebGL on: sequences (hover, then click, then type, then wait for a phase), slowed-down contact sheets that catch pops, and the no-WebGL fallback. It prints the readout after each shot, then any console errors and exceptions. Selectors default to the first `.iso-plate`, and fractions run 0..1 across the element.

```sh
node scripts/drive.mjs page.html '[["wait",1500],["move",".rt-stage",0.7,0.4],["wait",600],["shot","shots/hover.png"]]'
node scripts/drive.mjs page.html --actions steps.json --height 1300
node scripts/drive.mjs page.html --actions steps.json --no-webgl
node scripts/drive.mjs page-light.html --actions steps.json --preload slow.js
```
Options: `--width` (1440), `--height` (1100), `--scale` (1), `--reduced`, `--theme dark|light`, `--no-webgl` (every `getContext("webgl")` or `"webgl2"` returns `null`, to check the SVG fallback), `--preload file.js` (runs before the page's own scripts: counters, stubs, hooks, or `window.__driveSpeed=0.04` to run slowly from the first frame), `--actions file.json`.

`--theme` (in both scripts) only emulates `prefers-color-scheme`. Kit pages choose their theme when built (`data-theme` on `<body>`) and ignore that media query, so to check the light theme, build with `--light` and drive the `-light.html` file.

Actions: `scroll`, `wait`, `move`, `click`, `drag`, `key`, `slow`, `until`, `eval`, `shot`, `sheet`, plus `turn` and `orbit` for 3D figures and `lines` for the line-end check. Each action's exact form (real-pointer drag, key codes, slow mode, `null` selectors): `references/verify-drive.md`.

Traps:
- **Shots are correct after `scroll`**, so you can scroll to a figure lower on a page. A viewport tall enough for the whole card (`--height 1300`) is still simplest: visible at scroll 0, and its `IntersectionObserver` starts it.
- **Frame spacing in a sheet is `every` plus the capture time** (60–200 ms, more on heavy WebGL pages, where capture also stalls animation frames). For faster transitions put `["slow", 0.05]` before the sheet and `["slow", 1]` after it. An event that starts on load needs the page slow from its first frame: `--preload` a file with `window.__driveSpeed=0.04`.
- **Slow mode doesn't slow timers.** `wait`, `every` and `setTimeout` stay in real time, so at 0.05 a sheet every 100 ms is 5 ms of page time apart, and an idle tour's resume timer (the Raptor's 3.6 s `quietTour`) can restart the tour and close the engine mid-sheet; a key press holds it off for only about 3.6 s of real time, so press a harmless key again before each slowed sheet. Before every slowed sheet, stop the tour and wait for rest: preload a stub for that timer (`const st = window.setTimeout; window.setTimeout = (f, d, ...a) => (d === 3600 ? 0 : st(f, d, ...a));`), press `Escape`, wait `until` the readout includes `'cold'`, then press the starting key. A sheet labelled "opening" that starts from a tour that has already opened films a close.
- **Wait for a phase, don't guess.** `["until", "document.querySelector('[data-readout]').textContent.includes('main stage')", 8000]` returns as soon as the readout reaches the phase.
- **A `null` selector is the default** (first `.iso-plate`; for `key`, the focusable `[tabindex="0"]`), so `["sheet", "s.png", 200, 16, null, 0.5]` films the card.
- **Long eval strings break inline JSON quoting.** Put anything with `eval` or `until` in `--actions steps.json`.
- **Pages inline live code as `<script type="module">`,** so top-level variables aren't visible to `eval`; read state through the DOM (readout, `aria-valuetext`, `data-*`). For per-frame values, `--preload` a hook wrapping `requestAnimationFrame` or `HTMLCanvasElement.prototype.getContext`.

## Line ends
The audit sees recorded shapes, never line markup, so it can't see a seam, rule, rib or tick that stops in the middle of a face. `scripts/lines.mjs` checks the drawing itself, in headless Chrome:

```sh
node scripts/lines.mjs page.html --out shots/lines.png
node scripts/lines.mjs page-light.html --out shots/lines-light.png --reduced
node scripts/drive.mjs page.html '[["key"," "],["wait",2000],["lines","shots/lines-apart.png"]]'
```
Every open subpath of every `.iso-line` (seams, grooves, `fadedSvg` ribs, rule lines, ticks, needles, pointers, wires) must end within 1 viewBox px of another stroke, dot or outline, or under a later fill. A short straight mark (≤7 px: a tick) needs one end rooted within 2 px; both floating fails. Kit outlines/creases/bevels/tube edges and `fadeLineSvg`-ramped ends aren't checked. `lineSvg(d, { free: true })` (or `"start"`/`"end"`) marks a meant-to-stop end — printed-text rule lines, a needle's tail, a pointer's tip — nothing else. It prints e.g. `line ends: 3 of 1148 ends on 295 lines float`, then each floating end in card px (ready for `capture.mjs --zoom`) with the start of its `d`; `--out` rings them on a 2× card shot. Both themes, every resting pose, fix until 0:

| You see | Fix |
|---|---|
| A seam or weld line on a box inset from the corners | `k.sideSeam(plan, z, P, steps)` as the slab's `inner`: it wraps the corners and ends on the silhouette (`craft.md`, section 3). |
| A stiffener or panel line on one face, inset at both ends | Run it edge to edge: from the face's bottom to its top, or from end to end. |
| Ribs that stop short of their seams | `ribsOf(…, { seams: true })`, or `s0`, `s1` on the band's ends. |
| Ticks floating on a bare plate or hanging below an edge | Put them on a ruler strip, rooted on its edge (`topTicks` `edge`, `sideTicks` `top` on the face's top edge). |
| Vent or grille lines | Closed slots: a thin rounded outline, not a line. |
| A line that runs under a part and stops just past it | Draw it before the part, full length, and let the part hide it. |
| Rule lines on a label plate | `free: true`. They stand for text. |

## Audit
Screenshots catch what you think to look at; pipes, cables and round parts also need the geometry checked (a cable through a duct is invisible at 1×, obvious at 4×). Wire `kit/audit.mjs` into the build (`kit.md`, section 12): helpers into one `A.recorder(P, { order, spring })`, then `A.settle(R, P)`, ending `A.auditOrExit(R, P)`; run `node examples/raptor-engine/build.mjs --audit`.

It prints `audit passed` or `audit failed: n problems`, exiting non-zero on failure. Every line counts, including mid-flight and `items with no shape`, except two read-only lists: `in passing` and `free ends apart`. Depth order and pass-through are checked on the same replayed frames (springs opening/closing/reversing, prefix states; depth every fourth). Each line's meaning and fix: `references/verify-audit.md`.

A zero audit is necessary, not sufficient: it can't see a seam, a staircase or a texture that stops, and it only checks what you recorded. A stand-in shape that silences it is a bug, which is why it fails one. Run the line check, then look.

## Orbit (3D figures)
Turning groups (`references/3d.md`) add the orbit audit and browser checks, light and dark: full audit in the background (only `turn audit passed` counts; `--quick` undersamples, `--only` ends `partial`), `--verify` page for `--order`, `turn-check.mjs` (`--fidelity`/`--order`/`--pops`/`--lines`/`--perf`, controls first), orbit sheets at 15° and 0.1° across the largest order changes, clips slowed. Commands, sweeps, lines, 3D checklist: `references/verify-orbit.md`; fixes `3d.md` §13, checks §14, budgets §15.

## Close-ups
The owner found the Raptor's faults on a light-theme close-up: cables over the main duct, a stepped bell, bolt rows stopped dead. Shoot that close-up yourself, everywhere, first.

1. **Build both themes** (`node build.mjs`, `node build.mjs --light`) and list the junctions: every flange, tee, elbow, ball joint, clamp, valve, bellows, band, saddle pad, crossing, curved body (bells, throats, domes, cones, valve bulges, balls), `bandsOf` band joint and texture end. Flat parts too: box-face seams/welds/stiffeners/trim (reach both corners?), tick/mark rows (on a ruler strip?), rib rows' two ends, textured hoses at chunk joints and ferrules, sliding rods (rest, mid-stroke, full stroke), windows/screens with text or shader content.
2. **Shoot each area at 4× in both themes, assembled.** `--zoom x,y,w,h` takes a region in card px and scales it by `--zoom-scale` (4): `node scripts/capture.mjs page.html --out shots/joint-dark.png --zoom 200,80,220,170`, then the same on `page-light.html`.
3. **And apart**, if the figure comes apart. Drive it there, wait for rest, then shoot a region at scale 4. The Raptor toggles apart on Space and its readout starts `apart ·` only once every spring has arrived, so `apart.json` is `[["key", " "], ["until", "document.querySelector('[data-readout]').textContent.startsWith('apart')"], ["wait", 400], ["shot", "shots/apart-joint.png", null, 4, [200, 80, 220, 170]]]`, run with `node scripts/drive.mjs page.html --actions apart.json`, then again on `page-light.html`.
4. **Look at each PNG for, in order:** a line through or into something; a crossing drawn in wrong depth order; a bend, end or clamp on another line's outline; a flange off its port or sunk into it; stepping tone blocks, scallops or a pale wedge on a curved surface; a band ending on a straight cut; ribs, dots or rule lines stopping mid-surface; a hairline across a tube's shine/shade at a chunk joint; a seam notching the outline or stopping short of its edge (stiffeners and ribs too); a short mark on a top touching nothing; hose texture with straight hard sides, restarting or cut at a chunk joint; a rod outline breaking while it moves; text crossing its window; shader spilling past an opening's rim. Compare with the previous round's shot of the same region.
5. **Shaders:** the same regions during the effect, plus contact sheets slowed with `["slow", 0.05]` (`webgl.md`, section 9).

**Detail pass.** Last, sweep at 4× in a grid of crops (subject and mechanism for a Figure, whole drawing for a Hero/Epic; `SKILL.md`, workflow step 1) for any face, corner or base stretch with nothing true on it — every figure is highly detailed (`SKILL.md`). Add the real parts that belong there (screws, seams, bevels, label plates, scales, brackets), never decoration belonging to no part.

## Light-theme shaders
Light is the shipping theme; on paper a glow is ink. Every light conversion failed review first on what one frame doesn't show: ink rising while light fell, a pale flash, a salmon stage, a fringe beside a stroke. So measure the ink as well as looking at it (`webgl.md`, section 8): log the mean ink one canvas region lays on white, per frame, once per region that matters (a cavity, the core, an area only the fallback covers), slowed, across first light, every phase change and the fade-out. Ink follows the physical quantity monotonically — up as the light comes in, down as it goes — with no hump at a hand-off and no dip at first light. Also read colour along any heating/cooling ramp (dull red → orange → yellow → near-white, rim cooler, no salmon/grey), one cross-section across a flame/jet/stream (axis peak, translucent edges; edge-heavy is hollow), and every ink-meets-stroke place at 8–16×. Check both paths nested: dark matches its baseline (light changes gated on `uLight`); a dark plate on a light page and a light plate alone, each with and without WebGL. The hook and the exact reads: `references/verify-light-shaders.md`.

## The review checklist
**It is an object**
- [ ] At a glance it reads as one real, well-made, nameable thing — not a stack of abstract plates, not one plain slab.
- [ ] Its mechanism maps to the concept: what moves and what that means, in one sentence.

**Parts and volume**
- [ ] 30–60 solids for an inline figure; a hero subject that really has more parts can go far past that (the Raptor has about 270). Every part rests on another and has a job.
- [ ] Sides shaded and tops lighter; bevels on the main slabs; a halo under the base and under lifted parts.
- [ ] Small details belong to parts: screws at the corners of plates, grooves, rulers, knurls, label plates.

**Lines**
- [ ] At 4×, every line ends on a face, another line or a terminal dot. Nothing stops in the air.
- [ ] No leader lines, balloons, dimension arrows or floating labels; at most one engraved label.
- [ ] Painter's order is right everywhere: nothing behind shows through, springs and frames are split.
- [ ] **Audit zero.** With pipes, cables or round parts, `node build.mjs --audit` ends `audit passed`: zero on every failing line, assembled, apart and in every frame of the replayed explode (opening, closing and reversing). No interlock was hidden with a key bias, and every excused pair (`allow`, `crowd`) has been looked at at 8×.
- [ ] No pipe or cable passes through another pipe, cable or solid; every crossing is in depth order (nearer on top, on straights, well apart in depth); no line crosses the subject's face where it could run beside the structure; no bend pinches to a V; no bend, end or clamp lands on another line's outline, assembled or apart.
- [ ] Every flange sits on its port (on a saddle pad if the port is curved); every collar, clamp, band, bellows and valve gaps the pipe it wraps; every valve and bellows sits on a straight; no route doubles back on screen; every end, apart too, ends on a flange, coupling, connector or terminal dot.
- [ ] **Junction close-ups.** Every junction area shot at 4× in both themes, assembled and apart (see "Close-ups"), and each PNG read.
- [ ] **No staircase.** Every curved surface is smooth-shaded at 4×: no stepped tone blocks, scalloped terraces, pale wedge, band ending on a straight cut, or kink at a band joint; waisted bodies follow their true outline; seams meet the outline without a nick.
- [ ] **Line ends zero.** `node scripts/lines.mjs` prints `line ends: 0` on both themes and in every resting pose; every `free` end is a rule line standing for text, a needle tail or a pointer tip.
- [ ] **Shapes are true.** No stand-in shapes: what is recorded is what is drawn, including rods that slide.
- [ ] **No abrupt texture ends.** Ribs, bolt dots, rule lines and grooves end on a real edge or fade out, never at full strength mid-surface, flat faces included. Box seams wrap corners, rib rows end on seams, ticks sit on a ruler strip, hose texture follows its cross-section through every chunk joint, pipe stripes run onto end caps with no hairline at a chunk joint, also on a strongly curved tapered tube (a volute).

**Tone and colour**
- [ ] Base `lo`, structure `mid`, subject `hi`, exactly one `lit` accent; monochrome unless colour is the subject.

**Card and words**
- [ ] `Fig n` / title / hint / live readout are in the corners, with legend keys and a caption under the card.
- [ ] Every number is true, from the model; the readout changes as things move, its words and numbers come from the same instant (a phase word next to a lagging gauge reads `relief 85 bar` before the valve has cracked).
- [ ] Text the machine displays fits its window at its widest string and is clipped to it.

**Motion and access**
- [ ] Eased, calm, no snapping; an idle tour; pauses on interaction.
- [ ] Stops offscreen; still under `--reduced`; no console errors (including React key warnings).
- [ ] Keyboard works, the focus ring shows, and `aria-valuetext` reads the state in words.

**Shaders (if the figure has one; `references/webgl.md`)**
- [ ] A contact sheet across every transition (start, each phase change, steady, stop), slowed (`["slow", 0.05]`, or `--preload` `window.__driveSpeed=0.04` if it starts on load) so every crossfade frame shows: no sudden colour switch, one-frame flash or cut-out; brightness never rises during a fade-out.
- [ ] 2× and 4× crops where the effect meets the SVG: no seams, hard edges, banding, dark collars or double lines; things on a plane register with that plane's lines.
- [ ] The canvas's outer rows and columns read alpha 0 in every phase.
- [ ] Without WebGL (`--no-webgl`) the SVG alone still reads; under reduced motion you get one still, representative frame; the loop stops when idle and offscreen.
- [ ] **Light theme** (`webgl.md`, section 8; "Light-theme shaders" above): glows read through saturation, with a saturated body, a pale core and a coloured rim, never as dark or brown ink; what the light falls on is tinted, and the cavity that holds the light is a darker physical ground; hot bodies run in blackbody order with no salmon stage; smoke and steam are light grey; there are no halos in empty air; ink per frame follows the light monotonically through first light, every hand-off and the fade-out; ink stops at each stroke's inner edge at 8–16×; the fallback shows the same inks and ground, and hands over to the shader without a dip; dark is unchanged, and a dark plate on a light page still works.

**Composition**
- [ ] Centred, filling about 55–65% of the card; it doesn't touch the corner labels.
- [ ] Still readable at 390 px with no sideways scroll, with a part selected and during a burn, not only at rest: the longest readout must not run under the controls.

## Common faults and fixes
Known cause and fix for each fault (show-through, pasted-on posts/pipes, stepped bells, light ink…): `references/verify-faults.md`.

## Detail Files

- `references/verify-drive.md` — every `drive.mjs` action's exact form. Open with `muse.read` when writing a drive session.
- `references/verify-audit.md` — a clean run's output, which frames are replayed, and each `--audit` line's meaning and fix. Open with `muse.read` when an audit line fails.
- `references/verify-orbit.md` — 3D orbit commands, timing, state sweeps, audit lines, browser checks, orbit sheets and the 3D checklist. Open with `muse.read` when a figure has turning groups.
- `references/verify-light-shaders.md` — the ink-per-frame hook, colour-ramp and cross-section reads, stroke crops and nested-theme checks. Open with `muse.read` when a shader ships in the light theme.
- `references/verify-faults.md` — the common-faults table: what you see, its cause and its fix. Open with `muse.read` when a close-up or checklist item fails.
