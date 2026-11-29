# dotfiles

Josh's personal dotfiles, managed with [chezmoi](https://chezmoi.io). Linux and macOS.

## New machine

```sh
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin init --apply jbilligmeier
```

## Day to day

| Command | What it does |
|---|---|
| `cz edit ~/.zshrc` | edit a managed file (source copy) |
| `cz diff` / `cz apply` | preview / write changes into `~` |
| `cz re-add` | pull direct edits of managed files back into the source |
| `cz cd` | open a shell in the repo to commit and push |
| `reload` | `chezmoi update` + reload zsh |

## Layout

- `dot_*` files map to `~/.*`; `*.tmpl` files are templates.
- `.chezmoiscripts/` install apt packages and GitHub-release tools (into
  `~/.local/bin`) on Linux or Homebrew packages on macOS, install oh-my-zsh and
  update it monthly, and sync LazyVim plugins.
- `.eza/` holds the vendored Tokyo Night eza theme plus custom colors;
  `private_dot_config/eza/theme.yml.tmpl` merges them. Edit `.eza/extensions.yml`.
- New shells open with a welcome screen: fastfetch
  (`private_dot_config/fastfetch/`) plus status lines from `welcome-status`.
  List services to watch in `~/.config/welcome/services` (not tracked);
  run `welcome` to show it again.
- The prompt and `eza` icons need a Nerd Font. `.zshrc` turns them on in
  terminals known to have one (Ghostty, kitty, WezTerm, and Apple Terminal, where
  a macOS script sets JetBrains Mono Nerd Font) and otherwise uses the plain
  `starship-plain.toml`. Put `NERD_FONT=1` (or `0`) in `~/.zshrc.local` to
  override, e.g. for iTerm2 or Termius with a Nerd Font set.
- Machine-specific settings and secrets go in `~/.zshrc.local` and
  `~/.gitconfig.local` (not tracked).
  atlas's `~/.gitconfig.local` points GitHub at its fine-grained-token
  helper (`git-credential-agents`, from the infra repo) instead of `gh`.
