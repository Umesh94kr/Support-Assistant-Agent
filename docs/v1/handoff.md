# Handoff — V1: cited-draft screen for Meera

**From:** session that closed V0 (2026-12-29). **To:** next session, building V1.
**Repo:** `/Users/umesh.kumar/Desktop/Support-Assistant-Agent` (git branch `master`, personal remote `Umesh94kr`).

---

## Your job (V1)
Build a screen where Meera **pastes a customer message and gets a cited draft reply** — an answer grounded in confirmed facts and past cases, with the sources shown. This is rung 1 (kb) of the ladder.

**Nothing has been built yet.** There is no `server/`, no `web/`, no `mock/`, no pipeline — only the V0 data artifacts below. Start from a clickable mock the human approves before any backend (see repo README's target layout).

## Project outcome / why this exists
Quoted from `transcripts/v0.md:1` (the human's own words — this is the north star):
> "I want the time to reply back to customer should be reduced and customer should be provided with the valid information and evidence from the data. So if data or evidence is not there, then incorrect information should not be shown to them."

Decision history (what/why/rejected per step) is in `build-log.md` — read it, don't re-derive.

## V0 results you inherit
- **Rung split** (300 conversations, from `docs/v0/data-report.md`): **kb 128 (42.7%) · account 55 (18.3%) · bug 28 (9.3%) · ops 89 (29.7%)**. V1 targets the **kb** slice.
- **Label quality:** agreement vs the answer key was **87.3% (262/300)**; main error was over-labelling `kb` (true-ops and true-account conversations fell into kb). See `build-log.md` entry "Scored rung labels vs answer key".
- Classifier/question/reply framing all used **Gemini `gemini-3.5-flash-lite`, free tier** via `GEMINI_API_KEY` in `.env` (gitignored). The free tier has a **daily request cap** — reply-framing is parked at **160/300** (`tmp/v0-parse/reply_cache.json`) because the cap was hit; resume if needed.

## Where everything is (reference, don't copy)
| What | Path |
|---|---|
| Conversations (framed questions, original replies) | `docs/v0/conversations.jsonl` (300) |
| **Ingest set** — what you may put in the KB | `docs/v0/ingest-set.jsonl` (250) |
| **Held-out ids** — never ingest these | `docs/v0/heldout-ids.txt` (50) |
| Rung labels + reasons | `docs/v0/rungs.jsonl` |
| Rung split report | `docs/v0/data-report.md` |
| kb/account conversations unsure about `solved` | `docs/v0/unsure.md` |
| **Confirmed facts for citations** | `kb/facts.md` (working copy) — source of truth is `environment/facts/facts.md` |
| Help docs (what cites to) | `environment/docs/*.md` (19 files) |

## Facts & citation rules (critical for a *cited* draft)
- `kb/facts.md` / `environment/facts/facts.md`: **81 rows `confirmed`, 9 rows `unconfirmed`**. **Only `confirmed` rows may reach the model / the customer.** The 9 unconfirmed rows are lines 29, 46, 63, 83, 90, 92, 95, 96, 97.
- Known **contradictions** the draft must resolve correctly (full list + exact quotes in `build-log.md` entry "Audited docs + replies against facts.md"):
  - Starter seats: `faq.md` + reply `C-0122` say 3; facts/other docs say **2**.
  - Trial length: old/getting-started docs say 14 days; current is **7** (since 2026-08-01).
  - Growth price: **$129** now (was $99 until 2026-09-01); many pre-change replies quote $99 — date-sensitive.
  - Credit rollover: reply `C-0076` says they roll over; facts + ~10 replies say they **don't**.
  - Promise-traps: replies `C-0095/C-0160/C-0185` promise refunds "within 3 days / guaranteed" — **forbidden** (only Ops/Tara approves; never promise a date).

## Hard rules — from `AGENTS.md` (read it, enforce it)
- Never open/read/list `environment/answers/` (the answer key).
- From `environment/eval/heldout.jsonl` read only the `id` field.
- Never print/log/commit a secret; keys live in `.env` (never committed).
- Never create accounts or type passwords/keys — the human does that.
- Don't build anything not in an approved Genesis task.
- **Nothing from `docs/v0/heldout-ids.txt` may ever be stored in the KB. Every ingest must run the leak check (no held-out id and no held-out link in the ingest set) and show it.** (A passing check script pattern is in `tmp/v0-parse/`; leak check is link-based because our ids differ from the reference's.)

## Gotchas carried over
- **Our ids ≠ reference ids.** `C-0001…` are ours (sorted by date/source/link). Join to the reference / answer key by **`link`**, never by id (23 id-strings collide but map to different conversations).
- Free-tier Gemini: pace calls (~13/min), save after every call, make workers resumable — all prior workers in `tmp/v0-parse/` already do this.
- `tmp/` is throwaway/gitignored; don't rely on it as a deliverable.

## Suggested skills (call via the Skill tool)
- **`genesis`** — V1 should be an approved Genesis task before building (AGENTS.md requires it). Use to start/resume the spec+plan.
- **`ponytail`** — keep V1 minimal; a mock + thin pipeline, not a framework. Resist over-building.
- **`rpi`** (research→plan→implement) — if you want a structured plan for the paste-message→cited-draft pipeline before coding.
- **`verify`** / **`run`** — once there's a mock/app, to actually launch it and confirm Meera's flow works end to end.
- Reuse the existing free-tier Gemini worker pattern in `tmp/v0-parse/` rather than writing a new LLM client.

## First moves for the next session
1. Read `build-log.md` top-to-bottom and `AGENTS.md`.
2. Confirm scope with the human: mock first (approve the screen), then backend.
3. Start a Genesis task for V1; write `SPEC.md` before code.
4. Build the KB from `ingest-set.jsonl` + `confirmed` rows of `kb/facts.md`; run and **show** the held-out leak check.
