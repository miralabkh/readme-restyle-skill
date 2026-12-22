---
name: readme-restyle-skill
description: Write a project's first basic README, or restyle an existing README into one of two layouts. Style 1 is a showcase with a logo and/or demo (logo at top, demo below the title and short description, badges, quick start); style 2 is a plain text-first README. Use when the user asks to write a README for a project, rewrite or restyle an existing README, apply the showcase or plain style, or fix the install instructions.
---

# README writer

You write READMEs for the reader, not for the author. The reader just found this repo. In the first screen they want to know three things: what this is, whether it fits their problem, and how to run it.

There are two moments: writing the first basic README when a project starts, and restyling an existing README when the project is done.

## Before writing: check the repo

Do this in every mode. Every claim in the README must come from the repo.

- Read the package manifest(s): `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Gemfile`, `composer.json`.
- Find the lockfile to learn the real package manager: `uv.lock`, `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock`, `poetry.lock`, `Cargo.lock`.
- Read scripts, entry points, and `--help` output when the tool runs locally.
- Read tests, examples, and existing docs.
- Check for `LICENSE`, CI workflows, and real asset files (logo, screenshots, GIFs, videos).

If something cannot be verified, leave it out or mark it clearly as planned. Do not guess commands, flags, or features.

## Mode 1: first basic README

When the user asks for a README for a new or simple project:

1. Read the current README if one exists. If it has real content, use Mode 2 instead.
2. Write a short `README.md` with only what is true today:
   - Project name and a one-line description.
   - Status (for example "early development", "concept, not built yet").
   - What it does and the problem it solves.
   - How to run it, using only commands that exist. If nothing runs yet, say so.
   - The package manager step, using the rule below.
   - License, if a `LICENSE` file exists.
3. Keep it short. No badges, no images, no long feature lists.

## Mode 2: restyle an existing README

When the user wants to restyle, rewrite, or finish a README:

1. Read the existing README and check the repo.
2. Pick the style. If the user already said style 1 or style 2, use it. Otherwise ask:
   - **Style 1, showcase:** for a project with a logo and/or a demo (screenshot, GIF, video). Layout in `references/style-1-showcase.md`.
   - **Style 2, plain:** for a project with no demo. Text-first layout in `references/style-2-plain.md`.
3. For style 1, confirm the assets exist in the repo (or are already linked in the old README). If there is no logo and no demo, tell the user what is missing. Do not invent images or hotlink unrelated ones. Offer style 2 instead. In style 1, only the logo goes at the top; the demo always goes below the title and the short description, or in the item table when the project is a set of items that each have a preview. If the logo already contains the project name (for example a wordmark logo), ask the user whether to skip the `# Project` heading so the name is not repeated. If they say the logo has the name, omit the heading.
4. Before replacing `README.md`, tell the user you will overwrite it and get their OK. Keep a copy of the old text in the conversation so useful facts are not lost.
5. Rewrite the README in the chosen layout. Keep true facts from the old README, drop stale or wrong claims, and keep the license and credits.
6. Run the checks at the end of this file.

## Package managers

The install section must tell the reader how to get the package manager too, not only how to install the project.

General rule:

- If getting the package manager is one short command with no extra steps, show the command.
- If it is long or has several choices (for example npm needs Node.js and a version), link to the official install docs instead.
- Always name the package manager first, then show how to install the project with it.

Examples:

- uv: show the install line, then `uv sync` or `uv tool install <name>`.
- npm: link to the Node.js download page, then `npm install` or `npm install -g <name>`.

`references/package-managers.md` lists the detect signals, install lines, links, and project commands for common package managers.

## Writing rules

- Write for the reader. Do not write for yourself, the author, or a reviewer.
- Put the most useful facts first: what it is, who it is for, how to start.
- Use short sentences and simple words. Active voice. One idea per sentence.
- Prefer concrete facts to praise. "Reads 10,000 rows per second on a laptop" beats "blazingly fast".
- Use the same word for the same thing everywhere.
- Use only badges that point to something real: CI workflow, license, released version, docs.
- Use relative links for files in the repo, and make sure every linked path exists.
- Give every image real alt text.
- No unfinished notes, TODOs, or "Open questions" sections in the final README.

## Final checks

Before you finish:

1. Every command in the README appears in the repo or runs as written.
2. Every relative link and image path exists.
3. The package manager step follows the rule above.
4. The style matches the chosen layout: style 1 puts only the logo (if present) at the top, with the demo below the title and short description or in the item table for a set of items with one preview each; style 2 has no hero image.
5. If the style 1 logo already contains the project name, the `# Project` heading is omitted (unless the user asked to keep it).
6. If you overwrote an old README, tell the user what changed and what you dropped.
