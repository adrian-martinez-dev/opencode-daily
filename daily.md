Generate a daily standup message for my manager based on today's git activity in the current project. Brief, non-technical, following the format and language of a provided reference message (yesterday's, or the seed provided by the user).

## Resolve the project

1. Run `git rev-parse --show-toplevel` to get the repo root.
2. Derive the project key as the `basename` of that path (e.g. `/home/adrian/work/foo` -> `foo`). If `git rev-parse` fails (not a git repo), stop and tell the user to run `/daily` inside a git repository.

## Build the log path

3. The daily log lives at `~/Workspace/daily-log/<project-key>/`. The directory will be created at save time (step 14) once a message has been generated.

## Obtain the previous message

4. Parse `$ARGUMENTS`:
   - If **empty** (`/daily` with no args): read the most recent `*.md` file in `~/Workspace/daily-log/<project-key>/` (the one with the latest filename date, lexicographically). Use its content as the "previous message" to mirror the format.
     - If the directory is empty or has no `*.md` file: **stop and tell the user** there is no previous message saved and they must run `/daily "<message>"` to seed the format for the first time. Do NOT generate anything.
   - If **non-empty**: the text inside the **first pair of double quotes** is the "previous message". Anything after the closing quote is **extra context** to consider while writing (it is NOT part of the previous message).
     - If non-empty but contains no double quotes at all: treat the whole `$ARGUMENTS` as extra context only. If there is also no log file, stop and tell the user to provide the previous message inside quotes to seed the format. If there IS a log file, read the most recent one as the previous message and also use `$ARGUMENTS` as extra context.
     - If quotes are unbalanced, warn the user and ask them to properly quote the previous message.
   - `$ARGUMENTS` is a single string. There are no positional arguments (`$1`, `$2`, etc.) — do not interpret spaces in `$ARGUMENTS` as separate tokens.

## Collect today's work (requirements — do not skip any)

These are mandatory. You may run additional read-only git commands if the base ones are insufficient.

5. **Today's commits across ALL branches, authored by the current git user only**:
   - First run `git config user.name` to get the author name to filter by.
   - Start from: `git log --all --since="midnight" --author="$(git config user.name)"` (run in the repo root).
   - Do NOT use `--oneline` alone for the substantive review — use it to list, then read full commit bodies/descriptions with `git log --all --since="midnight" --author="$(git config user.name)" --format=fuller` (or `git show <sha>` per commit) so the summary actually reflects commit contents, not just subject lines.
   - Exclude any commits authored by someone else, even if merged by the current git user.

6. **Current uncommitted changes**:
   - Run `git diff HEAD` to see staged + unstaged work in progress.
   - If there are new untracked files, also run `git status --porcelain` so they appear too (they won't show in `git diff HEAD`).

7. **Allowed extra exploration**: you MAY run additional read-only git commands (e.g. `git branch -a`, `git log --stat`, `git show <sha> --stat`) if the base output is ambiguous, truncated, or looks incomplete. Stick to git in this repo — do NOT fetch data from external sources (issue trackers, email, slack, web).

## Generate the message

8. **Mirror the format of the previous message exactly** — this is the most important rule:
   - Same language, same section headers, same order, same tone.
   - If the previous message is in Spanish, the output MUST be in Spanish. Never switch to English.
   - If the previous message is in English, the output MUST be in English. Never switch to Spanish.
   - Do NOT fall back to any hardcoded format; the previous message is the ONLY format reference.

9. **Write a brief, non-technical** daily update. Each bullet must be one line, one idea. The previous message is a **format reference** (structure, language, section names) — NOT a content-length target. If the previous message had 6 bullets, today's can have 2 or 3. Match the *density per topic*, not the total volume. Do NOT let the message grow over successive days.

10. **One bullet per line rule**: each list item must be on its own line with a leading `- `. Never concatenate multiple items into one line (e.g. `- item1 — item2 — item3` is invalid). Preserve the line breaks of the previous message's format.

11. **Infer and include the prospective (next-day) section**:
    - The message must include a section that summarizes what will be worked on next, matching whatever that section is called in the previous message (e.g. "Qué se va a trabajar al día siguiente", "What will I work on next?", etc.).
    - Infer this section from today's work: what's halfway done (visible in `git diff HEAD`), what naturally follows from completed commits, and any pending items mentioned in commit bodies.
    - If there is truly nothing to project, write a single bullet meaning "nothing pending, day completed" **in the message's language** (e.g. `- Nada pendiente, día completado.` in Spanish, `- Nothing pending, day completed.` in English). Do not omit the section.

12. **Extra context**: if extra context was provided after the closing quote of `$ARGUMENTS`, weave it into the content naturally (e.g. emphasize a specific area the user called out). Do NOT mention "extra context" or "you said to" — just reflect it.

13. **Group by project** if the repo root contains several distinct components and the commit history makes the grouping obvious.

## Save the result

14. Save the newly generated message to `~/Workspace/daily-log/<project-key>/YYYY-MM-DD.md`, where YYYY-MM-DD is today's date (use `date +%F` to get it). Create the directory with `mkdir -p` if it does not exist (this is the only moment the directory is created). Overwrite if a file for today already exists.
15. Print the message to the chat and tell the user the absolute path where it was saved.

## Examples

- `/daily` — reads the last saved message from the project's log folder, generates today's, saves it.
- `/daily "Evolución del día / Qué se ha completado ... Qué se va a trabajar al día siguiente ..."` — seeds the format for the first time (if no log exists) or uses it as the previous message; generates today's message mirroring the Spanish format; saves it.
- `/daily "Evolución del día / ... día siguiente ..." emphasize the API refactor and skip mentions of CI` — previous message + extra context woven into the content.
- `/daily` (first time on a new project, no log) — responds: "No previous message found. Please run `/daily "<yesterday's message>"` to seed the format."