# Package managers: how to get them

Use this in the install section of every README. The reader may not have the package manager yet.

## The rule

1. Name the package manager the project actually uses. Detect it from the lockfile and manifest, not from habit. If the repo's CI and README disagree, follow CI.
2. Tell the reader how to get the package manager:
   - One short command, no extra prerequisites: show the command inline.
   - Long, multi-step, or many OS choices: link to the official installation docs.
3. Then show how to install or run the project with it.
4. When the package manager ships with a runtime the project needs (for example npm comes with Node.js), link the runtime install page once and name the package manager.

The official docs are the source of truth. If a command below looks old, use the link.

## Common package managers

### uv (Python)

- Detect: `uv.lock`, `[tool.uv]` in `pyproject.toml`, `uv` in CI or docs.
- Get uv: show inline.
  - macOS and Linux:

    ```sh
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

  - Windows:

    ```powershell
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```

  - Other methods: [uv installation docs](https://docs.astral.sh/uv/getting-started/installation/).
- Install the project: `uv sync`, then `uv run <command>`. For a CLI tool: `uv tool install <name>`.

### pip (Python)

- Detect: `requirements.txt`, `pip install` in docs or CI.
- Get Python and pip: link to [Python downloads](https://www.python.org/downloads/). pip ships with Python.
- Install the project: `pip install <name>` or `pip install -r requirements.txt`.

### Poetry (Python)

- Detect: `poetry.lock`, `[tool.poetry]` in `pyproject.toml`.
- Get Poetry: link to the [Poetry installation docs](https://python-poetry.org/docs/#installation). Several methods, so do not inline.
- Install the project: `poetry install`, then `poetry run <command>`.

### npm (Node.js)

- Detect: `package-lock.json`, `npm` scripts, `npx` in docs.
- Get Node.js and npm: link to the [Node.js download page](https://nodejs.org/en/download). npm ships with Node.js. Do not paste nvm or other version manager commands.
- Install the project: `npm install`, `npm install -g <name>`, or `npx <name>`.
- If the repo needs a specific Node version (`.nvmrc`, `engines` field), say which version and keep the link to the official page.

### pnpm (Node.js)

- Detect: `pnpm-lock.yaml`, `pnpm` in `packageManager` or CI.
- Get pnpm: show the Unix one-liner, and link for other platforms.

  ```sh
  curl -fsSL https://get.pnpm.io/install.sh | sh -
  ```

  Install docs: [pnpm installation](https://pnpm.io/installation).
- Install the project: `pnpm install`, `pnpm dlx <name>`.

### yarn (Node.js)

- Detect: `yarn.lock`, `yarn` in `packageManager` or CI.
- Get Yarn: link to the [Yarn install docs](https://yarnpkg.com/getting-started/install). It needs Node.js first, so link the Node.js download page too.
- Install the project: `yarn install`, `yarn dlx <name>`.

### Bun

- Detect: `bun.lock` or `bun.lockb`, `bun` in docs or CI.
- Get Bun: show inline.

  ```sh
  curl -fsSL https://bun.sh/install | bash
  ```

  Install docs: [Bun installation](https://bun.sh/docs/installation).
- Install the project: `bun install`, `bunx <name>`.

### Cargo (Rust)

- Detect: `Cargo.toml`, `Cargo.lock`.
- Get Rust and Cargo: show inline.

  ```sh
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  ```

  Install docs: [rustup](https://rustup.rs).
- Install the project: `cargo build --release`, or `cargo install <name>` for a CLI tool.

### Go modules

- Detect: `go.mod`.
- Get Go: link to the [Go download page](https://go.dev/dl/). There is an installer per OS, so do not inline.
- Install the project: `go install <module>@latest`, or run from source with `go run .`.

## Extra checks

- If the project is not published to a registry, do not show a registry install command. Say to clone the repo and run it locally instead.
- Keep the package name exactly as the manifest spells it.
- Show one install path per package manager. Put alternatives behind a link.
