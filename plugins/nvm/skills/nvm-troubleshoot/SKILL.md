---
name: nvm-troubleshoot
description: Diagnose and fix common nvm failures (command not found, profile sourcing, npm prefix conflicts, macOS/Apple Silicon, WSL DNS, Alpine/musl, cache, and set -e). Use when nvm or node version switching misbehaves.
---

# Troubleshoot nvm

Work through these in order. nvm is a sourced shell function — many “bugs” are profile/`PATH` issues.

## `nvm: command not found`

1. Confirm install: `[ -s "$HOME/.nvm/nvm.sh" ]` or check `$NVM_DIR`.
2. Ensure the profile for **this** shell sources `nvm.sh` (zsh → `~/.zshrc`; bash → `~/.bashrc` / `~/.bash_profile`).
3. Open a new terminal, or `source` the profile. On Linux this alone often fixes a fresh install.
4. macOS: default shell is zsh — create `~/.zshrc` if missing and re-run the install script. Install Xcode Command Line Tools before relying on git.
5. Manually add the standard `NVM_DIR` + `. "$NVM_DIR/nvm.sh"` snippet, then source it.

Verify with `command -v nvm` (not `which nvm`).

## Wrong Node / `system` stuck as current

- `nvm current` / `node -v` reflect `PATH`. Run `nvm use <ver>` or set `nvm alias default <ver>`.
- If `default` does not apply in new shells, ensure system Node’s `PATH` entries are not prepended **after** nvm’s source line incorrectly; the nvm source line should run so nvm can shim `PATH`.
- `nvm deactivate` undoes nvm’s `PATH` changes in the current shell only.

## `nvm is not compatible with the npm config "prefix" option`

Remove npm prefix overrides — they break nvm-managed installs:

- Delete `prefix=` from `~/.npmrc`
- Unset `NPM_CONFIG_PREFIX` and `PREFIX`

With nvm, global installs should be `npm install -g <pkg>` **without** `sudo`.

Also avoid `set -e` in the shell session that sources/uses nvm (known conflict).

## Install / download failures

```sh
nvm cache clear
nvm install -s <version>    # force source build when binaries are incompatible
nvm install -b <version>    # binaries only; or NVM_NO_SOURCE_FALLBACK=1
```

- Stale partial downloads often need `nvm cache clear`.
- Concurrent installs of the same version use locks under `$NVM_DIR/.cache/locks`; on timeout, inspect/remove a stale lock directory.
- Platforms without official binaries (some BSD, older Alpine) may require source builds or a mirror that hosts compatible artifacts.

## macOS / Apple Silicon

- Node ships arm64 Darwin binaries from v16+; prefer those versions on Apple Silicon.
- For older Node on Apple Silicon, use a Rosetta (`arch -x86_64`) shell, source nvm there, and install with appropriate flags (see project README “Macs with Apple Silicon chips”, including `--shared-zlib` when needed).
- vim/`path_helper` oddities: if subprocesses see the system Node, check macOS `path_helper` guidance in the README.

## WSL

If `curl` cannot resolve `raw.githubusercontent.com` but IP connectivity works, fix WSL DNS/`resolv.conf` generation (antivirus/VPN common causes). Prefer WSL2.

## Alpine Linux

Alpine uses musl, so nvm requests a musl build. nodejs.org publishes those only for some recent x64 releases (v24.20.0+ and v26.8.0+) and none for arm64. For other versions the download returns 404 and `nvm install` compiles from source, which needs build tools:

```sh
apk add -U curl bash ca-certificates openssl ncurses coreutils python3 make gcc g++ libgcc linux-headers grep util-linux binutils findutils
```

Or use prebuilt musl binaries from the unofficial builds project:

```sh
export NVM_NODEJS_ORG_MIRROR=https://unofficial-builds.nodejs.org/download/release
```

## Docker / CI “node not found”

The image build layer sourced nvm, but the runtime shell did not. Source `$NVM_DIR/nvm.sh` in `ENTRYPOINT`/`BASH_ENV`/job steps before calling `node` or `npm`.

## Debug checklist for agents

```sh
command -v nvm
nvm --version
nvm current
nvm ls
echo "NVM_DIR=$NVM_DIR"
echo "PATH=$PATH"
nvm debug          # environment diagnostic dump
```

Read project `README.md` sections **Problems**, **macOS Troubleshooting**, and **WSL Troubleshooting** for deeper case notes. Prefer fixing shell profile and npm config over reinstalling nvm unless `$NVM_DIR` is corrupted.
