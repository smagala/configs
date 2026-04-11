smagala/pirma-configs
=====================

Shared Nextflow configuration for [smagala/pirma](https://github.com/smagala/pirma),
modelled on [amd-ph-core/configs](https://github.com/amd-ph-core/configs).

This repo is auto-loaded by the pipeline's `nextflow.config` through
the `custom_config_base` mechanism. See [conf/pipeline/pirma/README.md](conf/pipeline/pirma/README.md)
for usage.

# Layout

```
.
├── pirma_custom.config                 # Top-level profile loader (auto-loaded)
├── pipeline/
│   └── pirma.config                    # Pipeline driver (auto-loaded)
└── conf/
    ├── amdp/                           # CDC AMDP environment overlays
    │   ├── amdp-dev.config
    │   ├── amdp-tst.config
    │   ├── amdp-uat.config
    │   ├── amdp-prd.config
    │   └── amdp-spoke.config
    ├── local/
    │   └── pirma-local.config          # Laptop / dev overlay
    └── pipeline/
        └── pirma/
            ├── README.md
            ├── params.config           # Lazy static_assets path resolution
            ├── containers.config       # Per-process container overrides
            ├── modules.config          # Per-process resource tuning
            └── resource_labels.config  # AMDP labels (pirma GUIDs)
```

# How it wires up to the pipeline

`smagala/pirma/nextflow.config` points `custom_config_base` at this
repo. Two auto-loaded includes pull in everything:

```groovy
// Profile definitions (amdp_*, pirma_local, …)
includeConfig "${params.custom_config_base}/pirma_custom.config"

// Pipeline driver (params, containers, modules, labels)
includeConfig "${params.custom_config_base}/pipeline/pirma.config"
```

`custom_config_base` can be a GitHub raw URL (prod) or a local
filesystem path (dev) — Nextflow's `includeConfig` supports both.
During local development, point it at this directory:

```
custom_config_base = "${projectDir}/../configs"
```

# Overlays

Environment overlay files under `conf/amdp/` and `conf/local/` set:

- `static_assets` — root of the pathogen module asset tree
- `docker.registry` / `podman.registry` — container registry prefix
- `workDir` — Nextflow scratch location (local or s3://)
- `process.executor` / `process.queue` — compute backend
- `aws.*` — AWS Batch settings (AMDP only)

The pipeline driver's `params.config` uses **lazy closure GStrings**
(`"${-> params.static_assets}/..."`) so that when an overlay sets
`static_assets` via `-profile`, all dependent asset paths resolve
correctly at access time — not at config parse time.

# Resource labels

`resource_labels.config` tags every process with AMDP identifiers:

| Label            | Value                                                |
|------------------|------------------------------------------------------|
| `AMDP-Workspace` | `PRG-f8ee6ac2-dfed-482e-b21d-264732388b0d`           |
| `AMDP-Workflow`  | `WKFLW-b7dead9b-cbdb-417e-97d7-71ca21bc4b64`         |
| `AMDP-Run`       | `Development_<runName>_<sessionId>` (runtime)        |
| `AMDP-User`      | `System.getProperty('user.name')`                    |

The GUIDs are unique to pirma and follow the AMDP naming convention
(`PRG-` for workspace, `WKFLW-` for workflow). They are distinct
from the identifiers used by sibling amd-ph-core pipelines.
