# Kit API

Everything is in `kit/iso-kit.ts`, with the same API in `kit/iso-kit.mjs`. World coordinates are `[x, y, z]`, x and y on the floor and z up, in units of about 1 px. Screen coordinates are `[sx, sy]` in the SVG viewBox. Paths come back as SVG `d` strings, rounded to 0.1.

Essentials only; exact signatures are in the detail files at the end — open the matching one before going beyond the basics here.

## 1. Types
```ts
type Flat = [number, number];            // screen point
type Point3 = [number, number, number];  // world point
type Plane = [number, number];           // floor point (x, y)
interface Plan { x: number; y: number; w: number; d: number; r: number }   // rounded rectangle on the floor
interface Projection { origin: Flat; scale: number; azimuth?: number; elevation?: number }
interface SolidPaths { fill; outline; crease; top; shades: string[4]; bevel?; seamless? }
type Tone = "hi" | "mid" | "lo" | "faint";
type LineTone = Tone | "lit" | "red" | "green" | "blue";
```

## 2. Camera
- `fitProjection(points, width, height, { pad = 24, headroom = 0, azimuth = 45, elevation = 30 })` centres and fits the points in the viewBox. Pass every extreme point, such as `boxCorners(plan, z0, z1)` and the tallest tip.
- `iso(point, P)` world to screen; `depthOf(point, P)` larger means nearer (sort ascending to paint back to front); `towardViewer(P)` the floor direction pointing at the viewer; `screenRise(h, P)` screen px per height `h`; `cameraOf(P)` the raw sines and cosines.

## 3. Solids
All solids are prisms: a floor outline extruded straight up.
- `slabOf(plan, z, h, P, steps = 8, bevel = 0)` a rounded box; `steps` points per corner (2–4 small parts, 8–10 large rounded), `bevel` (0.3–1.6) a highlight line inset on the top along the visible edges.
- `cylinder(cx, cy, r, z, h, P, steps = 32, bevel = 0)` a post, puck, foot, knob or pad (16–20 steps small, 56–72 big discs).
- `extrude(ring, z, h, P, { convex = true, bevel })` any floor outline; concave outlines need `convex: false`.
- `ringOf`/`roundedPlan(plan, steps)`, `circleRing(cx, cy, r, steps)` outlines as points; `insetPlan(plan, by)` shrinks a plan (negative grows); `corners(plan, inset)` for feet and screws; `boxCorners(plan, z0, z1)` for `fitProjection`; `haloOf(plan, z, h, P)` a soft-shadow fill path (`class="iso-halo"`).

A `SolidPaths` holds `fill` (paper-coloured, hides what's behind), `shades[0..3]` (visible sides by light), `top` (lighter), `crease`, optional `bevel`, and `outline`. `solidSvg` and `<Solid>` paint them in that order.

## 4. Lines on faces
`onTop(points, z, P, closed?)` and `lineOnTop(a, b, z, P)` on a horizontal face; `planOutline(plan, z, P, steps)` a rounded-rect outline for grooves and inlays; `ring(cx, cy, r, z, P, steps)` a circle for screw rings, bezels, seats; `segment(a, b, P)`, `rise(at, z0, z1, P)`; `pointsAt(points, P)` for screw/rivet dots; `dotGrid(x, y, cols, rows, gap, z, P)` perforations; `topMatrix(at, z, P, along = "x")` and `sideMatrix(at, z, P, "left" | "right")` lay text flat on a face for `faceTextSvg`/`FaceText`.

## 5. Parts library
- `knurl(cx, cy, r, z0, z1, count, P, inset = 0.4)` vertical lines on a cylinder's visible half; `sideArc(cx, cy, r, z, P, steps)` the visible front half of a circle on a cylinder side.
- `sideSeam(plan, z, P, steps = 8)` the same for a box, wrapping its corners and ending exactly on the slab's silhouette edges. Pass the slab's own `steps`, draw it as the slab's `inner`. It is the way to draw a weld bead, band, lid seam or trim line on a box: never a `segment` inset from the corners. `ringSeam(ring, z, P)` is `sideSeam` for any floor outline.
- `sideRing(center, r, "x" | "y", P)` a circle on a vertical face; `coil(from, to, [cy, cz], r, turns, axis, P)` returns `{ back, front }` spring halves (paint back → rod → front).
- `topTicks`/`sideTicks(from, to, step, every, edge/face, z/top, [minor, major], P, axis)` ruler ticks; `radialTicks(cx, cy, r, count, every, z, [minor, major], P, from = 0, span = 2π)` dial ticks, angle 0 to −y, clockwise from above.

## 6. Moving things
`translateAlong(P, [dx, dy, dz])` moves a pre-built group by a world offset (carriages, drawers, plungers, lifts). `holdStill(element, [dx, dy])` counter-translates every `[data-hold]` element inside, so a clip stays put while its group moves — call it with the same offset whenever you move an item holding a `G.rodOut` clip. `axisVector(P, [1, 0, 0])` is the screen vector of one world unit, for turning pointer movement into world movement. Rotations about z can't be a screen transform: rebuild the rotating paths each frame or step (cheap for a needle or small part).

## 7. SVG strings (framework-free)
- `solidSvg(paths, { tone = "hi", crease = "faint", halo, lit, flat, className, inner })`: `inner` is line markup placed just before the outline, for seams and band lines that must sit under the silhouette stroke. When `paths.seamless` is set, the group gets `data-seamless` and each tone region is stroked in its own colour so the abutting sheets show no hairline seams.
- `lineSvg(d, { tone = "lo", dotted, dashed, flow, className, free })`: `flow` animates dashes. `free: true`/`"start"`/`"end"` writes `data-free`, telling `scripts/lines.mjs` an end is meant to stop on a bare face (printed-text rules, a needle's tail); every other line end must land on something.
- `dotsSvg(points, { size = 0.5, tone = "mid", pulse })`: a point may carry opacity as `[x, y, alpha]`, how `dotsOf(..., { fade })` fades a bolt circle out.
- `fadedSvg(list, style)` draws `[{ d, alpha }]` lines grouped by opacity — for textures fading toward a limb. `fadeLineSvg(points, { fade, tone, className, stops })` fades one line out over its first/last px, for a line ending mid-face; keep a ramp under a quarter turn.
- `wireSvg(from, to, { via, tone, dotted, dashed, flow, ends, size })` a connector with terminal dots; `faceTextSvg(transform, text, { size = 3, tone, anchor })`; `groupSvg(children, { class, transform, "data-part" })`; `figureSvg({ width, height, label, body, standalone, className })` the `<svg>` — `label` is the accessible description, say what the object is and shows.

## 8. Card and page
`plateHtml({ fig, title, hint, readout, keys, caption, body })` is the card. `pageHtml({ title, theme = "dark", body, script, width = 650 })` is a standalone document with `ISO_CSS` inlined (`kit/iso.css` is the same text). From `scripts/inline-kit.mjs`: `kitScript()` lets live code call kit functions while animating; `glScript()` is `kit/gl.mjs` inlined after it (`kitScript() + glScript() + live`, or alone when live code calls no kit function); `turnScript()` is the 3D runtime, internals prefixed `t3`/`T3_` so it inlines beside both. Everything is one module script: live code must not redeclare `smooth`, `burst` or `settle` — a second `const smooth` is a SyntaxError that kills the page.

## 9. React components
`kit/react/draw.tsx` (server-safe): `<Solid paths tone crease halo lit flat className inner />`, `<Line d tone dotted dashed flow free />`, `<Wire from to via tone dotted dashed flow ends size />`, `<Dots points size tone pulse />`, `<FaceText transform size tone anchor>`, `<IsoFigure width height label>`, `<Plate fig title hint readout keys caption>`. `kit/react/live.tsx` (`"use client"`): `useReadout()` (`{ anchor, say }`), `useLoop(tick, running)` (returns `kick()`), `follow` (exponential easing), `spring` (sub-stepped, true when settled), `useEased`, `useInView`, `useStillness`, `asksForStillness`, and `Stage`, the wrapper `IsoFigure` uses (adds `data-inview`).

## 10. Round parts on any axis (`kit/lathe.mjs`)
`kit/lathe.mjs` turns a profile around **any** axis — bells, chambers, flanges, valve bodies, volutes, fittings, actuators at an angle — and returns the same `SolidPaths` as `slabOf`. Import `import * as G from "../../kit/lathe.mjs"`. Full detail: `references/kit-lathe.md`.

A frame is `{ o, a, u, v }`; a point is `(s, r, angle)`. `frameAlong(o, a)` picks `u`/`v`; `frameOf(o, a, u, v)` makes angles mean something. Also `pointOf`, `radialOf`, `tangentOf`, `angleToward`. A meridian is `[s, r]` points along the axis; `[s, r, 1]` marks a smooth ring (no crease, shading follows the curve).

- `solidOf(profile, F, P, options)` closes a profile to the axis at both ends: `G.solidOf([[0, 12], [6, 12], [8, 9, 1], [20, 9]], F, P)`. `lathe(meridian, F, P, { steps, fill = "auto", hole, bevel, rims, smooth = "auto", waist })` is the general solid; `outlineOf` only its fill/outline. `disc(s0, s1, r, F, P)` a short cylinder on the axis; `ringBand(s0, s1, rIn, rOut, F, P)` an annulus. `sphereOf(centre, r, P)` a ball with exact smooth tones, far cheaper than a smoothed turned ball. `saddleOf(F, a, start, s1, P)` seats a flange on a curved host with no rim gap. `prismOf(F, polygon, s0, s1, P)` extrudes a convex polygon along `F.a`; `stadium(r0, r1, offset)` is two circles' hull. `stepsFor` picks facet count (facets only set tone fills; outlines follow the true circle); `softOf` tests for smooth vertices.
- **Smooth shading:** without it a curved profile shows a staircase of tone blocks. Smooth knots make it follow on its own; hard knots describing a curve need `smooth: true`. Hand-typed knots are not a curve — the fitted slope plateaus at each knot and bands scallop — so a curved body larger than a fitting gets an analytic profile with `smooth: { slope }` (analytic `dr/ds`), or `{ slope, radius }`. The result is `seamless`; flat caps keep facet shading.
- **Long bodies in bands:** `bandsOf(profile, cuts, F, P, { slope, radius, steps, rows, rims, fill, samples })` cuts a body so each band depth-sorts against wrapping pipes. Bands share `steps`, normal field and surface, so tones cross joints without a step; `seam` goes in `inner`, `profile` is recorded for the audit, `sidesOf(from, to, { ends })` draws one continuous outline. Never hand-build bands from separate `bandOfProfile` chords. `profileCurve(profile)` derives shared `radius`/`slope`; `silhouetteOf`/`silhouettePoints` give the analytic side edges (path / 3D points for the audit).
- **Lines and dots** draw only what faces the viewer; `slope` is `dr/ds` at the ring. `arcOf(F, s, r, P, { slope, inward, from, to, trim })` a visible ring arc — draw seams as the solid's `inner`, under the outline, or the cap notches the silhouette. `circleOf` a full circle. `ribsOf(F, s0, s1, r, count, P, { twist, r1, fade, seams })` axial lines; with `fade` it returns `[{ d, alpha }]` for `fadedSvg`. `spokesOf` radial face lines. `dotsOf(F, s, r, count, P, { slope, all, fade })` a bolt circle for `dotsSvg` — pass `fade`, not a high `least`, or it stops mid-surface. `fadeOf` is their smoothstep; `facingOf(F, angle, P, slope)` how much a surface faces you.
- `rodOut(F, from, to, r, P, { stroke })` a rod sliding from a gland: draw it clipped by the returned `clip` (`data-hold` on the clip path), move the item, call `holdStill`, record `A.slide(F, from, to, r)`.
- **3D paths:** `fillet(points, radius, perArc, { P, tube, margin })` rounds a polyline's corners (lay out straight legs, then fillet; with `P`/`tube` bends grow so an edge-on bend doesn't fold the outline, but legs still cap it). `resample`, `pathLength`, `cut`, `pointAlong`, `tangentAlong` place fittings along a route; `spiral` and `arcPoints` give volute/manifold points.
- Camera/vectors: `viewOf(P)` (`dot3(p, viewOf(P))` = `depthOf(p, P)`), `lightOf`, `scaleOf`, `toneOf`, `bandOf`, `hullOf`, `runsOf`, `dot3`, `add3`, `sub3`, `mul3`, `len3`, `unit3`, `cross3`, `lerp3`.

## 11. Pipes, tubes and cables (`kit/tube.mjs`)
`import { tubePieces, tubeSvg, runsOf, crossingsOf } from "../../kit/tube.mjs";` Full detail: `references/kit-tubes.md`.

`tubePieces(points3, radius, P, { maxLength = 30, spacing = 2.2, closed, breaks, gaps, caps = true, stripes = "auto", rings })` splits a route into chunks drawn as ribbons (paper body, shine toward the light, shade away, two edges) with seamless joints. `radius` may be a function of `t` (tapers, volutes). `breaks` force chunk ends; `gaps` are spans covered by a collar/clamp/valve, ending flat with an elliptical cap, as do the route's ends unless `caps: false`/`[start, end]`. Each piece: `{ mid, body, shine, shade, edges, wide, points, radii, ends, from, to }` — `mid` depth-sorts it, `points`/`radii` are recorded for the audit. `tubeSvg(piece, { tone })` draws one; its fills are in `ISO_CSS`. `rings` adds cross-section texture (braid, corrugation, armour) continuous through joints, fading to the limbs; `ringsSvg` draws it alone. `runsOf(total, gaps)` the drawn spans (record each as its own tube); `crossingsOf(points, centre, axis, radius)` where a route crosses a clamp, for a gap of the clamp's thickness.

Draw each piece at its own depth, key `G.dot3(piece.mid, G.viewOf(P))` (short pieces where a pipe weaves, long for a floor ring); in dense figures let `orderKeys` settle keys. **Anything wrapping a pipe splits it:** gap the pipe at every collar/band/clamp/valve (`gaps: [[at - t/2, at + t/2]]`), or no key orders chunk against collar. Pattern: `fillet` at 2.6 × r (≥3; a valve/bellows needs a straight leg of its body plus both fillet cuts), collars first as `gaps`, record chunks and runs, draw collars with the pipe as `owner`. Cables end in a terminal dot (own assembly) or connector shell (another), so they still end on something apart; a line leaving a viewer-facing port starts from an `elbow`.

## 12. The audit (`kit/audit.mjs`)
`import * as A from "../../kit/audit.mjs";` The audit measures what the eye misses: pipes through parts, flanges off mounts, hanging/sunk parts, doubling-back routes, dangling ends, wrong draw order. Full detail: `references/kit-audit.md` and `references/kit-audit-checks.md`.

```js
const R = A.recorder(P, { order: STAGGER, spring: SPRING });
R.put({ piece: "base", at: centre, bias: 0.1, svg, shapes: [R.solid(A.slab(plan, 0, 6, { name: "base.plate" }))] });
R.route("base.cable", route, 0.6, { piece: "base", gaps, limp: true });
A.settle(R, P);
R.items.sort((a, b) => a.key - b.key);
A.auditOrExit(R, P, { crowd: [] });
```
Every helper puts its item and records its shapes; `settle` runs on every build; `node build.mjs --audit` reports and exits non-zero on failure (without the flag `auditOrExit` returns at once). No `order` = doesn't come apart, explode checks reduce to rest. `order`/`spring` come from the page's own data so audit and page can't drift.

Record a shape for everything drawn, including static back-layer parts. Constructors: `solid(F, profile, { radius, ...meta })`, `lathe(F, meridian, …)`, `body(F, polygon, meta)`, `disc`/`ring`, `box`/`orientedBox`, `slab`/`extruded`/`cylinder`, `prism`, `ball(at, r, meta)` (`meta.flats` cuts flats), `tube(points, radius, meta)`, `slide(F, from, to, r, meta)` on the moving item, plus `traced`, `moved`, `sdf`, `boundsOf`. `meta`: `name` (prefix-matched), `owner`, `touch`, `bundle`, `joined`, `limp`, `anchor: false`, `fitting`, `seated`, `cut`, `curve`; tube runs also `tips`, `tipAxes`, `tipRims`, `free`, `offset`, `total`. Shapes carry their item's `move`/`ride`/`piece` for posing in any explode state.

`audit(R, P, { allow, crowd, cover, ground, frames, apart })` runs every check; `allow`/`crowd`/`cover` excuse depth/crowding/stand-in pairs — look at each first. It never sees line markup: run `scripts/lines.mjs` for that. Checks: `clearances` (tube too close), `mountsOf`/`terminals` (rim >0.15 off its mount), `looseEnds` (end touching nothing that moves with it apart; own fitting doesn't count), `supports` (not grounded, sunk solids, hanging tubes), `solidClearances` (assemblies sweeping through each other), `seats` (seated shape cut to another assembly's host), `selfOverlaps` (chunk outline crossing itself), `wobble` (profile slope turning), `folds` (route pinching on screen), `crowding` (bend/end/clamp on another line's outline), `slenderOf` (rods/posts as crowding lines), `coverage` (shapes covering too little of the drawing). Depth order: `overlapsOf` ray-casts overlapping pairs in every explode state, `orderKeys` settles keys, `depthOrder` verifies. States: `explodeStates`, `uniformStates`, `springStates` (replays the page's springs, `reversalsOf` for quick hovers), `prefixStates`. `report`/`failures` format and count.

## 13. The WebGL layer (`kit/gl.mjs`)
`GLSL_ISO` is the prelude `glLayer` prepends (camera uniforms; `viewOf`, `project`, `rayOf`, `pixelOf`, `lightDir`, `onFloor`, `onWallX/Y`, hash/noise/fbm, `window`, `tonemap`) — don't redefine any of them. `rayOf(vb) + t·towardViewer()` is a pixel's ray, larger `t` nearer; `pixelOf()` is world units per canvas pixel. `glCamera(P)` gives `{ origin, k, cam }` (works in Node, put it in page `DATA`). `glLayer({ canvas, fragment, view, camera, uniforms, fixed, extensions, maxRatio = 1.5, onError })` returns `{ gl, extensions, set, draw, clear }` or `null` without WebGL/on compile error. Uniform values: number, vec2–4 array, or longer array/`Float32Array` for uniform arrays; no ints, matrices or samplers (bind textures via `layer.gl`). JS helpers `smooth`, `burst`, `settle` come free with `glScript()`. `GLSL_TURN`/`glslPose` follow turning groups in shaders. `references/webgl.md` is the full contract.

## 14. Tools
`scripts/capture.mjs` one-shot screenshots (WebGL on). `scripts/drive.mjs` scripted headless-Chrome sessions (`--no-webgl` for the SVG fallback; `["lines"]`/`["turn"]`/`["orbit"]` actions). `scripts/lines.mjs` the line-end check (`--out` rings failures, exits 1). `scripts/inline-kit.mjs` provides `kitScript()`/`glScript()`/`turnScript()`. `scripts/turn-check.mjs` 3D checks (`--fidelity`, `--order`, `--pops`, `--lines`, `--perf`, …; every check runs its planted control first). `scripts/turn-bench.mjs` 3D emit/order CPU time. See `references/verify.md` and `references/3d.md` section 14.

## 15. Turning groups (`kit/turn.mjs`, `turn-build.mjs`, `turn-audit.mjs`)
The optional 3D mode; `references/3d.md` is the guide.
```js
import { turning, separate, gjk } from "../../kit/turn-build.mjs";
import { TURN, TURN_CSS } from "../../kit/turn.mjs";
import * as TA from "../../kit/turn-audit.mjs";
```
`turning(P, { recorder, scale = 1 })` returns `T`: `T.group`, `T.layer`/`T.stack`, parts `T.prism`/`round`/`lathe`/`ball`/`tube`/`fixed`/`plane`/`billboard`/`split`, `T.build({ statics, poses, verify, strict })`, and the scene (`T.parts`, `groups`, `layers`, `routes`, `data`, `built`). `separate`/`gjk` return `{ n, d, margin }` for two point sets. `TURN.mount(stage, data, { onHold, onFrame, follow })` returns the controller (`set`, `render`, `angleAt`, `values`, `pose`, `detach`, `anchor`, `cover`, `order`, `events`, `stats`, `destroy`, …; installs `window.__isoTurn`); also `TURN.cover`, `poseUniforms`, `anchor`, `floorOf`, `rotation`/`quat`/`compose`, `materials`, `materialCss`, `css`, and pipeline internals for tools. Orbit audit: `orbitOrExit(T, R, P, options)` runs `orbit` under `--audit` and exits 1 on failure (`turn audit passed` only for a full run); `orbitReport`/`orbitFailures`, `posed`, `eventsOf`.

## Detail Files
- `references/kit-core.md` — sections 1–9 in full. Open with `muse.read` for an exact core signature or option.
- `references/kit-lathe.md` — section 10 in full (smooth modes, `lathe()` options, `bandsOf`, traps). Open with `muse.read` for turned parts beyond `solidOf`/`disc`.
- `references/kit-tubes.md` — section 11 in full (joints, caps, rings, Raptor `pipe()`/`cable()`). Open with `muse.read` when routing a pipe or cable.
- `references/kit-audit.md` — section 12, first half (recorder, shapes, states, depth order). Open with `muse.read` when wiring the recorder.
- `references/kit-audit-checks.md` — section 12, second half (each check's thresholds and excuses). Open with `muse.read` when an `--audit` line fails.
- `references/kit-runtime.md` — sections 13–15 in full. Open with `muse.read` for shaders, tools, or turning figures.
