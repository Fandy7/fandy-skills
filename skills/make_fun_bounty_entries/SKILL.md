# Make.fun Bounty Entries

## Connect and read the kit

- Check the saved make.fun connection status before you ask for a new approval link.

- Reuse a live connection when it checks out, and say which account you will enter as.

- Check competition requirements before you build anything, reading them for the slug through the make.fun connector linked below.

- Read how_to_submit.strict_transcripts first, and treat strict as live recording only with no transcript bundle upload.

- Download the current kit and read RULES.txt and competition.yaml before you build.

- Follow a kit version notice, and recheck prize, deadline, entry count and limits on the day you submit.

- Fetch the play code for this competition only from its competition page or kit, and never reuse a play code from another competition.

- Verify the code belongs to this slug before you draft any caption or copy, and use only the code listed for this competition.

## Build and check the entry

- Build from the kit starter in a new repository, and let the building sessions be the ones you later bundle.

- Init the entry repo with makefun init, not plain git init, so the first commit is the beacon root.

- Verify .makefun/freshness.json exists in the first commit before you build, because a plain git init entry passes the pre-submit check and is still refused at submit.

- For strict transcripts, init the repo as a git repo first, then start the live recording, then spawn the builder.

- Verify the recorder is alive before you spawn the builder, and build only in sessions begun after the recording starts.

- Do not reuse a session begun before the recording, because it seals malformed.

- Before sealing, write the builders usage rows from muse.db to the muse-usage file the recorder names.

- Keep the entry inside every kit limit, and run it twice when identical output is required.

- Read RULES.txt for the exact output path the grading sandbox expects, and write the program output to that absolute path.

- Never write program output to a relative output folder inside the repo, because the grading sandbox can mount the repo read only and the program then exits with code 1.

- Test the program once from a read only copy of the repo with write access only to the required output path, and confirm it exits with code 0 before you show the entry.

- Check live submission status before an improvement round, and stop when no submit remains.

- Run the kit pre-submit check, and fix every failed check before you show the entry.

- For a transcript coverage failure, re-author in a fresh recorded session, verify byte-identical output, and re-check.

- Redact personal details with the kit bundle command, and never edit a session log to fit a check.

- When the user gives a reference image, build a fresh entry in that style and never submit the reference file.

## Show the entry for review before submit

- Show the built entry before any submit, with exact text or image, title, size and check results.

- State that the most recent accepted submission before the deadline counts as final.

- Wait for confirmation of that exact entry before you submit.

- Keep unsubmitted builds saved, and show one reviewed candidate at a time.

- Check every social caption before you show it, and remove any earnings promise, referral link or crypto tag.

- Keep the play code in the video end card or other approved place only, and do not put an earnings promise or referral link in the caption.

## Submit and handle limits

- Submit only the confirmed entry, with its transcript bundle and signed entry message.

- For strict transcripts, use the live recording path only.

- Read submission status after submit, and report id, round, check results and deadline.

- Show the claim code only to the user in that chat, and never write it to memory, files or logs.

- For a replacement, build and show the new entry first, then submit after confirmation.

- Treat a documented limit as a ceiling, because the server can enforce a lower account limit.

- Stop and report on a quota or reputation refusal, and do not retry a refusal no retry can pass.

- Confirm the last accepted entry is still live after a refused replacement.

## Available connectors

- [make.fun](~/workspace/custom-connectors/custom.makefun/CONNECTOR.md) for listing open competitions and reading competition details and requirements through the public API.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- make.fun for the bounty page and kit download. Carry the competition slug into browser.browse and verify prize, deadline, entry count, kit version and limits there.

## Alternatives for better results

- Ask the user to pick a concept before you build several entries.

- Offer saved unsubmitted builds again when a replacement is refused.
