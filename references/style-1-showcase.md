# Style 1: showcase

Use this layout when the project has a **logo and/or a demo** (screenshot, GIF, or video). Reference repos: `danieldaeschle/rusty-teams`, `gofiber/fiber`, `commaai/openpilot`.

No logo and no demo? Do not use this style. Tell the user what asset is missing and offer style 2.

## Layout

Build the page in this order. Drop any section that has no real content.

### 1. Header block

- Centered logo or banner at the top. Use the image file in the repo with a relative path. If there is a light and a dark logo, use `<picture>` with `prefers-color-scheme`.
- Project name as the heading. If the logo already contains the project name (a wordmark logo), ask the user whether to keep or skip this heading. If the logo has the name, skip the heading so the name is not repeated.
- One-line pitch: what it is, who it is for, and why it is different. Plain words, no hype.
- A short badge row, two to five badges. Only real ones: license, CI status, latest release, docs, chat. Each badge links to the real target.
- Optional row of anchor links: Install, Features, Docs.
- Demo image, GIF, or video thumbnail with a link to the video. Put it in the header or right below it.

```markdown
<div align="center">

<img src="assets/logo.png" alt="<Project> logo" width="120">

# <Project>

**<What it is and who it is for.>**

[![CI](https://github.com/<owner>/<repo>/actions/workflows/<ci>.yml/badge.svg)](https://github.com/<owner>/<repo>/actions)
[![License](https://img.shields.io/badge/license-<license>-blue.svg)](LICENSE)

[Install](#install) · [Features](#features) · [Docs](https://example.com)

<img src="assets/demo.gif" alt="<What the demo shows>" width="720">

</div>
```

### 2. Body, in reader order

1. **What it is.** One short paragraph. Expand on the pitch: the problem, who it helps, what it does.
2. **Demo.** Only if it is not already at the top. A screenshot or GIF with alt text, or a link to a video.
3. **Install.** Prerequisites (language runtime, OS), the package manager step (see `package-managers.md`), the install command, and any platform notes.
4. **Quick start.** The smallest example that works. It must run as written. End with what the reader should see.
5. **Features.** Short, verified bullets. Put long lists in `<details><summary>` blocks so the page stays short.
6. **Docs.** Links to a docs site, wiki, or API reference, if they exist.
7. **Contributing and License.** Only if `CONTRIBUTING.md` or `LICENSE` exists.

## Size it to the project

- Small tool: header, install, quick start, a few features, license. About 60 lines.
- Library or framework: add docs, examples, platform support, and migration notes.
- Do not pad a small README to look like `fiber`. `fiber` is a large framework with a docs site; most projects need far less.

## Rules

- Do not copy sponsor rows, star-history charts, benchmark charts, or contributor walls from the samples unless the project really has them.
- One hero image is usually enough: a logo or a banner, not both. Use both only when the banner already includes the logo or the repo provides both.
- Use HTML only for things Markdown cannot do: centered header, `<picture>` theme swap, `<details>`, image width. Body sections stay normal Markdown.
- Every image gets real alt text. Every asset path is relative and exists in the repo.
- The demo must show something the project actually does. Do not use stock images or unrelated screenshots.
- If the project has a logo but no demo, use the logo header and skip the demo section. That still counts as style 1.
- If the logo already includes the project name, omit the `# <Project>` heading and start straight with the pitch. Ask the user when unsure.
