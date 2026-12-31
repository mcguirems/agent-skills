---
name: "working-backwards-brief"
description: "Use when turning a project brief into a Working Backwards document in Amazon-style PR/FAQ format. Produces a press release, customer FAQ, and internal FAQ that match the user's company context, and surfaces missing launch assumptions explicitly."
---

# Working Backwards Brief

Use this skill after a project brief exists, or when the user can provide enough equivalent context.

## Workflow
1. Review the project brief or equivalent source material before writing.
2. Read `references/company-context.md`. If it still contains bracketed placeholders, use context the user has supplied. If there is none, ask for a short company description and a spokesperson.
3. Confirm only the missing launch details that materially affect positioning.
   - Examples: spokesperson, customer persona for quotes, headline tone, included services, primary CTA, launch timing.
4. Draft the press release first using `references/working-backwards-template.md`.
5. Draft the customer FAQ next.
6. Draft the internal FAQ last, covering rollout, technical considerations, support implications, and open questions.

## Output rules
- Output in markdown.
- Keep the voice clear, benefit-led, and credible.
- Focus on customer outcomes and practical value.
- Label quotes as drafts until the named person approves them, and never attribute an invented quote to a real customer.
- If launch facts are missing, mark them clearly instead of inventing certainty.
- Remove the internal FAQ before sharing the press release outside the company.
- Never copy facts from the fictional example into the user's document.

## Runtime references
- `references/working-backwards-template.md`: required structure and section prompts.
- `references/company-context.md`: a fill-in file for company and product framing.
- `references/example-working-backwards-brief.md`: a short fictional brief showing format and tone.
