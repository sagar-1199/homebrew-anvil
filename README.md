# homebrew-anvil

Homebrew tap for [Anvil](https://github.com/sagar-1199/anvil-harness) —
a local TUI for any coding agent (Claude Code, Codex, …).

## Install

```bash
# 1. Install the CLI (the .app launcher needs this on PATH)
pipx install anvil-harness

# 2. Add the tap + install the .app
brew tap sagar-1199/anvil
brew install --cask anvil
```

Then launch via Spotlight or `open -a Anvil`.

## What's here

- `Casks/anvil.rb` — the `.app` launcher bundle.

The CLI itself (`anvil-harness`) is distributed via PyPI, not Homebrew —
bundling 40+ transitive Python deps as brew resources adds maintenance
burden out of proportion for a personal-scale OSS project. `pipx` handles
this cleanly already.

## License

The tap repo is MIT — see the main [anvil-harness LICENSE](https://github.com/sagar-1199/anvil-harness/blob/main/LICENSE).
