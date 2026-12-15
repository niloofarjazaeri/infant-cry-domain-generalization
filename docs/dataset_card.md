
# Dataset Card

## 1. Overview

This dataset card accompanies the research publication:

**LMU-Based Sequential Learning and Posterior Ensemble
Fusion for Cross-Domain Infant Cry Classification**

IEEE EMBC 2026.

[Research manuscript](https://arxiv.org/abs/2603.02245)

The study investigates efficient sequential learning
and calibrated posterior fusion across heterogeneous
infant acoustic domains.

## 2. Dataset Sources

### 2.1 Baby2020

**Original researchers:** Chunyan Ji, Ming Chen,
Bin Li, and Yi Pan.

**Original publication:** Infant Cry Classification
with Graph Convolutional Networks (2021).

[Original research paper](https://arxiv.org/abs/2102.02909)

#### Study Subset

| Property | Value |
|---|---|
| Age range | 0–3 months |
| Recordings | 2,190 |
| Duration | 1–7 seconds |
| Sampling rate | 16 kHz |
| Background noise | Low |
| Grouping identifiers | Infant and session |

#### Class Distribution

| Category | Recordings | Proportion |
|---|---:|---:|
| Hungry | 590 | 26.94% |
| Sleepy | 1,000 | 45.66% |
| Awake | 600 | 27.40% |
| **Total** | **2,190** | **100%** |

#### Access and Usage Restrictions

Baby2020 is used for research purposes only,
subject to the original dataset owner's approval
and applicable data-sharing conditions.

For access requests, contact:

**Dr. Chunyan Ji**  
Associate Professor, Computer Science  
Beijing Normal-Hong Kong Baptist University

- Email: [chunyanji@bnbu.edu.cn](mailto:chunyanji@bnbu.edu.cn)
- Academic profile: https://staff.bnbu.edu.cn/chunyanji/en

The dataset is not hosted or redistributed
by this repository.

### 2.2 Baby_Crying

Baby_Crying is an infant acoustic dataset
referenced in our research manuscript.

#### Dataset Characteristics

| Property | Value |
|---|---|
| Recordings used | 371 |
| Recording duration | 7–30 seconds |
| Average duration | Approximately 20 seconds |
| Original sampling rates | Variable |
| Processed sampling rate | 16 kHz |
| Background noise | Moderate |
| Original class count | 5 |
| Grouping identifiers | Session |

#### Access

- Platform: Baidu AI Studio
- Dataset: The Baby_Crying Database
- Reference year: 2021
- Source: https://aistudio.baidu.com/datasetdetail/84370

Researchers should obtain the dataset directly from
its original source and review the applicable
licensing and usage conditions.

## 3. Cross-Domain Characteristics

The two datasets exhibit differences in:

- Recording duration and acquisition conditions.
- Background noise and acoustic interference.
- Class distributions and annotation protocols.
- Available infant and session identifiers.
- Dataset-specific label spaces.

These differences motivate the investigation of
domain generalization and calibrated posterior
ensemble fusion.

## 4. Acoustic Preprocessing

The research framework incorporates:

- Audio resampling to 16 kHz.
- Mel-frequency cepstral coefficients (MFCC).
- STFT log-power representations.
- Fundamental-frequency estimation using CREPE.
- Pitch-confidence information.
- Waveform energy representations.
- Temporal alignment of acoustic features.

The common temporal representation uses 233 frames,
as described in the research manuscript.

## 5. Evaluation Protocol

The study uses group-level, leakage-aware
training, validation, and testing partitions.

- 20% of the data reserved for testing.
- 80% allocated to training and validation.
- 10% of the training portion reserved for validation.
- Five independent random-seed splits.
- Infant-level or session-level grouping,
  depending on identifier availability.

Validation data are used for model selection,
early stopping, and temperature calibration.

Held-out test data are reserved for final evaluation.

## 6. Intended Use

- Infant acoustic classification research.
- Biomedical signal processing.
- Cross-domain machine learning evaluation.
- Sequential representation learning.
- Model calibration and uncertainty analysis.
- Research on efficient healthcare AI systems.

## 7. Limitations

The datasets have limited population coverage,
heterogeneous recording protocols, and potentially
subjective annotations.

Session identifiers do not necessarily establish
infant-level independence when infant identifiers
are unavailable.

Results should not be interpreted as evidence of
universal clinical validity.

## 8. Privacy, Ethics and Redistribution

Infant acoustic recordings constitute sensitive
human-derived research data.

This repository does not distribute raw recordings,
participant information, private annotations,
or restricted research artifacts.

Data access and reuse must comply with the original
providers' ethical and licensing requirements.

The associated research is not intended for
standalone clinical diagnosis.

## 9. Acknowledgments

We gratefully acknowledge Dr. Chunyan Ji and
colleagues for their contributions to the Baby2020
dataset, as well as the original Baby_Crying dataset
contributors.

We also acknowledge the families and researchers
whose contributions make infant acoustic research
possible.

## 10. References

1. Ji, C., Chen, M., Li, B., & Pan, Y. (2021).
   Infant Cry Classification with Graph
   Convolutional Networks.
   https://arxiv.org/abs/2102.02909

2. The Baby_Crying Database (2021).
   https://aistudio.baidu.com/datasetdetail/84370

3. Jazaeri, N., Dajani, H. R., Janeczek, M.,
   & Bouchard, M. (2026).
   LMU-Based Sequential Learning and Posterior
   Ensemble Fusion for Cross-Domain Infant Cry
   Classification.
   https://arxiv.org/abs/2603.02245
