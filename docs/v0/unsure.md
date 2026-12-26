# V0 — unsure cases (`solved: null`)

9 of 300 conversations came back `solved: null` from the Gemini judge. They stay `null` in
`conversations.jsonl`; this note is the to-fix list. Looking at how each actually ended, most
are **model under-calls** (the thread does resolve) rather than genuinely ambiguous.

## Likely model misses — thread does end resolved (6)
These end with the customer accepting / confirming. The judge saw only the last ~3 turns and
missed it, usually because the question was multi-part or the confirmation was soft.

| id | source | why it got null | what it really looks like |
|---|---|---|---|
| C-0022 | slack | long onboarding thread | cust: "I connected my Gmail and the banner disappeared" → **solved** |
| C-0030 | slack | pricing eval | cust: "great that's what i needed, thanks. will probably go growth" → **solved** |
| C-0057 | email | multi-part (upgrade + annual) | cust upgraded, staff: "Done, you're on annual billing now" → **solved** |
| C-0136 | slack | payment-failed grace period | cust: "all running again, thank you!" → **solved** |
| C-0199 | slack | VAT-on-invoice timing | cust: "ok that makes sense, i will wait for the next one. thanks" → **solved (explained)** |
| C-0219 | email | multi-part (upgrade + annual) | staff: "Done, annual billing is active" → **solved** |

## Genuinely hard — resolution depends on something outside the text (3)
The answer hinges on account/credit state or a future action, so "solved" truly can't be read
from the words alone. These are the real account/logs-shaped cases (future V2).

| id | source | issue |
|---|---|---|
| C-0058 | email | send-delay counting question; ends on staff explanation, no customer acknowledgement |
| C-0271 | slack | 3 campaigns paused, `out_of_credits`; ends with staff offering top-up vs wait — no outcome |
| C-0299 | email | campaign stopped, `out_of_credits`; ends mid staff billing-log breakdown — no outcome |

## Fix ideas (later)
- Feed the judge the **whole** short conversation, not just the last 3 turns — would likely
  recover the 6 misses.
- Add a cheap deterministic pre-check: if the last customer turn is a clear thanks/confirmation
  ("works now", "thank you", "disappeared"), mark solved before calling the model.
- Leave the 3 account-dependent ones as `null` until V2 can look inside the account/logs.
