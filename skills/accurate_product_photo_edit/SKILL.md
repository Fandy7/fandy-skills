# Accurate Product Photo Edit

## Verify the named product before generating

- Treat a named model, generation or edition as a current product fact to verify, not as something memory settles. Search with `browser.search` for the exact model before the first edit whenever its release, design or colorways could have changed since training.

- Check the maker product page or another primary source for whether the model is released, what its distinguishing shapes are and which colorways exist. Carry only verified features into the edit prompt and the delivery message.

- Never call a product unreleased, a concept or upcoming from memory alone. When verification fails or sources conflict, say the design is unverified and keep release and colorway claims out of the reply.

- Find a clear reference photo of the exact model and angle with the image_search skill, stage it as that skill directs and open it with `muse.read` to confirm it shows the right model before passing it as a reference.

- Name the deciding features in the edit prompt, such as camera layout, body shape, buttons, logo placement and finish, instead of naming only the model and trusting the generator to know it.

## Honor the requested look without inventing facts

- Keep the color, case or styling the user asked for even when the maker does not sell it that way. Present that choice as user requested customization, never as a real colorway.

- Substitute a catalog color or design detail only when the user asks for the real product as sold, and say what changed before or with the delivery. Do not silently replace a requested look with the nearest catalog option.

- Change one requested detail at a time on follow up edits and keep the verified product features and the rest of the photo stable, so a case, color or background change does not quietly redesign the product.

## Check the result before delivering

- Open the generated image with `muse.read` and compare it against the reference features named in the prompt. Regenerate or correct the prompt when a deciding feature is wrong, instead of delivering it as the real design.

- Deliver with only claims the verification supports. Separate what is verified about the product from what the user chose for the edit, and label any feature that could not be verified.

- Own a wrong product claim plainly when the user corrects it, verify the current facts, then redo the edit from the reference rather than defending the first version or restating new design details from memory.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for a photo or screenshot of the exact product when search results mix generations, regions or lookalike models, and use that as the reference.

- Show the reference beside the edit when accuracy is the point of the request, so the user can judge the match without another round of corrections.
