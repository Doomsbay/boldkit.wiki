# Usage

Quick links: [Download](Download) | [Quick Start](Quick-Start) | [Examples](Examples) | [Splits + BIOSCAN-5M](Splits-and-BIOSCAN-5M)

## Table of Contents

- [Overview](#overview)
- [Bash Pipeline](#bash-pipeline)
- [Go CLI Commands](#go-cli-commands)
- [split](#split)
- [Splits + BIOSCAN-5M](Splits-and-BIOSCAN-5M)
- [Step-by-Step Manual Execution](#step-by-step-manual-execution)
- [Common Workflows](#common-workflows)
- [Performance Tips](#performance-tips)
- [Next Steps](#next-steps)

## Overview

BoldKit provides both a bash pipeline and a Go CLI for building taxonomy databases and marker FASTAs from BOLD snapshots.

### Choosing Between Bash and Go CLI

| Feature | Bash Pipeline | Go CLI |
|---------|---------------|--------|
| **Ease of Use** | Simple, one command | More control, individual commands |
| **Performance** | Slower | Faster, especially for large datasets |
| **Dependencies** | Bash, awk, TaxonKit | Go binary (no other deps) |
| **Flexibility** | Fixed pipeline | Individual commands for custom workflows |
| **Memory Usage** | Higher | Lower, more efficient |

## Bash Pipeline

The bash pipeline (`boldkit.sh`) runs all steps in sequence with simple flags.
You can also run each script individually for custom workflows.

### Basic Usage

```bash
./boldkit.sh --input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv
```

> **Note**: The bash pipeline only supports TSV input. For Parquet files, use the Go CLI commands below.

### With Packaging

```bash
./boldkit.sh \
  --input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  --package
```

### Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `--input` | Path to BOLD TSV file | Required |
| `--taxonkit-input` | Output path for taxonomy TSV | `taxonkit_input.tsv` |
| `--taxdump-dir` | Taxdump output directory | `bold-taxdump` |
| `--marker-dir` | Marker FASTA output directory | `marker_fastas` |
| `--releases-dir` | Release artifacts directory | `releases` |
| `--package` | Create release archives | `false` |
| `--skip-manifest` | Skip manifest.json generation | `false` |
| `--skip-checksums` | Skip SHA256SUMS.txt generation | `false` |
| `--help` | Show help message | - |

### Example: Custom Directories

```bash
./boldkit.sh \
  --input ./data/BOLD_Public.26-Sep-2025.tsv \
  --taxonkit-input ./output/taxonomy.tsv \
  --taxdump-dir ./output/taxdump \
  --marker-dir ./output/markers \
  --releases-dir ./output/releases \
  --package
```

## Go CLI Commands

The Go CLI provides individual commands for flexibility and better performance.

### extract

Extract taxonomy information from BOLD data (TSV or Parquet) and create input for TaxonKit.

```bash
./boldkit/boldkit extract [flags]
```

#### Flags

| Flag | Description | Default |
|------|-------------|---------|
| `-input` | Input BOLD file (TSV, TSV.GZ, or Parquet) | Required |
| `-output` | Output taxonomy TSV file | `taxonkit_input.tsv` |
| `-curate-protocol` | Extraction curation profile (`none`, `bioscan-5m`) | `none` |
| `-curate-report` | Optional curation JSON report path (BIOSCAN mode) | (empty) |
| `-curate-audit` | Optional curation audit TSV path (BIOSCAN mode) | (empty) |
| `-progress` | Show progress bar | `true` |

#### Example

```bash
# With TSV input
./boldkit/boldkit extract \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -output ./taxonkit_input.tsv

# With Parquet input (auto-detected)
./boldkit/boldkit extract \
  -input ./BOLD_Public.27-Mar-2026.parquet \
  -output ./taxonkit_input.tsv

# With BIOSCAN curation + trace outputs
./boldkit/boldkit extract \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -output ./taxonkit_input.tsv \
  -curate-protocol bioscan-5m \
  -curate-report ./extract_curation_report.json \
  -curate-audit ./extract_curation_audit.tsv
```

#### Output Format

The output is a TSV file with columns:
- `kingdom`
- `phylum`
- `class`
- `order`
- `family`
- `subfamily`
- `tribe`
- `genus`
- `species`
- `processid`

When `-curate-protocol bioscan-5m` is used:
- Placeholder labels are normalized to empty.
- Subfamily gaps are filled for `family+tribe` rows.
- Genus/species consistency is enforced.
- Open/empty species become BIN-based provisional labels (`Genus sp. BIN`).
- BIN canonical species are reused only for non-conflicted BINs.
- `PROCESSID` is not used as a species suffix fallback.
- Optional report/audit files can be emitted with `-curate-report` and `-curate-audit`.

---

### markers

Build marker-specific FASTA files from BOLD data (TSV or Parquet).

```bash
./boldkit/boldkit markers [flags]
```

#### Flags

| Flag | Description | Default |
|------|-------------|---------|
| `-input` | Input BOLD file (TSV, TSV.GZ, or Parquet) | Required |
| `-outdir` | Output directory for marker FASTAs | `marker_fastas` |
| `-workers` | Number of parallel workers | `8` |
| `-gzip` | Compress output files with gzip | `true` |

#### Example

```bash
# With TSV input
./boldkit/boldkit markers \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -outdir ./marker_fastas \
  -workers 16 \
  -gzip

# With Parquet input (auto-detected)
./boldkit/boldkit markers \
  -input ./BOLD_Public.27-Mar-2026.parquet \
  -outdir ./marker_fastas \
  -workers 16
```

#### Supported Markers

- COI-5P (Cytochrome oxidase I)
- ITS (Internal Transcribed Spacer)
- 16S (16S ribosomal RNA)
- And other genetic markers available in BOLD

---

### pipeline

Run the complete BoldKit pipeline with all steps.

```bash
./boldkit/boldkit pipeline [flags]
```

#### Flags

| Flag | Description | Default |
|------|-------------|---------|
| `-input` | Input BOLD file (TSV, TSV.GZ, or Parquet) | Required |
| `-taxdump-dir` | Taxdump output directory | `bold-taxdump` |
| `-marker-dir` | Marker FASTA output directory | `marker_fastas` |
| `-releases-dir` | Release artifacts directory | `releases` |
| `-package` | Create release archives | `false` |
| `-skip-manifest` | Skip manifest.json generation | `false` |
| `-skip-checksums` | Skip SHA256SUMS.txt generation | `false` |
| `-extract-curate-protocol` | Extraction curation profile (`none`, `bioscan-5m`) | `none` |
| `-extract-curate-report` | Optional extraction curation JSON report path | (empty) |
| `-extract-curate-audit` | Optional extraction curation audit TSV path | (empty) |

#### Example: Full Pipeline with Packaging

```bash
# With TSV input
./boldkit/boldkit pipeline \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -taxdump-dir ./bold-taxdump \
  -marker-dir ./marker_fastas \
  -releases-dir ./releases \
  -package

# With Parquet input (auto-detected, faster)
./boldkit/boldkit pipeline \
  -input ./BOLD_Public.27-Mar-2026.parquet \
  -taxdump-dir ./bold-taxdump \
  -marker-dir ./marker_fastas \
  -releases-dir ./releases \
  -package
```

#### Example: Pipeline Without Packaging

```bash
./boldkit/boldkit pipeline \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -taxdump-dir ./bold-taxdump \
  -marker-dir ./marker_fastas
```

---

### qc

Filter a FASTA with quality rules and (optionally) require complete taxonomy ranks.

```bash
./boldkit/boldkit qc [flags]
```

#### Flags

| Flag | Description | Default |
|------|-------------|---------|
| `-input` | Input FASTA/FASTA.gz | Required |
| `-output` | Output FASTA | Required |
| `-taxdump-dir` | Taxdump directory with `nodes.dmp`, `names.dmp`, `taxid.map` | `bold-taxdump` |
| `-taxid-map` | Override `taxid.map` path | (empty) |
| `-require-ranks` | Comma-separated ranks required to keep a sequence | `kingdom,phylum,class,order,family,genus,species` |
| `-min-length` | Minimum cleaned length (0 disables) | `0` |
| `-max-length` | Maximum cleaned length (0 disables) | `0` |
| `-max-n` | Maximum N count (-1 disables) | `-1` |
| `-max-ambig` | Maximum IUPAC ambiguous count (-1 disables) | `-1` |
| `-max-invalid` | Maximum invalid character count | `0` |
| `-dedupe` | Drop duplicate sequences | `true` |
| `-dedupe-ids` | Drop duplicate IDs | `true` |
| `-progress` | Show progress bar (approximate) | `true` |
| `-report` | Optional JSON report path | (empty) |

Progress uses input byte size, so the percentage is an estimate (especially for `.gz` inputs).

#### Example

```bash
./boldkit/boldkit qc \
  -input ./marker_fastas/COI-5P.fasta.gz \
  -output ./marker_fastas_qc/COI-5P.fasta \
  -taxdump-dir ./bold-taxdump \
  -min-length 200 \
  -max-length 700 \
  -max-n 0 \
  -max-ambig 0
```

---

### format

Generate classifier-specific FASTA and mapping outputs from a FASTA + taxdump.

```bash
./boldkit/boldkit format [flags]
```

#### Flags

| Flag | Description | Default |
|------|-------------|---------|
| `-input` | Input FASTA/FASTA.gz | Required |
| `-outdir` | Output directory | `formatted` |
| `-classifier` | Comma-separated classifiers | `blast,kraken2,sintax` |
| `-require-ranks` | Comma-separated ranks required to keep a sequence | `kingdom,phylum,class,order,family,genus,species` |
| `-taxdump-dir` | Taxdump directory with `nodes.dmp`, `names.dmp`, `taxid.map` | `bold-taxdump` |
| `-taxid-map` | Override `taxid.map` path | (empty) |
| `-progress` | Show progress bar (approximate) | `true` |
| `-report` | Optional JSON report path | (empty) |

Progress uses input byte size, so the percentage is an estimate (especially for `.gz` inputs).

Supported classifiers:
- `blast` (outputs `blast.fasta`, `blast_seqid2taxid.map`)
- `kraken2` (outputs `kraken2.fasta` with `kraken:taxid` headers)
- `sintax` (outputs `sintax.fasta` with `tax=` headers)
- `rdp` (outputs `rdp_seqs.fasta`, `rdp_lineage.tsv`)
- `idtaxa` (outputs `idtaxa_seqs.fasta`, `idtaxa_lineage.tsv`)
- `protax` (legacy output path: `protax_seqs.fasta`, `protax_seqid2tax.tsv`; currently under review while evaluating PROTAX-GPU)

#### Example

```bash
./boldkit/boldkit format \
  -input ./marker_fastas_qc/COI-5P.fasta \
  -outdir ./classifier_inputs \
  -classifier blast
```

---

### classify

Run QC + classifier formatting as a single pipeline.

```bash
./boldkit/boldkit classify [flags]
```

#### Flags

| Flag | Description | Default |
|------|-------------|---------|
| `-input` | Input FASTA/FASTA.gz | Required |
| `-outdir` | Output directory | `classifier_outputs` |
| `-classifier` | Comma-separated classifiers | `blast` |
| `-marker-dir` | Marker FASTA directory (used when `-input` is empty) | `marker_fastas` |
| `-markers` | Comma-separated markers to process (used when `-input` is empty) | `COI-5P` |
| `-taxdump-dir` | Taxdump directory | `bold-taxdump` |
| `-taxid-map` | Override `taxid.map` path | (empty) |
| `-require-ranks` | Ranks required to keep sequences | `kingdom,phylum,class,order,family,genus,species` |
| `-qc-min-length` | QC minimum length | `200` |
| `-qc-max-length` | QC maximum length | `700` |
| `-qc-max-n` | QC maximum N count | `0` |
| `-qc-max-ambig` | QC maximum IUPAC ambiguous count | `0` |
| `-qc-max-invalid` | QC maximum invalid count | `0` |
| `-qc-dedupe` | QC drop duplicate sequences | `true` |
| `-qc-dedupe-ids` | QC drop duplicate IDs | `true` |
| `-qc-progress` | Show QC progress bar (approximate) | `true` |
| `-format-progress` | Show format progress bar (approximate) | `true` |
| `-qc-only` | Run QC only | `false` |
| `-compress` | Compress classifier output dirs | `false` |
| `-force` | Overwrite existing archives | `false` |

Progress uses input byte size, so the percentage is an estimate (especially for `.gz` inputs).

#### Example

```bash
./boldkit/boldkit classify \
  -input ./marker_fastas/COI-5P.fasta.gz \
  -outdir ./classifier_outputs \
  -compress
```

Process multiple markers from a directory:

```bash
./boldkit/boldkit classify \
  -marker-dir ./marker_fastas \
  -markers COI-5P,ITS \
  -outdir ./classifier_outputs
```

---

### split

Run the open/closed-world library workflow in one command:
1) QC input FASTA
2) assign closed/open/heldout/pretrain splits
3) prune taxdump to `seen_train`
4) format classifier libraries from pruned taxonomy

```bash
./boldkit/boldkit split [flags]
```

#### Flags

| Flag | Description | Default |
|------|-------------|---------|
| `-input` | Input FASTA/FASTA.gz | (empty; use marker mode) |
| `-outdir` | Output directory | `libraries` |
| `-marker-dir` | Marker FASTA directory (used when `-input` is empty) | `marker_fastas` |
| `-markers` | Comma-separated markers to process | `COI-5P` |
| `-classifier` | Comma-separated format targets | `blast,kraken2,sintax` |
| `-taxdump-dir` | Taxdump directory | `bold-taxdump` |
| `-taxid-map` | Override taxid map path | (empty) |
| `-taxonkit-input` | Taxonomy label TSV | `taxonkit_input.tsv` |
| `-require-ranks` | Required ranks for QC and formatting | `kingdom,phylum,class,order,family,genus,species` |
| `-run-qc` | Run QC before split | `true` |
| `-qc-min-length` | QC minimum length | `200` |
| `-qc-max-length` | QC maximum length | `700` |
| `-qc-max-n` | QC maximum N count | `0` |
| `-qc-max-ambig` | QC maximum IUPAC ambiguous count | `0` |
| `-qc-max-invalid` | QC maximum invalid count | `0` |
| `-qc-dedupe` | QC drop duplicate sequences | `true` |
| `-qc-dedupe-ids` | QC drop duplicate IDs | `true` |
| `-qc-progress` | Show QC progress bar | `true` |
| `-format-progress` | Show format progress bar | `true` |

#### Output layout

For each marker, outputs are written to `libraries/<marker>/`:
- `seen_train.fasta`, `seen_val.fasta`, `seen_test.fasta`
- `test_unseen.fasta`, `val_unseen.fasta`, `keys_unseen.fasta`
- `other_heldout.fasta`, `pretrain.fasta`
- `taxdump_pruned/{nodes.dmp,names.dmp,taxid.map}`
- `formatted/*` (classifier reference libraries)
- `split_report.json`

Detailed split logic and BIOSCAN extraction curation workflow: [Splits + BIOSCAN-5M](Splits-and-BIOSCAN-5M).

#### Example (single marker)

```bash
./boldkit/boldkit split \
  -marker-dir ./marker_fastas \
  -markers COI-5P \
  -outdir ./libraries \
  -taxdump-dir ./bold-taxdump \
  -taxonkit-input ./taxonkit_input.tsv \
  -classifier blast,kraken2,sintax,rdp,idtaxa
```

> PROTAX note: PROTAX support is currently under review while evaluating PROTAX-GPU and discussing library build/intake requirements with the maintainer.

---

### package

Package generated files into release archives.

```bash
./boldkit/boldkit package [flags]
```

#### Flags

| Flag | Description | Default |
|------|-------------|---------|
| `-taxonkit-output` | Path to taxonkit_input.tsv | Required |
| `-taxdump-dir` | Taxdump directory | Required |
| `-marker-dir` | Marker FASTA directory | Required |
| `-releases-dir` | Output directory for releases | `releases` |
| `-snapshot-id` | Snapshot ID for naming | Auto-detected |
| `-move` | Move source directories after packaging | `false` |

#### Example: Package with Custom Snapshot ID

```bash
./boldkit/boldkit package \
  -taxonkit-output ./taxonkit_input.tsv \
  -taxdump-dir ./bold-taxdump \
  -marker-dir ./marker_fastas \
  -releases-dir ./releases \
  -snapshot-id "2025-01-15"
```

#### Example: Package and Move Source

```bash
./boldkit/boldkit package \
  -taxonkit-output ./taxonkit_input.tsv \
  -taxdump-dir ./bold-taxdump \
  -marker-dir ./marker_fastas \
  -releases-dir ./releases \
  -move
```

## Step-by-Step Manual Execution

You can also run each step manually using the individual scripts:

```bash
# 1) Extract taxonomy
./scripts/01_extract_taxonomy_from_bold.sh \
  ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  ./taxonkit_input.tsv

# 2) Build taxdump
./scripts/02_build_ncbi_taxdump.sh \
  ./taxonkit_input.tsv \
  ./bold-taxdump

# 3) Build marker FASTAs
./scripts/03_build_marker_fastas.sh \
  ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  ./marker_fastas

# 4) Package artifacts
./scripts/04_package_reference_db.sh \
  ./taxonkit_input.tsv \
  ./bold-taxdump \
  ./marker_fastas \
  ./releases
```

## Common Workflows

### Workflow 1: Quick Taxdump Only

If you only need the taxonomy database:

```bash
# Bash pipeline
./boldkit.sh \
  --input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv

# Go CLI
./boldkit/boldkit extract \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -output ./taxonkit_input.tsv

# Then run TaxonKit manually
taxonkit create-taxdump -i taxonkit_input.tsv -O bold-taxdump
```

### Workflow 2: Marker FASTAs Only

If you only need genetic marker sequences:

```bash
# Go CLI
./boldkit/boldkit markers \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -outdir ./marker_fastas \
  -workers 16
```

### Workflow 3: Complete Release Package

For a full release with archives and checksums:

```bash
# Bash pipeline
./boldkit.sh \
  --input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  --package

# Go CLI
./boldkit/boldkit pipeline \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -taxdump-dir ./bold-taxdump \
  -marker-dir ./marker_fastas \
  -releases-dir ./releases \
  -package
```

### Workflow 4: Full Pipeline + Split Libraries

Use this when you want benchmark-ready libraries after base precompute:

```bash
# 1) Build taxonkit_input + taxdump + marker FASTAs
./boldkit/boldkit pipeline \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -taxonkit-output ./taxonkit_input.tsv \
  -taxdump-dir ./bold-taxdump \
  -marker-dir ./marker_fastas

# 2) Build open/closed-world libraries from marker FASTAs
./boldkit/boldkit split \
  -marker-dir ./marker_fastas \
  -markers COI-5P \
  -outdir ./libraries \
  -taxdump-dir ./bold-taxdump \
  -taxonkit-input ./taxonkit_input.tsv \
  -classifier blast,kraken2,sintax,rdp,idtaxa
```

### Workflow 5: Custom Pipeline

Combine individual commands for a custom workflow:

```bash
# Step 1: Extract taxonomy
./boldkit/boldkit extract \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -output ./taxonkit_input.tsv

# Step 2: Build taxdump (manual)
taxonkit create-taxdump -i taxonkit_input.tsv -O bold-taxdump

# Step 3: Build markers with custom settings
./boldkit/boldkit markers \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -outdir ./marker_fastas \
  -workers 32

# Step 4: Package with custom snapshot ID
./boldkit/boldkit package \
  -taxonkit-output ./taxonkit_input.tsv \
  -taxdump-dir ./bold-taxdump \
  -marker-dir ./marker_fastas \
  -releases-dir ./releases \
  -snapshot-id "custom-2025"
```

### Workflow 6: Classifier Pipeline Script

Use the bash wrapper to run QC + classifier formatting on COI-5P.

```bash
# Defaults: blast only, QC min 200 max 700, no ambig, dedupe
./scripts/07_classifier_pipeline.sh \
  ./marker_fastas/COI-5P.fasta.gz \
  ./classifier_outputs \
  ./bold-taxdump

# Enable output compression
COMPRESS_OUTPUT=true ./scripts/07_classifier_pipeline.sh \
  ./marker_fastas/COI-5P.fasta.gz \
  ./classifier_outputs \
  ./bold-taxdump
```

## Performance Tips

1. **Use Go CLI**: The Go CLI is significantly faster than the bash pipeline
2. **Increase Workers**: Use more workers for marker generation on multi-core systems
   ```bash
   ./boldkit/boldkit markers -workers 32
   ```
3. **Use SSD**: Store input and output on fast storage for better I/O performance
4. **Compress Output**: Enable gzip compression to save disk space (default: enabled)
5. **Memory**: Ensure sufficient RAM (8GB+ recommended for full BOLD snapshots)

## Next Steps

- [Examples](Examples) - See real-world workflow examples
- [FAQ](FAQ) - Common questions and troubleshooting
