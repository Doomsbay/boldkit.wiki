# Quick Start

Start here after you have a BOLD data file (TSV or Parquet) and TaxonKit
installed. If you still need the tools, go to [Download](Download).

## Option 1: Shell Pipeline (boldkit.sh)

This builds the taxdump and marker FASTAs in one command:

```bash
./boldkit.sh --input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv
```

> **Note**: The shell pipeline only supports TSV input. For Parquet files, use the Go CLI below.

## Option 2: Go CLI (boldkit)

This produces the same outputs using the Go binary. Works with both TSV and Parquet:

```bash
# With TSV input
boldkit pipeline -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv

# With Parquet input (auto-detected)
boldkit pipeline -input ./BOLD_Public.27-Mar-2026.parquet
```

## Option 3: Classifier Pipeline (QC + Format)

QC a COI-5P marker FASTA and generate classifier-ready outputs (default: BLAST).

```bash
boldkit classify \
  -input ./marker_fastas/COI-5P.fasta.gz \
  -outdir ./classifier_outputs
```

Defaults:
- QC min length 200, max length 700, no ambiguous bases, dedupe on
- Per-classifier output directories
- Default classifier is BLAST (override with `-classifier`)
- Use `-markers` with `-marker-dir` to select specific markers

## Outputs:

- `bold-taxdump/` (taxdump files)
- `marker_fastas/` (marker FASTAs)

## Advanced Usage

- Shell pipeline options: [Usage](Usage#bash-pipeline)
- Go CLI commands and flags: [Usage](Usage#go-cli-commands)
