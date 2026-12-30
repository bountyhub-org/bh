# BountyHub CLI

> **Moved:** `bh` is now maintained in the BountyHub monorepo
> (`bountyhub-rs/crates/bh`). This repository is no longer maintained.
> Do not use the old `cargo install bh` instructions or binaries from this
> repository's releases page — they predate the rewritten CLI and are outdated.

## Installation

Install the current `bh` binary from the latest BountyHub runner release
(downloaded from `https://api.bountyhub.org/runner/...` and verified against
the release `SHA256SUMS`):

```bash
curl -fsSL https://api.bountyhub.org/bh/install.sh | sh
```

The installer picks the target from `uname` and installs `bh` to
`/usr/local/bin` when writable, otherwise `~/.local/bin`. Set
`BOUNTYHUB_INSTALL_DIR` to choose another directory, `BOUNTYHUB_BH_VERSION`
to pin a release, or `BOUNTYHUB_DOWNLOAD_BASE` to override the release
endpoint.

## Documentation

- Overview and configuration: https://docs.bountyhub.org/bh/overview
- Command reference: https://docs.bountyhub.org/bh/commands
- Examples: https://docs.bountyhub.org/bh/examples
