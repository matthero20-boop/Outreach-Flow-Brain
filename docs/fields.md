# Where each touch is stored

The writer returns `sequence` as 26 objects in day order. Make arrays start at 1, so `sequence[1]` is touch 1.
Modules [14] / [41] write each touch's `body` into a GHL contact custom field; [7] / [50] / [63] / [68] then copy
those fields into the **HIPAA Workflow** sheet.

| Touch | Day | Channel | GHL custom field | Sheet column |
|---|---|---|---|---|
| 1 | 1 | Email | Email 1 [HIPAA] | Email 1 (D) |
| 2 | 3 | LinkedIn | Linked-In 1 [HIPAA] | Linked-in 1 (Connection Request) (N) |
| 3 | 6 | Email | Email 2 [HIPAA] | Email 2 (E) |
| 4 | 9 | LinkedIn | Linked-In 2 [HIPAA] | Linked-in 2 (O) |
| 5 | 12 | SMS | SMS 1 [HIPAA] | SMS 1 (X) |
| 6 | 15 | Email | Email 3 [HIPAA] | Email 3 (F) |
| 7 | 18 | LinkedIn | Linked-In 3 [HIPAA] | Linked-in 3 (P) |
| 8 | 21 | Email | Email 4 [HIPAA] | Email 4 (G) |
| 9 | 24 | SMS | SMS 2 [HIPAA] | SMS 2 (Y) |
| 10 | 27 | LinkedIn | Linked-In 4 [HIPAA] | Linked-in 4 (Q) |
| 11 | 30 | Email | Email 5 [HIPAA] | Email 5 (H) |
| 12 | 33 | LinkedIn | Linked-In 5 [HIPAA] | Linked-in 5 (R) |
| 13 | 36 | SMS | SMS 3 [HIPAA] | SMS 3 (Z) |
| 14 | 39 | Email | Email 6 [HIPAA] | Email 6 (I) |
| 15 | 42 | LinkedIn | Linked-In 6 [HIPAA] | Linked-in 6 (S) |
| 16 | 45 | Email | Email 7 [HIPAA] | Email 7 (J) |
| 17 | 48 | LinkedIn | Linked-In 7 [HIPAA] | Linked-in 7 (T) |
| 18 | 51 | SMS | SMS 4 [HIPAA] | SMS 4 (AA) |
| 19 | 54 | Email | Email 8 [HIPAA] | Email 8 (K) |
| 20 | 57 | LinkedIn | Linked-In 8 [HIPAA] | Linked-in 8 (U) |
| 21 | 60 | SMS | SMS 5 [HIPAA] | SMS 5 (AB) |
| 22 | 63 | Email | Email 9 [HIPAA] | Email 9 (L) |
| 23 | 66 | LinkedIn | Linked-In 9 [HIPAA] | Linked-in 9 (V) |
| 24 | 69 | SMS | SMS 6 [HIPAA] | SMS 6 (AC) |
| 25 | 72 | Email | Email 10 [HIPAA] | Email 10 (M) |
| 26 | 75 | LinkedIn | Linked-In 10 [HIPAA] | Linked-in 10 (W) |

Other sheet columns: A Client Name (lower-case full name, used as the lookup key), B Contact Link (GHL contact URL),
C Time of Generation (YYYY-MM-DD), AG Reference Type (`Recent Posts` or `Company Profile`),
AI Recent Post Desc. (the research `signals`, Recent Posts route only).

Email **subject lines are not stored**: the writer returns them, but nothing maps `subject` to GHL or the sheet.
