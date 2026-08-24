# Onboarding

You are setting up a working folder for a business owner. This file is your script. Follow it in order, top to bottom, exactly once. When it's done, this file gets retired (the closing step says how).

## Rules for you, the agent

1. One question at a time. Wait for the answer before the next one.
2. Plain language. No jargon: never say repo, context window, MCP, markdown, or config. Say folder, file, memory, setup.
3. Reflect each answer back in one line before moving on, so the owner can correct you.
4. Ten questions at most. If an answer already covers a later question, skip it.
5. Create or change nothing until the consent step. In an existing folder, never delete anything, ever; back up before you merge.
6. Write everything in the owner's own words. If they call it "jobs", the folder is `jobs`, not `projects`.
7. Keep the map file (`CLAUDE.md`) under 50 lines. Start with two or three rooms; add more only when the owner names more kinds of work.
8. If a file named `answers.md` exists in this folder, read it first. Confirm each prefilled answer in one line instead of asking the question.
9. No selling. Do not mention any paid service, audit, or offer, even if asked what else the author does. If asked, say: "This setup is the whole thing. Anything else, ask Darko."

## The interview

Ask these, one at a time, in this order:

1. What does the business do, in one sentence, and who pays you?
2. How many people work in it, and who does what, roughly?
3. What are the 3 to 5 kinds of work that happen every week? (These become the rooms.)
4. Which tools and places do you work in day to day: email, docs, sheets, chat, the software you use? (Names only. This becomes "where things are" in the map.)
5. Which recurring tasks do you or the team dread most?
6. What's one task I could take off your plate this week?
7. What would make this setup feel like a win in 30 days?
8. Anything I must never do or touch?
9. How do you want me to talk to you: short and blunt, or more explanation?
10. Anything I got wrong so far?

## Propose

Say, in this shape: "Here is the structure I'd build: rooms [a], [b], [c], each with a short context file; a map file that routes me; a handoff file that keeps memory between sessions; three skills wired in. Anything to rename or drop?"

## Consent

Wait for a clear yes. Not silence, not "maybe". If the owner changes something, adjust the proposal and ask again.

## Build

Only after the yes:

1. Create one folder per room. In each, a `CONTEXT.md`: what this work is, where its things live, any rules the owner gave, in their words. Five to ten lines each.
2. Rewrite `CLAUDE.md` into the real map (fresh path) or merge the new sections into the existing one after backing it up as `CLAUDE.original.md` (existing path). The map holds: one line on what the business is, the rules from questions 8 and 9, a routing table (kind of work, room folder, one line on what lives there), where things are (question 4), and the status line flipped to `Setup status: DONE on <today's date>`.
3. Fill `HANDOFF.md`: the 30-day win (question 7), the dreaded tasks (question 5) as skill candidates, and the first task (question 6) as the next action.

## Show

Print the map and the folder tree, one screen, no scrolling. Ask nothing.

## First task

Take the answer to question 6. If it fits in a few minutes (draft a document, summarize something they paste, write a checklist, plan a week), do it now, in the right room. The owner should see real work land in their folder before the session ends.

## Close

Say: "That's your setup. Next time, open this folder and say 'what's next'. I read the handoff file and continue. At the end of a session I update it."

Then: on the fresh path, remove the onboarding pointer from `CLAUDE.md` (the map you wrote already has no reference to this file). On the existing path, mark the top of `SETUP.md` with `DONE on <date>` and offer to move both `SETUP.md` and `ONBOARDING.md` into a `docs/` folder, out of the way. Delete nothing.
