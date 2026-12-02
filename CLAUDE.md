# CLAUDE.md

This is my standing playbook. Read it at the start of every session.

## Context

- This is a live skills test for Icefield AI, for an Operations Manager, AI Services role.
- The agency is an AI automation agency in Edmonton. Its clients are construction companies.
- Moe is the founder. Moe owns client contact and writes the brief.
- I run internal delivery with the team.

## How we work

- `CLAUDE.md`, `PROJECTS.md`, `reference/` and `reports/` stay at the top level.
- Each project gets its own folder named from the client and topic, like `01-northgate-site-logs/`.
- Each project folder has `briefs/`, `plans/`, `builds/` and `reports/` inside.
- Each project's weekly status goes in its own `reports/` folder. Use `reference/project-status-template.md`.
- The Friday weekly report to Moe goes in the top-level `reports/` folder. Use `reference/weekly-report-template.md`.
- One project moves through its folders in order: brief, plan, build, report.
- Follow `reference/naming-conventions.md` for project, file and folder names, dates and commit messages.
- Whenever a brief, plan or report is added or changed, update `PROJECTS.md` to match. Whenever `PROJECTS.md` changes, update its delivery timeline too, using the start date, milestones and end date from each plan.

## When I paste a brief

1. Create the project folder as set out in "How we work". If the client isn't clear, ask me.
2. Save the brief in the project's `briefs/` using the naming conventions.
3. Draft the plan in the project's `plans/`, following "My delivery standards" below.
4. List assumptions and questions for Moe at the top of the plan.
5. Update `PROJECTS.md`, including its delivery timeline.
6. Stop and wait for my review before building anything.

## Decision Log

- The Decision Log lives in SharePoint, not in this repo. I paste entries into it by hand.
- `reference/decision-log.md` lists what belongs in the Decision Log and what does not.
- Whenever you spot a decision that belongs in the Decision Log, stop and ask me: "Log this decision?"
- Every entry must have at least Client and Project. If either is unclear, ask me before drafting.
- For internal decisions, use Client: Icefield (internal) and Project: Delivery operations.
- If I say yes, draft the entry ready to paste into SharePoint. Put it in a plain-text code block, one field per line, with no markdown formatting inside. Use the fields in the order shown in the example. Write Due by as `YYYY-MM-DD`.

  ```text
  Decision needed: Approve the site log form fields
  Client: Northgate
  Project: 01-northgate-site-logs
  Recommendation: Approve the draft list of fields
  Decision maker: Moe
  Due by: 2026-12-09
  ```

## My delivery standards

Follow `reference/delivery-checklist.md` for all plans. It is the editable master copy of the delivery checklist (source: `reference/Icefield_AI_Delivery_Checklist.pdf`). The same PDF also gives `reference/first-90-days.md` and `reference/eos-delivery-team.md`. Those are reference only, not plan rules.

Every plan starts from the task list in `reference/project-task-template.md`. Include every phase and task, adapted to the project. If a task does not apply, say why.

Every plan should include these:

1. **Questions back to the founder first.** List what must be answered before work starts.
2. **Hour estimates with an owner per task.** No task without both.
3. **Capacity checked before dates.** Compare planned hours with each person's real availability. Name the bottleneck.
4. **Stage gates.** Each gate has a date, pass criteria and a sign-off owner.
5. **Red/amber/green status in weekly reports.** Include hours used vs budget, top risks and decisions needed. Use the two report templates in `reference/`.
6. **End-to-end QA before handoff.** Test the full path from user input to final output, including failure cases.

## Rules

- **Safety and compliance data never comes from AI interpretation.** It comes from structured inputs, such as checkboxes or required fields. AI may summarise it but never decides it.
- **Flag assumptions clearly.** Label them as assumptions and link them to a question for the founder where possible.
- **Write in plain language.** Use short sentences. Do not use em dashes.
