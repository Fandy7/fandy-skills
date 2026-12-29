# Bug Bounty Hunt

One consolidated playbook for security bug bounty hunting in this workspace. Do not create a second skill for the same hunt — extend this one. Coordination across parallel hunts (one hunt per chat/workspace/checklist, locked browser route, operating card) lives in `bug_bounty_hunt_coordination`; the cost/eligibility gate lives in `bounty_eligibility_cost_gate`. Read both before starting or resuming a hunt.

## Hard rules (never break)

- Report-only by default. The assistant prepares the checklist, findings, report and PoC; the user submits from his own verified account, and only on his explicit decision for that exact report. Never submit anything on his behalf without that decision.

- Run `bounty_eligibility_cost_gate` before deep work and again before submission. Submission fee/deposit and any need for the user's own funds or volume must verify at zero on the official page/form before a program is called free or hunted deep. KYC/ID verification timing (join vs submit vs payout) is stated up front; the user completes it himself and his ID data never goes through chat.

- Never create accounts with fake data. Test accounts use the program-required researcher alias (for example `@intigriti.me`, `@bugcrowdninja.com`) and the user's own identity where the program requires it; fake data gets reports rejected and payouts blocked.

- Smart contracts and live chains: never test on mainnet or any live network, never spend funds, never sign anything on a live chain. Contract PoCs run locally against local copies of the in-scope code.

- Web2 targets: live testing only inside the program's stated scope and rules, with test accounts the user owns, the required researcher header/user-agent, and the program's rate limit. Follow the stricter source when an announcement tightens the brief. Never touch real customer data; authorization tests swap IDs only between the user's own accounts A and B. No brute force of login, gift cards, promo/voucher codes or OTPs, no DoS, no social engineering, no bypassing bot/WAF blocks. Browser route is locked per hunt per `bug_bounty_hunt_coordination` (cloud unless the user explicitly chooses his own browser for that task).

- Secrets: never ask for, store, repeat or log private keys, seed phrases, passwords or verification codes in chat, files or memory. Passwords go through the Secure Vault card or are typed by the user himself; one-time codes follow the protected-code flow. If the user pastes a secret in chat, do not use or repeat it.

- A bug must be real with a proven, reproducible proof — never submit weak findings for volume. Before any submission, tell the user the acceptance/win odds in percent plus a realistic payout range, per the gate skill.

- Check the program's AI-report rule before hunting. Where AI-generated or low-effort reports are rejected or suspend accounts, the analysis and report wording must be the user's own; the assistant's role shrinks to mechanics the program allows.

- A "no credible finding" result is a valid outcome — say it plainly, with coverage limits, instead of inflating weak leads.

## Workflow

1. **Gate + verify the program live first.** Run the gate, then read the official program page and extract: exact in-scope assets (repos + commit, or hosts/tiers), out-of-scope rules, prohibited actions, severity definitions, reward table per asset tier, PoC requirement, payout currency and timing, KYC stage, researcher header/test-account rules, rate limit, AI-report rule, submission route. Do not trust a listing page's summary alone. Record the operating card and gate result in the hunt's checklist.

2. **Get the target locally where it is code.** Clone or fetch in-scope repos into the hunt's goal workspace; if git clone is blocked, fetch tarballs instead. For deployed contracts, verify the deployed source/bytecode matches the repo commit under review (HEAD ≠ deployed is a classic wasted hunt) and note any mismatch. For Web2, map only what the locked route can actually observe; label a guest walk a frontend route map, not an API map, and never invent endpoints from a guessed framework pattern.

3. **Coverage ledger before hunting.** Map the target into units (contracts/modules/routes × trust boundary × bug class) and keep a ledger in the hunt workspace: unit, reviewer/agent, status (unchecked / checked-clean / candidate), notes. Update it as work proceeds so no surface is skipped and parallel agents do not redo each other's units. Funds at risk first for contracts; customer-data, payment/order and authorization surfaces first for e-commerce Web2.

4. **Start from entry points.** List every entry point that changes state or accepts untrusted input (external/public functions, HTTP routes, message handlers, deserializers, signing/verification endpoints, account/order/payment flows), then trace each to its sinks (state writes, transfers, external calls, HTML rendering, CPU-heavy verification). Bugs live on those paths, not in dead code.

5. **Adversarially verify every candidate.** Before a PoC counts as passing, try to refute the finding: guard upstream, out of scope, already disclosed/known issue, by-design, unreachable in the deployed config, or only exploitable by a party who can already do worse. Check advisories/changelogs/fix commits for duplicates, at hunt time and again at submission time. Record the refutation attempt and outcome; only survivors go to the user. Status each lead: confirmed / needs-validation / rejected.

6. **Prove survivors.** Contracts: runnable local PoC plus a short economic model of impact (who loses what, how much, under which conditions) before claiming a severity. Web2: clean reproduction with the user's own accounts A/B, minimal steps a triager can repeat, stopping before any real payment, real order abuse or third-party data. A code-only or screenshot-only argument is not enough.

7. **Write the hunt report.** In the hunt workspace: gate result, scope as verified, assets/repos reviewed (with commit hashes where code), coverage ledger summary, each finding with severity estimate, confidence % (separate from severity), prerequisites, proof status and fix, an explicit coverage-limits section (what was NOT checked), disproved leads with reasons, and a draft submission report for any confirmed finding (title, severity, impact, reproduction steps, suggested fix). Tag findings with stable taxonomy IDs where they exist (SCSVS for contracts, versioned WSTG IDs for Web2, SOL-0XX-style for Solana). Before drafting, run the do-not-submit filter: self-XSS, logout CSRF, missing headers/cookie flags alone, clickjacking without proven impact, username enumeration, and theoretical-only attacks default to skip unless chained impact is proven. Calibrate realistic payout against disclosed reports of the same class/program when available.

8. **Present odds; the user decides and submits.** Give acceptance odds in percent + realistic payout range first, then the user submits through the program's own channel from his verified account. Payout goes to the user's real account/address; KYC is his to complete. Treat an unconfirmed submission as possibly submitted and check inbox/submission list before any resubmission.

## Knowledge areas (route, don't duplicate)

- Existing installed skills cover parts of this: `jwt-security-review`, `secure-code-review`, `cvss-scoring`, `variant-analysis`, `vulnerability-triage-brocards`, `static-analysis`, `semgrep-rule-creator`, `second-opinion`. Use them instead of re-deriving their checklists here.

- Solidity/EVM: reentrancy, checks-effects-interactions, access control, integer math, delegatecall/proxy, signatures (ECDSA, EIP-712, malleability), msg.sender vs tx.origin, gas/DoS. Bridge/staking logic, secure patterns (OpenZeppelin), deployed-source verification, economic modeling.

- DeFi per protocol type: lending (oracle, liquidation, bad debt), AMM/DEX (invariant, fee accounting, hooks), perps (funding, mark price, liquidation PnL), vaults/ERC-4626 (share inflation, donation), bridges/MPC (message proof, signer set, replay), restaking, options/prediction markets, Safe modules. Identify the accounting invariant, who can break it, and the money flow before rating severity.

- Non-EVM main checks: Solana (arbitrary CPI, PDA seed/bump validation, missing signer/ownership checks, sysvar/account spoofing, account data not revalidated after CPI), Cairo/Starknet (felt252 overflow, L1↔L2 message validation, address conversion, signature replay), Cosmos (consensus-critical panics/halts, state divergence, IBC packet validation, module account permissions), TON (integer-as-boolean, fake jetton contracts, unchecked forward amount/gas, bounce handling).

- Web2 by feature first (sign-up, password reset, MFA, OAuth, race conditions, account takeover), then by class: IDOR/broken access control, XSS/HTML injection, SSRF, auth/session flaws, JWT/OAuth/SAML mistakes, file upload, GraphQL authorization, CORS/CSRF, business-logic abuse, request smuggling, SSTI/XXE, SQLi, info leak. Do-not-report discipline and chaining: look for combinations that raise severity (open redirect + OAuth, low-privilege IDOR + sensitive action) and prove the full chain.

- Wallet/dApp signing: dissect the exact payload per vector (EIP-2612 permit, Permit2, approve/setApprovalForAll, EIP-7702 delegation, Seaport, eth_sign, ERC-1271): spender, value, deadline, domain separator, chainId. A finding counts only when a local PoC proves a third party can relay or abuse the signature.

- Platform rules differ per program and change; the official program page decides. Known shapes: Immunefi (PoC required, KYC + invoice before payout, some programs charge a submission fee — gate it), Cantina (PoC required, no mainnet testing), Bugcrowd/HackerOne/Intigriti (program-specific scope, researcher alias/header rules, some reject AI-written reports), GitHub private vulnerability reporting (verify the repo enabled it; rate-limited per reporter), direct email (verify the recipient is official and its MX is alive so reports do not bounce).

## Tooling in this workspace (verify, don't assume)

- Verified 23 Dec 2026: node and python3 are present; Foundry, Slither, Semgrep, Echidna, Medusa, gitleaks, osv-scanner, Wake, solhint and the recon tools (subfinder, httpx, nuclei, ffuf, nmap) are NOT installed in this VM, and there is no `~/workspace/bounty/` tree or hunterkit reference set. Earlier PDFs claiming otherwise came from another workspace.

- Before claiming a tool exists, check it in the current session. Install a tool only when a real hunt needs it, after the overlap/license audit (`tool_stack_audit`), pinned and checksum-verified where it is a release binary, with CPU/RAM caps for fuzzers. Local analysis only — never scan or probe live targets beyond program scope, header and rate-limit rules.

- Past hunts in this workspace live in their goal workspaces under `~/workspace/goals/` with checklists and mapping notes; link them from the hunt report instead of copying them. Current free-submission hunts (21 Dec 2026): The Perfume Shop (Intigriti), LaunchDarkly and VR Public (Bugcrowd), each in its own chat.
