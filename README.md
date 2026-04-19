# homebrew-tap

Homebrew tap for [livedocs](https://github.com/sjarmak/livedocs) — live documentation for codebases.

Starting with livedocs v0.2, this tap ships a **Cask** (not a Formula). Casks install pre-built binaries from GitHub Releases, which avoids a local CGO/tree-sitter build.

## Install

One-liner:

```sh
brew install --cask sjarmak/tap/livedocs
```

Or tap first, then install:

```sh
brew tap sjarmak/tap
brew install --cask livedocs
```

## Upgrade

```sh
brew upgrade --cask livedocs
```

## Uninstall

```sh
brew uninstall --cask livedocs
```

## Notes

- macOS and Linux (amd64 / arm64) are supported.
- The Cask in `Casks/livedocs.rb` is generated automatically by [GoReleaser](https://goreleaser.com) on every livedocs release — do not hand-edit it.
- Homebrew verifies the archive SHA256 on install. Release checksums are also signed with [cosign](https://github.com/sigstore/cosign) (keyless) and published alongside each livedocs release for optional manual verification.

For issues, open a ticket on the [livedocs repo](https://github.com/sjarmak/livedocs/issues).
