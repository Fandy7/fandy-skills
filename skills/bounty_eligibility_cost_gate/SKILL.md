# Bounty Eligibility and Cost Gate

## Run the gate before the work

- Run this gate before hunting, building, writing, publishing or submitting for a bug bounty, bounty listing, competition or reward task, and before calling any of them free. The user's standing rule is free-submission programs only; a nonzero submission cost is a failed gate unless the user explicitly overrides it after seeing the exact amount.

- Verify on the official program or listing page and, when it can be opened without submitting or paying, on the submission form itself. An aggregator summary, a social post and a previous round are leads, never proof. Platform-level wording such as "no upfront fee" or "only a percentage of payout" is unverified for a specific program; a per-program entry fee can still appear in that program's join or submit flow inside an account.

- When the fee, KYC timing or an exam requirement is only visible after registration, label it unverified and say so before asking the user to register, complete a profile, take an exam or do KYC. Registration only to inspect inside terms needs its own explicit consent naming the unknown fee, and it stops before KYC, payment or an exam until the inside terms are reported back.

## Check the full cost and eligibility

- Cover the submission fee or credits and whether they are refunded, any deposit or review bond, gas, trading volume or other spending of the user's own funds, paid tools, and any scarce submission credit or entry slot the attempt consumes even when rejected.

- Cover region or residency, account age and follower or activity minimums, proof of humanity, invite or access codes, prior participation, and whether the program is paused, full or past its deadline in its own timezone.

- Separate identity checks by timing: needed to join, to submit, or only before payout. Never treat "no KYC at signup" as proof that submission is free or payout needs no KYC. "KYC required" with no timing, and an assumed payout timing, both count as unverified until the program flow shows the stage. The user completes KYC/ID verification himself; never ask for or share his ID data in chat.

- Check which severities or entry types are actually paid for the specific asset, not only the headline table. Read the asset tier and any possible-bounty field the submission form shows; when that field is zero or the asset sits in a no-bounty tier, start the realistic payout range at zero and say so before submission. Cover reward currency, review and payout timing, lockup and minimum payout, and label every reward figure an estimate until the program confirms it.

- Check the account's actual right to submit as its own gate, separate from KYC: reputation or signal score, trial report allowance, remaining submission slots, rate limits. A completed KYC or a live program page does not prove the submit form is unlocked for this account; open the form or state that access is unverified before promising a submission.

- Check the program rules on AI-assisted or LLM-generated reports before hunting. When a program does not pay such reports or suspends accounts for them, treat that as a failed gate for assistant-written analysis and do not spend hunt time or a submission slot there; the analysis and report wording must be the user's own where the program requires it.

- Trace the full entry chain before calling an event free: any pass, ticket, points balance, ranking or prior win needed to enter, how that prerequisite is earned, and what it costs when earning it is not guaranteed.

- Verify the submission route itself is live before deep work: the program is currently accepting reports through the named form, platform or address, and identity-verification processing time when the route requires it before submission.

## Check novelty and the latest version

- Search release notes, changelogs, public issue trackers, open and merged pull requests, security advisories, known-issue lists and recent fix commits for the same bug or weakness before presenting a finding as new or estimating its reward. A public pull request fixing the same issue kills novelty even when no advisory exists yet.

- Recheck novelty at submission time, not only at hunt time. A draft that sat in a queue while a rate limit, approval or account gate cleared can be disclosed or patched in the meantime.

- Partition parallel hunt lanes by target, component and finding, and share one do-not-submit list across lanes, so parallel workers do not produce the same finding or resubmit a closed, duplicate or ineligible one. Keep each hunt in its own chat and workspace per `bug_bounty_hunt_coordination`.

- Compare the version or commit the proof runs on with the latest in-scope release. Reproduce on the latest in-scope code, or report the finding as unproven on current code.

- Stop and mark the draft do-not-submit when the same issue is already disclosed, patched, a known issue or out of scope. Say so plainly and do not rerun work to rescue a duplicate.

- Verify a candidate finding with a reproducible proof before asking the user to approve submission, and state what the proof does and does not establish.

## State the odds before submission

- Give an acceptance or win probability range in percent and a realistic payout range before asking the user to approve any submission, in the same message as the gate result. A headline pool or maximum reward is not the realistic range.

- Base the range on what was verified: proof strength, paid severity, duplicate and prior-disclosure risk, discretionary or capped rewards, number of winners, and how much of the entry chain is already met. Say which factor holds the odds down.

- Order competing candidates by that probability and realistic payout, not by headline reward, so the user can approve, skip or reorder without asking what the chances are.

- Label the range an estimate and never promise acceptance or payout. When the user presses for certainty, restate the range, the count already awaiting a decision, and the next step instead of narrowing the range without new evidence.

- Do not submit a finding whose proof does not establish a real, in-scope issue just to raise volume. A weak or unproven candidate is reported as held or skipped with its odds, not sent.

## Report the gate result

- Give the gate result before the work starts, in one compact block. State "free and eligible" only when every cost and eligibility item is verified at zero or met, with the official source for each claim that matters.

- Report any nonzero cost, unmet eligibility rule or consumed credit as the headline, not as a footnote after the reward. Name the amount, when it is charged, and whether it comes back.

- Report an unchecked item as unverified, never as free. Say what still needs checking and check it on the official page, the form, or the per-program flow inside the account before recommending the user proceed.

- Put the gate fields in every delegation brief for bounty or listing work and require the worker to return the evidence for each field. Check those fields yourself before relaying a claim that work is free, eligible or ready to submit.

- Gate every item in a ranked list or search result before presenting the list, not only the item the user picks. Check each event's status and date with its year, the entry chain, and the payout asset against the headline, and drop or relabel anything ended, gated, or paid in a different asset than claimed.

- Re-verify the gate at submission time. Fees, credits, eligibility and deadlines change between rounds and listings on the same platform, so a free previous round proves nothing about the next one.

- Stop at a failed gate and preserve the draft when work already exists. Do not spend money, credits or the user's funds to rescue sunk work unless the user explicitly decides to after seeing the exact cost.

- Scope a "zero candidates" claim to what was actually checked. When the program list or terms inside an account were not checked, report zero from the public list with the inside-account scope still unchecked, never a flat zero for the platform.

- Treat a submission with no confirmation (spinner that never resolves, form with no success or error message) as possibly submitted. Check the account inbox, submission list and confirmation email before any resubmission, and never resubmit blind, since a duplicate can burn the slot or the finding.

## Alternatives for better results

- Rank candidate programs by verified cost, eligibility, deadline and payout timing before ranking by headline reward, so free and payable work comes before large but unreachable pools. Once programs pass the gate, order findings ready to submit by acceptance probability and realistic payout.

- Keep a short gate record with each hunt's checklist or draft, so a later session can see what was verified, when, and what needs rechecking before submission.
