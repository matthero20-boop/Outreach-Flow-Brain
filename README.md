# The Outreach Flow Brain (HIPAA campaign)

Make.com scenario that researches a lead and writes their whole outbound sequence. When GoHighLevel sends it a contact, it:

1. **Researches** the lead's company with Make AI Web Search: LinkedIn page, website, jobs and press. It returns a company profile plus up to 2 evidenced "signals" (expansion, admin hiring, operational strain, new service, press).
2. **Writes** a personalised 75-day, **26-touch sequence** with an AI agent: 10 emails, 10 LinkedIn messages and 6 SMS, in Virtual Worker Now's consultative voice. Anchored on the strongest signal, or on the company profile if there's none.
3. **Saves** every touch to the contact's GHL custom fields (so GHL workflows can send them) and logs the full sequence as one row on the **HIPAA Workflow** Google Sheet.

```
blueprint/outreach-flow-brain.blueprint.json   the scenario, ready to import (IDs replaced with placeholders)
prompts/01-lead-research.md                    research prompt (web search → company profile + signals JSON)
prompts/02-sequence-writer.md                  26-touch copywriting prompt (voice, cadence, CTA and JSON rules)
docs/flow.md                                   flow diagram and step-by-step
docs/fields.md                                 touch → day → channel → GHL field → sheet column
docs/known-issues.md                           bugs and gaps found in the current version
examples/                                      webhook payload, research output, sequence output
scripts/sanitize.py                            clean a fresh export before committing
scripts/describe.py                            print the module tree of a blueprint
```

## Stack

Make.com (Custom Webhook, Make AI Web Search, Make AI Agents, Router, Parse JSON) · GoHighLevel · Google Sheets

## Import into Make

1. **Create a new scenario → ⋯ → Import Blueprint** → `blueprint/outreach-flow-brain.blueprint.json`.
2. Re-select the connections: GoHighLevel (location with the `[HIPAA]` custom fields), Google Sheets, and the Make AI agent connection. Point the GHL workflow's webhook action at the new webhook URL.
3. In every Google Sheets module, replace `YOUR_SPREADSHEET_ID` with the HIPAA Workflow spreadsheet. In the contact-link columns, replace `YOUR_GHL_LOCATION_ID`.
4. Test with `examples/webhook-from-ghl.json` (Run once → send the payload to the webhook URL).

The GHL location needs these contact custom fields: `Email 1–10 [HIPAA]`, `Linked-In 1–10 [HIPAA]`, `SMS 1–6 [HIPAA]` (see `docs/fields.md`).

## Updating the repo after changing the scenario

```bash
cp scripts/sanitize.local.example.json scripts/sanitize.local.json   # once: add the real IDs (git-ignored)
# Make: ⋯ → Export Blueprint → save as raw/outreach.raw.json (git-ignored)
python3 scripts/sanitize.py raw/outreach.raw.json
git diff blueprint/ prompts/
git commit -am "Outreach Flow Brain: <what changed>"
```

If you change a prompt in Make, copy it into `prompts/` too, so prompt changes show up in history.

## Known issues

See `docs/known-issues.md`. The main ones:
- The sheet lookup matches leads by name with *contains* and then deletes the matched row, so it can hit the wrong lead.
- The lead's LinkedIn URL is taken from `linkedin_note`.
- Email subject lines are never saved.
- One route writes a broken GHL contact link.
