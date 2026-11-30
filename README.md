# nikbucher's Homebrew Tap

Homebrew tap for my CLI tools and macOS apps.

## Install

```bash
brew tap nikbucher/tap
```

## Install Packages

```bash
# formula
brew install nikbucher/tap/<name>

# cask
brew install --cask nikbucher/tap/<name>
```

## Packages

### Formulae

- [`clockify-to-solidtime`](https://github.com/nikbucher/clockify-to-solidtime) — CLI tool to migrate time tracking data (clients, projects, time entries, tags) from Clockify to Solidtime
- [`idgen`](https://github.com/nikbucher/idgen) — CLI tool for generating random NanoID-style identifiers
- [`konzertmeister-cli`](https://github.com/nikbucher/konzertmeister-cli) — CLI for the Konzertmeister API — manage appointments for music groups

### Casks

- [`audio-snip`](https://github.com/nikbucher/audio-snip) — Extract audio from video files using FFmpeg
- [`freetube`](https://freetubeapp.io/) — YouTube player focusing on privacy
- [`mark-text`](https://github.com/marktext/marktext) — Markdown editor

`freetube` and `mark-text` are not notarized, so homebrew/cask disabled them. These casks remove the
quarantine attribute from the installed app; versions are bumped weekly by `.github/workflows/bump-casks.yml`,
which merges each bump automatically once the cask installs on the macOS runner.

## Update / Uninstall

```bash
brew update
brew upgrade

brew uninstall <formula>
brew uninstall --cask <cask>
```

## Notes

- Run `brew info nikbucher/tap/<name>` for per-tool caveats (permissions, setup steps, etc.).
