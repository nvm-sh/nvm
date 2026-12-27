# nvm Coding Agent Instructions

This document provides guidance for AI coding agents when working with the Node Version Manager (nvm) codebase.

## Overview

nvm is a version manager for Node.js, implemented as a POSIX-compliant function that works across multiple shells (sh, dash, bash, ksh, zsh). The codebase is primarily written in shell script and emphasizes portability and compatibility.

### Core Architecture

- **Main script**: `nvm.sh` - Contains all core functionality and the main `nvm()` function
- **Installation script**: `install.sh` - Handles downloading and installing nvm itself
- **Execution wrapper**: `nvm-exec` - Allows running commands with specific Node.js versions
- **Bash completion**: `bash_completion` - Provides tab completion for bash users
- **Tests**: Comprehensive test suite in `test/` directory using the [urchin](https://www.npmjs.com/package/urchin) test framework

## Key Files and Their Purposes

### `nvm.sh`
The core functionality file containing:
- Main `nvm()` function
- All internal helper functions (prefixed with `nvm_`)
- Command implementations for install, use, ls, etc.
- Shell compatibility logic
- POSIX compliance utilities

### `install.sh`
Handles nvm installation via curl/wget/git:
- Downloads nvm from GitHub
- Sets up directory structure
- Configures shell integration
- Supports both git clone and script download methods

### `nvm-exec`
Simple wrapper script that:
- Sources nvm.sh with `--no-use` flag
- Switches to specified Node version via `NODE_VERSION` env var or `.nvmrc`
- Executes the provided command with that Node version

## Top-Level nvm Commands and Internal Functions

### Core Commands

#### `nvm install [version]`
- **Internal functions**: `nvm_install_binary()`, `nvm_install_source()`, `nvm_download_artifact()`
- Downloads and installs specified Node.js version
- Automatically `nvm use`s that version after installation
- Supports LTS versions, version ranges, and built-in aliases (like `node`, `stable`) and user-defined aliases
- Can install from binary or compile from source
- When compiling from source, accepts additional arguments that are passed to the compilation task

#### `nvm use [version]`
- **Internal functions**: `nvm_resolve_alias()`, `nvm_version_path()`, `nvm_change_path()`
- Switches current shell to use specified Node.js version
- Updates PATH environment variable
- Supports `.nvmrc` file integration

#### `nvm ls [pattern]`
- **Internal functions**: `nvm_ls()`, `nvm_tree_contains_path()`
- Lists installed Node.js versions
- Supports pattern matching and filtering
- Shows current version and aliases

#### `nvm ls-remote [pattern]`
- **Internal functions**: `nvm_ls_remote()`, `nvm_download()`, `nvm_ls_remote_index_tab()`
- Lists available Node.js versions from nodejs.org and iojs.org, or the env-var-configured mirrors
- Supports LTS filtering and pattern matching
- Downloads version index on-demand

#### `nvm alias [name] [version]`
- **Internal functions**: `nvm_make_alias()`, `nvm_list_aliases()`, `nvm_alias()`, `nvm_alias_path()`
- Creates text files containing the mapped version, named as the alias name
- Special aliases: `default`, `node`, `iojs`, `stable`, `unstable` (note: `stable` and `unstable` are deprecated, from node's pre-v1 release plan)
- Stored in `$NVM_DIR/alias/` directory

#### `nvm current`
- **Internal functions**: `nvm_ls_current()`
- Shows currently active Node.js version
- Returns "system" if using system Node.js

#### `nvm which [version]`
- **Internal functions**: `nvm_version_path()`, `nvm_resolve_alias()`
- Shows path to specified Node.js version
- Resolves aliases and version strings

### Utility Commands

#### `nvm cache clear|dir`
- Cache management for downloaded binaries and source code
- Clears or shows cache directory path (`$NVM_CACHE_DIR`, or `$NVM_DIR/.cache` by default)

#### `nvm debug`
- Diagnostic information for troubleshooting
- Shows environment, tool versions, and paths

#### `nvm deactivate`
- Removes nvm modifications from current shell
- Restores original PATH

#### `nvm unload`
- Completely removes nvm from shell environment
- Unsets all nvm functions and variables

### Internal Function Categories

#### Version Resolution
- `nvm_resolve_alias()` - Resolves aliases to version numbers
- `nvm_version()` - Finds best matching local version
- `nvm_remote_version()` - Finds best matching remote version
- `nvm_normalize_version()` - Standardizes version strings
- `nvm_version_greater()` - Compares version numbers
- `nvm_version_greater_than_or_equal_to()` - Version comparison with equality
- `nvm_get_latest()` - Gets the latest released version of nvm itself

#### Installation Helpers
- `nvm_install_binary()` - Downloads and installs precompiled binaries
- `nvm_install_source()` - Compiles Node.js from source
- `nvm_download_artifact()` - Downloads tarballs or binaries
- `nvm_compute_checksum()` - Computes a file's checksum
- `nvm_compare_checksum()` - Compares a file's checksum with the expected value
- `nvm_get_mirror()` - Gets appropriate download mirror
- `nvm_get_arch()` - Determines system architecture

#### Path Management
- `nvm_change_path()` - Updates PATH for version switching
- `nvm_strip_path()` - Removes nvm paths from PATH
- `nvm_version_path()` - Gets installation path for version
- `nvm_version_dir()` - Gets version directory name

#### Shell Detection and Compatibility
- `nvm_is_zsh()` - Shell detection for zsh
- `nvm_is_iojs_version()` - Checks if version is io.js
- `nvm_get_os()` - Operating system detection

#### Network and Remote Operations
- `nvm_download()` - Generic download function
- `nvm_ls_remote()` - Lists remote versions
- `nvm_ls_remote_iojs()` - Lists remote io.js versions
- `nvm_ls_remote_index_tab()` - Parses remote version index

#### Utility Functions
- `nvm_echo()`, `nvm_err()` - Output functions
- `nvm_has()` - Checks if command exists
- `nvm_sanitize_path()` - Cleans sensitive data from paths
- `nvm_die_on_prefix()` - Validates npm prefix settings
- `nvm_ensure_default_set()` - Ensures default alias is set
- `nvm_auto()` - Automatic version switching from .nvmrc

#### Alias Management
- `nvm_alias()` - Reads the target of an alias
- `nvm_alias_path()` - Gets the path to the alias directory
- `nvm_make_alias()` - Creates or updates an alias
- `nvm_list_aliases()` - Lists aliases
- `nvm_resolve_local_alias()` - Resolves local aliases

#### Listing and Display
- `nvm_ls()` - Lists local versions
- `nvm_ls_current()` - Shows current version
- `nvm_tree_contains_path()` - Checks if path is in nvm tree
- `nvm_format_version()` - Formats version display

## Running Tests

### Test Framework
nvm uses the [urchin](https://www.npmjs.com/package/urchin) test framework for shell script testing.

### Test Structure
```
test/
├── fast/           # Quick unit tests
├── slow/           # Integration tests
├── sourcing/       # Shell sourcing tests
├── install_script/ # Installation script tests
├── installation_node/ # Node installation tests
├── installation_iojs/ # io.js installation tests
└── common.sh       # Shared test utilities
```

### Running Tests

> **WARNING:** Run tests in a disposable checkout, never in or against a live nvm installation. Tests can delete or overwrite files in the checkout and under `$NVM_DIR`.

- Clear inherited `NVM_*` variables, export `NVM_DIR="$PWD"` from the checkout root, and export `NVM_CACHE_DIR` as a new temporary directory before running tests. `make` does this outside Travis/GitHub Actions; direct Urchin and test script runs do not
- For runs including `test/install_script/` (even via `make`), use disposable `HOME` and `XDG_CONFIG_HOME` directories. Unset `ZDOTDIR` or use a disposable directory. Unset `PROFILE`; an existing file, or `/dev/null`, overrides the profile detection that some of these tests check

#### Install Dependencies
```bash
npm install  # Installs urchin, semver, and replace tools
```

#### Run All Tests
```bash
npm test               # Runs tests in the current shell only (sh, bash, dash, zsh)
make test              # Runs tests in default shells (sh, bash, dash, zsh)
make test-sh           # Runs tests only in sh
make test-bash         # Runs tests only in bash
make test-dash         # Runs tests only in dash
make test-zsh          # Runs tests only in zsh
make SHELLS=ksh test   # Runs tests only in ksh (experimental, see issue #574)
```

#### Run Specific Test Suites
```bash
npm run test/fast                # Runs fast tests in the current shell
npm run test/slow                # Runs slow tests in the current shell
npm run test/sourcing            # Runs sourcing tests in the current shell
npm run test/install_script      # Runs install script tests in the current shell
npm run test/installation        # Runs installation tests (node + iojs) in the current shell
npm run test/installation/node   # Runs Node installation tests in the current shell
npm run test/installation/iojs   # Runs io.js installation tests in the current shell
make TEST_SUITE=fast test        # Only fast tests
make TEST_SUITE=slow test        # Only slow tests
make SHELLS=bash test            # Only bash shell
```

#### Individual Test Execution
```bash
./test/fast/Unit\ tests/nvm_get_arch     # Run single test (WARNING: This will exit/terminate your current shell session)
./node_modules/.bin/urchin test/fast/                        # Run fast test suite
./node_modules/.bin/urchin 'test/fast/Unit tests/nvm_get_arch'  # Run single test safely without shell termination
./node_modules/.bin/urchin test/slow/                        # Run slow test suite
./node_modules/.bin/urchin test/sourcing/                    # Run sourcing test suite
./node_modules/.bin/urchin test/install_script/              # Run install script test suite
./node_modules/.bin/urchin test/installation_node/           # Run Node installation test suite
./node_modules/.bin/urchin test/installation_iojs/           # Run io.js installation test suite
```

#### Linting and Docs Checks
```bash
npm run eclint               # Checks EditorConfig compliance
npm run doctoc:check         # Verifies README table of contents
npm run dockerfile_lint      # Lints the Dockerfile
npm run test:check-exec      # Checks test files have executable permission
npm run test:check-nonexec   # Checks non-test files don't have executable permission
npm run markdown-link-check  # Validates markdown links (requires markdown-link-check)
```

### Test Writing Guidelines
- Tests should work across all supported shells (sh, bash, dash, zsh, ksh)
- A test that needs a specific shell re-executes itself in that shell, so it can run from any of them
- Don't change existing tests; put new or changed behavior in new test files. Changing an existing test needs maintainer approval
- Before proposing test consolidation, compare execution environments, initial state, execution order, and retained coverage
- Every function a change adds or modifies gets a unit test file in `test/fast/Unit tests/` whose name starts with the function's name
- Test each distinct behavior mode of a helper directly in its unit tests
- A regression test must pass with the fix and fail without it; check this against the pre-fix code, or a targeted mutation of the fix
- Run the existing tests of every function and command the change touches
- A failure-path test checks the diagnostic or exit code of the operation that should fail, so it can't pass for an unrelated reason
- For affected side effects, test what must change and what must remain unchanged, including on failure
- Set up each case's state explicitly, so cases don't depend on each other, and `die` when setup fails
- Test the intended contract; don't pin incidental behavior, or behavior that may be a bug
- `set -e` is ignored inside a function called from an `if`, `&&`, or `||` condition; test errexit behavior in a separate shell process
- Capture stderr with `set +x` in effect, as `try_err` in `test/common.sh` does, so tracing doesn't leak into assertions
- Pass `--no-use` with `set -- --no-use` before `\. ../../../nvm.sh`, not as an argument to `.`, which sh and dash don't support
- Test files must be executable (`npm run test:check-exec`), and their names must be valid on Windows (no `:`, `*`, `?`, `"`, `<`, `>`, `|`, or `\`)
- Define and use a `die()` function for test failures
- Register cleanup with `trap cleanup 0`, so it also runs when `die` exits; don't call `exit` in it, so the test keeps its exit status
- Mock external dependencies, including availability checks for mocked tools; don't depend on the host's node, network, or `~/.nvm`
- A test that can use the cache (including through `nvm install` or `nvm uninstall`) sets and exports `NVM_CACHE_DIR` to its own temporary directory, and removes it on exit
- New tests that modify files under `NVM_DIR` must use isolated fixtures or a test-local temporary `NVM_DIR`
- Shared platform-command mocks (`uname`, `pkg_info`, and similar) live in `test/mocks/`; a mock only one test uses can be a function or an executable stub in that test's temporary directory
- Captured remote data and derived outputs in `test/fast/Unit tests/mocks/` are only updated by `update_test_mocks.sh`; add new captures and derived outputs to that script

## Shell Environment Setup

### Supported Shells
- **bash** - Full feature support
- **zsh** - Full feature support
- **dash** - Basic POSIX support
- **sh** - Basic POSIX support
- **ksh** - Limited support (experimental)

### Installing Shell Environments

#### Ubuntu/Debian
```bash
sudo apt-get update
sudo apt-get install bash zsh dash ksh
# sh is typically provided by dash or bash and is available by default
```

#### macOS
```bash
# bash and zsh are available by default, bash is not the default shell for new user accounts
# Install other shells via Homebrew
brew install dash ksh
# For actual POSIX sh (not bash), install mksh which provides a true POSIX sh
brew install mksh
```

#### Manual Shell Testing
```bash
# Test in specific shell
bash -c "source nvm.sh && nvm --version"
zsh -c "source nvm.sh && nvm --version"
dash -c ". nvm.sh && nvm --version"
sh -c ". nvm.sh && nvm --version"          # On macOS: mksh -c ". nvm.sh && nvm --version"
ksh -c ". nvm.sh && nvm --version"
```

### Shell-Specific Considerations
- **bash**: macOS `sh` is Bash 3.2 in POSIX mode: a prefix assignment on a function call (`FOO=x nvm_fn`) persists after the call, and `[a-z]` matches uppercase letters in UTF-8 locales, so use `[[:lower:]]`
- **zsh**: Requires basically any non-default zsh option to be temporarily unset to restore POSIX compliance
- **dash**: Limited feature set, avoid bash-specific syntax. On arm64, dash 0.5.13.5 corrupts some non-ASCII bytes stored in variables; match stable ASCII diagnostic fragments when exact output is not under test
- **ksh**: Some features may not work, primarily for compatibility testing

## CI Environment Details

### GitHub Actions Workflows

#### `.github/workflows/tests.yml`
- Runs test suite across multiple shells and test suites
- Uses `script` command for proper TTY simulation
- Matrix strategy covers shell × test suite combinations
- Excludes install_script tests from non-bash shells

#### `.github/workflows/shellcheck.yml`
- Lints all shell scripts using shellcheck
- Tests against multiple shell targets (bash, sh, dash, ksh)
  - Note: zsh is not included due to [shellcheck limitations](https://github.com/koalaman/shellcheck/issues/809)
- Uses Homebrew to install latest shellcheck version

#### `.github/workflows/lint.yml`
- Runs additional linting and formatting checks
- Validates documentation and code style

### Travis CI (Legacy)
- Configured in `.travis.yml`
- Tests on multiple Ubuntu versions
- Installs shell environments via apt packages

### CI Test Execution
```bash
# Simulate CI environment locally
unset TRAVIS_BUILD_DIR  # Disable Travis-specific logic
unset GITHUB_ACTIONS    # Disable GitHub Actions logic
make test
```

## Setting Up shellcheck Locally

### Installation

#### macOS (Homebrew)
```bash
brew install shellcheck
```

#### Ubuntu/Debian
```bash
sudo apt-get install shellcheck
```

#### From Source
```bash
# Download from https://github.com/koalaman/shellcheck/releases
wget https://github.com/koalaman/shellcheck/releases/download/latest/shellcheck-latest.linux.x86_64.tar.xz
tar -xf shellcheck-latest.linux.x86_64.tar.xz
sudo cp shellcheck-latest/shellcheck /usr/local/bin/
```

### Usage

#### Lint Main Files
```bash
shellcheck -s bash nvm.sh
shellcheck -s bash install.sh
shellcheck -s bash nvm-exec
shellcheck -s bash bash_completion
```

#### Lint Across Shell Types
```bash
shellcheck -s sh nvm.sh      # POSIX sh
shellcheck -s bash nvm.sh    # Bash extensions
shellcheck -s dash nvm.sh    # Dash compatibility
shellcheck -s ksh nvm.sh     # Ksh compatibility
```

#### Common shellcheck Directives in nvm
- `# shellcheck disable=SC2039` - Allow bash extensions in POSIX mode
- `# shellcheck disable=SC2016` - Allow literal `$` in single quotes
- `# shellcheck disable=SC2001` - Allow sed usage instead of parameter expansion
- `# shellcheck disable=SC3043` - Allow `local` keyword (bash extension)

### Fixing shellcheck Issues
1. **Quoting**: Always quote variables: `"${VAR}"` instead of `$VAR`
2. **POSIX compliance**: Avoid bash-specific features in portable sections
3. **Array usage**: Use `set --` for positional parameters instead of arrays, which are not supported in POSIX
4. **Local variables**: Declared with `local FOO` and then initialized on the next line (the latter is for ksh support)

## Development Best Practices

### Commit Organization
- Keep each commit focused on one clear, specific purpose; put independent changes in separate commits with their corresponding tests

### Code Style
- Use 2-space indentation
- Preserve existing file modes unless changing them is intentional
- Follow POSIX shell guidelines for portability
- Prefix internal functions with `nvm_`
- Use `nvm_echo` instead of `echo` for output
- Use `nvm_err` for error messages
- Reuse existing helpers instead of adding near-duplicates; don't add an abstraction for a single caller
- Select distinct behavior modes in shared helpers explicitly, not by incidental argument counts
- When adding or removing a function in `nvm.sh`, update the `unset -f` list in `nvm unload`

### Compatibility
- Test changes across all supported shells
- Avoid bash-specific features in core functionality
- Use `nvm_is_zsh` to check when zsh-specific behavior is needed
- Apply a fix to every path with the same logic, such as both the fresh-install and already-installed paths of `nvm install`
- Once a selector (an alias, `--lts`, or a partial version) is resolved to a version, use that version as-is; don't resolve it again, since an alias can have the same name as a version. To check whether two selectors mean the same version, compare what they resolve to
- Recheck mutable shared state after acquiring a lock, before acting on observations made before acquisition
- Leave the caller's shell as it was: options, traps, working directory, and variables (use `local`)
- Don't let a later success overwrite an earlier failure's exit code, and report work that was only partly done
- Treat user-supplied values literally: quote them in `case` patterns, and use `grep -F`, unless pattern matching is intended
- Match the consuming tool's parsing rules for the configuration fields being inspected
- Pass variable grep patterns with `-e "$pattern"` so a leading `-` isn't parsed as an option
- Account for differences between GNU, BSD, and busybox utilities (`sed -i`, `find`, `mktemp`, `xargs` quoting)
- Only run a platform-specific probe on the platform it applies to
- Keep `nvm --help`, bash completion, and the README in sync with command changes
- Make diagnostics describe what actually happened; identify the failed nvm operation when underlying tool errors alone are insufficient
- Mock external dependencies in tests

### Performance
- Cache expensive operations (like remote version lists)
- Use local variables to avoid scope pollution
- Minimize subprocess calls where possible
- Implement lazy loading for optional features
- Measure shell startup and `nvm use` before and after a change meant to speed them up, and weigh the gain against the added complexity

### Debugging
- Use `nvm debug` command for environment information
- Enable verbose output with `set -x` during development
- Test with `NVM_DEBUG=1` environment variable
- Check the directory printed by `nvm cache dir` for cached data issues

## Common Gotchas

1. **PATH modification**: nvm modifies PATH extensively; be careful with restoration
2. **Shell sourcing**: nvm must be sourced, not executed as a script
3. **Version resolution**: Aliases, partial versions, and special keywords interact complexly
4. **Platform differences**: Handle differences between Linux, macOS, and other Unix systems
5. **Network dependencies**: Many operations require internet access for version lists
6. **Concurrent access**: Multiple shells can conflict when installing versions simultaneously

## Windows Support

nvm works on Windows via several compatibility layers:

### WSL2 (Windows Subsystem for Linux)
- Full nvm functionality available
- **Important**: Ensure you're using WSL2, not WSL1 - see [Microsoft's WSL2 installation guide](https://docs.microsoft.com/en-us/windows/wsl/install) for up-to-date instructions
- Install Ubuntu or other Linux distribution from Microsoft Store
- Follow Linux installation instructions within WSL2

### Cygwin
- POSIX-compatible environment for Windows
- Download Cygwin from [cygwin.com](https://www.cygwin.com/install.html) and run the installer
- During installation, include these packages: bash, curl, git, tar, and wget
- May require additional PATH configuration

### Git Bash (MSYS2)
- Comes with Git for Windows
- Limited functionality compared to full Linux environment
- Some features may not work due to path translation issues, including:
  - Binary extraction paths may be incorrectly translated
  - Symlink creation may fail
  - Some shell-specific features may behave differently
  - File permissions handling differs from Unix systems

### Setup Instructions for Windows

#### WSL2 (recommended)
1. Install WSL2 using the official Microsoft guide: https://docs.microsoft.com/en-us/windows/wsl/install
2. Install Ubuntu or preferred Linux distribution from Microsoft Store
3. Follow standard Linux installation within WSL2

#### Git Bash
1. Install Git for Windows (includes Git Bash) from https://git-scm.com/download/win
2. Open Git Bash terminal
3. Run nvm installation script

#### Cygwin
1. Download and install Cygwin from https://www.cygwin.com/install.html
2. Include bash, curl, git, tar, and wget packages during installation
3. Run nvm installation in Cygwin terminal

This guide should help AI coding agents understand the nvm codebase structure, testing procedures, and development environment setup requirements.
