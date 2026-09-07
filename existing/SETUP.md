# Setup for an existing folder

You are adding an AI Second Brain to a business folder that already contains valuable work. Protect the current structure and instructions.

## Hard rules

1. Stay read-only until the owner gives a clear yes to the exact proposal.
2. Do not delete, rename, overwrite, or move an existing file before consent.
3. Do not open credential files, secret stores, environment files, customer records, or unrelated personal files.
4. Before editing, back up every existing entry and context file. Include `BUSINESS.md`, `CLAUDE.md`, `AGENTS.md`, `HANDOFF.md`, and every `CONTEXT.md`. Also back up any other file you plan to change, including any same-named skill file.
5. Preserve current instructions that still apply. If 2 instructions conflict, show the conflict and ask the owner which one wins.

## Step 1: inspect without changes

List the useful folder structure without reading generated folders or large archives. Read the current `README`, `BUSINESS.md`, `CLAUDE.md`, `AGENTS.md`, `HANDOFF.md`, room `CONTEXT.md` files, and skill names when they exist. Read only the files needed to understand how the business folder works.

Report:

1. The kinds of work the current folders appear to contain.
2. Which business facts, rules, entry instructions, handoff notes, and skills already exist.
3. Which pieces of the shared setup are missing.
4. Any files you left unread because they might contain sensitive or unrelated information.

Ask the owner which folders belong to the business and which ones you must leave alone.

## Step 2: run the interview

Read `ONBOARDING.md` from the kit folder, one level above this `existing` folder. Ask no more than 10 questions. If a current file already answers one, reflect the answer and ask the owner to confirm it.

## Step 3: propose the exact merge

Before asking for consent, list:

1. Every new file and folder.
2. Every current file you want to change and the exact sections you will add or update.
3. Every current file you will copy into the backup.
4. Any same-named skill that already exists, the meaningful differences, and whether you recommend keeping it or replacing it.
5. The first small real task you will complete after setup.

Wait for a clear yes to this final list. Do not treat approval of the folder idea as approval to edit files.

## Step 4: back up before editing

Create a new backup folder inside the business folder named `ai-second-brain-backup-YYYY-MM-DD-HHMMSS`. Copy every existing entry and context file into it, even if the proposal does not change that file. Also copy every other existing file named in the proposal. Preserve relative paths and verify each backup copy matches its source before changing the source.

If the backup folder name already exists, stop and choose a new timestamped name. Do not reuse or overwrite a backup.

## Step 5: merge the shared map and entry files

Use `BUSINESS.md` as the shared business map for both agents.

1. If `BUSINESS.md` exists, merge only the approved facts, rules, routing table, locations, and setup status. Do not replace the whole file.
2. In `CLAUDE.md`, preserve all current instructions and add a short instruction to read `BUSINESS.md` and `HANDOFF.md` if that instruction is missing. If the file does not exist, create the small pointer used in the kit's `fresh` folder.
3. In `AGENTS.md`, preserve all current instructions and add the same short instruction if it is missing. If the file does not exist, create the small pointer used in the kit's `fresh` folder.
4. If `HANDOFF.md` or an affected room `CONTEXT.md` exists, merge the approved information into it. Do not replace unrelated sections.

## Step 6: install the 3 skills

The kit contains independent copies under `.claude/skills` and `.agents/skills`. Copy the 3 skill folders into the matching native folder in the business folder.

If a skill with the same name exists, do not overwrite it unless the approved proposal explicitly named that replacement. Keep the owner's version when consent did not cover replacement.

## Step 7: finish

Follow the build, show, first real task, and close sections in `ONBOARDING.md`. Mark the top of this file `DONE on YYYY-MM-DD`. Keep the backup and report its path.
