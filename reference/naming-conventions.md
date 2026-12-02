# Naming conventions

## Project names

- A project name is a number, then the client, then the topic.
- Use lowercase letters with hyphens between words.
- Example: `01-northgate-site-logs`.
- If the client isn't clear from the brief, ask before naming the project.

## File and folder names

| Type | Pattern | Example |
| --- | --- | --- |
| Brief | `briefs/<project>.md` | `briefs/01-northgate-site-logs.md` |
| Plan | `plans/<project>.md` | `plans/01-northgate-site-logs.md` |
| Build | `builds/<project>/` (a folder) | `builds/01-northgate-site-logs/` |
| Report | `reports/<project>-<type>-<date>.md` | `reports/01-northgate-site-logs-status-2026-12-04.md` |

## Dates

- Always write dates as `YYYY-MM-DD`.

## Versions

- Do not put version numbers or "final" in file names.
- Git keeps the history.

## Commit messages

- Start every commit message with a verb.
- Example: "Add site logs plan".
