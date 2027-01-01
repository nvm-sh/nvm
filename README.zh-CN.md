<a href="https://github.com/nvm-sh/logos">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nvm-sh/logos/HEAD/nvm-logo-white.svg" />
    <img src="https://raw.githubusercontent.com/nvm-sh/logos/HEAD/nvm-logo-color.svg" height="50" alt="nvm project logo" />
  </picture>
</a>

[English](./README.md) | 简体中文

# Node Version Manager [![Tests](https://github.com/nvm-sh/nvm/actions/workflows/tests-fast.yml/badge.svg?branch=master)][3] [![nvm version](https://img.shields.io/badge/version-v0.42.0-yellow.svg)][4] [![CII Best Practices](https://bestpractices.dev/projects/684/badge)](https://bestpractices.dev/projects/684)

<!-- 要更新此目录，请确保已运行 `npm install`，然后运行 `npm run doctoc` -->
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## 目录

- [简介](#intro)
- [关于](#about)
- [安装与更新](#installing-and-updating)
  - [安装与更新脚本](#install--update-script)
    - [补充说明](#additional-notes)
    - [在 Docker 中安装](#installing-in-docker)
      - [在 Docker 中安装以用于 CI/CD 任务](#installing-in-docker-for-cicd-jobs)
    - [Linux 故障排查](#troubleshooting-on-linux)
    - [macOS 故障排查](#troubleshooting-on-macos)
    - [Ansible](#ansible)
  - [验证安装](#verify-installation)
  - [重要说明](#important-notes)
  - [通过 Git 安装](#git-install)
  - [手动安装](#manual-install)
  - [手动升级](#manual-upgrade)
- [用法](#usage)
  - [长期支持（LTS）](#long-term-support)
  - [版本类别](#version-categories)
  - [安装时迁移全局包](#migrating-global-packages-while-installing)
  - [在已安装版本之间迁移全局包](#migrating-global-packages-between-installed-versions)
  - [离线安装](#offline-install)
  - [安装时从文件安装默认的全局包](#default-global-packages-from-file-while-installing)
  - [io.js](#iojs)
  - [系统自带的 Node 版本](#system-version-of-node)
  - [列出版本](#listing-versions)
  - [清理旧版本](#pruning-old-versions)
  - [设置自定义颜色](#setting-custom-colors)
    - [持久化自定义颜色](#persisting-custom-colors)
    - [关闭彩色输出](#suppressing-colorized-output)
  - [恢复 PATH](#restoring-path)
  - [设置默认 Node 版本](#set-default-node-version)
  - [使用 Node 二进制文件的镜像](#use-a-mirror-of-node-binaries)
    - [向镜像传递 Authorization 请求头](#pass-authorization-header-to-mirror)
  - [没有官方二进制文件的平台](#platforms-without-official-binaries)
  - [.nvmrc](#nvmrc)
  - [更深入的 Shell 集成](#deeper-shell-integration)
    - [在进入含 `.nvmrc` 文件的目录时自动调用 `nvm use`](#calling-nvm-use-automatically-in-a-directory-with-a-nvmrc-file)
      - [bash](#bash)
      - [zsh](#zsh)
      - [fish](#fish)
- [运行测试](#running-tests)
- [环境变量](#environment-variables)
- [Bash 补全](#bash-completion)
  - [用法](#usage-1)
- [兼容性问题](#compatibility-issues)
- [在 Alpine Linux 上安装 nvm](#installing-nvm-on-alpine-linux)
  - [Alpine Linux 3.13+](#alpine-linux-313)
  - [Alpine Linux 3.5 - 3.12](#alpine-linux-35---312)
- [卸载 / 移除](#uninstalling--removal)
  - [手动卸载](#manual-uninstall)
- [用于开发环境的 Docker 镜像](#docker-for-development-environment)
- [常见问题](#problems)
- [macOS 故障排查](#macos-troubleshooting)
- [WSL 故障排查](#wsl-troubleshooting)
- [维护者](#maintainers)
- [项目支持](#project-support)
- [企业支持](#enterprise-support)
- [许可证](#license)
- [版权声明](#copyright-notice)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<a id="intro"></a>
## 简介

`nvm` 让你可以通过命令行快速安装和使用不同版本的 [node](https://nodejs.org)。

**示例：**
```sh
$ nvm install 24
Now using node v24.14.0 (npm v11.9.0)
$ node -v
v24.14.0
$ nvm use 22
Now using node v22.22.1 (npm v10.9.4)
$ node -v
v22.22.1
$ nvm use 20
Now using node v20.20.1 (npm v10.8.2)
$ node -v
v20.20.1
```

就是这么简单！

<a id="about"></a>
## 关于
nvm 是 [node.js](https://nodejs.org/en/) 的版本管理器，按用户安装、按 Shell 调用。`nvm` 适用于任何兼容 POSIX 的 Shell（sh、[dash](https://git.kernel.org/pub/scm/utils/dash/dash.git)、[ksh](https://github.com/ksh93/ksh)、[zsh](https://www.zsh.org)、[bash](https://www.gnu.org/software/bash/)），尤其支持以下平台：Unix、[macOS](https://www.apple.com/macos/) 以及 [Windows WSL](https://github.com/nvm-sh/nvm#important-notes)。

<a id="installation-and-update"></a>
<a id="installing-and-updating"></a>
<a id="install-script"></a>
<a id="install--update-script"></a>
## 安装与更新

### 安装与更新脚本

要**安装**或**更新** nvm，请运行[安装脚本][2]。你可以手动下载并运行该脚本，也可以使用下面的 [cURL](https://curl.se) 或 [Wget](https://www.gnu.org/software/wget/) 命令：
```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
```
```sh
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
```

运行上述任一命令都会下载脚本并执行。该脚本会把 nvm 仓库克隆到 `~/.nvm`，并尝试将下面代码片段中的加载行添加到合适的配置文件中（`~/.bashrc`、`~/.bash_profile`、`~/.bash_login`、`~/.zshrc` 或 `~/.profile`）。如果你发现安装脚本更新了错误的配置文件，请设置环境变量 `$PROFILE` 为正确配置文件的路径，然后重新运行安装脚本。

<a id="profile_snippet"></a>
```sh
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```

<a id="additional-notes"></a>
#### 补充说明

- 如果设置了环境变量 `$XDG_CONFIG_HOME`，`nvm` 的文件会被放到该目录下。

- 你可以在上述脚本末尾添加 `--no-use`，推迟到手动执行 [`use`](#usage) 时才启用 `nvm`：

```sh
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" --no-use # This loads nvm, without auto-using the default version
```

- 你可以使用 `NVM_SOURCE`、`NVM_DIR`、`PROFILE` 和 `NODE_VERSION` 变量自定义安装来源、目录、配置文件和版本。
如果使用自定义安装目录，请先创建该目录再运行安装程序，且 `NVM_DIR` 末尾不要带斜杠。
例如：`curl ... | NVM_DIR="/path/to/nvm" bash`。

- 安装程序可以使用 [`git`](https://git-scm.com/)、`curl` 或 `wget` 中任意一个可用的工具来下载 `nvm`。

- 如果你不希望安装程序修改 Shell 配置（例如你已通过 [zsh nvm 插件](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/nvm) 获得补全），可以在运行 `install.sh` 前设置 `PROFILE=/dev/null`。下面是实现该效果的一行命令：`PROFILE=/dev/null bash -c 'curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash'`

<a id="installing-in-docker"></a>
#### 在 Docker 中安装

当以非交互方式调用 bash 时（例如在 [Docker](https://www.docker.com) 容器中），不会加载任何常规配置文件。要像平常一样使用 `nvm`、`node` 和 [`npm`](https://www.npmjs.com)，可以指定特殊的 `BASH_ENV` 变量，bash 在非交互调用时会加载它。

```Dockerfile
# Use bash for the shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Create a script file sourced by both interactive and non-interactive bash shells
ENV BASH_ENV="${HOME:-/root}/.bash_env"
RUN touch "${BASH_ENV}"
RUN echo '. "${BASH_ENV}"' >> ~/.bashrc

# Download and install nvm
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | PROFILE="${BASH_ENV}" bash
RUN echo node > .nvmrc
RUN nvm install
```

<a id="installing-in-docker-for-cicd-jobs"></a>
##### 在 Docker 中安装以用于 CI/CD 任务

更稳健，适用于 CI/CD 任务，可在交互式和非交互式容器中运行。
参见 https://github.com/nvm-sh/nvm/issues/3531。

```Dockerfile
FROM ubuntu:latest
ARG NODE_VERSION=20

# install curl
RUN apt update && apt install curl -y

# install nvm
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash

# set env
ENV NVM_DIR="${HOME:-/root}/.nvm"

# install node
RUN bash -c "source $NVM_DIR/nvm.sh && nvm install $NODE_VERSION"

# set ENTRYPOINT for reloading nvm-environment
ENTRYPOINT ["bash", "-c", "source $NVM_DIR/nvm.sh && exec \"$@\"", "--"]

# set cmd to bash
CMD ["/bin/bash"]

```

此示例默认安装 Node.js 20.x.y。也可以通过 Docker 构建参数轻松覆盖版本：
```
docker build -t nvmimage --build-arg NODE_VERSION=19 .
```

镜像创建完成后，可以交互式启动容器并运行命令，例如：
```
docker run --rm -it nvmimage

root@0a6b5a237c14:/# nvm -v
0.42.0

root@0a6b5a237c14:/# node -v
v19.9.0

root@0a6b5a237c14:/# npm -v
9.6.3
```

非交互式示例：
```
user@host:/tmp/test $ docker run --rm -it nvmimage node -v
v19.9.0
user@host:/tmp/test $ docker run --rm -it nvmimage npm -v
9.6.3
```

<a id="troubleshooting-on-linux"></a>
#### Linux 故障排查

在 [Linux](https://www.kernel.org/) 上运行安装脚本后，如果出现 `nvm: command not found`，或输入 `command -v nvm` 后终端没有任何反馈，只需关闭当前终端、打开一个新终端，然后再次尝试验证。
或者，也可以在命令行针对不同 Shell 运行以下命令：

*bash*: `source ~/.bashrc`

*zsh*: `source ~/.zshrc`

*ksh*: `. ~/.profile`

这些命令应该能加载 `nvm` 命令。

<a id="troubleshooting-on-macos"></a>
#### macOS 故障排查

自 OS X 10.9 起，`/usr/bin/git` 由 [Xcode](https://developer.apple.com/xcode/) 命令行工具预置，这意味着我们无法正确检测 Git 是否已安装。运行安装脚本前需要手动安装 Xcode 命令行工具，否则安装会失败。（参见 [#1782](https://github.com/nvm-sh/nvm/issues/1782)）

如果运行安装脚本后出现 `nvm: command not found`，可能是以下原因之一：

  - 自 macOS 10.15 起，默认 Shell 是 `zsh`，nvm 会寻找 `.zshrc` 来更新，但系统默认没有该文件。用 `touch ~/.zshrc` 创建一个，然后重新运行安装脚本。

  - 如果你使用 bash（之前的默认 Shell），系统可能没有 `.bash_profile`、`.bash_login` 或 `.bashrc` 文件来设置命令。用 `touch ~/.bash_profile` 或 `touch ~/.bashrc` 创建其中一个，重新运行安装脚本，然后执行 `. ~/.bash_profile` 或 `. ~/.bashrc` 来加载 `nvm` 命令。

  - 你之前使用 `bash`，但安装了 `zsh`。你需要手动把[这些行](#manual-install)添加到 `~/.zshrc`，然后运行 `. ~/.zshrc`。

  - 你可能需要重启终端实例，或运行 `. ~/.nvm/nvm.sh`。重启终端／打开新标签页或窗口，或者执行 source 命令都会加载该命令和新的配置。

  - 如果以上方法都不奏效，你可能需要重启终端实例。试着在终端中打开一个新标签页／窗口后重试。

如果上述方法仍不能解决问题，可以尝试以下做法：

  - 如果你使用 bash，可能是你的 `.bash_profile`（或 `~/.bash_login`、`~/.profile`）没有正确加载 `~/.bashrc`。可以通过添加 `source ~/<你的配置文件>` 来修复，或执行下一步。

  - 尝试把[安装部分的加载片段](#profile_snippet)（用于找到正确的 nvm 目录并加载 nvm）添加到你常用的配置文件（`~/.bash_profile`、`~/.bash_login`、`~/.zshrc`、`~/.profile` 或 `~/.bashrc`）中。

  - 有关此问题的更多信息和可能的解决方法，请[参见这里](https://github.com/nvm-sh/nvm/issues/576)

**注意** 对于搭载 Apple Silicon 芯片的 Mac，Node 从 v16.0.0 开始提供 **arm64** 架构的 Darwin 安装包，并从 v14.17.0 开始提供源码编译的实验性 **arm64** 支持。如果使用 `nvm` 安装 Node 时遇到问题，建议升级到这些版本或更高版本。

<a id="ansible"></a>
#### Ansible

可以使用如下任务：

```yaml
- name: Install nvm
  ansible.builtin.shell: >
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
  args:
    creates: "{{ ansible_facts.env.HOME }}/.nvm/nvm.sh"
```

<a id="verify-installation"></a>
### 验证安装

要验证 nvm 是否已安装，请执行：

```sh
command -v nvm
```

如果安装成功，应输出 `nvm`。请注意 `which nvm` 不起作用，因为 `nvm` 是经 source 加载的 Shell 函数，而非可执行二进制文件。

**注意：** 在 Linux 上，运行安装脚本后，如果出现 `nvm: command not found`，或输入 `command -v nvm` 后终端没有任何反馈，只需关闭当前终端、打开一个新终端，然后再次尝试验证。

<a id="important-notes"></a>
### 重要说明

如果你使用的系统没有预编译二进制包，即需要从源码安装 node 或 [io.js](https://iojs.org)，需要确保系统装有 C++ 编译器。在 OS X 上 Xcode 即可；在基于 [Debian](https://www.debian.org)/[Ubuntu](https://ubuntu.com) 的 GNU/Linux 上，需要 `build-essential` 和 `libssl-dev` 软件包。

**注意：** `nvm` 在某些情况下也支持 Windows。视 WSL 版本而定，它应该可以通过 WSL（Windows Subsystem for Linux）工作，也可能适用于 [Git Bash](https://gitforwindows.org/)（[MSYS](https://www.msys2.org/)）或 [Cygwin](https://cygwin.com)。除此之外，Windows 下有一些替代方案，但它们既不受我们支持，也不是由我们开发：

  - [nvm-windows](https://github.com/coreybutler/nvm-windows)
  - [nodist](https://github.com/marcelklehr/nodist)
  - [nvs](https://github.com/jasongin/nvs)

**注意：** 使用 Cygwin 时，请通过 [Cygwin 的安装程序](https://cygwin.com/install.html)安装 `curl` 包。在 Cygwin 终端中运行 `command -v curl`，确保它指向 Cygwin 的 `curl`（例如 `/usr/bin/curl`），而不是 Windows 可执行文件。Windows 版 `curl` 可能无法将下载内容写入 Cygwin 路径（参见 [#2515](https://github.com/nvm-sh/nvm/issues/2515)）。

**注意：** `nvm` 也不支持 [Fish]（参见 [#303](https://github.com/nvm-sh/nvm/issues/303)）。有一些替代方案，但它们既不受我们支持，也不是由我们开发：

  - [bass](https://github.com/edc/bass) 让你可以在 fish shell 中使用为 Bash 编写的工具
  - [fast-nvm-fish](https://github.com/brigand/fast-nvm-fish) 只支持版本号（不支持别名），但不会明显拖慢 Shell 启动
  - [plugin-nvm](https://github.com/derekstavis/plugin-nvm) —— [Oh My Fish](https://github.com/oh-my-fish/oh-my-fish) 的插件，让 nvm 及其补全在 fish shell 中可用
  - [nvm.fish](https://github.com/jorgebucaran/nvm.fish) —— 专为 Fish 打造的 Node.js 版本管理器
  - [fish-nvm](https://github.com/FabioAntunes/fish-nvm) —— 面向 fish 的 nvm 包装器，将加载 nvm 延迟到实际使用时

**注意：** 我们在 [FreeBSD](https://www.freebsd.org) 上仍存在一些问题，因为 FreeBSD 没有官方预编译二进制文件，从源码编译可能需要[补丁](https://www.freshports.org/www/node/files/patch-deps_v8_src_base_platform_platform-posix.cc)；参见以下议题：

  - [[#900] [Bug] node on FreeBSD may need to be patched](https://github.com/nvm-sh/nvm/issues/900)
  - [nodejs/node#3716](https://github.com/nodejs/node/issues/3716)

**注意：** 在 OS X 上，如果你没有安装 Xcode，也不想下载约 4.3GB 的安装包，可以只安装 `Command Line Tools`。可以参考这篇博客了解具体做法：

  - [How to Install Command Line Tools in OS X Mavericks & Yosemite (Without Xcode)](https://osxdaily.com/2014/02/12/install-command-line-tools-mac-os-x/)

**注意：** 在 OS X 上，如果你安装过（或仍装有）“系统”版 Node，并希望全局安装模块，请注意：

  - 使用 `nvm` 时，用 `npm -g` 全局安装模块**不需要** `sudo`，因此不要执行 `sudo npm install -g grunt`，而应执行 `npm install -g grunt`
  - 如果你有 `~/.npmrc` 文件，请确保其中不含任何 `prefix` 设置（与 `nvm` 不兼容）
  - 你（或许不该）保留之前的“系统”版 Node，但 `nvm` 仅对安装 nvm 的那个用户账户可用。这可能导致版本不一致：其他用户使用 `/usr/local/lib/node_modules/*`，而你的账户使用 `~/.nvm/versions/node/vX.X.X/lib/node_modules/*`

不支持通过 [Homebrew](https://brew.sh) 安装。如果你在使用 Homebrew 安装的 `nvm` 时遇到问题，请先 `brew uninstall` 卸载它，再按下面的说明安装，然后再提交 issue。

**注意：** 如果你使用 `zsh`，可以很方便地将 `nvm` 作为 zsh 插件安装。安装 [`zsh-nvm`](https://github.com/lukechilds/zsh-nvm) 并运行 `nvm upgrade` 进行升级（可以[设置](https://github.com/lukechilds/zsh-nvm#auto-use) `NVM_AUTO_USE=true`，让它自动检测并使用 `.nvmrc` 文件）。

**注意：** 低于 v1.7 的 Git 版本通过 https 协议从 [GitHub](https://github.com) 克隆 `nvm` 源码时可能遇到问题；v1.6 之前的 Git 行为也有所不同，且早于 [v1.17.10](https://github.com/git/git/commit/5a7d5b683f869d3e3884a89775241afa515da9e7) 的 Git 无法克隆标签，因此最低要求的 Git 版本是 v1.7.10。如果你对这里提到的问题感兴趣，请参阅 GitHub 的 [HTTPS 克隆错误](https://help.github.com/articles/https-cloning-errors/)文章。

<a id="git-install"></a>
### 通过 Git 安装

如果你已安装 `git`（需要 git v1.7.10+）：

1. 在用户主目录根路径下克隆此仓库
    - 在任意位置执行 `cd ~/`，然后执行 `git clone https://github.com/nvm-sh/nvm.git .nvm`
1. 执行 `cd ~/.nvm`，并用 `git checkout v0.42.0` 检出最新版本
1. 在 Shell 中加载以激活 `nvm`：`. ./nvm.sh`

现在把下面几行添加到 `~/.bashrc`、`~/.profile` 或 `~/.zshrc`，以便登录时自动加载：
（你可能需要添加到上述文件中的多个文件里）

```sh
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```

<a id="manual-install"></a>
### 手动安装

要完全手动安装，请执行以下行，先把 `nvm` 仓库克隆到 `$HOME/.nvm`，然后加载 `nvm`：

```sh
export NVM_DIR="$HOME/.nvm" && (
  git clone https://github.com/nvm-sh/nvm.git "$NVM_DIR"
  cd "$NVM_DIR"
  git checkout `git describe --abbrev=0 --tags --match "v[0-9]*" $(git rev-list --tags --max-count=1)`
) && \. "$NVM_DIR/nvm.sh"
```

现在把下面几行添加到 `~/.bashrc`、`~/.profile` 或 `~/.zshrc`，以便登录时自动加载：
（你可能需要添加到上述文件中的多个文件里）

```sh
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```

<a id="manual-upgrade"></a>
### 手动升级

使用 `git` 手动升级（需要 git v1.7.10+）：

1. 切换到 `$NVM_DIR`
1. 拉取最新更改
1. 检出最新版本
1. 激活新版本

```sh
(
  cd "$NVM_DIR"
  git fetch --tags origin
  git checkout `git describe --abbrev=0 --tags --match "v[0-9]*" $(git rev-list --tags --max-count=1)`
) && \. "$NVM_DIR/nvm.sh"
```

<a id="usage"></a>
## 用法

要下载、编译并安装最新版 node，执行：

```sh
nvm install node # "node" is an alias for the latest version
```

要安装指定版本的 node：

```sh
nvm install 22.11.0 # or 24.0.0, etc
```

要设置别名：

```sh
nvm alias my_alias v22.11.0
```
请确保别名中不含空格或斜杠。

安装成功的第一个版本会成为默认版本。新 Shell 启动时将使用默认版本的 node（例如 `nvm alias default`）。

可以使用 `ls-remote` 列出可用版本：

```sh
nvm ls-remote
```

要隐藏低于某个版本的版本，可使用 `--min=`，或把同类的版本设置给 `NVM_MIN`（例如在 Shell 配置文件中）；`--min=` 会覆盖 `NVM_MIN`。`nvm install` 和 `nvm version-remote` 也接受该参数，并且不会选择低于该阈值的版本，而是报错：

```sh
nvm ls-remote --min=20
nvm ls-remote --only=lts --min=v18.2
```

当没有指定版本或 `--lts` 过滤条件时，列表还会标出 `node` 别名将安装的版本，以及你的自定义别名所指向的每个版本。每类标注总是从同一列开始，因此可以用 `cut -c` 等工具对输出进行切片：

```
        v20.9.0   (Latest LTS: Iron)                        (Aliases: work)
        v21.0.0
        v21.1.0
        v21.2.0                            (Latest: node)   (Aliases: default)
```

然后在任意新 Shell 中直接使用已安装的版本：

```sh
nvm use node
```

或者只运行它：

```sh
nvm run node --version
```

或者，在子 Shell 中用指定版本的 node 运行任意命令：

```sh
nvm exec 22.11 node --version
```

你还可以获取该版本可执行文件的安装路径：

```sh
nvm which 22.11
```

在 `nvm install`、`nvm use`、`nvm run`、`nvm exec`、`nvm which` 等命令中，可以用以下特殊默认别名代替 `"22"`、`"24.0"` 或 `"22.11.0"` 这类版本指针：

  - `node`：安装 [`node`](https://nodejs.org/en/) 的最新版本
  - `iojs`：安装 [`io.js`](https://iojs.org/en/) 的最新版本
  - `stable`：此别名已弃用，仅真正适用于 `node` `v0.12` 及更早版本。目前它是 `node` 的别名。
  - `unstable`：此别名指向 `node` `v0.11` —— 最后一个“不稳定”的 Node 版本；1.0 之后所有 Node 版本都是稳定的。（在 [SemVer](https://semver.org) 中，版本号表达的是破坏性变更，而非稳定性。）
  - `current`：当前 Shell 中激活的版本（即 `node` 通过 `$PATH` 解析到的版本）。它**不受** `.nvmrc` 影响。当你需要显式引用当前激活版本时很有用——例如无论是否存在 `.nvmrc` 文件，`nvm which current` 始终打印当前激活 `node` 的路径。

<a id="long-term-support"></a>
### 长期支持（LTS）

Node 有[长期支持（LTS）计划表](https://github.com/nodejs/Release#release-schedule)。你可以在别名和 `.nvmrc` 文件中用 `lts/*` 表示最新 LTS 版本，用 `lts/argon` 表示 "argon" 系列的 LTS 版本，例如。此外，以下命令支持 LTS 参数：

  - `nvm install --lts` / `nvm install --lts=argon` / `nvm install 'lts/*'` / `nvm install lts/argon`
  - `nvm uninstall --lts` / `nvm uninstall --lts=argon` / `nvm uninstall 'lts/*'` / `nvm uninstall lts/argon`
  - `nvm use --lts` / `nvm use --lts=argon` / `nvm use 'lts/*'` / `nvm use lts/argon`
  - `nvm exec --lts` / `nvm exec --lts=argon` / `nvm exec 'lts/*'` / `nvm exec lts/argon`
  - `nvm run --lts` / `nvm run --lts=argon` / `nvm run 'lts/*'` / `nvm run lts/argon`
  - `nvm ls-remote --lts` / `nvm ls-remote --lts=argon` `nvm ls-remote 'lts/*'` / `nvm ls-remote lts/argon`
  - `nvm version-remote --lts` / `nvm version-remote --lts=argon` / `nvm version-remote 'lts/*'` / `nvm version-remote lts/argon`

每当本地 `nvm` 连接到 https://nodejs.org 时，都会为所有可用的 LTS 系列重新创建相应的本地别名。这些别名（存储在 `$NVM_DIR/alias/lts` 下）由 `nvm` 管理，不应手动修改、删除或新建——你的改动会被覆盖，而且擅自改动这些文件引发的问题很可能不会得到支持。

要安装最新的 LTS 版本并迁移已有的已安装包，请使用：

```sh
nvm install --reinstall-packages-from=current 'lts/*'
```

<a id="version-categories"></a>
### 版本类别

每个 Node 版本都恰好属于以下类别之一：

  - `alpha`：Alpha 预发布版，如 `v27.0.0-alpha.1.0.0`，先于某个主版本的首次正式发布
  - `lts`：在镜像的 `index.tab` 中标记为 LTS 的版本
  - `non-lts`：其他任何 Node 版本
  - `iojs`：来自 io.js 镜像的任何 io.js 版本

默认情况下，`nvm` 从除 `alpha` 外的所有类别中选择版本，因此 `nvm install node`、`nvm install 27` 和 `nvm ls-remote` 都不会选取或显示 Alpha 版本。每个选择或列出版本的命令都接受 `--only=`，后接逗号分隔的类别列表以替代默认选择；只有包含 `alpha` 时才会选中 Alpha 版本（即使给出精确版本号）：

```sh
nvm ls-remote --only=alpha
nvm install --only=alpha 27
nvm use --only=alpha,lts,non-lts 27.0.0-alpha.1.0.0
```

要更改默认选择，可将同样的列表赋给 `NVM_ONLY`（例如在 Shell 配置文件中）；`--only=` 会覆盖它。LTS 选择（`--lts`、`--lts=<name>` 或 `lts/` 形式的版本）通过匹配的 `lts/` 别名选版本，因此只会选中 LTS 版本，且不能与排除 `lts` 的 `--only=` 组合使用。

别名中也可以存储 `--only=`，因此 `nvm alias default --only=alpha node` 会让包含 Alpha 在内的最新已安装 Node 版本成为默认版本。

区分已安装的 `lts` 与 `non-lts` 版本，依赖 `nvm` 每次下载可用版本列表时记录的 LTS 状态；如果从未下载过，第一个需要该信息的命令会先下载一次列表。

<a id="migrating-global-packages-while-installing"></a>
### 安装时迁移全局包

如果要安装一个新版本的 Node.js，并把之前版本的 npm 包迁移过去：

```sh
nvm install --reinstall-packages-from=node node
```

这会先用 `nvm version node` 确定要迁移包的当前版本，然后从远程服务器解析并下载要安装的新版本，最后运行 `nvm reinstall-packages` 把之前版本 Node 中的 npm 包重新安装到新版本。

也可以像这样从指定版本的 Node 安装并迁移 npm 包：

```sh
nvm install --reinstall-packages-from=5 6
nvm install --reinstall-packages-from=iojs v4.2
```

请注意，重新安装包**明确不会更新 npm 版本**——这是为了避免 npm 被意外升级到与新 Node 版本不兼容的版本。

若要同时更新 npm，请添加 `--latest-npm` 标志，例如：

```sh
nvm install --reinstall-packages-from=default --latest-npm 'lts/*'
```

或者，你可以随时运行以下命令，在当前 Node 版本上获取受支持的最新 npm 版本：
```sh
nvm install-latest-npm
```

如果你已经遇到类似 "npm does not support Node.js" 的错误，需要：(1) 回退到之前的 Node 版本（`nvm ls` 后执行 `nvm use <ls 中最近可用的版本>`），(2) 删除新创建的出错版本（`nvm uninstall <ls 中出错的 Node 版本>`），然后 (3) 带上 `--latest-npm` 标志重新运行 `nvm install`。

<a id="migrating-global-packages-between-installed-versions"></a>
### 在已安装版本之间迁移全局包

`--reinstall-packages-from` 与 `nvm install` 绑定。若要在**已经安装**的版本之间迁移全局 npm 包，而不（重新）安装任何 Node 版本，可以先 `nvm use` 目标版本，再以独立命令运行 `nvm reinstall-packages`，并指向要**从中复制**的版本：

```sh
nvm use 22.22.2
nvm reinstall-packages 22.20.0
```

这会把 `22.20.0` 中的所有全局包重新安装到当前激活的版本（`22.22.2`）。与 `--reinstall-packages-from` 一样，npm 版本本身不会改变。

npm 不会记录全局包的安装来源，因此这两个命令都会按照配置的 npm registry 按包名和版本重新安装每个全局包，并只重新链接通过 `npm link` 链接的包。从 tarball、git URL 或其他 registry 安装的全局包，会改为从你配置的 registry 按名称获取；如果其他人也在该 registry 发布了同名同版本的包，安装的将是他们的包。请避免使用未发布到你所配置 registry 的全局包。

<a id="offline-install"></a>
### 离线安装

如果你之前下载过某个 Node 版本（或它仍在缓存中），可以使用 `--offline` 标志在完全无网络的情况下安装：

```sh
nvm install --offline 22.11.0
```

该命令仅使用本地已安装版本和已缓存的下载内容来解析版本，不会尝试下载任何东西。这适用于隔离网络环境、飞机上，或希望避免网络延迟的场景。

只有在校验和验证通过后，下载内容才会被加入缓存（`$NVM_DIR/.cache`，若设置了 [`$NVM_CACHE_DIR`](#environment-variables) 则使用该目录）。`--offline` 不会再次验证缓存归档，因此通过其他方式放入缓存的内容会被原样信任。

你可以将 `--offline` 与 `--lts` 组合，安装缓存中最新的 LTS 版本（前提是之前已通过 `nvm ls-remote --lts` 填充过 LTS 别名）：

```sh
nvm install --offline --lts
```

<a id="default-global-packages-from-file-while-installing"></a>
### 安装时从文件安装默认的全局包

如果你有一份每次安装新版本时都希望安装的默认包列表，我们也支持——只需将包名逐行写入 `$NVM_DIR/default-packages` 文件即可。可以填写 npm 在命令行中能接受的任何包参数。

```sh
# $NVM_DIR/default-packages

rimraf
object-inspect@1.0.2
stevemao/left-pad
```

<a id="iojs"></a>
### io.js

> [!WARNING]
> io.js 是 [Node.js 的一个分支](https://en.wikipedia.org/wiki/Node.js#History)，创建于 2014 年，并于 2015 年合并回 Node.js。io.js 发布了 v1、v2、v3 版本线；合并之后，node.js 从 v4 开始发布。

如果要安装 io.js：

```sh
nvm install iojs
```

如果要安装新版 io.js 并从旧版本迁移 npm 包：

```sh
nvm install --reinstall-packages-from=iojs iojs
```

前面针对 Node 迁移 npm 包的准则同样适用于 io.js。

<a id="system-version-of-node"></a>
### 系统自带的 Node 版本

如果要使用系统安装的 Node 版本，可以使用特殊默认别名 `system`：

```sh
nvm use system
nvm run system --version
```

<a id="listing-versions"></a>
### 列出版本

查看已安装的版本：

```sh
nvm ls
```

查看可安装的版本：

```sh
nvm ls-remote
```

<a id="pruning-old-versions"></a>
### 清理旧版本

要清理陈旧、不再使用的 Node.js 版本，请使用 `nvm prune`：

```sh
nvm prune
```

它会卸载每个主版本组中除最新版本以外的所有已安装版本（`v0.x` 按每个次版本组保留，例如如果你有 `v16.1.0` 和 `v16.2.0`，将保留 `v16.2.0`），然后展示将要删除的内容，并在删除前请求确认。

- **安全性**：当前激活的版本，以及任何别名（包括 `default`）指向的版本，**绝不会**被删除，即使它们不是所属组中的最新版本。
- **`.nvmrc` 文件**：`nvm prune` 无法知道项目的 `.nvmrc` 文件需要哪些版本，因此可能会删除其中之一；建议先用 `--dry-run` 预览。
- **确认**：`nvm prune` 会列出将要删除的版本并在删除前请求确认。传入 `--force` 可跳过交互提示，例如用于脚本中。
- **全局模块**：如果要卸载的版本包含全局 npm 模块（内置的 `npm` 和 `corepack` 除外），`nvm prune` 会发出警告。
- **预览**：使用 `nvm prune --dry-run` 查看哪些版本会被删除，既不提示也不删除任何内容。
- **次版本保留**：使用 `nvm prune --minor` 按每个**次版本**组而非主版本组保留最新版本。
- **预发布版**：像 `v22.0.0-rc.1` 这样的预发布版，只有其对应的正式版 `v22.0.0` 已完整安装时才符合清理条件。通常的当前版本与别名保护仍然适用。只有当 [`$NVM_ONLY`](#version-categories) 包含 `alpha` 时才会考虑 Alpha 版本。

<a id="setting-custom-colors"></a>
### 设置自定义颜色

你可以设置五种用于显示版本和别名信息的颜色，它们会替换默认颜色。
初始颜色为：g b y r e

颜色代码：

    r/R = 红色 / 粗体红色

    g/G = 绿色 / 粗体绿色

    b/B = 蓝色 / 粗体蓝色

    c/C = 青色 / 粗体青色

    m/M = 品红色 / 粗体品红色

    y/Y = 黄色 / 粗体黄色

    k/K = 黑色 / 粗体黑色

    e/W = 浅灰 / 白色

```sh
nvm set-colors rgBcm
```

<a id="persisting-custom-colors"></a>
#### 持久化自定义颜色

如果希望退出 Shell 后自定义颜色仍然生效，请在 Shell 配置文件中导出 `NVM_COLORS` 变量。例如，若想使用青色、品红、绿色、粗体红和粗体黄，可添加以下行：

```sh
export NVM_COLORS='cmgRY'
```

<a id="suppressing-colorized-output"></a>
#### 关闭彩色输出

`nvm help`（或 `-h`、`--help`）、`nvm ls`、`nvm ls-remote` 和 `nvm alias` 通常输出彩色内容。可以使用 `--no-colors` 选项（或设置环境变量 `TERM=dumb`）禁用颜色：

```sh
nvm ls --no-colors
nvm help --no-colors
TERM=dumb nvm ls
```

<a id="restoring-path"></a>
### 恢复 PATH
要恢复 PATH，可以停用 nvm：

```sh
nvm deactivate
```

<a id="set-default-node-version"></a>
### 设置默认 Node 版本
要设置在任何新 Shell 中使用的默认 Node 版本，请使用 `default` 别名：

```sh
nvm alias default node # this refers to the latest installed version of node
nvm alias default 22 # this refers to the latest installed v22.x version of node
nvm alias default 22.11  # this refers to the latest installed v22.11.x version of node
nvm alias default --lts node # this refers to the latest installed LTS version of node
nvm alias default --lts=jod 22 # this refers to the latest installed v22.x version of node from the "jod" LTS line
```

每次下载可用版本列表时，nvm 都会记录每个版本的 LTS 状态，因此 `--lts` 别名能够识别哪些已安装版本属于 LTS。

<a id="use-a-mirror-of-node-binaries"></a>
### 使用 Node 二进制文件的镜像
要使用 Node 二进制文件的镜像，请设置 `$NVM_NODEJS_ORG_MIRROR`：

```sh
export NVM_NODEJS_ORG_MIRROR=https://nodejs.org/dist
nvm install node

NVM_NODEJS_ORG_MIRROR=https://nodejs.org/dist nvm install 22.11
```

要使用 io.js 二进制文件的镜像，请设置 `$NVM_IOJS_ORG_MIRROR`：

```sh
export NVM_IOJS_ORG_MIRROR=https://iojs.org/dist
nvm install iojs-v1.0.3

NVM_IOJS_ORG_MIRROR=https://iojs.org/dist nvm install iojs-v1.0.3
```

某些平台和架构在默认镜像主机上根本没有二进制文件；参见[没有官方二进制文件的平台](#platforms-without-official-binaries)。

默认情况下，`nvm use` 不会创建 `current` 符号链接。把 `$NVM_SYMLINK_CURRENT` 设为 `"true"` 可启用此行为，这对某些 IDE 很有用。请注意，在启用该环境变量后，在多个 Shell 标签页中同时使用 `nvm` 可能引发竞态条件。

<a id="pass-authorization-header-to-mirror"></a>
#### 向镜像传递 Authorization 请求头
要向镜像 URL 传递 Authorization 请求头，请设置 `$NVM_AUTH_HEADER`

```sh
NVM_AUTH_HEADER="Bearer secret-token" nvm install node
```

该请求头只会随发往镜像下 URL 的请求发送，绝不会发送到其他主机。如果只设置了 `$NVM_NODEJS_ORG_MIRROR` 和 `$NVM_IOJS_ORG_MIRROR` 中的一个，则只有该镜像收到它；如果两者都设置了，则两者都会收到；如果都未设置，则默认镜像（`https://nodejs.org/dist` 和 `https://iojs.org/dist`）会收到。

nvm 优先使用的 `curl` 7.58.0 及更高版本，在镜像重定向到其他主机会丢弃该请求头。当只有 `wget` 可用时，nvm 仅在重定向保持同一来源（协议、主机和端口）时才让 GNU Wget 跟随重定向，否则会失败，因为 `wget` 也会把请求头发送到重定向目标；对于会把下载转交其他主机的镜像，请配合 `curl` 使用。其他 `wget` 实现（如 BusyBox 版）无法阻止跟随重定向，会把请求头发送到镜像重定向到的任何地方。

nvm 通过配置文件（对 GNU Wget 而言是一个私有临时文件，同时包含 `~/.wgetrc` 的副本）把请求头传给 `curl` 和 GNU Wget，而不是作为命令行参数，以免同一台机器上的其他用户读取到。其他 `wget` 实现（如 BusyBox 版）不读取配置文件，因此在多人共用的机器上，使用 `$NVM_AUTH_HEADER` 前请先安装 `curl`。

`$NVM_AUTH_HEADER` 是向镜像进行认证的推荐方式。直接在镜像 URL 中嵌入凭据（`https://user:password@host/...`）也可行，nvm 打印此类 URL 时会把凭据遮蔽为 `***@`。与请求头一样，此类 URL 也是通过配置文件传给 `curl`、通过标准输入传给 GNU Wget，而不是命令行参数；其他 `wget` 实现（如 BusyBox 版）只能把 URL 作为参数，因此在多人共用的机器上，往镜像 URL 中放凭据前请先安装 `curl`。

<a id="platforms-without-official-binaries"></a>
### 没有官方二进制文件的平台

nodejs.org 并非为 nvm 能检测到的所有平台和架构都发布二进制文件。在没有二进制文件的地方，`nvm install` 默认会回退为从源码编译，这很慢且需要 C++ 工具链（参见[重要说明](#important-notes)）；将 `$NVM_NO_SOURCE_FALLBACK` 设为 `1`，可让缺少二进制文件直接报错，而不是回退。

[unofficial-builds.nodejs.org](https://unofficial-builds.nodejs.org/download/release/)（[nodejs/unofficial-builds](https://github.com/nodejs/unofficial-builds)）为 Node.js 项目未官方支持的平台发布了二进制文件。要使用它们，将 [`$NVM_NODEJS_ORG_MIRROR`](#use-a-mirror-of-node-binaries) 指向该站点：

```sh
export NVM_NODEJS_ORG_MIRROR=https://unofficial-builds.nodejs.org/download/release
```

| 平台 | nodejs.org 上的二进制文件 | unofficial-builds 上的二进制文件 |
| --- | --- | --- |
| `freebsd`, `openbsd`（任意架构） | 无 | 无 |
| `sunos`（Solaris, illumos） | v13.x 及更早 | 无 |
| `linux-x86`（32 位） | v9.x 及更早 | v8.16.0 至 v21.x |
| `linux-armv6l` | v11.x 及更早 | v8.16.0 至 v22.x |
| `linux-armv7l` | v23.x 及更早 | 无 |
| `linux-x64-musl`（Alpine） | 仅 v22.23.3+、v24.20.0+ 和 v26.8.0+ | v8.16.0 及以后 |
| `linux-arm64-musl`（Alpine） | 无 | v20.20.1 及以后 |
| `linux-loong64` | 无 | v18.18.0 及以后 |
| `linux-riscv64` | 无 | v17.7.1 至 v26.0.0 |
| `win-x86`（32 位） | v22.x 及更早 | 无 |

两个站点都不是无间隙覆盖的，且覆盖情况会随时间变化；各站点根目录的 `index.tab` 才是权威依据。若两者都没有对应二进制文件，`nvm install` 会从源码编译，但在非 WSL 的 Windows 上 nvm 无法编译；在 FreeBSD 和 OpenBSD 上则会跳过下载，直接走源码编译。Alpine 有专门的一节：[在 Alpine Linux 上安装 nvm](#installing-nvm-on-alpine-linux)。

<a id="nvmrc"></a>
### .nvmrc

你可以在项目根目录（或任意父目录）创建一个 `.nvmrc` 文件，其中写入 Node 版本号（或 `nvm` 能理解的其他字符串；详见 `nvm --help`）。
之后，如果命令行没有提供版本，`nvm use`、`nvm install` 和 `nvm which` 会使用 `.nvmrc` 文件中指定的版本；如果也没找到 `.nvmrc`，则以状态码 `127` 退出。（`nvm exec` 和 `nvm run` 遵循同样的 `.nvmrc` 查找逻辑，但如果两者都无法解析，目前会回退到当前激活的 node —— 请将该回退视为未定义行为；需要可预测的脚本行为时请显式传入版本。）如果要使用当前激活的版本，请显式传入 `current`（例如 `nvm which current`）—— `current` 不受 `.nvmrc` 影响。

例如，让 nvm 对当前目录默认使用最新的 22.11 版本、最新 LTS 版本或最新 Node 版本：

```sh
$ echo "22.11" > .nvmrc

$ echo "lts/*" > .nvmrc # to default to the latest LTS version

$ echo "node" > .nvmrc # to default to the latest version
```

[NB 这些示例假定使用的是兼容 POSIX 的 `echo`。如果你在 Windows `cmd` 开发环境中（例如 `.nvmrc` 用于配置远程 Linux 部署），请注意引号 `"` 会被一并写入，导致文件无效。请去掉引号。]

然后运行 nvm use：

```sh
$ nvm use
Found '/path/to/project/.nvmrc' with version <22.11>
Now using node v22.11.0 (npm v10.9.0)
```

运行 nvm install 也会切换到正确版本，但如果尚未安装该 Node 版本，它会先为你安装：

```sh
$ nvm install
Found '/path/to/project/.nvmrc' with version <22.11>
Downloading and installing node v22.11.0...
Downloading https://nodejs.org/dist/v22.11.0/node-v22.11.0-linux-x64.tar.xz...
#################################################################################### 100.0%
Computing checksum with sha256sum
Checksums matched!
Now using node v22.11.0 (npm v10.9.0)
```

`nvm use` 等命令会从当前目录向上遍历目录结构查找 `.nvmrc` 文件。换句话说，在含 `.nvmrc` 目录的任意子目录中运行 `nvm use` 等命令，都会使用该 `.nvmrc`。

`.nvmrc` 文件的内容**必须**恰好包含一个 `<version>`（如 `nvm --help` 所述）并紧跟换行符。`.nvmrc` 文件也可以包含注释。注释分隔符为 `#`，它及其后的任意文本、空行以及首尾空白在解析时都会被忽略。除制表符外的任何其他控制字符都会使文件无效。

使用 `=` 的键值对也允许出现并被忽略，但保留供将来使用，未来可能引发校验错误。

运行 [`npx nvmrc`](https://npmjs.com/nvmrc) 可校验 `.nvmrc` 文件。如果该工具的结果与 nvm 不一致，则两者之一存在 bug —— 请提交 issue。

<a id="deeper-shell-integration"></a>
### 更深入的 Shell 集成

你可以使用 [`nvshim`](https://github.com/iamogbz/nvshim) 为 `node`、`npm` 和 `npx` 可执行文件加一层 shim，自动使用当前目录的 `nvm` 配置。`nvshim` **不受** `nvm` 维护者支持。请[向 `nvshim` 团队报告问题](https://github.com/iamogbz/nvshim/issues/new)。

如果你偏好更轻量的方案，下面是由 `nvm` 用户贡献的配置方法。它们**不受** `nvm` 维护者支持。不过，我们欢迎提交更多示例的 PR。

<a id="calling-nvm-use-automatically-in-a-directory-with-a-nvmrc-file"></a>
#### 在进入含 `.nvmrc` 文件的目录时自动调用 `nvm use`

在你的配置文件（`~/.bash_profile`、`~/.bash_login`、`~/.zshrc`、`~/.profile` 或 `~/.bashrc`）中添加以下内容，使每次进入新目录时自动执行 `nvm use`：

<a id="bash"></a>
##### bash

将以下内容放在 `$HOME/.bashrc` 的末尾：

```bash
cdnvm() {
    command cd "$@" || return $?
    nvm_path="$(nvm_find_up .nvmrc | command tr -d '\n')"

    # If there are no .nvmrc file, use the default nvm version
    if [[ ! $nvm_path = *[^[:space:]]* ]]; then

        declare default_version
        default_version="$(nvm version default)"

        # If there is no default version, set it to `node`
        # This will use the latest version on your machine
        if [ $default_version = 'N/A' ]; then
            nvm alias default node
            default_version=$(nvm version default)
        fi

        # If the current version is not the default version, set it to use the default version
        if [ "$(nvm current)" != "${default_version}" ]; then
            nvm use default
        fi
    elif [[ -s "${nvm_path}/.nvmrc" && -r "${nvm_path}/.nvmrc" ]]; then
        declare nvm_version
        # Let nvm parse `.nvmrc`, so that comments are ignored and the content of an invalid
        # or symlinked `.nvmrc` is not passed along to other nvm commands, which may print it
        nvm_version="$(nvm_process_nvmrc "${nvm_path}/.nvmrc")" || return

        declare locally_resolved_nvm_version
        # `nvm ls` will check all locally-available versions
        # If there are multiple matching versions, take the latest one
        # Remove the `->` and `*` characters and spaces
        # `locally_resolved_nvm_version` will be `N/A` if no local versions are found
        locally_resolved_nvm_version=$(nvm ls --no-colors "${nvm_version}" | command tail -1 | command tr -d '\->*' | command tr -d '[:space:]')

        # If it is not already installed, install it
        # `nvm install` will implicitly use the newly-installed version
        if [ "${locally_resolved_nvm_version}" = 'N/A' ]; then
            nvm install "${nvm_version}";
        elif [ "$(nvm current)" != "${locally_resolved_nvm_version}" ]; then
            nvm use "${nvm_version}";
        fi
    fi
}

alias cd='cdnvm'
cdnvm "$PWD" || exit
```

这个 alias 会从当前目录向上查找 `.nvmrc` 文件。如果找到，就切换到该版本；否则使用默认版本。

如果其他东西已经定义了 `cd` 函数，`command cd` 会跳过它。
例如，[`rvm`](https://rvm.io) 就是这样切换 Ruby 版本的；
若要保留该功能，请把 `command cd "$@"` 替换为 `__zsh_like_cd cd "$@"`。

<a id="zsh"></a>
##### zsh

这个 Shell 函数会在找到 `.nvmrc` 时安装（如需要）并 `nvm use` 指定的 Node 版本，否则执行 `nvm use default`。

把它放入 `$HOME/.zshrc`，以便在每次进入含 `.nvmrc` 文件的目录（其中写明了要 `use` 的 Node 版本）时自动调用 `nvm use`：

```zsh
# place this after nvm initialization!
autoload -U add-zsh-hook

load-nvmrc() {
  # skip during tab completion, which can run `cd` in a subshell
  (( $+compstate )) && return
  local nvmrc_path
  nvmrc_path="$(nvm_find_nvmrc)"

  if [ -n "$nvmrc_path" ]; then
    local nvmrc_version
    # Let nvm parse `.nvmrc`, so that comments are ignored and the content of an invalid
    # or symlinked `.nvmrc` is not passed along to other commands
    nvmrc_version="$(nvm_process_nvmrc "${nvmrc_path}")" || return

    local nvmrc_node_version
    nvmrc_node_version=$(nvm version "${nvmrc_version}")

    if [ "$nvmrc_node_version" = "N/A" ]; then
      nvm install
    elif [ "$nvmrc_node_version" != "$(nvm version)" ]; then
      nvm use
    fi
  elif [ -n "$(PWD=$OLDPWD nvm_find_nvmrc)" ] && [ "$(nvm version)" != "$(nvm version default)" ]; then
    echo "Reverting to nvm default version"
    nvm use default
  fi
}

add-zsh-hook chpwd load-nvmrc
load-nvmrc
```

保存文件后，运行 `source ~/.zshrc` 重新加载包含最新改动的配置。

<a id="fish"></a>
##### fish

这要求你已安装 [bass](https://github.com/edc/bass)。
```fish
# ~/.config/fish/functions/nvm.fish
function nvm
  bass source ~/.nvm/nvm.sh --no-use ';' nvm $argv
end

# ~/.config/fish/functions/nvm_find_nvmrc.fish
function nvm_find_nvmrc
  bass source ~/.nvm/nvm.sh --no-use ';' nvm_find_nvmrc
end

# ~/.config/fish/functions/load_nvm.fish
function load_nvm --on-variable="PWD"
  set -l default_node_version (nvm version default)
  set -l node_version (nvm version)
  set -l nvmrc_path (nvm_find_nvmrc)
  if test -n "$nvmrc_path"
    # Let nvm parse `.nvmrc`, so that comments are ignored and the content of an invalid
    # or symlinked `.nvmrc` is not passed along to other commands.
    # bass runs its arguments as bash code, so pass the path and version in the environment.
    set -lx NVMRC_PATH $nvmrc_path
    set -lx NVMRC_VERSION (bass source ~/.nvm/nvm.sh --no-use ';' nvm_process_nvmrc '"$NVMRC_PATH"')
    or return
    set -l nvmrc_node_version (nvm version '"$NVMRC_VERSION"')
    if test "$nvmrc_node_version" = "N/A"
      nvm install '"$NVMRC_VERSION"'
    else if test "$nvmrc_node_version" != "$node_version"
      nvm use $nvmrc_node_version
    end
  else if test "$node_version" != "$default_node_version"
    echo "Reverting to default Node version"
    nvm use default
  end
end

# ~/.config/fish/config.fish
# You must call it on initialization or listening to directory switching won't work
load_nvm > /dev/stderr
```

<a id="running-tests"></a>
## 运行测试

测试使用 [Urchin] 编写。按如下方式安装 Urchin（及其他依赖）：

    npm install

测试分为慢速测试和快速测试。慢速测试会执行安装 node 并校验所用版本等操作；快速测试则模拟这些操作，用于测试别名、卸载等功能。在 nvm git 仓库的根目录下，按如下方式运行快速测试：

    npm run test/fast

按如下方式运行慢速测试：

    npm run test/slow

按如下方式运行全部测试：

    npm test

`npm run test/fast` 会在干净环境（`env -i ... bash -lc`）中运行 `make`，因此 `node` 必须出现在全新登录 `bash` Shell 的 `PATH` 中。
如果 `node` 仅在当前 Shell 中通过 `nvm` 可用，即使 `npm install` 已成功，也会失败并提示 "Did you forget to run `npm install` after cloning the repo?"。
此时，可以直接在 nvm git 仓库根目录运行 `make`，指定测试套件和 Shell：

    make TEST_SUITE=fast test-zsh

注意：测试运行期间请避免同时运行 nvm。

<a id="environment-variables"></a>
## 环境变量

nvm 提供以下环境变量：

- `NVM_DIR` - nvm 的安装目录。如果在加载 `nvm.sh` 时未设置该变量，bash、zsh 和 ksh93 会使用包含 `nvm.sh` 的目录；其他 Shell（如 dash）无法得知被 source 文件的位置，因此使用默认安装位置（设置了 `XDG_CONFIG_HOME` 时为 `$XDG_CONFIG_HOME/nvm`，否则为 `~/.nvm`）。如果 nvm 安装在别处，请在加载 `nvm.sh` 之前设置 `NVM_DIR`。
- `NVM_BIN` - 当前激活 Node 版本的 node、npm 和全局包的安装位置。
- `NVM_INC` - Node 的头文件目录（用于构建 Node 的 C/C++ 插件）。
- `NVM_CD_FLAGS` - 用于保持与 zsh 的兼容性。
- `NVM_RC_VERSION` - 正在使用的 `.nvmrc` 文件中的版本。

此外，nvm 在切换版本时会修改 `PATH`，在存在 `manpath` 命令时还会修改 `MANPATH`，并在 `NODE_PATH` 存在时修改它。

可以将 `NVM_ONLY` 设为逗号分隔的[版本类别](#version-categories)列表，作为命令默认的选择范围。

可以将 `NVM_CACHE_DIR` 设为某个目录的绝对路径，用于替代 `$NVM_DIR/.cache`，存放 nvm 的下载和源码构建缓存；例如在 Shell 配置文件中：

```sh
export NVM_CACHE_DIR="$HOME/.cache/nvm"
```

  - 更改它不会迁移已有缓存；`nvm cache dir` 会打印当前使用的位置。
  - `nvm cache clear` 只会删除名称符合 nvm 命名规则的条目（例如 `src/node-v22.11.0`），其他内容不受影响；最好使用仅供 nvm 使用的目录。
  - 安装锁保存在缓存目录中，因此共享同一个 `NVM_DIR` 的多个 Shell 应使用相同的 `NVM_CACHE_DIR`。
  - 只能使用不受信任用户无法写入的目录，因为 `nvm install --offline` 会直接安装缓存中的归档而不做校验。

以下环境变量可用于配置 `nvm install`：

- `NVM_NO_SOURCE_FALLBACK` - 设为 `1` 时，二进制下载失败会直接中止，而不是静默回退到（慢得多的）源码编译；等价于持久启用 `-b` 标志，与 `-s` 互斥。
- `NVM_INSTALL_LOCK_TIMEOUT` - 等待同一版本的并发安装完成的最大秒数，超过则放弃（默认为 `600`）。超时后 nvm 会打印锁路径，以便删除被中断安装遗留的锁。
- `NVM_INSTALL_LOCK_STALE` - 多少分钟后认为安装锁已被遗弃并自动抢占；`0`（默认值）从不抢占。

`nvm install <version>` 会按版本获取一把建议性锁（位于[缓存目录](#environment-variables)下的 `locks` 目录中），因此两个 Shell 同时安装同一版本不会破坏该版本目录；安装*不同*版本之间不会互相阻塞。

<a id="bash-completion"></a>
## Bash 补全

要启用补全，需要加载 `bash_completion`：

```sh
[[ -r $NVM_DIR/bash_completion ]] && \. $NVM_DIR/bash_completion
```

把上面这行放在配置文件（`.bashrc`、`.bash_profile`、`.bash_login`）中 nvm 加载行的紧下方。

<a id="usage-1"></a>
### 用法

nvm：

> `$ nvm` <kbd>Tab</kbd>
```sh
alias               deactivate          install             list-remote         reinstall-packages  uninstall           version
cache               exec                install-latest-npm  ls                  run                 unload              version-remote
current             help                list                ls-remote           unalias             use                 which
```

nvm alias：

> `$ nvm alias` <kbd>Tab</kbd>
```sh
default      iojs         lts/*        lts/argon    lts/boron    lts/carbon   lts/dubnium  lts/erbium   node         stable       unstable
```


> `$ nvm alias my_alias` <kbd>Tab</kbd>
```sh
v10.22.0       v12.18.3      v14.8.0
```

nvm use:
> `$ nvm use` <kbd>Tab</kbd>

```
my_alias        default        v10.22.0       v12.18.3      v14.8.0
```

nvm uninstall:
> `$ nvm uninstall` <kbd>Tab</kbd>

```
my_alias        default        v10.22.0       v12.18.3      v14.8.0
```

<a id="compatibility-issues"></a>
## 兼容性问题

如果你设置了某些非默认配置，`nvm` 可能会遇到一些问题。（参见 [#606](https://github.com/nvm-sh/nvm/issues/606)）
已知会导致问题的设置包括：

`~/.npmrc` 中：

```sh
prefix='some/path'
```

环境变量：

```sh
$NPM_CONFIG_PREFIX
$PREFIX
```

Shell 设置：

```sh
set -e
```

<a id="installing-nvm-on-alpine-linux"></a>
## 在 Alpine Linux 上安装 nvm

[Alpine Linux](https://www.alpinelinux.org) 使用 [musl libc](https://www.musl-libc.org/)，并通过 [BusyBox](https://www.busybox.net/) 提供许多命令行工具。在 Alpine 上，即使安装了 `gcompat` 之类的 glibc 兼容层，nvm 也仍会请求 Node.js 的 `musl` 构建版本。

nodejs.org 为 v22、v24 和 v26 系列中的部分版本发布了 `linux-x64-musl` 二进制文件。关于可用版本及替代方案（包括 `arm64`），参见[没有官方二进制文件的平台](#platforms-without-official-binaries)。

<a id="alpine-linux-313"></a>
### Alpine Linux 3.13+

此示例在较新的 `x86_64` Alpine 发行版（例如 `alpine:3` Docker 镜像）上安装预编译二进制文件。该二进制文件需要 `libstdc++` 和 `libgcc`，Node.js v26 还需要 `libatomic`。较旧的 Alpine 发行版可能没有提供足够新的 `libstdc++` 来运行这些二进制文件。

```sh
apk add --no-cache bash ca-certificates curl libstdc++ libgcc libatomic
export NVM_DIR="$HOME/.nvm"
mkdir -p "$NVM_DIR"
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
. "$NVM_DIR/nvm.sh"
nvm install -b v24.20.0
node -v
npm -v
```

`-b` 标志会让 nvm 在无法安装二进制文件时直接失败。默认情况下，`nvm install` 会回退为从源码编译。例如，如果镜像的校验和列表中没有所请求二进制文件的条目，nvm 无法验证它，就会回退为源码编译。

要编译 Node.js，请在运行 `nvm install` 之前添加下面的构建工具。使用 `nvm install -s` 可完全跳过二进制下载。

```sh
apk add --no-cache openssl ncurses coreutils python3 make gcc g++ linux-headers grep util-linux binutils findutils
```

<a id="alpine-linux-35---312"></a>
### Alpine Linux 3.5 - 3.12

对于需要使用 Python 2 从源码编译的较旧 Node.js 版本，请在安装 nvm 之前安装以下软件包。

```sh
apk add -U curl bash ca-certificates openssl ncurses coreutils python2 make gcc g++ libgcc linux-headers grep util-linux binutils findutils
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
```

Alpine 软件仓库中的 Node.js 版本并不限制 nvm 可安装的版本。从源码构建较新的 Node.js 可能需要更新的编译器或 Python 版本。

作为可能的替代方案，[@mhart](https://github.com/mhart)（Node 贡献者）提供了一些[预装 Node（可选 npm）的 Alpine Linux Docker 镜像](https://github.com/mhart/alpine-node)。

<a id="removal"></a>
<a id="uninstalling--removal"></a>
## 卸载 / 移除

<a id="manual-uninstall"></a>
### 手动卸载

要手动移除 `nvm`，请执行以下操作：

首先，用 `nvm unload` 从当前终端会话中移除 nvm 命令，并删除安装目录：

```sh
$ nvm_dir="${NVM_DIR:-$HOME/.nvm}"
$ nvm unload
$ rm -rf "$nvm_dir"
```

如果设置了 `NVM_CACHE_DIR`，请在 `nvm unload` 之前运行 `nvm cache clear`，因为该缓存位于安装目录之外。

编辑 `~/.bashrc`（或其他 Shell 资源配置文件），删除以下几行：

```sh
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
[[ -r $NVM_DIR/bash_completion ]] && \. $NVM_DIR/bash_completion
```

<a id="docker-for-development-environment"></a>
## 用于开发环境的 Docker 镜像

为了让开发和测试更轻松，我们提供了一个用于开发的 Dockerfile。它基于 Ubuntu 基础镜像，预装了 `nvm` 开发所需的基本且实用的工具。要构建该环境镜像，请在 `nvm` 仓库根目录执行 Docker 构建：

```sh
docker build -t nvm-dev .           # Create the nvm-dev image
docker images                       # Confirm nvm-dev appears in the list.

#   Create a container named `nvm-dev` (with the same hostname)
#   and enter an interactive session in it.
docker run --name nvm-dev -h nvm-dev -it nvm-dev
```

这会以 `nvm` 用户身份把你带入容器中的 `~/.nvm/` 目录。退出容器时不会被删除（以免丢失其中的工作）；可以用 `docker start -i nvm-dev` 重新进入，或用 `docker container rm -f nvm-dev` 永久删除。（关于 Docker 的更多信息，参见[官网][docker-www]和[文档][docker-docs]。）

请注意，构建过程需要几分钟，且会占用远超半 GB 的磁盘空间，因此不适合生产环境使用。

<a id="problems"></a>
## 常见问题

  - 如果你尝试安装某个 Node 版本但安装失败，请务必运行 `nvm cache clear` 删除缓存的 Node 下载文件，否则可能遇到如下错误：

    curl: (33) HTTP server doesn't seem to support byte ranges. Cannot resume.

  - 我的 `sudo node` 去哪了？参见 [#43](https://github.com/nvm-sh/nvm/issues/43)

  - 在 node v0.8.6 发布之后，nvm 会尝试从二进制包安装。但在某些系统上，官方二进制包因共享库不兼容而无法工作。这种情况下，使用 `-s` 选项强制从源码安装：

```sh
nvm install -s 0.8.6
```

  - 如果设置 `default` 别名后新 Shell 中仍未生效（即 `nvm current` 返回 `system`），请确保系统 Node 的 `PATH` 在 Shell 配置文件中位于 `nvm.sh` 加载行的**前面**（参见 [#658](https://github.com/nvm-sh/nvm/issues/658)）

<a id="macos-troubleshooting"></a>
## macOS 故障排查

**在 [vim](https://www.vim.org) 的 Shell 中找不到 nvm 的 Node 版本**

如果你用 `nvm use 6.2.1` 把 Node 版本设为与系统 Node 不同，然后打开 vim 运行 `:!node -v`，本应看到 `v6.2.1`，却看到系统版本 `v0.12.7`。你需要运行：

```shell
sudo chmod ugo-x /usr/libexec/path_helper
```

关于该问题的更多信息见 [dotphiles/dotzsh](https://github.com/dotphiles/dotzsh#mac-os-x)。

**nvm 与 npm 配置 "prefix" 选项不兼容**

该问题的一些解决方案可在[这里](https://github.com/nvm-sh/nvm/issues/1245)找到。

还有一个导致此问题的特殊边界情况：**`$HOME` 路径与用户主目录的实际名称大小写不一致**。

你必须确保 `$HOME` 中的用户目录名与运行 `ls /Users/` 看到的用户目录名**大小写完全一致**（[参见此 issue](https://github.com/nvm-sh/nvm/issues/2261)）。

要修改用户目录和／或账户名，请按照[这里的说明](https://support.apple.com/en-us/HT201548)操作。

[1]: https://github.com/nvm-sh/nvm.git
[2]: https://github.com/nvm-sh/nvm/blob/v0.42.0/install.sh
[3]: https://github.com/nvm-sh/nvm/actions/workflows/tests-fast.yml
[4]: https://github.com/nvm-sh/nvm/releases/tag/v0.42.0
[Urchin]: https://git.sdf.org/tlevine/urchin
[Fish]: https://fishshell.com

**Homebrew 使 zsh 目录变得不安全**

```shell
zsh compinit: insecure directories, run compaudit for list.
Ignore insecure directories and continue [y] or abort compinit [n]? y
```

Homebrew 会生成不安全的目录，如 `/usr/local/share/zsh/site-functions` 和 `/usr/local/share/zsh`。这**不是** `nvm` 的问题，而是 Homebrew 的问题。相关解决方法请[参见这里](https://github.com/zsh-users/zsh-completions/issues/680)。

**搭载 Apple Silicon 芯片的 Mac**

Node.js v15.3 增加了对 Apple Silicon 芯片架构的实验性支持，v16.0 增加了完整支持。
因此，如果照常尝试安装较旧版本的 Node，很可能会遇到安装时的编译错误或运行代码时的内存不足错误。

所以，如果要在 Apple Silicon Mac 上运行 v16.0 之前的版本，最好以 `x86_64` Intel 架构为目标编译 Node，以便 [Rosetta 2](https://support.apple.com/en-us/HT211861) 将 `x86_64` 处理器指令转译为基于 ARM 的 Apple Silicon 指令。
操作步骤如下：

- 如果尚未安装 Rosetta，请先安装

  ```sh
  $ softwareupdate --install-rosetta
  ```

  你可能会疑惑：“我的 Apple Silicon Mac 怎么知道要为 Intel 芯片编译的 Node 版本使用 Rosetta？”
  如果可执行文件只包含 Intel 指令，macOS 会自动使用 Rosetta 转译这些指令。

- 打开一个以 Rosetta 方式运行的 Shell

  ```sh
  $ arch -x86_64 zsh
  ```

  注意：也可以在 Finder 中找到 Terminal 或 [iTerm](https://iterm2.com) 应用，右键选择“显示简介”，勾选“使用 Rosetta 打开”来达到同样效果。

  注意：此时这个终端会话运行的是 `zsh`。
  如果 `zsh` 不是你平常使用的 Shell，那么你的 dotfiles 可能不会像平时那样自动 `source` `nvm`。
  如果是这样，请务必手动加载 `nvm`。

  ```sh
  $ source "${NVM_DIR}/nvm.sh"
  ```

- 安装你感兴趣的旧版 Node。以 12.22.1 为例。
  这会获取 Node 源码并编译，需要几分钟。

  ```sh
  $ nvm install v12.22.1 --shared-zlib
  ```

  注意：你可能会好奇为什么要加 `--shared-zlib`。
  苹果系统 [`clang`](https://clang.llvm.org/) 编译器的近期版本存在一个 bug。
  如果你系统上安装了这些有问题的版本，即使不加 `--shared-zlib` 标志，上面的步骤很可能仍然成功。
  但之后，当你用这个旧版 Node.js 执行 `npm install` 时，会看到 `incorrect data check` 错误。
  为了避免处理这个麻烦，请带上该标志。
  更多细节参见[此 issue](https://github.com/nodejs/node/issues/39313)和[这条评论](https://github.com/nodejs/node/issues/39313#issuecomment-902395576)

- 退出回到原生 Shell。

  ```sh
  $ exit
  $ arch
  arm64
  ```

  注意：如果你在第二步选择的是勾选“使用 Rosetta 打开”而不是运行 CLI 命令，这里会显示 `i386`。
  除非你有其他理由勾选该选项，否则现在可以取消勾选。

- 检查架构是否正确。`x64` 是 `x86_64` 的缩写，正是你想看到的结果。

  ```sh
  $ node -p process.arch
  x64
  ```

现在你应该可以像平常一样使用 node 了。

<a id="wsl-troubleshooting"></a>
## WSL 故障排查

如果在 WSL-2 上遇到以下错误：

  ```sh
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                  Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:--  0:00:09 --:--:--     0curl: (6) Could not resolve host: raw.githubusercontent.com
  ```

可能是杀毒软件、VPN 或其他原因导致的。

表现为可以 `ping 8.8.8.8`，却无法 `ping google.com`。

在根目录下运行以下命令或许就能解决：

  ```sh
  sudo rm /etc/resolv.conf
  sudo bash -c 'echo "nameserver 8.8.8.8" > /etc/resolv.conf'
  sudo bash -c 'echo "[network]" > /etc/wsl.conf'
  sudo bash -c 'echo "generateResolvConf = false" >> /etc/wsl.conf'
  sudo chattr +i /etc/resolv.conf
  ```

这会删除 WSL 启动时自动生成的 `resolv.conf` 文件，创建一个写入 `nameserver 8.8.8.8` 的新文件，再创建 `wsl.conf` 文件并加入 `[network]` 和 `generateResolveConf = false`，以防止该文件被自动生成。

可以用以下命令检查文件内容：

  ```sh
  cat /etc/resolv.conf
  ```

<a id="maintainers"></a>
## 维护者

目前唯一的维护者是 [@ljharb](https://github.com/ljharb) —— 非常欢迎更多维护者加入，我们希望随着时间推移扩充团队。[治理说明](./GOVERNANCE.md)将随着项目发展重新评估。

<a id="project-support"></a>
## 项目支持

仅支持最新版本（目前为 v0.42.0）。

<a id="enterprise-support"></a>
## 企业支持

如果你无法升级到最新版 `nvm`，我们的[合作伙伴](https://openjsf.org/ecosystem-sustainability-program)为所有不受支持的版本提供商业安全修复：

  - [HeroDevs Never-Ending Support](https://www.herodevs.com/support?utm_source=OpenJS&utm_medium=Link&utm_campaign=nvm_openjs)

<a id="license"></a>
## 许可证

参见 [LICENSE.md](./LICENSE.md)。

<a id="copyright-notice"></a>
## 版权声明

Copyright [OpenJS Foundation](https://openjsf.org) and `nvm` contributors. All rights reserved. The [OpenJS Foundation](https://openjsf.org) has registered trademarks and uses trademarks.  For a list of trademarks of the [OpenJS Foundation](https://openjsf.org), please see our [Trademark Policy](https://trademark-policy.openjsf.org/) and [Trademark List](https://trademark-list.openjsf.org/).  Trademarks and logos not indicated on the [list of OpenJS Foundation trademarks](https://trademark-list.openjsf.org) are trademarks™ or registered® trademarks of their respective holders. Use of them does not imply any affiliation with or endorsement by them.
[The OpenJS Foundation](https://openjsf.org/) | [Terms of Use](https://terms-of-use.openjsf.org/) | [Privacy Policy](https://privacy-policy.openjsf.org/) | [Bylaws](https://bylaws.openjsf.org/) | [Code of Conduct](https://code-of-conduct.openjsf.org) | [Trademark Policy](https://trademark-policy.openjsf.org/) | [Trademark List](https://trademark-list.openjsf.org/) | [Cookie Policy](https://www.linuxfoundation.org/cookies/)

<!-------------------------------------------------------------------->
[docker-docs]: https://docs.docker.com/
[docker-www]: https://www.docker.com/
