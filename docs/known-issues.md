# Known issues in the current blueprint

Found while documenting the export of 18 Dec 2026. The committed blueprint is unchanged, so it
matches what runs in Make today.

1. **Lead LinkedIn URL comes from `linkedin_note`.** The research prompt in [8] fills
   "Lead Linked-IN" with `{{2.linkedin_note}}`. The contact also has a `Linkedin Link` field.
   If `linkedin_note` is a note, not the profile URL, the agent never sees the lead's own
   profile or posts. Check which field holds the URL.
2. **Row lookup can hit the wrong lead.** [56] and [64] search column A with *contains* on the
   lower-case full name, and the Client Found branch then **deletes** that row. "ali hassan"
   also matches "ali hassanein". Match on the GHL contact ID (or the contact link) with
   *equal* instead.
3. **Broken contact link on one route.** [50] (Company Profile Route, new row) writes
   `…/location/<id>` without `/contacts/detail/{{41.id}}`. [7], [63] and [68] have the full link.
4. **Subject lines are dropped.** The writer returns a `subject` for every email, but nothing
   saves it. GHL already has `subject_line_1/2/3` fields that are unused.
5. **Company profile isn't saved.** On the Company Profile route the research (the only
   context the sequence was built from) isn't written anywhere. The Recent Posts route saves
   `signals` to column AI.
6. **Agent token limit.** Both agents have `tokenLimit` = 50. A 26-touch JSON reply is long. If
   this field caps the output, replies get cut and Parse JSON fails. Check it in Make.
7. **Leftover modules.** Three disconnected modules (Iterator [15], Text replace [19],
   Aggregator [17]) still reference the old Parse JSON. They don't run, so they can be deleted.
8. **Placeholder Parse JSON structure.** [10] and [39] use a data structure with only an `ID`
   field. Generating one from `examples/sequence-output.json` makes `sequence[n].body` show
   up properly in the mapping panel.
9. **Prompt text cut off.** In the writer prompt, the lines "Do not use HTML tags like `" and
   "(no **, #, `" end mid-sentence (some characters were lost when pasting into Make).
   Rewrite them so the rule is complete.
