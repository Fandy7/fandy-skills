# Audit a Tool Stack Before Installing

## Inventory before judging

- Check what is already installed before saying what is needed, missing or overlapping. Read the manifests and folders that hold the stack, such as `package.json` files, skill folders and the workspace README that records past installs.

- Search with `muse.skill_search` for skills and `muse.connector_search` for connectors before calling a capability absent. A list item can already be present under a different name.

- Separate a direct dependency from one that only arrives through another package. Promote a transitive package to a direct dependency only when the work will call it by name.

- Distinguish a skill or instruction file from a library or application in the same list. Judge each by what it adds to work the user actually does, not by how impressive the list looks.

- Correct an earlier stack claim plainly in the same conversation when the inventory contradicts it. Name what was already present and what, if anything, is genuinely new.

## Decide what earns a place

- Install only what a real task needs now or is clearly about to need. Leave the rest as a reference list that can be taken from later in minutes.

- Check the license before installing, especially for work that may be submitted, sold or published. Flag non-commercial and copyleft terms as a reason to skip or remove.

- Check what a candidate needs to run, such as a paid API key, a heavy runtime or an account. Count that cost against the benefit before recommending it.

- Verify each new install actually runs with a small real exercise of its main function. Record the date, version, what was taken and what was skipped with reasons in the workspace README, so the next audit starts from the last decision instead of from memory.

## Prune overlap when asked

- Group the stack by function, such as tweening, video from code or canvas drawing, and name the overlap honestly even when the tools are not exact duplicates. Say what each one is distinctly good for.

- Keep the strongest tool in each group for the work the user does, and keep a small specialist when its output style is distinct rather than duplicated. Explain the keeper choice in one line per group.

- Check that nothing in the user's projects imports or invokes a tool before removing it. Search project sources and manifests, not only the stack folder itself.

- Remove the losers only after that usage check, then verify every survivor still loads or runs. Report what was removed, what remains and the size or count change.

- Treat removal as reversible when the tool can be reinstalled from its registry. Say so, so pruning does not feel like a one-way door.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Compare a candidate against the installed keeper on one small real task from the user's own work when the choice is close. A head-to-head on real output beats feature lists.
