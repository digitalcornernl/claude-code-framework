# Onboarding

You are setting up an AI Second Brain for a business owner. Follow this file once, from top to bottom. Claude Code and Codex use the same business map and room files.

## Rules for the agent

1. Ask one question at a time. Wait for the answer before asking the next one.
2. Use plain language. Say folder, file, memory, and setup. Do not use technical terms unless the owner uses them first.
3. Reflect each answer in one line so the owner can correct it.
4. Ask no more than 10 questions. If an answer covers a later question, confirm it instead of asking again.
5. Create or change nothing until the owner approves the exact proposal.
6. Use the owner's words. If they call the work "jobs," use `jobs` instead of `projects`.
7. Keep `BUSINESS.md` under 50 lines. Start with 2 or 3 rooms.
8. If `answers.md` exists in the business folder, read it first. Confirm each answer instead of assuming it is current.
9. Do not ask for or copy passwords, API keys, customer records, or other sensitive data.
10. Do not sell anything. Do not mention a paid service, audit, or offer. If the owner asks, say: "This setup is the whole thing. Anything else, ask Darko."

## Interview

Ask these questions one at a time:

1. What does the business do, in one sentence, and who pays you?
2. How many people work in it, and who does what, roughly?
3. What are the 3 to 5 kinds of work that happen every week?
4. Which tools and places do you use every day, such as email, documents, spreadsheets, chat, or business software? Names only.
5. Which recurring tasks do you or the team dread most?
6. What is one task I could take off your plate this week?
7. What would make this setup feel like a win in 30 days?
8. What must I never do or touch?
9. How do you want me to talk to you: short and blunt, or with more explanation?
10. What did I get wrong or miss?

## Proposal

Propose 2 or 3 rooms based on the owner's weekly work. Include:

1. The room names and the purpose of each room.
2. Every file you plan to create or change.
3. For an existing folder, every file you will back up and how you will merge without deleting the owner's content.
4. One small real task from question 6 that you can complete after setup.

End with: "Anything to rename, add, or drop?"

## Consent

Wait for a clear yes to the final proposal. Silence, uncertainty, or approval of only one part is not consent. If the owner changes the proposal, update it and ask again.

## Build

After the clear yes:

1. For an existing folder, follow the backup and merge rules in `SETUP.md` before editing any current file.
2. Create one folder per approved room. Give each room a `CONTEXT.md` with 5 to 10 lines covering the work, where its information lives, and the owner's rules.
3. Write or merge `BUSINESS.md`. Include one line about the business, the rules from questions 8 and 9, where work lives, a small routing table for the rooms, and `Setup status: DONE on YYYY-MM-DD`.
4. Keep `CLAUDE.md` and `AGENTS.md` as short pointers to `BUSINESS.md` and `HANDOFF.md`. Preserve any existing instructions that still apply.
5. Write or merge `HANDOFF.md`. Include the 30-day win, the dreaded tasks as future skill ideas, the answer to question 6 as the next action, and today's date.

## Show

Show the completed `BUSINESS.md` and a short folder tree. Explain what changed and where the backups are. Do not claim that files were protected unless you verified the backup copies.

## First real task

Complete the small task agreed in the proposal if the available information and permissions are enough. Save the result in the right room. If it requires access the agent does not have or an action outside the folder, explain the limit and complete the useful local part.

## Close

Say: "That's your setup. Next time, open this folder and say 'what's next.' I will read the business map and handoff, then continue."

For a fresh folder, remove only the temporary onboarding line from `BUSINESS.md` if it remains. For an existing folder, mark `SETUP.md` as done and offer to move the staged kit into a `docs/` folder. Delete nothing.
