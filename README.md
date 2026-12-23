# My dotfiles

> [!WARNING]
> Please be careful. You use the configurations at your own risk. It is possible that something may not work as described. This tool is for internal use and is subject to rapid change.
> If you have any questions or problems, please post them in the discussions.

## **Install some packages (Fedora)**

```bash
sudo dnf install htop fd-find fzf zoxide ripgrep golang zsh git curl stow
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh # Rust installation
cargo install tlrc
```

## Install dotfiles on another computer

Install Git and GNU Stow with your package manager, then clone the repository.

```bash
git clone https://github.com/RomanAverin/dotfiles.git "$HOME/dotfiles"
cd "$HOME/dotfiles"
```

Each top-level package directory can be installed independently. Use the same package names in the preview and install commands. This example installs Tmux, Vim, Starship, Zsh, and Atuin.

```bash
stow --simulate --verbose --no-folding --target="$HOME" tmux vim starship zsh atuin
stow --no-folding --target="$HOME" tmux vim starship zsh atuin
```

### On a computer with existing configs

Run the preview first. If Stow reports a conflict, review and back up the file or symlink it names before retrying. For example, if `~/.config/atuin/config.toml` already exists as a regular file, move it aside and rerun the preview.

```bash
mv -i "$HOME/.config/atuin/config.toml" "$HOME/.config/atuin/config.toml.before-stow"
```

If the repository is already cloned, use that checkout. Replace `~/dotfiles` below if you cloned it elsewhere. Pull the latest version, then preview and refresh the packages you use.

```bash
cd "$HOME/dotfiles"
git pull --ff-only
stow --simulate --verbose --restow --no-folding --target="$HOME" tmux vim starship zsh atuin
stow --restow --no-folding --target="$HOME" tmux vim starship zsh atuin
```

### Zsh PATH

Keep static `PATH` setup in `zsh/.zshenv`, not `.zshrc`, so every zsh invocation sees it. Login shells initialize the selected Node.js version through `fnm` in `zsh/.zprofile`; restart the tmux server after changing that environment.

### Atuin setup for Zsh

Install Atuin in `~/.local/bin`, the path used by `.zshenv` and the optional update timer.

```bash
curl --proto '=https' --tlsv1.2 -fsSL \
  https://github.com/atuinsh/atuin/releases/latest/download/atuin-installer.sh \
  | ATUIN_INSTALL_DIR="$HOME/.local/bin" ATUIN_NO_MODIFY_PATH=1 sh
```

If `atuin info` reports `~/.atuin/config.toml` as the client config, move that file aside so Atuin picks up the Stow link under `~/.config/atuin`. This keeps the previous settings as a backup and leaves the history database in place. [Atuin configuration docs](https://docs.atuin.sh/main/configuration/config/)

```bash
mv -i "$HOME/.atuin/config.toml" "$HOME/.atuin/config.toml.before-dotfiles"
```

From the dotfiles checkout, add the `atuin` package to an existing Zsh setup. The package contains the config, Charleston theme, and user systemd units. Add `zsh` to both Stow commands if you also want the Zsh startup files from this repository.

```bash
stow --simulate --verbose --no-folding --target="$HOME" atuin
stow --no-folding --target="$HOME" atuin
```

If you keep your own `.zshrc`, add `eval "$(atuin init zsh)"` if it does not already initialize Atuin. Run `exec zsh` to reload your shell.

Stow also migrates the links created by the old `zsh` package. If the update timer was already enabled, run `systemctl --user enable --force atuin-update.timer` to update its enablement link.

In the new shell, run `atuin info` and check that `client config` points to `~/.config/atuin/config.toml`. With a custom `XDG_CONFIG_HOME`, set `ATUIN_CONFIG_DIR="$HOME/.config/atuin"` in your shell environment before starting Zsh.

The dotfiles configure Atuin for local history with sync disabled. Run `atuin import zsh` once if you want to keep your existing history.

For weekly updates on Linux with systemd, enable the user timer.

```bash
systemctl --user daemon-reload
systemctl --user enable --now atuin-update.timer
```

## Neovim configurations in a separate repository

```bash
# Clone repository with nvim configurations
git clone https://github.com/RomanAverin/neovim-dot ~/config/nvim
```

[https://github.com/RomanAverin/neovim-dot](https://github.com/RomanAverin/neovim-dot)

## Troubleshooting

- **fzf problem**

```bash
fzf --zsh
unknown option: --zsh
```

Install latest version of the fzf

- **zsh compinit: insecure directories**

  Problem with permissions
  Fix it

```bash
compaudit | xargs chown -R "$(whoami)"
compaudit | xargs chmod go-w
```
