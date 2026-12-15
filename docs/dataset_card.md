
# Dataset Documentation

## Overview

This research investigates cross-domain infant cry
classification using heterogeneous acoustic datasets.

The primary objective is to evaluate generalization
across different data distributions rather than
relying exclusively on within-dataset performance.

## Datasets

| Dataset | Modality | Research Application |
|---|---|---|
| Baby2020 | Infant cry audio | Acoustic classification and cross-domain evaluation |
| Baby Crying | Infant cry audio | Independent acoustic domain and cross-domain evaluation |

Detailed dataset characteristics, sample counts,
label distributions, and experimental partitions
are provided in the associated research manuscript.

[Research manuscript](https://arxiv.org/abs/2603.02245)

## Acoustic Representations

The research framework integrates:

- Mel-frequency cepstral coefficients (MFCC)
- Short-time Fourier transform (STFT)
- Fundamental-frequency contours (F0)

These representations capture complementary
spectral and temporal characteristics of infant cries.

## Domain Shift Considerations

Potential sources of distribution shift include:

- Recording equipment and microphone characteristics.
- Environmental and background noise.
- Infant-specific acoustic variability.
- Recording and annotation protocols.
- Differences in class distributions.

## Evaluation Integrity

The research uses leakage-aware data partitions.

Reproduction of the experiments should preserve
the original data partitioning protocol described
in the manuscript.

Dataset preprocessing, model selection, and
calibration must avoid using held-out test labels.

## Data Access

The datasets are not redistributed through this
repository.

Researchers must obtain access through the
appropriate dataset providers and comply with
their original usage and licensing conditions.

## Privacy and Ethical Considerations

Infant acoustic recordings may contain sensitive
information about infants and their caregivers.

Users of these datasets are responsible for
appropriate data protection, ethical approvals
where applicable, and compliance with relevant
data-sharing agreements.

Raw recordings and identifiable participant
information must not be committed to this
repository.

## Intended Use

- Biomedical audio research
- Acoustic representation learning
- Cross-domain machine learning evaluation
- Sequential architecture benchmarking
- Uncertainty-aware model evaluation

## Out-of-Scope Use

This dataset documentation and associated research
do not establish clinical diagnostic validity.

The research should not be used as a substitute
for professional medical assessment.

## Reference

Jazaeri et al. (2026).
LMU-Based Sequential Learning and Posterior Ensemble
Fusion for Cross-Domain Infant Cry Classification.

https://arxiv.org/abs/2603.02245
