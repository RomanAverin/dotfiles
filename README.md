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

## Install a dotfiles

```
stow tmux vim starship zsh
stow --no-folding atuin

```

### Zsh PATH

Keep static `PATH` setup in `zsh/.zshenv`, not `.zshrc`, so every zsh invocation sees it. Login shells initialize the selected Node.js version through `fnm` in `zsh/.zprofile`; restart the tmux server after changing that environment.

### Atuin on another computer

From the dotfiles checkout, install Atuin in `~/.local/bin` and apply the `zsh` and `atuin` packages. The dotfiles configure Atuin for local history with sync disabled.

```bash
curl --proto '=https' --tlsv1.2 -fsSL \
  https://github.com/atuinsh/atuin/releases/latest/download/atuin-installer.sh \
  | ATUIN_INSTALL_DIR="$HOME/.local/bin" ATUIN_NO_MODIFY_PATH=1 sh
stow --restow --no-folding --target="$HOME" zsh atuin
exec zsh
```

If you previously installed Atuin through the `zsh` package, run `stow --no-folding --target="$HOME" atuin` to update the existing links. If the update timer was already enabled, run `systemctl --user enable --force atuin-update.timer` to update its enablement link.

In the new shell, run `atuin import zsh` once if you want to keep your existing history. For weekly updates on Linux with systemd, enable the user timer.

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
