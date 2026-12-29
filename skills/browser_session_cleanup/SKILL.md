# Browser Session Cleanup

## Identify whose browser holds the tab

- Record for each tab you open or use whether it lives in the Muse cloud browser or in the user's own browser on their device through the browser extension.

- Treat those as separate browsers with separate tabs, logins and reachability, even when both show the same site and account.

- Check whether the user's browser extension is online before you promise any action in the user's own browser.

- Ask the user to bring the extension online or to act in their own browser when it is offline, instead of assuming the cloud browser can reach those tabs.

## Close and verify

- Close each finished tab or window once its task is done, to save memory, unless the user asked to keep it open or a login or handoff still needs it.

- Verify the close in the same browser that held the tab, by checking the remaining windows or tabs after the close.

- Claim a tab is closed only for the browser where you verified the close.

- State plainly when a tab in the user's own browser could not be closed from here, name the reason such as an offline extension, and tell the user exactly which tab to close by hand.

- Never report cleanup as fully done while any tab you named is still unverified or still open in either browser.

## Report the end state

- Report cleanup per browser, so the user can tell what closed in the cloud browser and what remains in their own browser.

- Name any tab you deliberately left open and why, such as a pending login the user still needs to complete.

- Correct a wrong cleanup claim as soon as the user shows a tab is still active, and recheck both browsers before you report again.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Close tabs as each sub-task finishes instead of batching cleanup at the end, so ownership is still fresh when you verify.

- Keep one named window per task so cleanup closes that window without touching unrelated tabs.
