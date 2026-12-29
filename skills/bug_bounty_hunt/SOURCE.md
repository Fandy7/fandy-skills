# Source

Adapted 23 Dec 2026 from `bug-bounty-hunt-SKILL.pdf`, uploaded by the user to `~/workspace/user/files/` the same day. Installed after an overlap audit against `bug_bounty_hunt_coordination` and the 8 installed security skills; the user chose the adapted version over verbatim.

Adaptations for this workspace:
- Web2 live testing is allowed only in-scope with the user's own test accounts under program rules (header, rate limit, locked cloud browser route); the PDF's blanket "never test live, local PoC only" is kept for smart contracts/mainnet, where it belongs.
- The user submits from his own verified account; the assistant prepares report + PoC.
- Passwords/codes follow the Secure Vault / protected-code flow instead of the PDF's blanket refusal.
- Removed claims that do not hold in this VM: `~/workspace/bounty/` past hunts, hunterkit references, and the installed-tooling inventory (Foundry/Slither/Semgrep/fuzzers/recon tools verified absent 23 Dec 2026). Tooling section now says verify before claiming, install only when a hunt needs it.
- Knowledge areas condensed into routing notes pointing at the already-installed security skills, instead of duplicating their checklists.
- Linked to `bounty_eligibility_cost_gate` and `bug_bounty_hunt_coordination` rather than restating them.
