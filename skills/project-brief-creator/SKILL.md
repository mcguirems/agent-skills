---
name: "project-brief-creator"
description: "Use when drafting or refining a project brief for a feature, app initiative, launch, strategic update, or scoped workstream. Converts rough inputs into a standard seven-section brief, identifies missing decisions, and aligns rationale and metrics to the user's own company context."
---

# Project Brief Creator

Use this skill to turn a rough project concept, task export, task list, or early product notes into a complete project brief in markdown.

## Workflow
1. Load the company context.
   - Read `references/company-context.md`. If it still contains bracketed placeholders, use context the user has supplied in the conversation or their files. If there is none, ask for a few lines about the company, its customers, and its current goals.
2. Start with the project rationale.
   - Draft the "why now" from the user's description and the company context.
3. Identify missing inputs before finalizing.
   - Ask only for information that materially affects scope, ownership, milestones, KPIs, or success metrics.
   - If facts are still missing, insert `[Update Required]` rather than inventing specifics.
4. Produce the brief in the standard seven-section structure from `references/project-brief-template.md`.
5. Keep the brief operational.
   - Confirm scope boundaries, investigation items, role ownership, dependencies, and milestone dates where possible.

## Output rules
- Output in markdown unless the user asks for another format.
- Preserve the company's own product names and terminology.
- Use concise business prose with short paragraphs, and bullets where they make the brief easier to scan.
- Do not include strategy statements that are not grounded in the user's inputs or company context.
- Never copy facts from the fictional example into the user's brief.

## Runtime references
- `references/project-brief-template.md`: required section order and field expectations.
- `references/company-context.md`: a fill-in file for mission, customers, goals, and KPI themes.
- `references/example-project-brief.md`: a short fictional brief showing format and tone.
