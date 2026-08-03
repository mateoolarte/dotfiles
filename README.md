# setup

A personal repository with a guideline and checklist of things to consider before setting up a new computer.

## About

Setting up a new machine involves many small steps that are easy to forget. This repository serves as a reference so the process is consistent and repeatable every time. It gathers the configuration files, tools, and settings worth restoring or reviewing when starting fresh.

## Contents

- **`.zshrc`** — Zsh shell configuration (oh-my-zsh, spaceship theme, zsh-syntax-highlighting plugin, NVM, Bun, and more).
- **`.gitconfig`** — Git configuration with preferred settings and aliases.

## Applications

Applications to install on a fresh machine, with direct links to their websites to download them:

- [Homebrew](https://brew.sh/) — Package manager for macOS.
- [Oh My Zsh](https://ohmyz.sh/) — Framework for managing Zsh configuration (install via `git clone --depth=1 https://github.com/ohmyzsh/ohmyzsh.git ~/.oh-my-zsh`).
- [Spaceship](https://spaceship-prompt.sh/) — Zsh prompt theme (install via `git clone --depth=1 https://github.com/spaceship-prompt/spaceship-prompt.git "$ZSH_CUSTOM/themes/spaceship-prompt"` and symlink to `spaceship.zsh-theme`, or as an [Oh My Zsh theme](https://spaceship-prompt.sh/guide/getting-started/)).
- [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) — Syntax highlighting for the shell (install via `git clone --depth=1 https://github.com/zsh-users/zsh-syntax-highlighting.git "$ZSH_CUSTOM/plugins/zsh-syntax-highlighting"` and add to `plugins=(...)` in `.zshrc`).
- [GitHub CLI](https://cli.github.com/) — GitHub command line tool (install via `brew install gh`).
- [NVM](https://github.com/nvm-sh/nvm) — Node version manager (install via `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash`).
- [Bun](https://bun.sh/) — JavaScript runtime & toolkit (install via `curl -fsSL https://bun.sh/install | bash`).
- [OpenCode](https://opencode.ai/) — AI coding agent (install via `brew install opencode`).
- [Google Chrome](https://www.google.com/chrome/) — Web browser.
- [Raycast](https://www.raycast.com/) — Productivity launcher for macOS.
- [VSCode](https://code.visualstudio.com/) — Code editor. To open it from the terminal, press `Cmd+Shift+P` and run "Shell Command: Install 'code' command in PATH", then restart your terminal.
- [FiraCode Nerd Font](https://www.nerdfonts.com/font-downloads) — Code font with icons (install via `brew install --cask font-firacode-nerd-font`).
- [Logi Options+](https://www.logitech.com/software/logi-options-plus.html) — Logitech device customization software (install via `brew install --cask logi-options-plus`).
