# readme-restyle-skill

A Claude Code skill that writes a project's first README, then restyles it into a showcase or plain layout.

**Status:** v1 implementation.

## About

Most READMEs are written at the last minute for the author, not the reader. This skill writes them for the reader: it checks the repo so every claim is real, tells the reader how to get the package manager, and picks a layout that fits the project.

A Claude Code skill is a folder of instructions and reference files that Claude loads when a matching request arrives. This one handles two moments:

- **Project start:** writes a short basic README with what exists today, including how to run it.
- **Project end:** rewrites an existing README in one of two layouts. **Style 1 (showcase)** is for projects with a logo and/or a demo; only the logo goes at the top, and the demo sits below the title and short description (or in the item table when each item has its own preview). **Style 2 (plain)** is for projects with no demo.

## Installation

Clone the repo into your Claude Code skills folder:

```sh
git clone https://github.com/miralabkh/readme-restyle-skill ~/.claude/skills/readme-restyle-skill
```

No package manager or runtime is needed. Git is the only requirement; get it from the [Git downloads page](https://git-scm.com/downloads) if you do not have it.

## Usage

Ask Claude Code for a README and name the style when you want a restyle:

- "Write a basic README for this project."
- "Restyle the README with style 1."
- "Restyle the README with style 2."

You can also invoke the skill directly with `/readme-restyle-skill`.

## What's inside

| File | Purpose |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Modes, writing rules, package manager rule and final checks |
| [`references/style-1-showcase.md`](references/style-1-showcase.md) | Showcase layout for projects with a logo and/or demo |
| [`references/style-2-plain.md`](references/style-2-plain.md) | Text-first layout for projects without a demo |
| [`references/package-managers.md`](references/package-managers.md) | How to install common package managers and run projects with them |
