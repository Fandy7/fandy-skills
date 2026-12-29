# Supervise a Long-Running Bot

## Set up supervision before you start

- Start no long-running bot without a supervisor that restarts it after a crash.

- Give the supervisor a restart limit and a backoff delay so a repeated failure pauses instead of looping forever.

- Run the bot detached with its output to a log file so a restart does not lose the run history.

- Launch the supervisor detached in its own session with setsid so it survives cleanup of the shell that started it.

- Do not launch the supervisor with plain nohup alone because plain nohup leaves it in the launching shell process group and session cleanup can kill the supervisor and the bot together a few minutes after a restart.

- Keep the supervisor independent of the bot process so a bot crash cannot kill its own watcher.

- Confirm the target, the guard limits and the stop condition with the user before the first run.

- Agree the reporting cadence and any quiet hours before the first run, defaulting to progress checkpoints with prompt reports only for decision-changing events when the user names none, and keep reporting separate from the watchdog check interval so fast recovery never turns into a message every few minutes.

## Clean the starting state

- Read every default in a copied starter file before you run it.

- Replace the donor account, wallet, target and prior totals with the user's own values.

- Verify the starting totals against the service dashboard or statement before the bot starts, and cost any target or tier chase from that settled dashboard figure, never from a sum of the bot's own past runs, which can count fills the service never settled.

- Check every configured pair or leg is actually tradable before the first round, not merely listed, and drop any leg whose market is cancel-only, halted or otherwise unable to complete its sell-back side.

- Record the starting totals, the target and the guard limits in a state file before the first action.

- Stop and ask the user when a starting total cannot be verified against its source of truth.

## Size the whole run before you start

- Project the rounds or actions the target needs from the average chunk over the whole run, not the first full chunk, and model the chunk shrinking as fees burn the balance that sizes it.

- Check every hard cap that can stop the run short of the target before the first round, including maximum rounds, orders or runtime in the bot, supervisor and watchdog copies, and any key, session or daily limit that expires mid-run.

- Raise a cap that the projection would hit, with headroom, in every copy that carries it, and verify the copies agree before starting, because a cap found mid-run stops the bot cleanly short of the target even when nothing has failed.

- Estimate duration from the projected rounds and the observed round time, then add expected downtime from the recent death frequency multiplied by the recovery latency, which is bounded by the watchdog interval.

- Quote a finish range with its assumptions, and keep the clean-run pace separate from the effective pace, so a pace measured only while the bot is alive is never presented as the expected finish when deaths are recurring.

- Recompute the finish estimate from effective progress over a trailing window that includes downtime and the shrinking chunk, instead of repeating the earlier estimate.

- Shorten the watchdog interval, where the scheduler allows it, when deaths are frequent enough that the worst-case dead time between checks is a large share of the run, and say what recovery latency that leaves.

## Renew credentials without moving the secret

- Check how the current credential was created before you instruct a renewal, including whether the service accepts a bring your own keypair, a provider generated key, or a registered API connection, because the safe renewal route differs for each.

- Generate a replacement keypair locally in the bot workspace when the service accepts a public key, store the private key only in a file with owner only permissions, and give the user only the public key with the exact permissions, allowlist and validity to register.

- Store the non secret key identifier beside the local private key file with owner only permissions, whether the registration page shows it to you or the user returns it after registering the public key themselves. Ask the user to return only that identifier and the registration status, never the secret.

- Never ask the user to send a private key, signing secret or provider generated secret in chat or as a chat attachment, and never promise that deleting an attachment erases it from chat history.

- Use the secure credential flow for a provider generated key the registered connection supports. When the scheme is unsupported, such as a signed request or multi secret scheme with no public key route, stop and explain that limit instead of inventing a file transfer workaround.

- Keep the old credential in use until the replacement passes a harmless read against the intended account, then swap the bot to the replacement, verify one normal cycle, and only then have the user revoke the old credential.

- When registering the replacement in a browser needs a one-time authenticator code, secure control of that browser and fill the whole form before triggering the verification dialog, because the request and the code both expire within minutes and a code asked for early is wasted. Tell the user to wait for your prompt before sending any code, and warn them first that creating the credential and saving its permissions can each trigger a separate verification, so a second prompt is expected rather than a failure.

- Enter a code the user sends for a waiting dialog in that same turn, immediately. Never hold, queue or save a code for a later step, and never tell the user a held code will be used if the site asks again, because it will have rotated by then. When no dialog is waiting, say so plainly and ask for a fresh code only once the dialog is open and asking.

- Agree who enters the code before the dialog is triggered, you or the user in their own browser, and do not switch mid-dialog. When the browser is in the user's hands through takeover, get control handed back before requesting a code, then reopen the verification if it expired and ask for the newest code. A code sent while you cannot reach the dialog cannot be entered and should not be acknowledged as received and usable.

- Record the credential expiry, permissions, renewal route, how many verification steps registration took and how fast each request expired in the state file, without recording any secret value, so the next renewal starts from the verified route and can warn the user and sequence the prompts instead of following a generic dashboard recipe.

## Watch health and restart

- Check on a short cadence that the process is alive and the log is still advancing.

- Retry a transient API failure inside the bot with backoff before you treat it as a crash.

- Treat repeated gateway timeouts as a transient failure and let the supervisor retry with backoff.

- Classify insufficient funds, minimum notional, precision, validation and cancel-only or trading-halted rejections as deterministic errors, not transient failures, and never retry the same quantity or leg unchanged.

- Re-read the available balance, distinct from the total or locked balance, after a sizing error, then shrink that leg to fit with a fee reserve or skip it, including dust below the minimum, record the skipped leg, and let the round complete without it.

- Isolate a failed leg so the remaining legs and the round can complete, and retry a whole multi-leg round only when completed legs are checkpointed so they are not repeated.

- Restart the bot automatically after a crash, unless a guard or pause marker stands, and record the time, the round and the last known totals.

- Check that no live copy is already running before you start another one.

- Relaunch the supervisor from the main session with setsid when a cron or watchdog restart dies within minutes without a traceback, instead of retrying the same cron path.

- Verify the bot survives past the kill window with two checks at different times before you treat a restart as recovered or report it alive at a checkpoint.

## Keep each watchdog tick cheap and bounded

- Bound every watchdog tick well under its interval and any scheduler resolution timeout. Put the routine alive, log advance and totals check in a deterministic script or hook precheck where the scheduler offers one, and wake an agent only when that precheck finds a change that needs judgment.

- Give the watchdog a terminal fast path. Once the target or a guard stop is reached, recorded and reported, later ticks read only the state file or stop marker and exit, without re-reading logs, dashboards, memory or tracking records to re-prove a finished run.

- Treat recording a terminal run and reporting it to the user as separate steps. Before a tick takes the fast path, compare the terminal event in the state file against the last-reported watermark. When the watermark does not yet cover that event, deliver the completion or guard stop report once, advance the watermark only after delivery, and only then take the fast path.

- Disarm the watchdog or lengthen its interval once the run is terminal, recorded and reported, and re-arm it when a new run starts. Leave a fast tick running indefinitely only when the scheduler cannot disarm it, and then keep that tick on the fast path above.

- Store the run record identifier and its record type in the state file at setup, so a tick never rediscovers or guesses which tool owns the record. Read that record only on a state change, not on every tick.

- Backfill that identifier and type into the state file the first time this method is applied to a bot that predates it, verified from the record itself, because a setup only instruction never migrates an existing run and its ticks keep guessing.

- Treat an empty process search after a clean stop as the expected state, not a failed check. Handle the no match exit in the check itself so routine terminal ticks do not record tool failures.

## Report at a human cadence

- Do not send the user a message for each crash and restart once the same pattern is established and recovery is working, and keep those events in the log with their cause and downtime for the next summary.

- Report promptly only what changes a decision or needs the user, including the first crash of a new pattern or cause, a restart that fails, a guard stop or pause, the target being reached, downtime past the agreed threshold, and a material slip in the finish estimate or expected cost.

- Fold routine same-cause deaths and verified restarts into the next agreed progress checkpoint as one summary with the count since the last report, the total downtime, the current progress and the revised finish estimate.

- Hold routine recovered events that fall in the agreed quiet hours until the next checkpoint, unless the user asked for immediate reports or must act before then.

- Keep one last-reported watermark with the time, round and event, shared by the watchdog, progress checks and completion check, and suppress any report that repeats an event already sent or adds no material change since that watermark.

- Write the reporting cadence into every scheduled job that can message the user about the run, including the watchdog, each progress check and the completion check, and verify the definitions agree, because a promise made in chat does not change jobs that still instruct a report on every restart.

- Arm the mechanism that will notice completion before you promise a completion report in chat, and verify it is active for this run, because a chat promise with no armed check behind it leaves a finished run unreported until some later look happens to find it.

- Prove that arming in the start message itself by naming the check and when it next runs, instead of a bare promise to report when the run finishes. A watchdog that only restarts the bot or records the terminal state does not count unless its instructions also deliver the report and advance the last-reported watermark. When the run is expected to finish before that next check, or no check is due within about an hour of the expected finish, schedule a one-off completion check near the expected finish before promising, including for a short run that may end minutes after it starts.

- Treat a user signal that the reports are too many or confusing as a cadence change to apply at once, not only as a complaint to apologise for, and update every reporting path before the next routine event so the flood actually stops.

## Keep trapped capital from eroding the run

- Watch the free or available balance and the per-round chunk size across rounds, not only whether the process is alive and the total is advancing.

- Treat a chunk or free balance that shrinks round after round faster than the planned fee-burn projection, while a held asset grows and cannot be sold back, as a trapped leg, where the buy side still runs but the sell-back side cannot complete because the asset is reserved, locked with no open order, or its market went cancel-only.

- Pause and remove every leg that buys into the trapped asset as soon as that decay pattern appears, because each further round converts more free balance into the trapped asset and the target becomes unreachable no matter how long the bot runs.

- Say plainly that no finish time exists while the chunk is decaying from trapped capital rather than from planned fee burn.

- Free trapped capital only through a route you have verified is tradable, such as a cross pair into a healthy market, and only with the user's approval when that conversion was not already authorised.

- Distrust any equity or valuation figure computed while a held asset's market is halted or mispriced, and recompute it from balances and a healthy price before reporting cost or progress.

## Tell a guard stop from a crash

- Write a stop marker when the bot stops itself on a guard limit or when you pause it on purpose, including while waiting for the user's decision, and put the time, the round and the reason in the marker so neither stop is read as a crash.

- Stand down every restart path before you report a pause, including the supervisor, the scheduled watchdog and any one-off completion or progress check that can restart the bot, or make each of them read the pause marker and refuse to restart while it stands.

- Verify no armed restart remains after pausing, because a watchdog or scheduled check that restarts a paused bot keeps spending or trapping the very balance the pause was meant to protect.

- Clear the marker only when you intentionally start or resume a run, never from a watchdog or scheduled check, so a later crash cannot inherit an old stop and a pause cannot be cleared by the path meant to honour it.

- Treat a marker as fresh only when its time and round match the latest bot exit, and ignore or delete a marker that does not match.

- Never decide from one log line alone, and check the process state, the log advance and the marker before you refuse a restart.

- Add a scheduled watchdog as a second layer that restarts the supervisor itself when both the bot and the supervisor are dead and no stop marker stands, and let that watchdog use the same freshness check.

- Launch the watchdog restart detached with setsid as well so the same shell cleanup cannot kill the restarted supervisor.

## Stop cleanly and report

- Stop the bot when it reaches its target or its guard limit.

- Leave the account in the agreed end state and verify the final totals against the dashboard.

- Report the start and end totals, the number of actions and the fees paid, and summarise crashes and restarts by count, cause and total downtime instead of listing every one unless the user asks for the full log.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a managed scheduler or process manager when the machine offers one instead of a hand built watcher.

- Split a very long run into bounded batches with a verified stop between batches when the service allows it.
