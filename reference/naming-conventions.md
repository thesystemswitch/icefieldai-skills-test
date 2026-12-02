# Naming conventions

## Repo layout

- `CLAUDE.md`, `PROJECTS.md` and `reference/` stay at the top level.
- Each project gets its own top-level folder, named with the project name.
- Each project folder has four folders inside: `briefs/`, `plans/`, `builds/` and `reports/`.

```
CLAUDE.md
PROJECTS.md
reference/
01-northgate-site-logs/
  briefs/
  plans/
  builds/
  reports/
```

## Project names

- A project name is a number, then the client, then the topic.
- Use lowercase letters with hyphens between words.
- Example: `01-northgate-site-logs`.
- If the client isn't clear from the brief, ask before naming the project.

## File and folder names

File names keep the project name, so a file is still clear when it is shared on its own.

| Type | Pattern | Example |
| --- | --- | --- |
| Project folder | `<project>/` | `01-northgate-site-logs/` |
| Brief | `<project>/briefs/<project>.md` | `01-northgate-site-logs/briefs/01-northgate-site-logs.md` |
| Plan | `<project>/plans/<project>.md` | `01-northgate-site-logs/plans/01-northgate-site-logs.md` |
| Build | `<project>/builds/` (build files go inside) | `01-northgate-site-logs/builds/` |
| Report | `<project>/reports/<project>-<type>-<date>.md` | `01-northgate-site-logs/reports/01-northgate-site-logs-status-2026-12-04.md` |

## Dates

- Always write dates as `YYYY-MM-DD`.

## Versions

- Do not put version numbers or "final" in file names.
- Git keeps the history.

## Commit messages

- Start every commit message with a verb.
- Example: "Add site logs plan".
