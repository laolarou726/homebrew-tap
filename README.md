# Homebrew Tap for Pawsh

Official [Homebrew](https://brew.sh) tap for [**Pawsh**](https://github.com/laolarou726/Pawsh) — a fast, GPU-accelerated terminal emulator and pure-Rust remote workstation.

## Install

```bash
brew install --cask laolarou726/tap/pawsh
```

## Upgrade

```bash
brew upgrade --cask laolarou726/tap/pawsh
```

## Uninstall

```bash
brew uninstall --cask pawsh
# Remove all local settings and caches as well:
brew uninstall --cask --zap pawsh
```

> **Note (macOS Gatekeeper):** Prebuilt macOS releases are currently ad-hoc signed rather than Apple-notarized. If macOS blocks the first launch, allow Pawsh in **System Settings → Privacy & Security**, or run:
>
> ```bash
> xattr -dr com.apple.quarantine /Applications/Pawsh.app
> ```
