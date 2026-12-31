# Install Project Brief Creator

`project-brief-creator` is a portable file-based skill for drafting and refining project briefs in a standard seven-section markdown format.

## What To Install

Install the full `project-brief-creator/` folder, or unzip `project-brief-creator.zip` and install the extracted `project-brief-creator/` folder.

Preserve the folder name exactly and keep these contents together:
- `SKILL.md`
- `README.md`
- `Install-this-skill.md`
- `references/`
- `agents/openai.yaml`

`SKILL.md` must remain at the root of the installed folder.

## Generic Install Steps

1. Download the skill folder or the packaged `.zip`.
2. Copy `project-brief-creator/` into your agent's skills directory.
3. Confirm that `SKILL.md` is at `.../project-brief-creator/SKILL.md`.
4. Keep the bundled `references/` folder with it.
5. Restart or refresh the agent if the skill does not appear immediately.

If an older version already exists, replace it only after confirming that you want to overwrite it.

## Common Install Locations

### Codex

- `~/.codex/skills/project-brief-creator/`

```bash
mkdir -p ~/.codex/skills && cp -R ./project-brief-creator ~/.codex/skills/project-brief-creator
```

### Claude-compatible local environments

- `/mnt/skills/user/project-brief-creator/`

```bash
mkdir -p /mnt/skills/user && cp -R ./project-brief-creator /mnt/skills/user/project-brief-creator
```

### Other file-based agents

Install the folder into that agent's equivalent shared skills directory, preserving the same top-level folder name.

## macOS Finder Install

1. Unzip the package if needed.
2. In Finder, open the destination skills directory for your agent.
3. Drag `project-brief-creator/` into that directory.
4. If the destination is hidden, use `Go > Go to Folder...` and enter the path directly.

## Set Up

Fill in `references/company-context.md` with your own company details. Keep the completed copy private.

## After Install

Confirm:
- the final installed path
- that `references/` was included
- whether the agent needs a restart or refresh

## Update

Replace the existing installed folder with the latest packaged `project-brief-creator/` folder.

## Uninstall

Delete the installed `project-brief-creator/` folder from the agent's skills directory.
