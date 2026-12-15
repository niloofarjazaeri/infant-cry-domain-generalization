
# Cross-Domain Infant Cry Classification

### Efficient Sequential Learning and Calibrated Posterior Fusion for Healthcare AI

[![arXiv](https://img.shields.io/badge/arXiv-2603.02245-B31B1B?style=flat-square)](https://arxiv.org/abs/2603.02245)
![Conference](https://img.shields.io/badge/IEEE-EMBC_2026-00629B?style=flat-square)
![Research](https://img.shields.io/badge/Research-Healthcare_AI-00897B?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Overview

Developing robust infant cry classification systems remains
challenging due to heterogeneous recording environments,
limited annotated data, class imbalance, and distribution
shifts across datasets.

This research investigates efficient sequential learning
and uncertainty-aware posterior fusion to improve
cross-domain infant cry classification.

## Publication

**LMU-Based Sequential Learning and Posterior Ensemble
Fusion for Cross-Domain Infant Cry Classification**

IEEE Engineering in Medicine and Biology Conference
(EMBC), 2026 — Oral Presentation.

[Read the research paper](https://arxiv.org/abs/2603.02245)

## Research Contributions

- Multi-branch convolutional acoustic representation learning.
- Integration of MFCC, STFT, and fundamental-frequency features.
- Efficient sequential learning using Legendre Memory Units.
- Calibrated posterior ensemble fusion.
- Entropy-gated weighting of domain-specific predictions.
- Cross-domain evaluation of infant acoustic classification.

## Framework Overview


## Proposed Architecture

<p align="center">
  <img src="assets/architecture.png"
       alt="LMU-based infant cry classification framework"
       width="900">
</p>

<p align="center">
  <em>Figure 1. Overview of the proposed multi-branch
  acoustic representation learning, LMU-based sequential
  modelling, and calibrated posterior ensemble framework.</em>
</p>

For the complete architectural formulation and training
methodology, see our [research paper](https://arxiv.org/abs/2603.02245).


## Research Areas

| Area | Research Focus |
|---|---|
| Biomedical Audio | Infant acoustic representation |
| Sequential Learning | Efficient temporal modelling |
| Domain Generalization | Cross-dataset robustness |
| Trustworthy AI | Calibration and predictive entropy |
| Healthcare AI | Non-invasive acoustic monitoring |

## Experimental Evaluation

The research investigates cross-domain classification,
class-specific performance, macro-F1, and the effectiveness
of calibrated posterior fusion.

Detailed experimental results are available in the
[research manuscript](https://arxiv.org/abs/2603.02245).

## Repository Status

Research implementation and reproducibility materials
are being progressively organized.

Additional implementation details, experiment configurations,
and evaluation utilities will be included subject to
research collaboration and data-sharing permissions.

## Limitations

This project is intended for research purposes.
It is not a clinically validated diagnostic system.

Further external validation is required to establish
generalization across populations and recording conditions.

## Future Research Directions

- Self-supervised audio foundation models
- Generative biomedical audio
- Low-resource acoustic classification
- Uncertainty-aware health sensing
- Efficient on-device machine learning


## Research Documentation

| Document | Description |
|---|---|
| [Research Paper](https://arxiv.org/abs/2603.02245) | Scientific methodology and experimental results |
| [Dataset Card](docs/dataset_card.md) | Data provenance, domain shift, and responsible usage |
| [Scientific Limitations](docs/limitations.md) | Generalization challenges and research limitations |
| [Citation](CITATION.cff) | Standardized publication citation |

## Reproducibility Statement

This repository accompanies our research on
cross-domain infant cry classification.

Research implementations and reproducibility
materials are being organized for public release,
subject to collaboration agreements and
data-sharing permissions.

## Responsible AI Statement

This project investigates uncertainty-aware and
generalizable machine learning for biomedical audio.

It is intended for research purposes and is not
a clinically validated diagnostic system.


## Citation

Please cite the associated research paper:

https://doi.org/10.48550/arXiv.2603.02245

## Author

**Niloofar Jazaeri**

Ph.D. Candidate in Computer Science
University of Ottawa

Machine Learning | Healthcare AI | Biomedical Audio |
Foundation Models | Trustworthy AI

[GitHub Profile](https://github.com/niloofarjazaeri)
