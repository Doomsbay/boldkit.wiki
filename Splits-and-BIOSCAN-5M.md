# Splits + BIOSCAN-5M

Quick links: [Home](Home) | [Usage](Usage) | [Quick Start](Quick-Start)

This page documents how BoldKit processes taxonomy labels with the optional BIOSCAN-5M extraction profile, and how `split` builds deterministic open/closed-world libraries.

## 1) BIOSCAN-5M extraction curation

Enable with:

```bash
./boldkit/boldkit extract \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -output ./taxonkit_input.tsv \
  -curate-protocol bioscan-5m
```

Equivalent pass-through in full pipeline:

```bash
./boldkit/boldkit pipeline \
  -input ./BOLD_Public.26-Sep-2025/BOLD_Public.26-Sep-2025.tsv \
  -extract-curate-protocol bioscan-5m
```

### Processing stages

1. **BIN priming pass**
   - Reads `bin_uri`, `genus`, `species`.
   - Collects only resolved species labels per BIN.
   - Builds deterministic BIN decisions before row curation.

2. **Row curation pass**
   - Normalizes placeholders and whitespace.
   - Applies taxonomy repair rules.
   - Reuses BIN canonical species only when BIN decision is accepted.

### Rules applied

- **Placeholder normalization**
  - Normalizes common null-like tokens (for example: `None`, `NA`, `NULL`, `unknown`) to empty values.
  - Trims and collapses repeated whitespace.

- **Missing-rank handling**
  - If `family` and `tribe` are present but `subfamily` is missing:
    - `subfamily = "<family> subfam. incertae sedis"`

- **Genus/species consistency**
  - If species is epithet-only and genus exists, species becomes `Genus epithet`.
  - If species is resolved but genus is missing, genus is inferred from species.
  - If genus and resolved species genus conflict, species is demoted to provisional `Genus sp. BIN`.

- **Open nomenclature / empty species**
  - Open labels (for example `sp.`, `cf.`, `aff.`) are treated as unresolved.
  - Unresolved labels are converted to provisional `Genus sp. BIN` when possible.

- **No PROCESSID fallback in BIOSCAN mode**
  - BIOSCAN profile does **not** use `PROCESSID` in provisional species labels.
  - If BIN is missing, provisional species is left empty.

### BIN canonical species reuse and conflicts

For each BIN, resolved species votes are tallied.

- Accept BIN canonical species if:
  - there is exactly one resolved species, **or**
  - there is a unique strict majority (>50%).

- Mark BIN as conflicted otherwise (tie or no strict majority).
  - Conflicted BINs do not propagate a canonical species to unresolved rows.

This keeps transfer conservative and deterministic.

### Trace outputs

Optional outputs:

```bash
-curate-report ./extract_curation_report.json
-curate-audit  ./extract_curation_audit.tsv
```

- **Report JSON**: protocol, ruleset version, BIN summary (`observed/canonical/conflicted`), and rule counters.
- **Audit TSV**: per-record before/after genus/species/subfamily plus applied rule tags (changed rows only).

## 2) Split workflow

Run split directly on marker FASTAs:

```bash
./boldkit/boldkit split \
  -marker-dir ./marker_fastas \
  -markers COI-5P \
  -outdir ./libraries \
  -taxdump-dir ./bold-taxdump \
  -taxonkit-input ./taxonkit_input.tsv
```

### Split stages

1. **Optional QC**
   - Length/ambiguity/invalid filtering, dedupe, and optional required-rank checks.

2. **Label loading**
   - Species labels are loaded from `taxonkit_input.tsv` by `processid`.
   - Missing/invalid species labels are routed to `pretrain`.

3. **Barcode grouping**
   - Sequences are grouped by barcode hash (`md5(sequence)`).
   - Barcode groups mapping to multiple species labels are routed to `pretrain`.

4. **Class assignment**
   - Remaining groups are assigned by species class:
     - `seen_*` if class has enough data.
     - Otherwise deterministically routed to `unseen_*` or `other_heldout`.

5. **Write split FASTAs**
   - `seen_train`, `seen_val`, `seen_test`
   - `test_unseen`, `val_unseen`, `keys_unseen`
   - `other_heldout`, `pretrain`

6. **Prune taxdump from seen_train**
   - Keep only `seen_train` taxids and their ancestors.
   - Write `taxdump_pruned/{nodes.dmp,names.dmp,taxid.map}`.

7. **Format classifier libraries**
   - Uses `seen_train.fasta` + pruned taxdump.
   - Writes classifier-ready outputs under `formatted/`.

### Determinism guarantees

- No random split assignment.
- Deterministic hashing and stable ordering.
- Same input + same flags => same split layout and taxdump pruning.

## 3) Practical recommendations

- Use BIOSCAN extraction (`bioscan-5m`) before split when you want stricter, BIN-aware labels.
- Keep `taxonkit_input.tsv`, `split_report.json`, and extraction curation report together for reproducibility.
- When comparing runs, compare:
  - extraction curation report deltas,
  - split class/record counts,
  - formatted library record counts.
