# Agent Skills

- `skills/<slug>/` is the installable skill. Its `SKILL.md` is canonical for runtime behavior. Keep its front matter limited to `name` and `description`.
- `docs/skills/` holds the human-facing pages.
- `scripts/build_agent_index.py` generates `docs/skills/llms.txt` and `docs/skills/skills.json`. Edit the source pages and rerun the script when they change.

## Keep private material out

This repository is public, and its history is permanent. Before every commit, check that nothing includes company documents, names or contact details of other people, internal links or IDs, or credentials. Check inside ZIP files too. Use fictional examples and placeholders such as `[Project Link]`.

## Publishing checklist

1. Match the folder slug, the `SKILL.md` name, and the page's `skill` field. Fill in the page's `title`, `description`, `skill`, `version`, `updated`, `audience`, `works_with`, `requires`, and `status`.
2. Start new skills at `1.0.0`. For a revision, bump the semantic version, set `updated`, and add a dated line at the top of `## Changes`.
3. Rebuild the ZIP with one top-level `<slug>/` folder. Update the [catalogue](docs/skills/index.md) and [README](README.md).
4. Run `python3 scripts/build_agent_index.py`, then `python3 scripts/build_agent_index.py --check`.
5. Review the full diff before publishing.
