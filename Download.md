# Download and Install

[![Release](https://img.shields.io/github/v/release/Doomsbay/boldkit)](https://github.com/Doomsbay/boldkit/releases)
[![Downloads](https://img.shields.io/github/downloads/Doomsbay/boldkit/total)](https://github.com/Doomsbay/boldkit/releases)

## Current Release

- Current version: v0.5.0
- Changelog notes: https://github.com/Doomsbay/boldkit/releases/tag/v0.5.0
- Release history: https://github.com/Doomsbay/boldkit/releases

## Go CLI Binaries

Each archive contains a single `boldkit` executable (or `boldkit.exe` on Windows).

| Platform | File |
|----------|------|
| Linux x86_64 | [`boldkit_v0.5.0_linux_amd64.tar.gz`](https://github.com/Doomsbay/boldkit/releases/download/v0.5.0/boldkit_v0.5.0_linux_amd64.tar.gz) |
| Linux arm64 | [`boldkit_v0.5.0_linux_arm64.tar.gz`](https://github.com/Doomsbay/boldkit/releases/download/v0.5.0/boldkit_v0.5.0_linux_arm64.tar.gz) |
| macOS Intel | [`boldkit_v0.5.0_macos_amd64.tar.gz`](https://github.com/Doomsbay/boldkit/releases/download/v0.5.0/boldkit_v0.5.0_macos_amd64.tar.gz) |
| macOS Apple Silicon | [`boldkit_v0.5.0_macos_arm64.tar.gz`](https://github.com/Doomsbay/boldkit/releases/download/v0.5.0/boldkit_v0.5.0_macos_arm64.tar.gz) |
| Windows 64-bit | [`boldkit_v0.5.0_windows_amd64.tar.gz`](https://github.com/Doomsbay/boldkit/releases/download/v0.5.0/boldkit_v0.5.0_windows_amd64.tar.gz) |

## Install Prebuilt Binary

```bash
# Download and extract (Linux/macOS)
tar -xzf boldkit_v0.5.0_<os>_<arch>.tar.gz

# Move into PATH
sudo mv boldkit /usr/local/bin/

# Verify
boldkit version
```

Windows: move `boldkit.exe` somewhere on your PATH.

## Build from Source

```bash
git clone https://github.com/Doomsbay/boldkit.git
cd boldkit

# Option A: build to dist/boldkit
make build
dist/boldkit version

# Option B: install directly to $GOPATH/bin
make install
boldkit version
```

## Install with Git Clone (Shell Pipeline)

Use this if you only need the bash pipeline and scripts (no Go required):

```bash
git clone https://github.com/Doomsbay/boldkit.git
cd boldkit
chmod +x boldkit.sh
./boldkit.sh --help
```

## TaxonKit

TaxonKit is required for taxdump generation:

- Installation: https://github.com/shenwei356/taxonkit#installation
- Downloads: https://github.com/shenwei356/taxonkit/releases

## Links

- Quick Start: [Quick-Start](Quick-Start)
- Usage (shell + Go): [Usage](Usage)
- BOLD datasets: https://doi.org/10.5883/DP-BOLD_Public
- Release history: https://github.com/Doomsbay/boldkit/releases
