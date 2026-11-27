# MyoGraph-Fusion

Research implementation accompanying the manuscript **MyoGraph-Fusion: Robust Anatomical Graph Factorization and Adaptive Nonlinear Fusion for Skeletal Muscle MRI Analysis**.

This repository contains the archived Python implementation and selected aggregate experimental results. It is a research method for sampled cross-sequence MRI signal regression, not a clinically validated diagnostic or segmentation tool. The manuscript reports exploratory acquisition-grouped evaluation on HuashanMyo, Folkhälsan and a secondary lumbar cohort, and retrospective external transfer on MyoSegmenTUM thigh MRI.

## Contents

- `code/`: original preprocessing, graph factorization, fusion, baselines, statistical analysis, robustness, conformal calibration and plotting scripts. Only the legacy audit script's results directory was corrected for this distribution.
- `results/`: selected archived aggregate tables, including the final nine-method comparison (`bspc_summary.csv`) and 24-test Holm family (`bspc_paired.csv`). The historical filenames are retained because scripts depend on them; they do not indicate publication in BSPC.
- `nodes/`, `pdff_nodes/`: local directories for derived data; no participant-level data are included.
- `overleaf/figures/`: local output directory for generated figures; manuscript and MRI images are not included.

## Setup

Use Python 3.11 or 3.12 on Linux, with libarchive available for RAR extraction. The archived dependency versions are in `requirements.txt`; install the CPU PyTorch wheel from its index. Compatibility of these exact versions on your system has not been tested for this distribution.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install torch==2.10.0+cpu --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements.txt
```

## Data access and reproduction

Obtain the original archives independently, subject to their terms of use. See [DATA_ACCESS.md](DATA_ACCESS.md) for sources and expected filenames. Original MRI volumes, node descriptors, scan-level predictions and scan-level audit outputs are deliberately not redistributed. The supplied aggregate outputs are historical outputs, not independently reproduced by this packaging step.

Run from the repository root. `DATA` below is the local path containing the original archives. The extraction scripts depend on the original archive layout; inspect errors and compare the resulting acquisition counts before training.

```sh
python code/prepare.py DATA nodes --skip-thigh
python code/fusion.py
python code/modern.py
python code/neural_benchmark.py
python code/shared_ensemble.py
python code/final_report.py
python code/journal_analysis.py
python code/quadratic_baseline.py
python code/robustness_calibration.py
python code/pdff_validation.py DATA --workers 2
python code/extended_report.py
python code/architecture.py
python code/figures.py DATA
python code/final_benchmark.py
```

These commands regenerate local results and may overwrite archived aggregate CSVs. Preserve a separate copy for comparison. The full original-image pipeline requires the original archives and `Table2.csv`; no synthetic substitute is supplied. The scripts have been syntax-checked but end-to-end execution and dataset provenance have not been independently verified in this release preparation.

## Interpretation

The fat-to-total stored signal ratio is distinct from independently calibrated PDFF. STIR prediction uses stored intensity. The input water signal contributes algebraically to the ratio target. Reference anatomical masks and finite target support are used for sampling. Participant-level independence is not established for all internal cohorts. Official TabM and TabPFN were not evaluated. Descriptor perturbations do not represent raw MRI corruption; external transfer has substantial positive bias. Benefits vary by cohort.

## Citation and rights

See `CITATION.cff` for the manuscript's current author list. A persistent DOI may be added after an actual Zenodo deposit. No public reuse license has been granted in this package; the authors/institution must confirm the applicable code license and authority to redistribute the material before public release. Dataset rights remain with their respective owners.
