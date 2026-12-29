# V0 data report


| File | What it shows | Your number |
|---|---|---|
| `docs/v0/conversations.jsonl` | Your parse of the raw exports | conversations: |
| `docs/v0/data-report.md` | The rung split | kb / account / bug / ops: |
| Your score from Step 11 | How good your agent's labels were | agreement: |
| `docs/v0/heldout-ids.txt` and `ingest-set.jsonl` | The exam, locked away | 50 + __ |
| `kb/facts.md` | The facts a human confirmed | confirmed rows: |


Rung classification of all 300 conversations in `docs/v0/conversations.jsonl`.
Labels in `docs/v0/rungs.jsonl`. Model: `gemini-3.5-flash-lite` (free tier). Definitions from `environment/README.md`. `environment/answers/` never opened.

## The split

| Rung | Count | Percent |
|------|------:|--------:|
| kb | 128 | 42.7% |
| account | 55 | 18.3% |
| bug | 28 | 9.3% |
| ops | 89 | 29.7% |
| **total** | **300** | **100.0%** |

## Example questions per rung

**kb** — past cases and docs answer it
- `C-0003` How do I fix low open rates and emails going to spam for a new mailbox, and should I turn off open tracking for cold emails?
- `C-0004` Does Larkline offer a discount for small teams and startups, and is there an active referral program?
- `C-0005` How do I fix weird characters in names after uploading a CSV, and what columns are required in the file?

**account** — must look inside the customer's account or logs
- `C-0012` Why did step 2 of my Tandemgate outreach campaign not go out after 2 days, and why does my sender account show as disconnected since Monday?
- `C-0016` How do I resolve the "too many senders" error when downgrading from Growth to Starter, and how do I confirm the downgrade is scheduled?
- `C-0028` Why is the 'Embergate Q2 CFOs' campaign still showing zero sent after changing the campaign timezone, and why do some imported leads have blank first names despite being present in the CSV?

**bug** — a real code fix is needed
- `C-0002` How long is the Dune Talent trial and do I need a credit card, and how do I fix the workspace_create_failed (409) slug already in use error when logging in?
- `C-0009` Why is the leads tab empty after uploading a CSV file and why did the upload dialog close without showing an error message?
- `C-0015` Why does the CSV importer fail with an "email column missing" error when the email column is the first column, and how can this be resolved?

**ops** — a person must do something (refund, extension, plan change)
- `C-0001` How do I request a refund for my first monthly charge and how do I fix a CSV file upload error?
- `C-0010` Can I get a refund for the June Growth plan charge since no campaigns were run, and how do I cancel the plan?
- `C-0017` Can I get an extension on my 14-day trial?

## Edge cases

Counted from each customer's **raw first message** (verbatim, before question-framing), not the cleaned question.

- **Two problems in one message:** 61 conversations (20.3%). The customer raised two distinct asks in a single message (e.g. `C-0012` "two things. 1) ... 2) ...", `C-0008` "its not working?? also how do i stop paying ... and the export thing"). Each conversation was still assigned exactly one rung — the hardest action the conversation required.
- **Too vague to label:** 2 conversations (0.7%). The raw message was too thin to classify on its own (`C-0088` "hi. its not working??", `C-0252` "yes hello. I hear"); the rung was inferred from the full conversation.
