---
name: skill-repo-publisher
description: Use when you are working in a skills repository with this layout (`skills/`, `docs/skills/`, `scripts/`) and need to import a skill from another local source directory into this repo as a transportable canonical skill, repair portability issues in the repo copy, generate the matching Flowershow page, create the installable zip, and then ask whether to publish to Git/Flowershow or stop.
---

# Skill Repo Publisher

Use this skill when you are already working inside your skills repository and want to import a source skill from another local directory into it as a downloadable public skill.

Do not use this skill for routine edits to a skill that is already packaged correctly inside this repo unless the task also includes repackaging, re-zipping, or republishing.

## Goal

Create a transportable repo-managed skill package under `skills/<slug>/` plus a matching public Flowershow page under `docs/skills/<slug>.md`, while leaving the original source folder outside this repo unchanged.

## Start Condition

This skill should be run from the root of your skills repository, not from the original source skill folder.

At the beginning of the run, ask for exactly one required input if it is not already provided:
- the full local path to the source skill directory that should be imported

If the source path is missing, stop and request it before doing any packaging work.

## Core Rules

- Treat the original skill folder as read-only source material.
- Make portability fixes only in the copied repo version.
- Package everything needed for installation inside the repo-managed skill folder.
- Generate a `.zip` that expands to one clean top-level `<slug>/` folder.
- Publish a public page with visible source and download links.
- Update only this repo's files for Git tracking and publishing.
- Do not silently publish to Git or Flowershow at the end.

## Flowershow Publishing Assumption

This repo is prepared for Git-based Flowershow publishing: generated pages live under `docs/`, and publishing normally happens by committing and pushing repo changes, after which Flowershow rebuilds or syncs from the connected repository.

Do not run `fl` CLI commands unless the user explicitly says this repo is published through the Flowershow CLI. If the publishing method is unclear at the final publish step, ask whether this repo is connected to Flowershow through GitHub or requires a manual or CLI sync.

## Required Workflow

Follow this order:

1. Confirm you are operating from the skills repository.
2. Ask for the source skill directory if it was not provided explicitly.
3. Inspect the source skill folder.
4. Choose the public title and normalized slug.
5. Copy the skill into `skills/<slug>/`.
6. Repair portability problems in the repo copy.
7. Ensure `SKILL.md` has YAML frontmatter with `name` and `description`.
8. Ensure install instructions are platform-neutral first and agent-specific second.
9. Remove unresolved placeholders, local-only paths, and external file dependencies.
10. Create or update:
   - `SKILL.md`
   - `README.md`
   - `Install-this-skill.md`
   - `references/` and other required support files
11. Run the Privacy check on the finished skill folder and all release files prepared so far. Review the findings with the user before building the ZIP.
12. Build `<slug>.zip` inside the skill folder.
13. Repeat the Privacy check on the finished ZIP, including every member and nested archive. Stop for the user's review.
14. Create or update `docs/skills/<slug>.md` using the public page standard below.
15. Update the appropriate audience group in `docs/skills/index.md`. Run `python3 scripts/build_agent_index.py`, then `python3 scripts/build_agent_index.py --check` from the repository root. Include both generated index files in the review.
16. Show the changed files and summarize what was prepared.
17. Ask one final question in this exact format:
   - `Packaging is complete. What should I do next?`
   - `1. Publish now`
   - `2. Stop now`
18. Explain the consequence of each option briefly:
   - `Publish now` means prepare the staged changes, repeat the Privacy check, and wait for the user's review before committing and pushing. If the Flowershow site is GitHub-connected, Flowershow should rebuild from the pushed commit. Otherwise, identify the required manual or CLI sync step.
   - `Stop now` means leave the prepared changes uncommitted.
19. If the user selects `1. Publish now`, stage the intended changes and repeat the Privacy check on the exact staged contents, including the ZIP and generated indexes, immediately before any commit. Show the findings and wait for explicit approval of the reviewed staged contents. If anything staged changes, rerun the check and obtain a fresh approval. Commit and push only after approval.
20. If the user selects `2. Stop now`, leave the changes ready for review.

## Privacy check

At each pass, inventory and inspect every file in scope, including hidden files, filenames and metadata. A repository-wide review covers the working files and generated artifacts, including ignored files and archives. A pre-commit review covers the exact staged snapshot.

- Ask the user for company, client, and product names to search for if they have not supplied them. Reuse the supplied names for later passes.
- Extract and search text inside PDFs and Office files, including headers, notes, comments, and embedded files where present. Inspect every member of ZIP and `.skill` archives recursively, including nested documents and archives. Render and visually inspect images, including embedded images and scanned pages. Use OCR to supplement the visual check.
- Look for the supplied names, other people's names and contact details, internal links and identifiers for Asana, Slack, Google Drive, PostHog, and Miro, financial or strategy information, and credentials.
- Report a suspected credential by its file path only, including the archive member path when applicable. Never print the value in logs, tool output, findings, or messages.
- Flag every unreadable file or member and explain the coverage gap. Include encrypted, unsupported, malformed, or inaccessible material.
- Stop and show the user the findings, including unreadable files and a summary when the check finds nothing. Wait for the user to review each pass. Commit and push only after the user explicitly approves the reviewed staged contents.

## Transportability Standard

The packaged repo copy must be installable without access to the original source location.

Check for:
- absolute paths
- references to parent folders
- dependencies on files outside the packaged folder
- missing examples, references, templates, or assets
- unresolved placeholders

If any of those exist, fix them in the repo copy before publishing.

## Public Page Standard

Every published skill page must include a `## Source` section near the top with:
- a direct `.zip` download link
- a GitHub folder link
- a direct raw `SKILL.md` link

Set the page's `title`, one-line `description`, matching `skill` slug, `version`, `updated`, `audience`, `works_with`, `requires`, and `status`. Use `general` or `personal` for the audience. Use inline lists for `works_with` and `requires`, with `requires: []` when there are no dependencies to list. Ask if the audience is unclear.

Start a new skill at `1.0.0`. For an update, bump its semantic version and set `updated` to the release date in `YYYY-MM-DD` format. Keep this release metadata in the public page.

After Source, include Purpose, When to use it, When not to use it, Requirements, Install, Example requests, and Changes. Put any skill-specific sections before Requirements. Link to `Install-this-skill.md` in Install. Add one dated line per version to Changes, newest first.

## Zip Standard

The `.zip` must:
- live inside `skills/<slug>/`
- include one top-level `<slug>/` folder
- contain all required install files
- exclude junk files such as `.DS_Store`

## Git Boundary

Never add Git control to the original source folder.

Git actions apply only to:
- `skills/<slug>/`
- `docs/skills/<slug>.md`
- `docs/skills/index.md`
- `docs/skills/llms.txt` and `docs/skills/skills.json`
- other repo-managed publishing files that this repo owns

Git publish is an explicit final branch, not an implicit default.

## Completion Criteria

The task is complete only when:
- the canonical repo copy is self-contained
- the zip artifact is rebuilt
- the Privacy check covers every file before packaging, every member of the finished ZIP, and the exact staged snapshot before any commit
- the user has reviewed the findings and unreadable files from each Privacy check and explicitly approved the staged contents before any commit or push
- the public page includes the release metadata, change history, download link, and source links
- the landing page lists the skill
- both generated agent indexes pass the freshness check
- the user has either:
  - chosen to stop with the repo changes prepared, or
  - chosen publish and the commit/push flow has completed
