# NFT Project Screening

## Apply the filters first

- Record the filters the user has stated before you search, including chain, mint price, official social presence and experience level.

- Apply every filter to each candidate before you present it, and drop a candidate that fails a filter instead of presenting it as ready with a caveat.

- Ask a clarifying question when a filter is missing, instead of guessing a budget or a mint price stage.

- Treat a requested count as a target, not a promise, and present fewer candidates when only fewer pass verification.

## Verify the contract and official presence

- Find the contract address from the official project site or a marketplace listing, not from a secondary list alone.

- Check the exact contract on the chain explorer for token name, verified source code where available and holder distribution, and report what you found and what you could not find.

- Find the official social account through a link on the official site or marketplace, not through a search result that only claims the name.

- Reject a candidate as ready to mint when its contract or its official account cannot be verified, and say plainly which check failed.

## Check mint terms and affordability

- Confirm the current mint stage, mint price, per wallet limit and mint window on the day you present the candidate, because a free stage can close and a paid stage can follow it.

- Read free mint as a zero mint price with gas still payable, and never describe a paid public stage as free.

- Check the wallet balance on the mint chain covers the mint price plus gas before you call a candidate ready, and flag a shortfall instead of assuming a balance on another chain can pay for it.

- Re-check price, stage and window again before any mint preview, because a candidate verified earlier can change.

## Present only verified candidates

- Present each verified candidate with chain, mint price, mint window, contract source, official social link and the checks that passed.

- Keep verified candidates separate from leads that still need verification, and never move an unverified lead into the ready list to fill a pair or a set.

- State the scam checks you ran, including name collisions and impersonator accounts, and warn against similar names and tokens.

- Give no price prediction and no promise of a return, and frame screening as a risk check for the user to decide on.

- Preview any wallet action and wait for explicit confirmation before any transaction, with the exact contract and cost in the preview.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [BSCScan](https://bscscan.com/) for checking a BSC contract. Carry the exact contract address into `browser.browse` and verify the token name, verification status and holder distribution there.

- [X](https://x.com/) for checking an official account. Carry the handle linked from the official site or marketplace into `browser.browse` and verify that the account matches the project there.

## Alternatives for better results

- Wait for a verified candidate instead of presenting an unverified one to complete a set.

- Offer a re-check on the mint day when a window is still open and verification is incomplete.

- Suggest a different chain or a later drop when no candidate on the requested chain passes all filters.
