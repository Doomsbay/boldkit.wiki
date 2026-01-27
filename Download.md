# Download and Install

[![Release](https://img.shields.io/github/v/release/Doomsbay/boldkit)](https://github.com/Doomsbay/boldkit/releases)
[![Downloads](https://img.shields.io/github/downloads/Doomsbay/boldkit/total)](https://github.com/Doomsbay/boldkit/releases)

## Current Release

- Current version: v0.2.0
- Changelog notes: https://github.com/Doomsbay/boldkit/releases/tag/v0.2.0
- Release history: https://github.com/Doomsbay/boldkit/releases

## Go CLI Binaries

Each archive contains only the executable. After extracting, place `boldkit`
(or `boldkit.exe` on Windows) somewhere in your `PATH`.

| Platform | File | Link |
|----------|------|------|
| Linux x86_64 | `boldkit_v0.1.0_linux_amd64.tar.gz` | https://github.com/Doomsbay/boldkit/releases/download/v0.2.0/boldkit_v0.2.0_linux_amd64.tar.gz |
| Linux arm64 | `boldkit_v0.1.0_linux_arm64.tar.gz` | https://github.com/Doomsbay/boldkit/releases/download/v0.2.0/boldkit_v0.2.0_linux_arm64.tar.gz |
| macOS Intel | `boldkit_v0.1.0_macos_amd64.tar.gz` | https://github.com/Doomsbay/boldkit/releases/download/v0.2.0/boldkit_v0.2.0_macos_amd64.tar.gz |
| macOS Apple Silicon | `boldkit_v0.2.0_macos_arm64.tar.gz` | https://github.com/Doomsbay/boldkit/releases/download/v0.2.0/boldkit_v0.2.0_macos_arm64.tar.gz |
| Windows 64-bit | `boldkit_v0.1.0_windows_amd64.tar.gz` | https://github.com/Doomsbay/boldkit/releases/download/v0.2.0/boldkit_v0.2.0_windows_amd64.tar.gz |

## Install with Git Clone (Shell Pipeline)

Use this if you want the bash pipeline and scripts:

```bash
git clone https://github.com/Doomsbay/boldkit.git
cd boldkit
chmod +x boldkit.sh
./boldkit.sh --help
```

## Install the Go Executable (Prebuilt)

```bash
# Extract the archive
# Linux/macOS/Windows (PowerShell tar)
tar -xzf boldkit_v0.1.0_<os>_<arch>.tar.gz

# Move into PATH (Linux/macOS)
chmod +x boldkit
sudo mv boldkit /usr/local/bin/

# Windows: move boldkit.exe somewhere on PATH (eg. system32)
```

## Build from Source (Go)

```bash
go build -o boldkit ./boldkit
```

Optional: install into your PATH.
```bash
go install ./boldkit
```

## TaxonKit

TaxonKit download and installation links:

- Installation link: https://github.com/shenwei356/taxonkit#installation
- Download page: https://github.com/shenwei356/taxonkit/releases

## Links

- Quick Start: [Quick-Start](Quick-Start)
- Usage (shell + Go): [Usage](Usage)
- BOLD datasets: https://doi.org/10.5883/DP-BOLD_Public
- Release history: https://github.com/Doomsbay/boldkit/releases
