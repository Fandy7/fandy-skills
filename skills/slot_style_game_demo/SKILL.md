# Slot-Style Game Demo

## Lock the reference and the standing directives

- Extract the reference before building, covering palette, board proportions, tile size and gaps, symbol shapes, background, feature art and animation timing.

- Match the reference style with original artwork, and never copy protected assets from the reference game.

- Keep a short directive ledger for the session, listing every rule the user sets about timing, animation order, blur, layout, sounds and mechanics.

- Read the ledger back before every edit and check the finished edit against every line, not only the newest request.

- Keep each game variant separate, and carry a rule such as a multiplier ladder resetting or persisting across free spins only when the user states it for that variant.

- Restate an ambiguous timing rule in plain words before coding it, for example whether a guaranteed scatter lands at a random spin inside a window or exactly on the last spin.

- Treat a short absence statement such as no scatter as ambiguous between a broken feature and a request to remove it, and ask before editing with choices that include fixing it, removing only its guarantee and removing the feature entirely.

## Edit from the version the user liked

- Snapshot or copy the current build before an edit so the last liked version stays recoverable.

- Change only what the user asked for in that turn, and leave colours, spacing, symbols and mechanics that already pleased them untouched.

- Restart from the named version when the user says to fix this version, instead of patching a later edit they already rejected.

- Show the result after each meaningful change and let the user judge it before stacking more changes on top.

- Remove a rejected sound, voice or effect completely, and never re-add it in a later edit without a fresh request.

- Remove a feature fully when the user confirms a temporary removal for fun, without preserving a natural chance of it appearing.

## Check the picture before delivery

- Compare a screenshot of the build against the reference for colour, scale and density before reporting it done.

- Verify every symbol stays inside its tile bounds, with no artwork spilling past the tile edge.

- Set tile gaps from the reference and the user's words, distinguishing tiles packed flush to the frame lines from tiles squeezed too tight.

- Give blank or gold tiles a faint symbol or texture so they never read as empty holes.

- Keep winning tiles, feature characters and background art sharp, and add blur only where the user asked for it.

- Cut out character images with a transparent background and no white box, and size them so they sit above overlays without hiding the win text.

- Test small-screen scaling before delivery, since a board that fits at desktop size can still crowd or clip on a phone.

## Prove the mechanics with forced tests

- Force the scatter count in a test spin and confirm free spins actually start, including any anticipation effect as the final scatter approaches and the pause before free spins begin.

- Test the guaranteed-scatter window by simulation and confirm it fires once at a random spin inside the window the user set.

- Verify the multiplier sequence in order, so any character animation and sound finish before the multiplier appears, and empty cells fill the way the user specified.

- Check the multiplier ladder for the variant, the retrigger amount, the free-spin total summary and the background change during free spins.

- Verify buy-feature price and button placement, bet minimum and maximum, turbo behaviour and the claim or refill control that appears when the balance runs out.

- Use only original, openly licensed or user-supplied sounds, preview each new sound in place, and sequence landing, win and feature sounds so they do not talk over each other.

- Rerun the forced tests after visual edits, because layout and animation changes can silently break a trigger that worked before.

## Publish and verify the live page

- Publish under the exact name and host the user chose, and show the final link and text before posting anywhere public.

- Open the published page and play at least one spin there, checking fullscreen, sound, scatter behaviour and balance controls on the live build rather than the editor preview.

- Report which version went live and what changed in it, so the user can tell the new build from the one they last approved.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for a reference screenshot or short clip when words alone leave colour, spacing or animation timing unclear, and build from that instead of guessing.

- Offer a win-settings panel with clearly labelled presets when the user wants to tune generosity, and keep the default preset matching the behaviour they already approved.
