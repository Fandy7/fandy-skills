# Bug Bounty Hunt Coordination

## Give each hunt its own operating card

- Keep one hunt per chat, workspace and checklist by default. When the user adds a second or third program while another hunt is running, propose the split before starting parallel work and keep any shared list chat for the list only.

- Record an operating card for each hunt before delegating work. Cover the program and platform, when the scope and rules were last checked, the researcher identity and any required header or test account domain, the purpose of test accounts A and B, the chosen browser route, the current phase, the blocker and who owns the next action, and the submission gate such as identity verification, a fee or a ban on AI written reports.

- Name the program in every status report and never rely on a bare number. When a numbered list is already in play, keep the same numbers and order for the whole session and repeat the program name beside the number.

- Report status as running, waiting on the user, waiting on an outside party, paused or done, with one line per hunt. Verify that a task is actually running before calling it running, and separate planned work from work in flight.

- Explain why a test account, organization or second account is needed before creating it. Name the program rule that requires it, what testing it unlocks, and what will not be done with it, such as a purchase the user has not approved.

## Lock the browser route before delegating

- Treat the browser route as a per hunt and per task choice. Permission to use the user's own browser for one login check does not carry over to mapping, testing or another hunt, and the user's latest explicit route choice replaces every earlier one.

- Write the locked route into the delegation and state it when the task starts, as the cloud browser or the user's own browser. Verify which browser actually holds the window before telling the user the task has started or asking them to act on a login card.

- Stop a task that opens in the wrong browser, close it there, and check whether a login, invite or form submission already took effect before redoing it in the right browser. Name any stale card or panel the user should ignore, by site, so a leftover prompt is not filled in by mistake.

- Offer cloud alternatives first when the user has chosen cloud only. Present the user's own browser only as an explicit exception that needs a yes, with one plain sentence on what it would add, instead of listing it as an equal default.

- Keep one live user action at a time across parallel hunts. Before asking the user to fill a password, enter a code or click a verification link, name the program, the site, the exact card or panel and the field, and confirm the submission was received before reporting that the hunt is waiting on the user.

## Match the method to what the route can observe

- Check the program scope, prohibited actions, identity header, rate limit, test account rules and submission gate from the program page before active testing. Follow the stricter source when an announcement tightens a brief summary.

- Promise only what the chosen route can observe. The cloud browser has shown rendered text, links and images without exposing a network log, script bundle list, view source or developer tools, so do not promise XHR or fetch endpoints, headers, status codes or bundle contents from it unless that capability is verified in the current session.

- Label the deliverable by what was actually mapped. A guest walk of rendered pages produces a frontend route map, not an API map, and inferred endpoint patterns stay labelled as inference rather than verified endpoints.

- Test one harmless public page before promising a mapping method. When a host blocks datacenter addresses, expect the local machine and the cloud browser to be blocked alike, stop without bypassing, and do not switch to the user's residential browser without an explicit yes.

- Verify that a public specification or script file actually loads through an allowed route before promising extraction from it. Quote exact strings from a loaded file and never invent endpoints from a guessed framework pattern.

- Use only test accounts the user owns for access control work, starting from the lowest role. Check the member and pending invite list before resending an invite, treat plus address forwarding as unproven until mail arrives, and keep verification and invite clicks in the locked browser route.

## Present the plan simple first

- Lead with the simple version of a hunt plan, what the user personally must do, and what happens without them. Put the full phase list, gate detail and consultant reasoning after that, because a complete multi step plan presented first reads as work dumped on the user.

- Offer the passive only slice as its own choice when a plan needs registration, identity checks or a wallet. Name what that slice excludes, such as no account signup, no identity check and no wallet connection, so the user can approve useful work without approving the heavy steps.

- Name the skills actually used when reporting gate checks or hunt planning, with one line on what each one decided. Installed is not used, and the user should not have to ask whether the playbook ran.

- Keep an unanswered simple versus skip choice unanswered. Do not start the passive slice or re pitch it until the user picks, and do not treat a reaction that the plan sounds complicated as approval of either option.

## Report and hand off without mixing hunts

- Report each hunt in its own chat, opening with the program name, then what was verified, what stayed blocked or unverified and the next step. Never bury one hunt's result inside another hunt's account setup.

- Hand off a split chat with the operating card and the checklist location, without passwords, codes or verification links. The receiving chat resumes from that card instead of restarting discovery.

- Close finished tabs in the browser that held them and report cleanup per browser, following the `browser_session_cleanup` skill.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a program's public documentation and specification for endpoint and role mapping when they load, and reserve live account work for the access questions documentation cannot answer.
