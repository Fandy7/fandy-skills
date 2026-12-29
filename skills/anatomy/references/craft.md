# Craft

How a figure reads as a crafted object rather than a diagram; every rule came from a figure a demanding reviewer rejected or approved. Sections 3 and 8 keep their rules here; their full recipes are in the detail files listed at the end.

## 1. What "crafted" means

The approved figures share five qualities.

1. **A real object you could build.** The reader names it at a glance: a test rig, a dial indicator, a chest of drawers, a gantry plotter, a lock. It is invented for the subject, never traced from a reference.
2. **Many small, precise parts.** Inline: 30–60 solids, 300–500 paths; a hero with really more parts carries more (desk computer ~85 solids, Raptor ~270 in 478 depth-sorted items). Every part rests on another, aligns, has a job. Density from structure (feet, rails, stops, bushings, knobs), not texture.
3. **Volume.** Parts have real thickness, sides shaded in four tones, lighter tops, bevels that catch light, and a soft halo underneath.
4. **Calm.** Thin 0.6 px lines and a restrained palette. One lit accent tells the eye where to look. Motion is eased and slow enough to follow.
5. **Truth.** The readout shows live, correct numbers, and the motion follows the real model: springs with real stiffness, true sizes and thresholds.

## 2. Anti-patterns

Reviewers rejected each of these, so don't do them:

- **Abstract stacks.** Floating plates/slabs/tiles for "layers" read as nothing; make drawers, trays in a rack, plates on guide pillars, cards in a holder.
- **One big plain slab.** Too flat: break into base, carriage and parts; add groove, screws, ruler, label plate.
- **Blueprint furniture.** Leader lines, numbered balloons, dimension arrows, hatching, dashed hidden edges, floating labels belong in legend and caption.
- **Lines that stop in mid-air.** Guide fans, connectors that end short of a part, or a crease that stops before the silhouette corner. Every line must land on something.
- **Wireframes.** See-through boxes where the back edges show.
- **Colour everywhere.** Monochrome unless colour is the subject: one lit accent, true RGB only for colour channels. A fluid is not colour by default — oil, water, coolant are tints of the figure's own inks, and the `--no-webgl` fallback draws the same tint as the shader (a blind-test bench had saturated orange oil, grey in its fallback).
- **Text in the drawing.** Allow at most one tiny engraved label (`FaceText` on a face). Everything else goes in the card corners, legend or caption. Text a machine displays on its own screen is part of the object (section 10).
- **Copying a reference.** Take mood and finish from a reference, then invent the object.
- **Raw pointer jumps.** Parts that snap to the cursor. Ease everything.
- **Pipes through pipes.** Zooming the first Raptor, the owner found cables passing through ducts and each other, "which makes no sense" — fine at 1×. Every line keeps clear of all but its own connection, crossings draw in true depth order, `kit/audit.mjs` proves both (section 8).
- **Textures that stop.** Bolt dots stopped dead mid-surface on the Raptor's chamber; bell and throat shaded as a staircase of tone blocks. The owner's words: if a texture has to end, "we'd rather fade them out at the end than an instant stop". Same fault flat: seams inset from corners, ticks floating with no ruler under them, ribs stopping short of seam arcs, braid as a dashed centreline breaking at chunk joints. A texture ends on a real edge or fades: `k.sideSeam` edge to edge, `ribsOf(…, { seams: true })`, ticks on a ruler's edge, pipe texture from `tubePieces(…, { rings })`, curved surfaces shaded smoothly. `node scripts/lines.mjs page.html` fails line ends that touch nothing (`verify.md`, "Line ends").
- **Shaders that pop or are cut.** The first Raptor plume changed colour instantly between its phases, "as if cut out", and a glow ended in a straight line at the canvas edge. Every shader term rides an envelope and reaches zero before any bound (`webgl.md`, section 7).
- **Stand-in shapes.** A builder recorded a 0.45-thick disc at each of five overlapping rod copies to quiet the audit; it passed, and the lit rod's outline was notched every 12 units while moving. Record the true shape; the stand-in check fails recorded shapes covering under 60% of the drawing. A rod out of a gland is one rod (section 3).
- **Dark-theme glows pasted on white.** Light ships for every site figure; seven dark-plate shader figures had to be converted. Darkening a dark glow gave "red ink smoke", outline flames, dirt-like sparks, salmon cooling glass. On paper, light reads through saturation and a darker physical ground (section 7, `webgl.md` section 8).
- **Fixing one close-up by eye.** Tuning a key or waypoint to one screenshot breaks another frame or theme; the Raptor's hand-set keys looked right at 1× with 323 depth-order problems. Measure (section 8), then look.

## 3. Parts vocabulary, with recipes

`P` is the projection, `k` the kit (`import * as k from "./iso-kit"`); heights in world units, z up. The 13 recipes with code — base plate, ruler/label plate, box seams, rod out of a gland, rails/carriage, post/collar/clamp, knob, coil spring, dial gauge, drawer, turntable, perforations, lamp/probe/finger — are in `craft-parts.md`. Three rules bind any of them:

- **Ticks are rooted** on a ruler strip or dial face edge: `topTicks`' `edge` on (or within 1 unit of) the strip edge, `sideTicks`' `top` the face's top edge, not 2 below. Marks on a bare plate float. Only label-plate rule lines (printed text) may stop on a bare face: pass `free: true`.
- **Seams run edge to edge.** A box seam/weld/band wraps the visible corners and ends on the silhouette edges (`k.sideSeam` with the slab's `steps`, as its `inner`), like `sideArc` on a cylinder. A one-face line runs the full face, never inset — at 4× an inset reads as a texture that stops. Slots and vents are closed outlines with no ends.
- **A rod out of a gland is one rod**, built at full length (visible plus stroke) with `G.rodOut`, clipped at the gland face by a `data-hold` clip; the mover calls `holdStill(el, [dx, dy])` so the gland face stays put. Same helper retracts. Faint seal ring on the gland (`circleOf`, `r + 0.4`); record `A.slide` so the audit stretches rather than translates it. Never overlapping copies — each lit edge stops where the next fill starts.

## 4. Tones

| Element | Tone |
|---|---|
| Base, feet, floors | `lo` |
| Structure: posts, rails, frame, carriage, case | `mid` |
| The subject: the thing being explained | `hi` |
| The part the reader should watch now | `lit` (one only) |
| Grooves, inset outlines, floor grid | `faint` |
| Minor ticks | `lo` |
| Major ticks | `mid` |
| Zero mark, pointer line | `hi` |
| Screws and rivets | dots `mid` at 0.4–0.55 |
| Crease (top/side join) | `faint` (default), `lo` on hi parts |

A `Solid` with `lit` gets a white edge and a lighter top. Use it for the moving subject, the plunger or a picked drawer.

## 5. Painter's order

- Draw the base first, then everything resting on it.
- Within a level, sort by `depthOf(centre, P)`, ascending: far before near.
- **Split wrapping parts**: back half, inner part, front half (test rig: back frame bars → rods + back coil halves → carriage → glass → front coil halves → front bars → dial).
- **Moving parts** draw at their slot, inside a moving `<g transform>`. One that can pass both in front of and behind a neighbour: split the neighbour or bound the motion so order never changes.
- **Things standing on a stepped surface.** Order the steps so the taller ones are further back. A probe resting on a lower step then can't be hidden by a taller one in front of it.
- Vertical parts that pass through a horizontal one (a post through a clamp) are drawn in two segments, below and above, around the horizontal part.
- **A clip cut is an edge.** Where a clip ends one part against another (cable-chain run into its loop, rod at a gland), keep the clip section flush with the joint plane and stroke the cut, moving with the clip (`data-clip`). On the plasma cutter a run reached 26 units into the loop's hollow and ended on an unstroked vertical cut — a line stopping in mid-air that no key order could fix.
- **Dense figures settle their keys from geometry.** Past a few dozen overlapping parts, hand-set biases fight. Record true shapes, let `kit/audit.mjs` measure which surface is nearer at every overlap, and `orderKeys` raises each key just enough (`kit.md`, section 12); what it can't satisfy interlocks and needs a split. Raptor hand-set keys: 190 pairs wrong assembled, 133 apart; measured keys took both to zero.
- **Crossings sort per chunk.** `tubePieces` chunks are separate items at their own depth, so a line passes in front of one part, behind the next; at a screen crossing the nearer chunk draws later. Break long chunks at crossings (`breaks`) so neither chunk also runs behind the other elsewhere.

## 6. Camera and composition

- Default azimuth 45°, elevation 30°. Rotate azimuth (35–60°) so the mechanism face points at the viewer (test rig 57°, long side); raise elevation to look into something open (ripple tank 44°, water and paper both read).
- Fit with `fitProjection(boxCorners(...) ∪ tallest points, width, height, { pad: 24–34, azimuth })`. Typical viewBoxes are 600 × 340–380.
- The object fills about 55–65% of the card. Leave air around it, don't let it touch the corner labels, and keep sizes consistent across a set of figures.
- On phones (390 px) check it still reads; if parts shrink too far, scale the SVG to ~110–118% in an `overflow: hidden` card with negative margin (`stretch.css`, test rig).

## 7. Themes

`ISO_CSS` tokens on `.iso` (dark default, `.iso[data-theme="light"]` for light); every fill/stroke reads a token, so a theme is just a token set:

- **Paper** (`--anatomy-paper`) equals the card colour, so fills hide what is behind without showing as patches.
- **Shades.** Four steps from darkest (0, facing away from the light) to lightest (3). Keep them close: about 3% apart in luminance.
- **Lines.** In dark mode, `hi` is near-white and `faint` barely above the paper. Light mode inverts this.
- **Halo.** A blurred dark fill under the base: strong in dark mode, about 30% in light.

**Light ships.** Every figure on the isometrics site is light, including its shaders. Design light first and keep dark working where that is cheap. What the seven shader conversions taught about the drawing:

- **Every colour is a token** — a colour typed into CSS or shader is a theme bug waiting. Light value plus dark override (`.iso[data-theme="dark"] .x { --x: … }`); the shader reads the token (`webgl.md`, section 8.3).
- **Cavities get their own token set.** A furnace mouth, ladle, cutaway vessel, water column or duct window is darker for a reason (soot, depth, shadow): its group redefines `--anatomy-paper`, `--anatomy-face`, `--anatomy-top`, the four shades and line tones to darker, warmer or bluer greys — all tones kept for form, mixed toward the light's hue by a live variable, `inherit` in dark. Glows get a ground, not a black box.
- **Mind nested themes.** A dark plate can sit on a light page. A rule written `.iso:not([data-theme="dark"]) .x` also matches through the page around it. Order the dark rule after the light one, or key on the plate's own theme.
- **Opacity fades a pale colour to grey.** Anything that fades by opacity in light (a fallback glow, a lit accent) gets a saturated token, and its tints are multiply-blended so the lines under them stay visible.

## 8. Round parts and pipes

Engines, pumps, valves, lamps and instruments are mostly turned parts and pipes, built along any axis by `kit/lathe.mjs` and `kit/tube.mjs` (`kit.md`, sections 10 and 11). Full rules with the Raptor cases are in `craft-round-parts.md`; `examples/raptor-engine/build.mjs` has every recipe in working form. The load-bearing rules:

- **Think in meridians.** A turned part is its half-section `[s, r]`, turned with `G.solidOf`. Radius jumps at one `s` make machining creases; smooth-marked curve points (`[s, r, 1]`) shade smoothly. A waisted body is never hulled (`fill: "auto"`, true silhouette). Seams: `G.arcOf(…, { slope })`, `faint`, as `inner`, ending at the limb. Long bodies cut into bands (`G.bandsOf`) under one outline; a ring splits its band. Open end: `ringBand` lip, filled void, bolt dots.
- **Parts seat on a round body.** Flange back face on the route end, bolts skipped edge-on (`|dot(a, V)| < 0.12`), boss at least flange-wide. Sagitta over ~0.15 gets a saddle pad (`G.saddleOf`, `cut`/`seated`), inside one host band, off the silhouette, owned by the host assembly. Igniter plug: one terminal. Valve on a straight, pipe gapped under it, actuator perpendicular. Volute centreline: housing + tube + 0.3. Tees/balls are spheres; `ribsOf`, `spokesOf` for ribs and vanes.
- **Pipes run port to port**: straight legs between real ports, fillet bend ~2.6 × radius, ending on a flanged port or a terminal dot, with bands, bellows and valves where a real line has them. Few sizes: ducts r 5–8, feed r 2–4, sense r 0.9–1.5, cables r 0.5–0.65.
- **Route big lines first**, then feed, sense, cables. Start on the port's normal (room for flange + bend); follow structure (parallel, or a ring at skin + ~1.5 × line radius); stay on your side, never across the front; legs across the screen; straight room for fittings; never land along a rod/post/rail on screen, any pose; cross once, on straights, clear angle, deep separation. Wrappers gap the pipe — split, don't overlap.
- **Nothing is sunk into anything**: flat-on-flat, tangent, or rim on a round body (`sqrt(R² − a²)`); sunk is in front of and behind its host at once. Tees `R ≥ sqrt(a² + b²)`; branches from tee/saddle, never bare skin; struts end in ball joints; moving joints balls with flats (`3d.md` §5); every solid held, connected to the stand.
- **Prove clearance, don't eyeball it.** Centreline ~1.5 radii from all but its own connection. Record true shapes for everything (`A.recorder(P, { order, spring })` via helpers), `A.settle(R, P)` over every state and explode frame, `A.auditOrExit(R, P)`, `node build.mjs --audit` to all zeros; an interlock is a geometry bug, never bias it away. No screen double-backs (`folds`) or pinched bends: elbow ball, viewer-facing bend (`sideOn`), or move the port; ≥ `R + 3r` straight by a port. Crossings on straights only, else ≥1 px gap (2 for a clamp); `CROWD_OK` only after an 8× look. First Raptor: 54 clearance, 323 depth problems, both to zero.
- **Shade and texture curved surfaces smoothly**, never facet tones per row. Textures end on an edge or fade, along the axis too (`seams: true`); pipe texture via `tubePieces(…, { rings })`, never dashed centreline; bolt/rib rows fade to the turn (`[0.04, 0.42]` / `[0.1, 0.55]`); lone mid-face lines `fadeLineSvg`; up-facing rows `all: true`, never radial `least`. Tone bands taper from zero width; one monotone Hermite drives shape and shading; bodies over fitting size pass analytic `smooth: { slope }` (audit `wobble`). Outlines analytic ~1.5 px, facets for fills only. Stripes run through chunk joints (bodies overlap 0.5, stripes 1); chunk marks phase by arc length, +1 past joints.
- **Cables route like a harness**: parallel ring lanes, entered/left in order (outermost leaves first), climbing beside pipes, short branches to plugs, gapped at clamps. Ends land on connector/plug/sensor/valve lid — terminal dot if staying, shell if coming off. Count drawn cables (`CABLES`) for the readout (first Raptor claimed 8, drew 11).

## 9. Exploded views

An exploded view earns its place when the parts are the explanation (what feeds what, in what order):

- Choose the assemblies the real thing comes apart into (the Raptor has 11), not single solids.
- Move each assembly along its real disassembly direction, far enough that its silhouette clears its neighbours: down along the axis for stacked stages, out radially for side units.
- Every part keeps a home. Bridging parts (actuators, cables) go with the assembly they stay attached to and, apart, still end on something of their own: flange, coupling nut, connector shell. Strut ends are ball studs on hosts, saddle pads stay on hosts. Mark ends that come off (`free: [true, false]`); audit `looseEnds` fails any other end touching nothing of another owner apart, and lists the free ones so each is a choice.
- Highlight and motion are separate. A chamber-bolted sensor highlights with the plumbing but rides the chamber's spring (`ride`/`data-ride`); on another assembly's vector it slides along its mount and sinks in mid-flight.
- Vectors and stagger so nothing passes through anything in any frame (`references/motion.md`, "Order the stagger…"); the audit replays every spring frame — opening, closing, reversing halfway — and fails any pass-through.
- List the assemblies in the legend as numbered buttons (`01 Gimbal and thrust puck`…) that select, the same as hovering does.
- Springs, staggering and per-frame depth re-sorting are in `references/motion.md`.

## 10. Screens and things on faces

A screen, a dial face or a display is drawn in the plane of the face it sits on (`examples/desk-computer/`):

- **The face plane.** `sideMatrix([0, y], 0, P, "left")` maps a group's local `(x, −z)` coordinates onto the vertical face at `y`. Draw everything on the screen (the glow, scanlines, a mark, `<text>` and a cursor) in those flat coordinates inside that `<g transform>`.
- **A recess.** Clip to the rounded outline (`clipPath`, same plane); inner sides are quads from face to face-moved-`depth`-back, shaded by facing (tops `iso-top`); outline `lo` on the face, `faint` at the back.
- **Motion on the face** is a transform in face coordinates. The CRT power-off scales the picture about the screen centre to a line, then to a dot, with a beam line and a fading dot.
- **Text the machine displays** is part of the object, not a label, so the one-label rule doesn't apply. Fit it in the screen's own type: cap height ~0.55 of window height, widest string ever shown (`8.88`) fitting the width with ~a tenth of the height as margin, clipped to the window. A blind-test flow meter's 5.6 px digits in a 12.8 × 8 window crossed the left border and ran into the unit label.
- **Content through an opening** (sight glass, gauge window, recess) sits behind the face: draw inner walls face-to-back-plane shaded by facing, clip content to the opening plane and its own. Bare face inside reads as a hole drawn on the surface. Shader behind an opening: `webgl.md`, section 5.

## 11. Shaders

Fire, exhaust, water, caustics, lamp light, steam go in a WebGL layer *inside* the drawing — world space, same camera, between back and front SVG. `references/webgl.md` has the layer stack, camera contract, craft rules (nothing pops, no hard cut-offs, tonemap/dither, per-theme blending) and verification; this page still applies to the SVG around the effect. Its section 8 covers shipping light: inks solved from the colour paper should show, ink growing with light, a dark ground for every glow, hot metal/glass/sparks/flame/steam/plasma/Cherenkov recipes, and a matching no-WebGL fallback.

## Detail Files

- `~/workspace/custom-skills/anatomy/references/craft-parts.md` — section 3 in full: the 13 part recipes with code (base plate, ruler/label plate, box seams, rod out of a gland, rails/carriage, post/collar/clamp, knob, coil spring, dial gauge, drawer, turntable, perforations, lamp/probe/finger). Open with `muse.read` when building a figure from standard parts.
- `~/workspace/custom-skills/anatomy/references/craft-round-parts.md` — section 8 in full: meridians and turned parts, parts on a round body, pipe sizes and waypoints, contacts and junctions, the clearance/crossings audit procedure, shading and textures on curved surfaces, harness routing. Open with `muse.read` when a figure has turned parts, pipes, cables or a harness.
