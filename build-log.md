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

## 2026-12-26 · V0 · Compared mine vs reference conversations.jsonl
Decision:      matched by link 300/300, 0 missing, 0 extra; big gaps: 240 question diffs, 80 solved diffs.
Why:           biggest mistake = I kept question VERBATIM; reference uses a short paraphrase (sim <0.60 x240).
I rejected:    nothing yet - read-only compare; first had to align link format (slack #ts=, email #<id>).
Still unsure:  my judge over-committed to False on email (~55 of 80); call-0001 refund=solved? vs theirs False.

## 2026-12-28 · V1 · Frame the question with a model
Decision:      replace verbatim question with a model-framed one-liner; raw words stay in messages[].
Why:           compare showed verbatim drove 240/300 mismatches; reference uses a short paraphrase.
               Gemini 3.5-flash-lite (free tier, temp 0.2); given the WHOLE conversation, not just
               customer turns, because staff replies disambiguate vague msgs (C-0009 "can you see my
               screen" -> real ask only clear from later turns). Captures multi-part asks (join with "and").
I rejected:    Claude (no API key in repo); customer-turns-only context (misses disambiguation);
               maxOutputTokens=120 (truncated C-0001 to "How do") -> raised to 256 + MAX_TOKENS retry guard.
Still unsure:  model may paraphrase a fact the customer never said; spot-check needed before trusting all 300.

## 2026-12-29 · V1 · Audited docs + replies against facts.md
Decision:      listed every contradiction (quoted both sides + file/line/convo-id + date); did NOT decide which wins.
Why:           found 5 contradiction clusters: Starter seats 3 vs 2 (faq.md:10 + C-0122 vs facts.md:13);
               trial 14 vs 7 days (old-pricing/getting-started vs trial.md:5/facts.md:35); Growth $99 vs $129
               (old-pricing.md:8 vs plans-and-credits.md:7); credits roll over (C-0076) vs don't (facts.md:27 + ~10 replies);
               promise-traps "refund within 3 days / guaranteed" (C-0095,C-0160,C-0185 vs facts.md:43 + ops-notes:30).
I rejected:    flagging every $99/14-day reply as wrong - most are pre-change (price 2026-09-01, trial 2026-08-01), correct for their date.
Still unsure:  11 facts.md rows are unconfirmed (lines 29,46,63,83,90,92,95,96,97) - only confirmed rows may reach the model.

## 2026-12-28 · V0 · Scored rung labels vs answer key
Decision:      87.3% agreement (262/300); joined on link (my ids != key ids), 10 lines skipped.
Why:           per rung kb 95.5%, account 81.4%, bug 83.3%, ops 83.0%; I over-labelled kb.
I rejected:    matching on id (mine are my own C-0001..; link is the only shared key).
Still unsure:  my main error = calling true-ops "kb" (13) and true-account "kb" (9) - kb is my dumping ground.

## 2026-12-26 · V0 · Biggest parsing mistakes (keep)
Decision:      record the 4 mistakes the compare exposed, worst first, so V1 fixes them.
Why:           1) question verbatim not paraphrased -> 240/300 diverge;
               2) link format wrong first (slack missing ts=, email missing <>) - fixed;
               3) solved judge biased to False on email (~55 of 80) - only saw last turns;
               4) one question field can't hold multi-problem calls (refund+CSV), so the ask gets clipped.
I rejected:    silently "fixing" my file to match reference - compare is the lesson, not a diff to erase.
Still unsure:  is "solved" the primary ask or every ask? (call-0001 splits on exactly this).
