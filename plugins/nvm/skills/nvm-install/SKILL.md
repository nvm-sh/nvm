---
name: nvm-install
description: Install or update nvm itself (curl/wget install script, git checkout, profile sourcing, Docker/CI notes). Use when setting up nvm on a machine, verifying the install, or upgrading nvm.
---

# Install and update nvm

nvm is a POSIX shell **function**, not a binary. It must be **sourced** into the shell (`nvm.sh`). Prefer official install paths from this repository over Homebrew.

## Preferred install / update

Pin the install script to a release tag (example: `v0.42.0`):

```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
# or
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
```

The script clones/updates into `$NVM_DIR` (default `~/.nvm`, or `$XDG_CONFIG_HOME/nvm` when that env var is set) and appends source lines to a profile (`~/.bashrc`, `~/.zshrc`, `~/.profile`, etc.).

Profile snippet the installer adds (conceptually):

```sh
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

Useful installer knobs:

- `NVM_DIR=...` — install location (no trailing slash). Create a custom directory first, or the installer stops with "that directory does not exist"
- `PROFILE=/path/to/file` — which profile to edit; `PROFILE=/dev/null` skips edits
- `NODE_VERSION=...` — optionally install a Node version during setup
- Append `--no-use` when sourcing `nvm.sh` to load nvm without activating the default Node version

## Git / manual install

Requires git ≥ 1.7.10:

```sh
git clone https://github.com/nvm-sh/nvm.git "$HOME/.nvm"
cd "$HOME/.nvm" && git checkout v0.42.0
. ./nvm.sh
```

Add the `NVM_DIR` + `nvm.sh` (+ optional `bash_completion`) lines to the shell profile. Upgrade by `git fetch` + checkout of a newer tag in `$NVM_DIR`.

## Verify

```sh
command -v nvm   # must print: nvm
```

Do **not** use `which nvm` — nvm is not an executable on `PATH`.

If verification fails after install: open a new terminal, or `source` the profile (`source ~/.bashrc`, `source ~/.zshrc`, `. ~/.profile`). On macOS with zsh, create `~/.zshrc` before re-running the installer if it was missing.

## Docker / non-interactive bash

Non-interactive bash does not load normal profiles. Source via `BASH_ENV` / `PROFILE`, or explicitly:

```sh
export NVM_DIR="${HOME}/.nvm"
. "$NVM_DIR/nvm.sh"
nvm install "$NODE_VERSION"
```

For containers that should expose `node`/`npm` on every `docker run`, source `nvm.sh` in the entrypoint before `exec`.

## Platform notes agents must respect

- Supported shells: bash, zsh, dash, sh, ksh (POSIX). Fish is not supported by nvm.
- Windows: use WSL2 (preferred), or Git Bash / Cygwin with caveats; nvm-windows is a different project.
- Homebrew-installed nvm is unsupported — uninstall brew nvm and use the script/git methods above.
- Compiling Node from source needs a C++ toolchain (`build-essential`/`libssl-dev` on Debian/Ubuntu; Xcode CLT on macOS).

## After nvm is installed

Install a Node version next (`nvm install --lts` or `nvm install node`). See the `nvm-workflows` skill for day-to-day commands.
