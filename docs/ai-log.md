# AI log

One short entry per lab — a few honest lines are enough.
If you did not use AI in a lab, write one line instead: "Lab 2 — AI not used."
Never give an AI tool passwords, keys or other people's personal data.

## Lab 1 — 2026-12-22

| Field | Content |
|---|---|
| **Tool** | Gemini |
| **What I asked** | Checked my draft `use-case-diagram.puml` and `docs/1-requirements/README.md` against the checklist and naming rules. |
| **What I accepted** | Kept `Decide on Booking` as one use case and added the `HA -- UC3` (`Cancel Booking`) link in `use-case-diagram.puml`. |
| **What I rejected, and why** | Kept `Cancel Booking` separate from `Decide on Booking` — both are distinct user goals in my domain. |

## Lab 2 — 2026-12-22

| Field | Content |
|---|---|
| **Tool** | Gemini |
| **What I asked** | Reviewed my draft `docs/2-structure/README.md` (class diagram, ERD, mapping table, and association wording) against Lab 2 rules. |
| **What I accepted** | Aligned the `paid by` reading in `How to read it` with the diagram and clarified the enforcement note for `BR-2`. |
| **What I rejected, and why** | Kept my own domain classes, ERD structure, mapping table, and `payments.booking_id` as `FK` in Mermaid (with `UNIQUE` noted for DDL/application logic) because the design already fit the sports hall booking requirements. |

## Lab 3 — 2026-12-25

| Field | Content |
|---|---|
| **Tool** | Gemini |
| **What I asked** | Reviewed my own draft of `docs/3-behavior/README.md` (sequence diagram, state machine, state-event table, `F1`/`F2` findings) for consistency with Labs 1–2 and the checklist. |
| **What I accepted** | Added two short wording notes in my mapping table (for `Payment` in steps 5–7 and retry in `6a`) and a note under the state machine about omitted idempotent `ignore` arrows. |
| **What I rejected, and why** | Kept my own diagrams, state-event table, `F1`/`F2` findings, and `UC2 Book Hall` naming decisions; treated the extra race-condition notes as implementation reminders for Lab 5 rather than changes to the Lab 3 model. |

<!-- Copy the block above for Lab 2, Lab 3, Lab 4 and Lab 5. -->
