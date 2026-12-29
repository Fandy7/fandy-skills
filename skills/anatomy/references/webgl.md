# WebGL inside the drawing

Putting a shader effect (fire, water, light, glow) inside an isometric figure so it reads as part of the object, through the same camera. Examples: `examples/raptor-engine/` (plume, shock, splash, steam), `examples/ripple-tank/` (caustics, shadows, rippled water); read their `live.js` beside this page.

The user loved the first shader figure but noticed its colour changed instantly between phases, as if cut The bar: **nothing pops, nothing is cut, everything sits in the drawing's perspective.** Every rule came from a bug that broke it; cases are in the detail files at the end.

## 1. When a shader earns its place

Use one for things lines can't draw: emitted light and glow, fire and exhaust, water surfaces, caustics, soft shadows from a real lamp, smoke and steam — continuous fields that are the subject or what the subject does.

Don't use one for solids (parts, edges, ticks, screws stay SVG), decoration (shimmer, gradients, bloom on every edge, noise for "richness"), or what SVG shows well (a glowing LED is a `lit` dot). If you could delete the effect and the explanation still holds, delete it.

The SVG must read alone: the Raptor without WebGL shows engine, rim light and CSS deck glow; the ripple tank draws crests/nodal lines as SVG (`patternOf`), clipped to the tank shadow's outline, hidden by `.rt-stage[data-gl] .rt-fallback { display: none }` once WebGL runs.

## 2. The layer stack

A shader can't be depth-tested against SVG, so order layers in one `position: relative` stage, all with the same viewBox: back SVG (what the effect covers; `k.figureSvg` carries the label), canvas (`position:absolute; inset:0; pointer-events:none`), front SVG (what covers the effect; `aria-hidden`).

For every part ask: **covered by the effect, or covering it?** Covered goes back, covering front. If both: **split the art** per layer; **model it in the shader** as an occluder (simple shape staying in back SVG); or **split the effect** across a second canvas above the front SVG, a proxy sending each sample back with weight `1 − f` or front with `f` — drawn once, no seam, proxy generous. Two canvases also serve effects at two heights (paper light; tank water). Full stacks/CSS: `references/webgl-examples-api.md`.

Screen blending can only brighten, so only light-emitting canvases use it, only in dark, premultiplied with alpha = largest channel; a canvas that also darkens what it covers (water tinting paper) stays normal premultiplied. If the front SVG takes hover, give it `pointer-events: none` and its items `pointer-events: visiblePainted`.

## 3. The camera contract

`kit/gl.mjs` prepends `GLSL_ISO` to your fragment; don't redefine any of it. Uniforms: `uCanvas` (device px), `uView` (viewBox `[W, H]`), `uOrigin`/`uK` (projection origin; screen units per world unit, `glCamera(P).k` = `scaleOf(P)`), `uCam` (`sinA, cosA, sinE, cosE`), `uTime` (the time passed to `draw`). Functions: `viewOf(gl_FragCoord.xy)` device pixel → viewBox (flips y); `project(p)` world → viewBox, identical to `iso()`; `towardViewer()` unit 3D view direction `(cosA·cosE, sinA·cosE, sinE)` — every `p + t·towardViewer()` lands on the same pixel, and it is not the JS `towardViewer(P)` 2D floor direction; `rayOf(vb)` the world point under `vb` on the vertical plane through the origin facing the camera, so `rayOf(vb) + t·towardViewer()` is the pixel's ray; `pixelOf()` world units per canvas pixel, `(uView.x / uCanvas.x) / uK`; `lightDir()` = `lightOf(P)`, so shader shading agrees with SVG tones; `onFloor(vb, z)`, `onWallX(vb, x)`, `onWallY(vb, y)` world points on those planes under the pixel; `hash12/13`, `noise2/3`, `fbm2/3` (4-octave); `window(x, a, b, soft)` 1 inside `[a + soft, b − soft]`, 0 outside `[a − soft, b + soft]`, 0.5 at the bounds; `tonemap(c, exposure)` = `1 − exp(−c·exposure)`, use instead of `clamp`.

`onFloor`/walls round-trip exactly (`project(onFloor(vb, z)) == vb`) — that registers shader content to SVG lines.

**World space, always.** A screen-space ellipse or glow column floats, runs through the deck, or keeps its shape when the camera changes. Build from world points/sizes; screen = world × `uK`. Antialiasing: `pixelOf()` across the screen, ÷ `uCam.z` (sinE) for floor depth, ÷ `uCam.w` (cosE) up a wall; soften registered edges ~`0.7 * px`. Where refraction stretches the image, enable `GL_OES_standard_derivatives` and widen penumbra by `length(fwidth(q.xy)) / length(fwidth(rest))` (1 at rest), `#ifdef` fallback.

## 4. Ray-marching in the iso camera

Orthographic, uniform scale, projection rows orthonormal. So: every pixel is a ray `p0 + t·V` (`V = towardViewer()`, `p0 = onFloor(vb, h)` or `rayOf(vb)`, larger `t` nearer); screen distance ÷ `uK` is the exact perpendicular distance from the ray to a world point (spherical flash/shock/glow from that distance, closest approach `tc = dot(C − p0, V)`); and a Gaussian at `tc`, width `sigma`, behind a first opaque hit at `tLow` is visible by `1/(1 + exp(2.41·(tLow − tc)/sigma))` — a soft but geometric cut.

To march a volume: (1) find the first opaque hit — floor plus any heightfield the SVG draws, from the same numbers as its profile; only `t > tLow` is air. (2) Bound the march with a cylinder or box, every term windowed to exactly zero before the bound. (3) Dither samples, `t = ta + (i + hash12(gl_FragCoord.xy))·dt`, so 28 samples don't band. (4) Normalise each term by its chord so centre brightness is step-count independent: a vertical Gaussian of radius `σ` integrates to `σ√π / cosE` along the ray, so weight samples by `dt·cosE/(σ·1.772)`. (5) A uniform cylinder's sqrt profile looks softer than the flat drawing; in dark add a limb shell (Raptor: orange shear layer at `0.9·Re`), in light weight the body toward the axis instead, or the shell inks a hollow outline (section 8).

Not everything marches: a thin horizontal disc is an exact ellipse, `u² + ((s0 − sc)/tanE)² < rm²` (Mach disks); a thin spherical shell is limb-brightened, brightness ∝ `rs·w / sqrt(rs² − d² + 2·rs·w)` — square the normalised profile or it reads as a milky bubble.

## 5. Registering shader content to the SVG

- **Same numbers:** pass the SVG's plans and heights through `DATA` as `fixed` uniforms; test the same rounded rectangles with a signed-distance `sdRect`, so a lit corner ends on the drawn radius.
- **Same plane:** `onFloor` for horizontal planes, `onWallX/Y` for vertical ones. Never screen offsets.
- **Seen through an opening, masked twice:** content behind an opening (sight glass, window, recess, gauge under bezel) is masked by its own plane and by the opening in the opening's plane, multiplied. One mask spills past the rim on one side and leaves bare face inside the other. Draw the recess's inner walls in the front SVG, shaded by facing (`craft.md` §10), so the plane offset reads as wall.
- **Only the deviation moves:** displacement effects (refraction) apply only the difference from rest, so at rest the shader aligns with the SVG; fade the shift near parts drawn over it (`legClear`).
- **Heightfields match the lathe:** same radii and heights as the SVG profile, so hard edges appear only at real silhouettes. Check registration at 4× (section 9).

## 6. API

`glCamera(P)` → `{ origin, k, cam }` (Node and browser; put it in page `DATA`). `glLayer({ canvas, fragment, view, camera, uniforms, fixed, extensions, maxRatio = 1.5, onError })` compiles `GLSL_ISO + fragment` on a premultiplied-alpha WebGL1 context, returning `{ gl, extensions, set, draw, clear }` or `null` without WebGL/on compile error (`onError`, default `console.error`, gets the log). `fixed` sets uniforms once; requested extensions the context has are enabled and prepended. `draw(values, time)` resizes to CSS box × `min(maxRatio, devicePixelRatio)`, sets camera uniforms and `uTime`, draws one full-screen triangle; `set` sets without drawing; `clear` clears only if something was drawn.

Uniform values: number, vec2–4 array, or longer array/`Float32Array` for uniform arrays. No ints/matrices/samplers through these calls — bind textures on `layer.gl` (unit 0). Unknown/optimised-away names skipped. Fragment writes **premultiplied** `gl_FragColor`; canvas covers exactly the SVGs' box/aspect (`viewOf` assumes uniform scale). `smooth`/`burst`/`settle` are the envelopes uniforms ride on (§7, `motion.md`; `settle` true while moving); standalone pages inline `kitScript()` then `glScript()` and use them directly, never redeclare. Full table/minimal page: `references/webgl-examples-api.md`.

## 7. Craft rules (cases: `references/webgl-craft-cases.md`)

**Nothing pops.** Every uniform rides a smooth envelope with attack and decay; never 1 in a single frame. One-shots (flash, shock, ring, pop, shake) use `burst(age, rise, fall)`, 50–90 ms attack, zero slope at onset; whole-card flashes stay low. Phase changes crossfade on the physical quantity (pressure on a spring), colour gets its own slower `settle` envelope, and brightness moves monotonically as hue moves — a colour crossing hidden inside a flash is still a cut. Fade-out brightness only falls (freeze the glow at shutdown, scale by falling quantities only); recheck neighbouring springs after changing one; one-shot flags belong to the event. Changes travel through the medium at group speed with phase continuous (ripple history texture), never re-laying the field or damping amplitude while a parameter moves. First light fades in and, in light, only brightens: ground drawn from frame one at its unlit tone, plain fill the shader replaces hidden, emitter ink only growing.

**No hard spatial cut-offs.** Every term reaches zero before any `if`, bound, plane or canvas edge; `if` only where provably ~0, costly terms gated on uniforms. Cell noise: `offset + wobble + radius + tail` under half a cell, or test 3 × 3 neighbours. Radial noise from `noise3` of the direction vector, not `atan`. CSS gradients `circle closest-side`. Last canvas rows and columns read exactly 0 in every phase.

**World space.** A shock is a sphere hit at two roots, not a 2D circle; splash wraps its ring as a torus occluder; haze stops at columns modelled as opaque boxes. Glow outlines go in their own overlay SVG at the exact lip (screen in dark; in light the rim is ink itself).

**Tonemap and dither.** `tonemap()`, never `clamp`. Dither after tonemap, ±1 LSB animated triangular noise gated so empty pixels stay 0, or soft terms staircase. Band-limit detail under 2.5–5 device px projected wavelength, or moiré.

**Render only while it matters.** Ratio capped 1.5; draw while active; clear and stop below 1e-3 on every envelope; stop offscreen (`IntersectionObserver`); redraw on `resize`. A never-resting effect keeps the shader drawing at idle, not the SVG loop. Don't animate `uTime` if the field doesn't need it.

**Reduced motion:** jump to a representative steady state, freeze `uTime`, zero event envelopes, redraw only when uniforms change, still respond to input. **Fallback:** guard every `glLayer` call against `null`, mark the stage `data-gl` so CSS swaps fallback and shader, test stubbed (section 9).

## 8. Light theme

Light is the shipping theme: design for paper, don't convert a dark plate. Seven conversions (reactor, foundry, afterburner, glory hole, tokamak, plasma cutter, forge) each took three review rounds; recipes/tokens/fault table: `references/webgl-light-recipes.md`. Never copy the Raptor's light plume — hue × dark red, alpha = brightness, hottest gas darkest: "red ink smoke".

### 8.1 Ink on paper
Normal-blended premultiplied, never `screen` (screen over white is white); nothing is brighter than paper, so light reads through **saturation and local contrast**: a glow is a saturated body, pale near-white core and coloured rim; surfaces the light falls on take a capped-alpha tint, not brightness; the holding volume is darker for a physical reason (soot, refractory, deep water, shadow), never a black box.

**Design the colour paper should show, then solve for the ink.** Ramp energy to the seen colour, then invert compositing over white (`rgb + (1 − a)`):
```glsl
vec4 inkFor(vec3 seen,float cover){
  vec3 absorbed=1.-seen;
  float a=max(max(absorbed.r,max(absorbed.g,absorbed.b)),cover);
  return vec4(vec3(a)-absorbed,a);
}
```
This composites to exactly `seen`. `cover` floors alpha at the hot end, or the pale core is transparent and reads as a hole. `vec4(colour·a, a)` also works; `inkFor` guarantees the seen colour.

**One ink per kind of light:** separate accumulators — emission (alpha to .96–.97), surface tint (capped .5–.8), haze (`1 − exp(−density·k)`), sparks on top — inked separately and stacked back to front, `over(top, under) = top + under·(1 − top.a)`. Summing energies first gives one hue and loses the pale core. Finish: clamp `rgb ≤ a` after sums, dither final premultiplied rgb and alpha gated to keep empty pixels 0, edges exactly 0, tonemap before the ramp.

### 8.2 Ink grows with light
More light means more ink; formulas that add ink as light falls (or remove it as light rises) were the commonest reviewer fault.
- **Fade the finished ink once:** premultiplied ink × `u` is an exact monotonic crossfade from paper. Build inks unfaded; fading terms first lets the pale core precede its body — pale, then dark.
- **Fade glow by energy and alpha together:** alpha alone goes milky grey, energy alone runs down the ramp; scale energy to a floor, alpha the rest.
- **Hue at steady brightness:** falling energy reddens hue while alpha holds, so ink rises as fire dies. Divide by lit strength, blend by energy share, tie alpha to energy, match ember ink at low cover.
- **Hand-offs are plain premultiplied mixes,** each copy gated from the other's terms; `max(alpha)` cover doubles ink. Freeze first-light growth while the effect falls. Fallback handover exact (8.5).

### 8.3 A ground for the light
A glow on white with nothing around it is a stain. Cavities take a darker SVG token set (all four shade tones kept; `inherit` in dark) so they read as refractory, soot or deep water, and the tokens `color-mix` toward the light's hue by a loop-written variable, warming even without WebGL. Shader-painted ground reads the token (probe + `getComputedStyle`), never a retyped copy. Tint around the source needs a long tail or the vessel stays grey. **No bloom in empty air** — a halo round a stream is a smudge; keep the rim inside the body, tint the surfaces reached. Light lands only where the source can see, occluded by the geometry the SVG draws.

### 8.4 Recipes by phenomenon
Hot bodies run dull red → orange → yellow → near-white, no other order (red toward white is salmon; nothing looks like that). One stop table in the model, compiled to GLSL and reused for the fallback, indexed by brightness temperature; rim cooler/darker, pale core only where emission peaks, dark skin under the glow growing as it cools. Sparks: saturated head, darker cooler tail, ≥ ~1.25 device px wide, vanishing over hotter emitters, depth-faded behind jets. Flame: saturated orange-yellow weighted to the axis, dark limb mantle cut, raggedness outer only, pale core at the nozzle, ink cross-section peaking on axis. Steam/smoke: light grey, own self-shadow, warmed pale amber near heat, never dark glow ink over it. Exact stops and plasma/Cherenkov/arc/glass/shock-diamond recipes: `references/webgl-light-recipes.md`.

### 8.5 The SVG and the fallback in light
Read the theme once; live code takes the nearest `[data-theme]`, passes `uLight` as `fixed`, gates every light change on it so dark is unchanged. No colour literals — tokens with dark overrides; beware `.iso:not([data-theme="dark"])` matching through a light page round a dark plate (dark rule last at equal specificity, or key on the plate). Fallback: multiply saturated tints, normal-blend pale cores, colours from the shader's ramp, saturated hues (opacity on a pale token greys it), shape changes crossfaded with weights summing to 1, no gapped strokes under translucent ink (fill the face), a fallback for every body the shader draws. **Handover exact:** fallback opacity `(1 − u)/(1 − u·α)` as canvas ink rises by `u`, or the middle of the fade is paler than either end.

### 8.6 Where the ink meets a line
Canvas over the back SVG's 0.6 px strokes: misregistration shows as a pale gap or coloured line, not a dark seam. End face ink at the stroke's inner edge, half the line weight in (0.3 vb; measure the computed width), and pad tints by the same half stroke. Never clear ink at an unstroked crease — draw it in ink (×0.72, ≥0.8 canvas px). Supersample where neighbouring rays disagree on hit/depth/kind/normal/cut. A body entering from out of frame may fade in screen-space, starting far enough in that the edge reads 0.

## 8b. Shaders on a turning group
In a 3D figure (`references/3d.md`) parts move as rigid groups; the shader follows. **Anchor to a part:** `controller.anchor(group, restPoint, restDir)` → `{ world, screen, direction }` per frame, passed as uniforms (LED on a fingertip, flame on a line's end, sparks at a knuckle). **Anchor to a surface:** prepend `glslPose("Dial")` (or `GLSL_TURN`), pass `TURN.poseUniforms(controller, "dial", "uDial")`; `toDial(onFloor(vb, z))` is the point in rest-world coordinates, so oil, revealed texture and scorch turn with it. **World stays world:** smoke, departed sparks and bench oil emit at the anchor, then integrate untransformed. **Occlusion:** a front canvas masks ink by parts painted after the effect's part — `TURN.cover(controller, [partName])` → `uCoverEdge`, `uCoverCount`, `ink *= 1. - coverOf(vb, .7 * px)`; exact convex silhouettes pushed out 0.3 vb, six polygons of ten edges; read `MAX_FRAGMENT_UNIFORM_VECTORS`, keep the SVG fallback below 128. A back canvas between live layers needs no masks: the receiving surface sits in its own layer under what covers it. **Moving fallback:** `T.billboard` markup is viewBox px at the projected point, not world units — scale by `G.scaleOf(P)` (lens radius 1.1 → `r="${(1.1 * G.scaleOf(P)).toFixed(2)}"`, not `r="1.1"`, a pin-dot a third of the size); check `--no-webgl` at 4×.

## 9. Verify
`scripts/drive.mjs` moving, `capture.mjs` stills; usage `references/verify.md`, shader setup/numbers `references/webgl-verify-performance.md`. Beyond the normal checklist: contact sheet across every transition, clock slowed, idle tours held, waiting on readouts; per-frame numbers (uniforms, mean RGB read in the draw's task; light ink/region `1 − lum(rgb + 1 − a)` monotonic, centre/rim in blackbody order); last 10 rows/columns 0 every phase; dark unchanged behind `uLight`, dark plate in light page ±WebGL; 2×/4× crops at SVG meets (8–16× ink/stroke in light), front- vs canvas-hidden; `--no-webgl` fallback both themes, dip-free handover; `--reduced` still; console clean.

## 10. Performance
Cost ≈ pixels × samples. Bound the march, start at the ground hit, gate terms on uniforms; two canvases are two passes, so clear the empty one. Measure in a real browser before shipping heavier than the examples, log `gl.RENDERER` (headless may be SwiftShader), cut samples before `maxRatio`. Idle at 60 fps is a bug. Measured example costs: `references/webgl-verify-performance.md`.

## Detail Files

- `references/webgl-examples-api.md` — full stacks, split-art/occluder cases, CSS, complete API, minimal page. Open with `muse.read` for a first page or the exact API.
- `references/webgl-craft-cases.md` — §7 bugs/numbers: envelopes, springs, travelling change, first light, seams, dither, idle/reduced cases. Open with `muse.read` when an effect pops, cuts, seams, bands or won't rest.
- `references/webgl-light-recipes.md` — §8 in full: ramps/`cover`, monotonicity cases, cavity tokens, phenomenon recipes, fallback/handover, ink-meets-line, fault table. Open with `muse.read` for a phenomenon or named fault.
- `references/webgl-verify-performance.md` — §9–10 in full: slowed sheets, per-frame logging, crops, measured costs. Open with `muse.read` when verifying or judging weight.
