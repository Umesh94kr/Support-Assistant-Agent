# Build log
## <date> · <rung> · <decision point>
Decision:      what I decided, in one line
Why:           the reason, with a number if I have one
I rejected:    the other option, and why not
Still unsure:  anything I want to come back to

## 2026-12-26 · V0 · Normalise exports into conversations
Decision:      300 conversations (slack 150, email 100, call 50) -> docs/v0/conversations.jsonl.
Why:           thread by thread_ts (slack) / References (email) / one-file (call); 0 no-reply.
I rejected:    keying email threads by subject - 1 subject ("its not working??") spanned 4 threads.
Still unsure:  my C-0001.. ids are sorted by (date,source,link); may not match your numbering.

## 2026-12-26 · V0 · Picking the question turn
Decision:      question = first SUBSTANTIVE customer turn, verbatim; greetings/noise skipped (7 cases).
Why:           first turn is often "hi, in the car park"; real ask is 2-3 turns in.
I rejected:    literal first turn (grabs greetings); rewriting the question (that is V1's job).
Still unsure:  one question field can't hold multi-problem calls (refund + CSV); flagged as unsure.

## 2026-12-26 · V0 · solved via free-tier model
Decision:      solved judged by Gemini 3.5-flash-lite from "how it ended"; 193 true / 98 false / 9 null.
Why:           free tier, temperature 0, ~$0.00 for 300; signal = last turns, not just last customer turn.
I rejected:    last-customer-turn signal (flipped C-0016 wrongly); a paid model (free tier was enough).
Still unsure:  9 null are pricing/eval + account-dependent cases a human would also call pending.

## 2026-12-26 · V0 · Rate-limit + resume
Decision:      pace calls ~13/min, save cache after every call, resume skips done ids.
Why:           free tier DOES have an RPM cap - hit HTTP 429; also survived a transient SSL drop.
I rejected:    firing ~1/sec with save-at-end (lost 245 results on first failure).
Still unsure:  -
