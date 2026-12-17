# How the scenario runs

```mermaid
flowchart TD
  W["[2] Webhook<br/>GHL (HIPAA) webhook"] --> S["[8] Make AI Web Search<br/>lead research → JSON"]
  S --> R{"[30] Router<br/>any signals?"}
  R -- "signals ≥ 1<br/>Recent Posts Route" --> A1["[4] AI agent<br/>26-touch writer"]
  R -- "signals = 0<br/>Company Profile Route" --> A2["[38] AI agent<br/>26-touch writer"]
  A1 --> P1["[10] Parse JSON"] --> Z1["[18] Sleep 300 s"] --> G1["[14] GHL: update contact<br/>26 custom fields"]
  A2 --> P2["[39] Parse JSON"] --> Z2["[40] Sleep 300 s"] --> G2["[41] GHL: update contact"]
  G1 --> F1["[56] Sheets: find row<br/>name contains"] --> R1{"[51]"}
  G2 --> F2["[64] Sheets: find row"] --> R2{"[65]"}
  R1 -- "not found" --> N1["[7] add row"]
  R1 -- "found" --> D1["[57] delete row"] --> N1b["[63] add row"]
  R2 -- "not found" --> N2["[50] add row"]
  R2 -- "found" --> D2["[67] delete row"] --> N2b["[68] add row"]
```

## Steps

1. **Trigger [2].** A GoHighLevel workflow posts the contact to the webhook (contact fields plus custom fields such as `Company Linked-In`, `linkedin_note`, `company_name`).
2. **Research [8].** Make AI Web Search reads the company LinkedIn page, website, jobs and press. It always returns a `company_profile` (overview, leadership, locations, services, team, operations) and up to 2 evidenced `signals`: expansion, admin hiring, operational strain, new service, press. See `prompts/01-lead-research.md`.
3. **Route [30].**
   - **Recent Posts Route:** at least one signal found. The sequence is anchored on the signal.
   - **Company Profile Route:** no signal. The sequence is built from the company profile.

   Both routes use the same writer prompt. They differ only in the sheet's `Reference Type` column and in whether the signals are saved.
4. **Write [4] / [38].** The AI agent turns the research into a 75-day, 26-touch sequence (10 emails, 10 LinkedIn, 6 SMS) in VWN's voice, signed by Ash Collins, as strict JSON. See `prompts/02-sequence-writer.md`.
5. **Parse [10] / [39] → wait 5 min [18] / [40] → GHL [14] / [41].** Each touch body is saved to the contact's custom fields `Email 1–10 [HIPAA]`, `Linked-In 1–10 [HIPAA]`, `SMS 1–6 [HIPAA]`. GHL workflows send from those fields.
6. **Log to the sheet.** Finds the lead on **HIPAA Workflow** by lower-case full name. If there's an old row, it's deleted. Then a fresh row is added with all 26 touches, the contact link and the date. See `docs/fields.md`.
