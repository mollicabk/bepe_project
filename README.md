# Multimodal Neurovisceral Integration under HRV Biofeedback

Computational methods for the multimodal integration of physiological signals
(EEG, ECG/HRV, corrugator EMG, and facial thermography) to characterize the
neurovisceral system and its reorganization under heart-rate-variability
biofeedback (HRV-BFB) breathing during an active-avoidance task.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

> **Status:** work in progress. This repository is being developed as part of a
> FAPESP research internship abroad (BEPE). Modules are added as the analysis
> pipeline is implemented; sections marked *(planned)* are not yet available.

---

## Overview

This repository provides an open, reusable pipeline to integrate four
simultaneously recorded physiological modalities and relate them to affective
state, task phase, and behavioral performance. It addresses four analytical
challenges of multimodal physiological data — heterogeneity, differing temporal
scales, high dimensionality relative to sample size, and missing/degraded
segments — by adapting techniques from computational genomics and multimodal
machine learning.

The pipeline is organized in three fronts:

1. **Joint latent representation** — a shared low-dimensional space across
   modalities (Multi-Omics Factor Analysis / MOFA as the primary method, with
   autoencoders and similarity network fusion as alternatives).
2. **Cross-modal coupling** — reconstruction of each modality from the others to
   build a quantitative neurovisceral coupling map and to recover degraded
   windows.
3. **Prediction and classification** — models for affective state and task phase
   (SVM baseline; temporal convolutional networks, attention, and graph neural
   networks), evaluated against the baseline.

All predictive analyses use subject-wise cross-validation and permutation tests,
with fixed random seeds for reproducibility.

## Scientific context

This code supports an Undergraduate Research project (Iniciação Científica) and
an associated FAPESP research internship abroad (BEPE) carried out at the
Division of Biomedical Information Analysis, Medical Institute of Bioregulation,
Kyushu University, in collaboration with the laboratory of Prof. André Fujita
(IME, University of São Paulo).

- **Host supervisor:** Prof. Masao Nagasaki (Kyushu University)
- **Home advisor:** Prof. André Fujita (IME-USP)
- **Data:** collected under a protocol approved by the Research Ethics Committee
  of the University of São Paulo (CAAE: 90968725.9.0000.5561).

## Repository structure *(planned)*

```
.
├── data/            # data loading and consolidation (no raw data is shared)
├── src/             # pipeline source code
│   ├── preprocessing/   # temporal alignment, feature extraction, HDF5 assembly
│   ├── latent/          # joint latent representation (MOFA, AE, SNF)
│   ├── coupling/        # cross-modal imputation and coupling maps
│   ├── prediction/      # SVM baseline and deep models
│   └── validation/      # subject-wise CV, permutation tests, GLMMs
├── notebooks/       # exploratory and example notebooks
├── results/         # generated figures and tables (not versioned)
├── environment.yml  # or requirements.txt
├── LICENSE
└── README.md
```

## Requirements

Core dependencies *(to be pinned in `environment.yml` / `requirements.txt`)*:

- Python ≥ 3.10
- [MNE-Python](https://mne.tools/) — temporal alignment of modalities (BSD-3)
- [NeuroKit2](https://neuropsychology.github.io/NeuroKit/) — peripheral signal
  descriptors, e.g. HRV, EMG envelope (MIT)
- [h5py](https://www.h5py.org/) — HDF5 storage
- [mofapy2](https://github.com/bioFAM/mofapy2) — Multi-Omics Factor Analysis
  (LGPL-3.0; used as an imported library)
- scikit-learn — SVM baseline and utilities
- PyTorch — deep models *(planned)*

> **Note on licensing of dependencies:** this project is released under the MIT
> license. `mofapy2` is distributed under the LGPL-3.0 and is used here as an
> imported library without modification, which is compatible with an MIT-licensed
> codebase.

## Installation *(planned)*

```bash
git clone https://github.com/<org-or-user>/<repo-name>.git
cd <repo-name>
conda env create -f environment.yml   # or: pip install -r requirements.txt
conda activate <env-name>
```

## Usage *(planned)*

The pipeline runs in stages, from consolidated data to final results:

```bash
# 1. Consolidate and align modalities into an HDF5 store
python -m src.preprocessing.build_dataset --config configs/example.yaml

# 2. Learn the joint latent representation
python -m src.latent.fit_mofa --config configs/example.yaml

# 3. Estimate cross-modal coupling
python -m src.coupling.run --config configs/example.yaml

# 4. Train and evaluate predictive models
python -m src.prediction.train --config configs/example.yaml
```

(Exact commands and configuration options will be documented as modules are added.)

## Data availability

Raw physiological recordings are **not** included in this repository. Access to
de-identified data may be considered on reasonable request and is subject to the
approved ethics protocol (CAAE: 90968725.9.0000.5561). Example or synthetic data
for testing the pipeline may be provided separately.

## Reproducibility

- Subject-wise cross-validation (leave-one-subject-out or subject-grouped k-fold).
- Hyperparameter tuning on internal validation splits only.
- Statistical significance assessed via permutation tests.
- Fixed random seeds and versioned, documented code throughout.

## Citation

If you use this code, please cite it. A citation file (`CITATION.cff`) will be
added; in the meantime:

```
Mollica B. K. , Fujita A., Nagsaki M.(2026). Multimodal Neurovisceral Integration under HRV
Biofeedback. https://github.com/mollicabk/bepe_project.git
```

## Funding

This work was supported by the São Paulo Research Foundation (FAPESP): BEPE
grant #2026/xxxxx-x and thematic grant #2023/18337-3; and by CNPq grants
#443972/2024-9 and #446168/2024-6. The opinions, hypotheses, and conclusions or
recommendations expressed in this material are those of the author and do not
necessarily reflect the views of FAPESP.

## Acknowledgments

Developed with the support of the laboratory of Prof. Masao Nagasaki (Medical
Institute of Bioregulation, Kyushu University) and the laboratory of Prof. André
Fujita (IME-USP), with infrastructure from CEPID NeuroMat (NUMEC-USP).

## License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for details.

## Contact

Bruno Kleine Mollica — <bkmollica@usp.br>
