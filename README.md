# Dotfiles

I use these configurations to keep a familiar command-line setup across macOS and Linux. They cover Zsh startup, tmux scrolling and Git's pager and merge preferences. [chezmoi](https://www.chezmoi.io/) manages the files and lets you preview changes before applying them.

| Configuration | Installed files | What you get |
| --- | --- | --- |
| [Zsh](dot_zshrc) | `~/.zshrc`, `~/.zprofile`, `~/.config/dotfiles/zsh/path.zsh` | Built-in completion, listing aliases and a shared PATH for login and interactive shells. On macOS, the PATH picks up Homebrew in its default prefix when installed. On Linux, the shell recognises `fdfind` and `batcat` as alternatives to `fd` and `bat`. |
| [tmux](dot_config/tmux/tmux.conf) | `~/.config/tmux/tmux.conf` | Mouse support and 50,000 lines of scrollback for new panes. |
| [Git](dot_config/git/dotfiles.gitconfig) | `~/.config/git/dotfiles.gitconfig` | An optional include with `zdiff3` conflict markers and a pager that uses `delta`, `less` or `cat`, in that order. |

## Compatibility

| Component | Requirements and test coverage |
| --- | --- |
| chezmoi | Tested with 2.74.0 on Ubuntu 26.04.1 (x86-64). |
| Zsh | Tested with 5.9 on Ubuntu. The Homebrew PATH logic targets Apple Silicon and Intel macOS. Both branches were exercised with fixtures on Linux. Native macOS startup is unverified. |
| tmux | Use 3.2 or newer for the default config path. Tested with 3.6 on Ubuntu. |
| Git | Use 2.35 or newer if you enable the include. Tested with 2.53 on Ubuntu. |

`eza`, `fd`, `bat` and `delta` are optional. The configurations use no package installer, plugin manager or shell-startup downloads.

## Try it in a temporary home

Install [chezmoi](https://www.chezmoi.io/install/) and Zsh, then open a terminal in a local clone of this repository. This example keeps the test files and chezmoi state in one temporary directory.

```sh
trial=$(mktemp -d)
mkdir "$trial/home"

env HOME="$trial/home" XDG_CONFIG_HOME="$trial/home/.config" \
  XDG_CACHE_HOME="$trial/cache" \
  chezmoi --source "$PWD" --destination "$trial/home" \
  --config /dev/null --config-format toml --cache "$trial/cache" \
  --persistent-state "$trial/state" apply

env HOME="$trial/home" ZDOTDIR="$trial/home" zsh -il
```

In that shell, run `alias ll la` to see the active listing aliases. Type `exit` to return to your original shell.

## Install

From the root of the clone, run `chezmoi --source "$PWD" --destination "$HOME" diff`. Back up any files the diff would replace and keep an existing terminal open. If you already manage these files with chezmoi, merge the settings you want into your existing source. If you set `ZDOTDIR` or `XDG_CONFIG_HOME` to a custom location, check the paths in the table before applying.

```sh
chezmoi --source "$PWD" --destination "$HOME" apply --interactive
chezmoi --source "$PWD" --destination "$HOME" status
```

- **Zsh.** Start a new Zsh session. Put machine-specific aliases or PATH additions in `~/.zshrc.local` to load them after the shared settings.
- **tmux.** Start a new tmux server to pick up the file. If you already use `~/.tmux.conf`, merge the two settings into that file or source the new config from it.
- **Git.** To opt in, add the following section to your existing global config with `git config --global --edit`. Place it before any settings you want to take precedence. You can inspect the effective settings with `git config --show-origin --get merge.conflictStyle`.

```gitconfig
[include]
    path = ~/.config/git/dotfiles.gitconfig
```

To undo the install, restore the files you backed up and remove the managed files that were new. Remove the Git include if you added it. If Zsh startup causes trouble, open `zsh -f` while you restore the files.
