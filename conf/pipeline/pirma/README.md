Pipeline Config Runbook
================
smagala/pirma

Pipeline-specific configs are auto-loaded via `custom_config_base`.
Users select an environment overlay profile (`amdp_dev`,
`pirma_local`, …) to set `static_assets` and any environment-
specific settings (AWS Batch, container registry, etc.).

# Config Files

| File                     | Description                                                  |
|--------------------------|--------------------------------------------------------------|
| `params.config`          | Asset path resolution from `static_assets` (lazy closures)   |
| `containers.config`      | Per-process container image overrides                        |
| `modules.config`         | Per-process CPU, memory, and time tuning                     |
| `resource_labels.config` | AMDP workspace/workflow/run/user labels (pirma GUIDs)        |
| `modules/*.config`       | IRMA algorithmic parameter overlays (see Layering below)     |

# Driver load order

The driver `pipeline/pirma.config` chain-includes in this order:

1. `params.config`
2. `containers.config`
3. `modules.config`
4. `resource_labels.config`
5. `modules/defaults.config` — IRMA global defaults, always loaded
6. `modules/<module>.config` — loaded when `--module` is set
7. `modules/<module>/<platform>.config` — loaded when `--module` + `--platform` are set

Later files override values set by earlier ones.

# IRMA parameter layering

Pirma ports every IRMA shell config (`defaults.sh`, `FLU/config/defaults.sh`,
`FLU/config/FLU-minion.sh`, …) into Nextflow `params` files. The load order
mirrors IRMA's own `source` order so behaviour is identical:

```
modules/defaults.config           (~60 params, IRMA global defaults.sh)
       │
       ▼  overridden by
modules/<module>.config           (e.g. flu.config — FLU init.sh)
       │
       ▼  overridden by
modules/<module>/<platform>.config  (e.g. flu/nanopore.config — FLU-minion.sh)
```

- `modules/defaults.config` — every value from IRMA's top-level `defaults.sh`
  that pirma cares about. Grid / qsub / ALLOW_TMP / proc-count settings are
  intentionally omitted because Nextflow owns execution.
- `modules/<module>.config` — only the values that differ from
  `defaults.config`. Keep these files diff-style, not full copies. Each
  module file also declares its lazy asset paths (e.g. `flu_reference`,
  `flu_profiles`) against `params.module_assets_root`.
- `modules/<module>/<platform>.config` — only the values that differ from
  `<module>.config`. Again, keep them diff-style. `modules/flu/illumina.config`
  is an intentional no-op (IRMA's FLU.sh is metadata-only, so Illumina-PE is
  the implied baseline for everything above it).

IRMA's "platform" directory is actually a mix of sequencing platforms
(minion, pacbio, pgm, roche) and biological / QC config variants (avian,
lowQC, sensitive, fast, …). Pirma's `--platform` flag has no enum — any
file under `modules/<module>/<name>.config` is a valid value. The configs
repo is the source of truth.

## Adding a module

1. Create `modules/<module>.config` with just the diff from `defaults.config`.
2. Declare lazy asset paths against `params.module_assets_root`:
   ```groovy
   params {
       <module>_reference = "${-> params.module_assets_root}/<MODULE>/reference/consensus.fasta"
       <module>_profiles  = "${-> params.module_assets_root}/<MODULE>/profiles"
   }
   ```
3. (Optional) Create `modules/<module>/<platform>.config` for each
   platform variant, again diff-style.

No change to the driver is needed — `pipeline/pirma.config` selects the
module file from `params.module` at parse time.

# Commands

## Local dev run (local checkout of smagala/configs)

```bash
nextflow run . -profile docker,pirma_local \
  --input samplesheet.csv \
  --outdir results \
  --module FLU \
  --custom_config_base $PWD/../configs
```

## Local dev run (fetching configs from GitHub)

```bash
nextflow run . -profile docker,pirma_local \
  --input samplesheet.csv \
  --outdir results \
  --module FLU
```
(`custom_config_base` defaults to `https://raw.githubusercontent.com/smagala/configs/main`.)

## AMDP dev run

```bash
nextflow run smagala/pirma -r main \
  -profile docker,amdp_dev \
  --input s3://bucket/samplesheet.csv \
  --outdir s3://bucket/results \
  --module FLU
```

## FLU on Nanopore

```bash
nextflow run . -profile docker,pirma_local \
  --input samplesheet.csv \
  --outdir results \
  --module FLU \
  --platform nanopore
```

# Extending

Add per-process overrides to `containers.config` and `modules.config`
as new processes are introduced. Module- and platform-specific IRMA
parameters live under `modules/` — see Layering above.
