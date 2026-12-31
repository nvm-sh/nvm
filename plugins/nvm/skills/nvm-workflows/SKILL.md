---
name: nvm-workflows
description: Core nvm workflows for installing, switching, listing, and aliasing Node.js versions, including .nvmrc, LTS, nvm-exec, mirrors, and global package migration. Use when managing Node versions with nvm.
---

# nvm core workflows

nvm modifies `PATH` (and related vars) in the **current shell**. Always run nvm commands in a shell where `nvm.sh` has been sourced.

## Install and switch Node

```sh
nvm install node          # latest Node (alias: node)
nvm install --lts         # latest LTS
nvm install 22            # newest 22.x.y from remote
nvm install 22.11.0       # exact version
nvm use 22                # switch current shell
nvm use --lts
nvm alias default 22      # new shells start on this version
nvm current               # active version via PATH (ignores .nvmrc)
```

`nvm install` automatically `use`s the installed version. The first installed version becomes `default` if unset.

Offline / cached installs (checksum-verified cache under `$NVM_DIR/.cache`):

```sh
nvm install --offline 22.11.0
nvm install --offline --lts
```

Binary-only or source-only:

- `nvm install -b <ver>` — binaries only (`NVM_NO_SOURCE_FALLBACK=1` makes failed binary downloads abort instead of compiling)
- `nvm install -s <ver>` — compile from source

## Project `.nvmrc`

Put one version specifier in `.nvmrc` (comments with `#` allowed). Then:

```sh
nvm install    # install + use from .nvmrc
nvm use        # use from .nvmrc
nvm which      # path for .nvmrc version
```

If no version argument and no `.nvmrc` are found, `install` / `use` / `which` exit `127`. Prefer `lts/*`, `node`, or a major like `22` in `.nvmrc`.

`nvm use --save <ver>` / `nvm install --save <ver>` write `.nvmrc`.

## List, resolve, run

```sh
nvm ls                    # installed versions + aliases
nvm ls-remote --lts       # remote index (network)
nvm version 22            # resolve local
nvm version-remote 22     # resolve remote
nvm which 22              # path to that version's node
nvm run 22 --version      # run node with args under a version
nvm exec 22 npm test      # run a command with PATH set for a version
```

Filter helpers (also via `NVM_MIN` / `NVM_ONLY`):

- `--min=<ver>` — only versions at or above
- `--only=lts,non-lts,iojs,alpha` — category filter (alphas excluded by default)
- `--lts` / `--lts=<name>` / `lts/*` / `lts/<name>`

## Aliases

```sh
nvm alias                 # list
nvm alias myapp 22.11.0
nvm unalias myapp
```

Built-ins: `node`, `iojs` (legacy), `stable`/`unstable` (legacy), `system`, `default`, `current` (active PATH version; not affected by `.nvmrc`). LTS aliases under `$NVM_DIR/alias/lts` are managed by nvm — do not hand-edit.

## Global packages across versions

```sh
nvm install --reinstall-packages-from=current --lts
nvm install --reinstall-packages-from=22 --latest-npm 24
nvm use 24 && nvm reinstall-packages 22
nvm install-latest-npm
```

Optional `$NVM_DIR/default-packages` (one npm package argument per line) installs those packages on every new Node install unless `--skip-default-packages`.

## One-off version without changing the shell

`nvm-exec` (and `nvm exec` / `nvm run`) run a command under a version. `NODE_VERSION` or `.nvmrc` select the version for `nvm-exec`.

## Mirrors and auth

```sh
export NVM_NODEJS_ORG_MIRROR=https://nodejs.org/dist
export NVM_IOJS_ORG_MIRROR=https://iojs.org/dist
# Authorization header for private mirrors when required by the environment
```

## Cleanup

```sh
nvm uninstall 16.0.0
nvm prune                 # keep newest per major (confirm); --dry-run / --force
nvm cache dir
nvm cache clear
nvm deactivate            # remove nvm PATH changes in this shell
nvm unload                # unset nvm functions/vars
```

## Environment variables worth knowing

| Variable | Role |
| --- | --- |
| `NVM_DIR` | Install root |
| `NVM_BIN` / `NVM_INC` | Active version bin and headers |
| `NVM_RC_VERSION` | Version read from `.nvmrc` when applicable |
| `NVM_ONLY` / `NVM_MIN` | Default selection filters |
| `NVM_NO_SOURCE_FALLBACK` | Prefer failing over source compile |
| `NVM_INSTALL_LOCK_TIMEOUT` / `NVM_INSTALL_LOCK_STALE` | Concurrent install lock behavior |

For install failures, profile/`command not found`, npm `prefix` conflicts, Apple Silicon, WSL DNS, or Alpine/musl issues, use the `nvm-troubleshoot` skill.
