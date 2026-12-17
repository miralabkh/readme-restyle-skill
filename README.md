# readme-restyle-skill

A Claude Code skill that starts a project README, then restyles it into a showcase or plain layout when the project is ready.

**Status:** concept, not built yet. This README is a first pass and will be revised.

## The problem

READMEs are often written at the last minute, for the author and not for the reader. Install steps assume the reader already has the package manager. A project with a logo or a demo looks the same as one without.

## How it works

The skill runs in two moments.

1. **Project start.** The user asks for a basic README. The skill reads the repo and writes a short starting README.
2. **Project end.** The user picks a style, and the skill rewrites the existing README in that style. It asks before replacing the old file.
   - **Style 1, showcase:** for projects with a logo and/or demo. Logo or banner at the top, screenshot or GIF, a short pitch, then quick start. Based on repos like `gofiber/fiber` and `commaai/openpilot`.
   - **Style 2, plain:** for projects with no demo. Text-first, no hero image. Based on repos like `openai/plugins` and `obra/superpowers`.

Rules for both styles:

- Write for the reader, not the author. Assume the reader just found the repo.
- Check the repo to verify every claim. Do not guess commands, flags, or features.
- Use short, simple sentences.
- Name the package manager in the install section. If installing it is one short line (`uv`), show the command inline. If it is long (`npm`), link to the official installation docs.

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

## Planned stack

- A Claude Code skill: `SKILL.md` plus reference files, installed globally at `~/.claude/skills/readme-restyle-skill/`.
- Markdown only. No runtime dependencies.
