# dotfiles

Personal macOS setup: zsh, git, Ghostty, starship, plus a Brewfile.
Each folder is a package that mirrors the home folder and is linked into place with GNU Stow.
The Neovim config lives in its own repo and is cloned separately.

## Setting up a new laptop

1. Install Homebrew (https://brew.sh), then clone this repo to `~/dotfiles`.
2. Install the tools: `brew bundle --file=~/dotfiles/Brewfile`
3. Install oh-my-zsh without letting it replace the `.zshrc`:
   `KEEP_ZSHRC=yes sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"`
4. Add the completions plugin the `.zshrc` expects:
   `git clone https://github.com/zsh-users/zsh-completions ~/.oh-my-zsh/custom/plugins/zsh-completions`
5. Link the config. Move any existing `~/.zshrc`, `~/.zprofile` or `~/.gitconfig` out of the way first, because Stow will not overwrite real files:
   `cd ~/dotfiles && stow zsh git starship ghostty`
6. Create the per-laptop files (not tracked):
   - `touch ~/.zshrc.local` for aliases that only this laptop needs.
   - `~/.gitconfig.local` with your identity:
     ```
     [user]
         name = Your Name
         email = you@example.com
     ```
7. GitHub: `gh auth login`, then `ssh-keygen -t ed25519` and `gh ssh-key add ~/.ssh/id_ed25519.pub`.
8. Node: `nvm install --lts`
9. Neovim: `git clone <your nvim repo url> ~/.config/nvim`, then open `nvim` once and let the plugins install.
10. Check the font: run `/Applications/Ghostty.app/Contents/MacOS/ghostty +list-fonts | grep -i fira`.
    If nothing is listed, the font was not installed and Ghostty is using its built-in one.

## Not included

Machine-specific or private files: SSH keys, tokens, shell history, and anything tied to an employer.
