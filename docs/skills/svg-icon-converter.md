---
title: SVG Icon Converter
description: "Normalize an SVG icon and export it in black plus every color in your palette."
skill: svg-icon-converter
version: 1.0.0
updated: 2026-12-31
audience: general
works_with: [codex]
requires: [python-3]
status: active
---

# SVG Icon Converter

## Source

- [Download the installable `.zip`](https://raw.githubusercontent.com/mcguirems/agent-skills/main/skills/svg-icon-converter/svg-icon-converter.zip)
- [Download the skill source on GitHub](https://github.com/mcguirems/agent-skills/tree/main/skills/svg-icon-converter)
- [Direct `SKILL.md`](https://raw.githubusercontent.com/mcguirems/agent-skills/main/skills/svg-icon-converter/SKILL.md)

## Purpose

`svg-icon-converter` normalizes an uploaded or pasted SVG, preserves its geometry, and exports a ZIP containing a black default plus one variant for each palette color.

## When to use it

Use this skill when you need to:

- convert a filled or outline SVG to a consistent format
- remove inconsistent inline color styling
- create a full set of brand-color variants
- receive the finished variants in one validated ZIP

## When not to use it

Do not use this skill for raster images or SVGs that rely on unsupported features such as gradients, masks, clipping elements, embedded images, text, or advanced CSS. Those files require case-specific review.

## Output

The skill produces these SVG files:

1. one black default using `#000000`
2. one variant for each color you name, or an eight-color default palette

The bundled Python converter verifies filenames, XML declarations, colors, and ZIP contents before completion.

## Included Files

- `SKILL.md`
- `README.md`
- `Install-this-skill.md`
- `agents/openai.yaml`
- `scripts/convert_svg.py`
- `references/conversion-rules.md`
- filled and outline SVG examples
- user and team instructions
- `svg-icon-converter.zip`

## Requirements

Python 3 for the bundled SVG converter and access to the source SVG.

## Install

[Installation instructions](https://github.com/mcguirems/agent-skills/blob/main/skills/svg-icon-converter/Install-this-skill.md)

The ZIP is the preferred installation artifact. It expands into one top-level `svg-icon-converter/` folder and includes the converter script and all required public references.

## Example requests

- “Use `$svg-icon-converter` to convert this SVG.”
- “Create variants of this icon in #1976D2 and #388E3C.”
- “Normalize this outline SVG without changing its geometry.”

## Changes

- 2026-12-31 · 1.0.0 — First public release.
