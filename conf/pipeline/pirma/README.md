Pipeline Config Runbook
================
smagala/pirma

Pipeline-specific configs are auto-loaded via `custom_config_base`.
Users select an environment overlay profile (`amdp_dev`,
`pirma_local`, …) to set `static_assets` and any environment-
specific settings (AWS Batch, container registry, etc.).

# Config Files

| File                   | Description                                                  |
|------------------------|--------------------------------------------------------------|
| `params.config`        | Asset path resolution from `static_assets` (lazy closures)   |
| `containers.config`    | Per-process container image overrides                        |
| `modules.config`       | Per-process CPU, memory, and time tuning                     |
| `resource_labels.config` | AMDP workspace/workflow/run/user labels (pirma GUIDs)      |

# Load order

The driver `pipeline/pirma.config` chain-includes the files in
the order: `params` → `containers` → `modules` → `resource_labels`.
Later files can reference values set by earlier ones.

# Commands

## Local dev run

```bash
nextflow run . -profile docker,pirma_local \
  --input samplesheet.csv \
  --outdir results \
  --module FLU
```

## AMDP dev run

```bash
nextflow run smagala/pirma -r main \
  -profile docker,amdp_dev \
  --input s3://bucket/samplesheet.csv \
  --outdir s3://bucket/results \
  --module FLU
```

# Extending

Add per-process overrides to `containers.config` and `modules.config`
as new processes are introduced. Module- and platform-specific IRMA
parameters live in `modules/<module>.config` (see tech debt #31).
