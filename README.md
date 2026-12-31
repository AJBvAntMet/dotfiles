# dotfiles

This is the location of my dotfiles. There are some prerequisites noted below, and we use GNU Stow to manage the links.

## Stowing

From this directory, stow individual packages into your home directory:

```sh
stow --dotfiles --target="$HOME" bash
stow --dotfiles --target="$HOME" git ssh tmux
```

Replace the package names with the directories you want. To remove links for a
package, use `stow --dotfiles --target="$HOME" --delete bash`. Existing files in
the target can conflict with Stow's links; review them before moving them aside.

The packages preserve the original paths relative to the target, including
`Microsoft.PowerShell_profile.ps1`, `putty.reg`, `sa-learn.sh`, and `Obsidian Vault`.
Some packages also contain machine-specific application state, such as VS Code
extensions and GnuPG data; stow those only where appropriate. Applications may
modify stowed files in this repository.

## Prerquisites

### TMUX TPM

Tmux requires TPM to be installed

`git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm`

### Oh-my-zsh Dracula Theme

`git clone https://github.com/dracula/zsh.git
ln -s $DRACULA_THEME/dracula.zsh-theme $OH_MY_ZSH/themes/dracula.zsh-theme`

### Starship

For a really nice prompt

`curl -sS https://starship.rs/install.sh | sh`




