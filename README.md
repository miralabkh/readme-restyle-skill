# readme-restyle-skill

A Claude Code skill that writes a first README for a project and later restyles it into a showcase or plain layout.

**Status:** v1 implementation.

## The problem

READMEs are often written at the last minute, for the author and not for the reader. Install steps assume the reader already has the package manager. A project with a logo or a demo looks the same as one without.

## How it works

The skill runs in two moments.

1. **Project start.** Ask for a basic README. The skill reads the repo and writes a short starting README.
2. **Project end.** Ask to restyle the README and pick a style. The skill rewrites the existing README and asks before replacing the file.
   - **Style 1, showcase:** for projects with a logo and/or demo. Logo at top, badges, demo below the title and short description (or in the item table for a set of items that each have a preview), quick start. Based on repos like `gofiber/fiber` and `commaai/openpilot`.
   - **Style 2, plain:** for projects with no demo. Text-first, no hero image. Based on repos like `openai/plugins` and `obra/superpowers`.

Both styles:

- Write for the reader, not the author.
- Check the repo to verify every claim.
- Use short, simple sentences.
- Name the package manager in the install section. If installing it is one short line (`uv`), show the command inline. If it is long (`npm`), link to the official install docs.

## Install

Clone the repo into your Claude Code skills folder:

```sh
git clone https://github.com/MiraLabKH/readme-restyle-skill ~/.claude/skills/readme-restyle-skill
```

## Usage

Ask Claude Code for a README and say what you want:

- "Write a basic README for this project."
- "Restyle the README with style 1."
- "Restyle the README with style 2."

## What's inside

- `SKILL.md`: modes, rules, and final checks.
- `references/style-1-showcase.md`: layout for projects with a logo and/or demo.
- `references/style-2-plain.md`: layout for text-first projects.
- `references/package-managers.md`: install steps and official links for common package managers.

## Scope

In:

- A basic starting README for a new project.
- Rewriting an existing README in style 1 or style 2.
- Install sections that tell the reader how to get the package manager.
- Reading the repo to verify what the README says.

Out:

- Writing application code.
- Making logos, screenshots, or demo recordings.
- Documentation websites.
- Translating READMEs.

## Stack

- A Claude Code skill: `SKILL.md` plus reference files, installed globally at `~/.claude/skills/readme-restyle-skill/`.
- Markdown only. No runtime dependencies.
