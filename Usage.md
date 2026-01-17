# Usage

Quick links: [Download](Download) | [Quick Start](Quick-Start) | [Examples](Examples)

## Table of Contents

- [Overview](#overview)
- [Bash Pipeline](#bash-pipeline)
- [Go CLI Commands](#go-cli-commands)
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

Extract taxonomy information from BOLD TSV and create input for TaxonKit.

```bash
./boldkit/boldkit extract [flags]
```

#### Flags

| Flag | Description | Default |
|------|-------------|---------|
| `-input` | Input BOLD TSV file | Required |
| `-output` | Output taxonomy TSV file | `taxonkit_input.tsv` |
| `-progress` | Show progress bar | `true` |

#### Example

```bash
./boldkit/boldkit extract \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -output ./taxonkit_input.tsv
```

#### Output Format

The output is a TSV file with columns:
- Process ID
- BIN
- Phylum
- Class
- Order
- Family
- Subfamily
- Tribe
- Genus
- Species

---

### markers

Build marker-specific FASTA files from BOLD TSV.

```bash
./boldkit/boldkit markers [flags]
```

#### Flags

| Flag | Description | Default |
|------|-------------|---------|
| `-input` | Input BOLD TSV file | Required |
| `-outdir` | Output directory for marker FASTAs | `marker_fastas` |
| `-workers` | Number of parallel workers | `8` |
| `-gzip` | Compress output files with gzip | `true` |

#### Example

```bash
./boldkit/boldkit markers \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -outdir ./marker_fastas \
  -workers 16 \
  -gzip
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
| `-input` | Input BOLD TSV file | Required |
| `-taxdump-dir` | Taxdump output directory | `bold-taxdump` |
| `-marker-dir` | Marker FASTA output directory | `marker_fastas` |
| `-releases-dir` | Release artifacts directory | `releases` |
| `-package` | Create release archives | `false` |
| `-skip-manifest` | Skip manifest.json generation | `false` |
| `-skip-checksums` | Skip SHA256SUMS.txt generation | `false` |

#### Example: Full Pipeline with Packaging

```bash
./boldkit/boldkit pipeline \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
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

### Workflow 4: Custom Pipeline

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
