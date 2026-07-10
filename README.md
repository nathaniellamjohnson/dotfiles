# Dotfiles

Nathaniel's personal configuration managed with **chezmoi**.

Brewfile lists packages installed as of 7/10/2026.

## Edit

```bash
chezmoi edit ~/.zshrc
```

## Preview changes

```bash
chezmoi diff
```

## Apply changes

```bash
chezmoi apply
```

## Update repository

```bash
cd "$(chezmoi source-path)"
git add .
git commit -m "Update dotfiles"
git push
```

## Install on a new machine

```bash
chezmoi init https://github.com/<username>/dotfiles.git
chezmoi apply
```
