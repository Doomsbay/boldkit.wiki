# BoldKit

[![CI](https://github.com/Doomsbay/boldkit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Doomsbay/boldkit/actions/workflows/ci.yml)
[![Downloads](https://img.shields.io/github/downloads/Doomsbay/boldkit/total)](https://github.com/Doomsbay/boldkit/releases)
[![License](https://img.shields.io/github/license/Doomsbay/boldkit)](https://github.com/Doomsbay/boldkit/blob/main/LICENSE)

Build NCBI-style taxonomy databases and marker-specific FASTA reference sets from BOLD public snapshots.

## Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Release Tags](#release-tags)
- [Data and Links](#data-and-links)
- [Citation](#citation)
- [License](#license)
- [Pages](#pages)

## Features

- **Taxonomy extraction**: Converts BOLD TSV or Parquet snapshots into NCBI-style taxdump files (`nodes.dmp`, `names.dmp`, `taxid.map`).
- **Marker FASTAs**: Builds compressed marker FASTA files for COI-5P, ITS, 16S, and more.
- **Two workflows**: Run the bash pipeline for simplicity or the Go CLI for speed.
- **Parquet support**: Process BOLD Parquet exports (smaller, faster) alongside traditional TSV — auto-detected by file extension.
- **QC + classifier formatting**: Filter FASTAs and generate classifier-ready inputs.
- **Release-ready output**: Packages artifacts with manifests and checksums.
- **Snapshot friendly**: Process any BOLD release for longitudinal comparisons.

## Quick Start

- [Download and install](Download)
- [Quick Start](Quick-Start)
- [Usage (shell + Go)](Usage)
- [Splits + BIOSCAN-5M](Splits-and-BIOSCAN-5M)

## Release Tags

- Go releases use `vX.Y.Z` tags (binaries).
- Data releases use `data-YYYY-MM-DD` tags (processed snapshots).
- Tags page: https://github.com/Doomsbay/boldkit/tags

## Data and Links

- BOLD data portal: https://doi.org/10.5883/DP-BOLD_Public
- GitHub releases: https://github.com/Doomsbay/boldkit/releases
- Issue tracker: https://github.com/Doomsbay/boldkit/issues

## Citation

If you use BoldKit-generated databases, please cite the BOLD snapshot:

> BOLD DNA Barcode Reference Library. Release 26-SEP-2025. https://doi.org/10.5883/DP-BOLD_Public.26-Sep-2025

## License

MIT License. See https://github.com/Doomsbay/boldkit/blob/main/LICENSE.

## Pages

- [Download](Download)
- [Quick Start](Quick-Start)
- [Usage](Usage)
- [Splits + BIOSCAN-5M](Splits-and-BIOSCAN-5M)
- [Examples](Examples)
- [FAQ](FAQ)
