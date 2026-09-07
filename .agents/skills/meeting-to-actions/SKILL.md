---
name: meeting-to-actions
description: Use when the owner pastes meeting notes, a call transcript, or a voice-note dump and wants to know what to do about it. Extracts decisions, actions with owners and deadlines, and drafts the follow-up.
---

# Meeting to actions

The owner pastes whatever they have: a transcript, rough notes, a voice note turned to text. You turn it into the three things that matter.

1. Read the whole thing first.
2. Extract, in this order:
   a. Decisions made, one line each. Only real decisions, not topics discussed.
   b. Actions: who, what, by when. If the text doesn't say who or when, mark it "unassigned" or "no date" instead of inventing one.
   c. Open questions nobody answered.
3. Draft the follow-up message to the other people in the meeting: two or three sentences, the decisions and the actions with names and dates, in the owner's tone (check `BUSINESS.md` for how they talk). No corporate padding.
4. Show all of it on one screen. Ask which room this belongs to, save it there as `meeting-<date>-<topic>.md`, and add any actions for the owner to `HANDOFF.md`.
