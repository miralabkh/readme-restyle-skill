# Style 2: plain

Use this layout when the project has no demo. Text-first, no hero image, no logo requirement. Reference repos: `openai/plugins`, `obra/superpowers`, `google-gemini/gemini-skills`.

## Layout

Start with the title and one line that says what the repo is. Then add only the sections the project needs, in reader order.

```markdown
# <Project>

<One-line description of what it is.>

## About

<What it is, the problem it solves, and who it is for.>

## Installation

<Package manager step and install command.>

## Usage

```sh
<Smallest working command.>
```

## Features

- <Feature>: <what it does>

## Links

- [Docs](https://example.com)

## License

<License name, or link to LICENSE.>
```

## Sections in reader order

1. **Title and one-line description.** No tagline formatting, no badges unless they are genuinely useful (CI, license). No images.
2. **About.** One to three short paragraphs: the problem, what this repo gives you, who it is for. Explain a term the first time it appears.
3. **Installation.** Prerequisites, package manager step (see `package-managers.md`), install command. When a repo installs into several tools or platforms (for example per coding agent), add a subsection per tool with its own command, like `superpowers` does.
4. **Usage or Quick start.** Copy-paste commands and the smallest example. Show what success looks like.
5. **What's inside, Features, or Skills.** Use a table when each item is a name plus a description (like the skills table in `gemini-skills`). Use grouped bullet lists for larger collections (like `superpowers`). For a very small repo, a plain list of what the repo contains is enough (like `openai/plugins`).
6. **Configuration or Options.** A table of option, default, and meaning, only when they exist.
7. **Links or More info.** Docs, blog posts, community chat.
8. **Contributing.** Only if `CONTRIBUTING.md` exists or the repo takes contributions.
9. **License.** Name the license and link `LICENSE`.

## Length and structure

- Small repo or collection: 20 to 60 lines. `openai/plugins` is 22 lines and that is fine.
- Bigger tool or library: more sections, still no hero image.
- Add a table of contents only when the README is long enough to need one (many sections, as in `superpowers`). Skip it for short READMEs.
- Use GitHub alert blocks (`> [!NOTE]`, `> [!IMPORTANT]`) only for a real warning or moved-content notice, as the reference repos do.
- Prefer tables for lists of items, fenced code blocks with a language tag for commands, and numbered steps for sequences.

## Rules

- No logo, no banner, no screenshot at the top. This style is for projects without a demo.
- Do not invent a "Features" section for a repo that only holds files. Say what the repo contains.
- Keep the same heading names throughout the README.
- The style is about structure, not about being terse at the cost of clarity. A short About section is better than a slogan.
